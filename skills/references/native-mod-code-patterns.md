# Native mod code patterns: structure, plumbing, guards

The four studied implementations are small because their code is shaped, not because they do
little. This reference collects the code-level patterns they share: how to lay out the project, how
to keep raw-memory access in one place, how to write a detour that cannot leak state, and which
C++ habits keep the hot path safe. It complements the technique references; nothing here names a
specific game build.

## 1. Project layout that stays testable

```
src/core/*.hpp        pure logic, no platform or engine headers, host-testable
src/native/*.hpp/.cpp the ONLY units that touch the game image (profile, at, fn, vfn, exec)
src/feature/*.hpp     feature logic on top of interfaces, no raw memory helpers
src/lifecycle.cpp     import/export, gate, hook table, wiring
tests/                host tests for core; SDK stubs for units that include platform headers
tools/                signature generation, binary verification, packaging, checks
```

Rules that pay off:

- A pure header (math, parsing, layout, state machine) can be compiled and tested on the host in
  milliseconds. Anything that needs the game image goes through an interface the test can fake.
- Exactly one translation unit owns the address table and the read/write helpers. Every other
  unit calls typed wrappers, so a wrong offset is one edit, not a search.
- Feature units never include platform or engine headers; they take small structs and callbacks.
  This is what lets a lifecycle unit be tested with stubbed SDK headers.

## 2. Lifecycle skeleton

```cpp
class Mod final {
public:
    static Mod &instance();
    bool load(const pl::mod::ModContext &ctx);   // prepare, gate, create dirs
    bool enable();                               // register UI, install hooks
    bool disable();                              // invalidate state, remove UI
    bool unload();                               // release, unhook
};
PL_REGISTER_MOD(Mod, Mod::instance())
```

- `load`: read config, capture only the values you are allowed to keep, run the build gate, and
  fail closed before touching anything. Do not install hooks here unless the host guarantees the
  image is mapped and settled.
- `enable`: publish UI, install hooks/patches, start workers. Every failure unwinds what was
  already done.
- `disable`: flip the active flag first, invalidate sessions, unregister UI, stop workers.
- `unload`: release handles; if the library is linked non-deletable, only clear a liveness flag.
- Wrap every callback body in `try/catch (...)`; an exception crossing the loader or the game is a
  crash, not an error.

## 3. The only raw-memory file

```cpp
inline std::uintptr_t base();                       // module base, resolved once
template <class T> T at(const void *p, std::size_t off);   // memcpy read, never a cast store
template <class F> F fn(Entry e);                   // typed function pointer from the profile
template <class F> F vfn(const void *obj, int slot);       // vtable slot, null-safe
inline bool in_code(std::uintptr_t address);        // inside an executable segment
inline bool valid_vec(Vec v);                       // finite and in world range
```

Patterns:

- The profile is a `constexpr` array of `{name, rva, pattern}`; `fn()` looks up by name, `vfn()`
  reads the vtable pointer then the slot and refuses anything outside executable code.
- `at<T>` copies bytes into a local; it never binds a reference to a guessed layout. Callers
  validate pointers and values before use.
- One `resolve()` runs at load: base + range check + full pattern compare, or nothing. There is no
  runtime scan and no "try the next candidate" path.

## 4. Hook table with rollback

```cpp
struct HookSpec {
    const char *name;
    void *target;
    void *detour;
    void **original;
    bool installed{};
};

bool install_all(std::span<HookSpec> hooks);   // stop at first failure
void remove_all(std::span<HookSpec> hooks);    // reverse order, idempotent
```

Detour shape:

```cpp
static Ret detour(Args... args) {
    Ret result{};
    if (original) result = original(args...);      // always first
    if (!g_active.load(std::memory_order_acquire)) return result;
    try {
        observe(args...);                          // read-only or append-only
    } catch (...) {
        report_once("observe");                    // no exception escapes
    }
    return result;
}
```

- Head-replacement patches are different: read the current bytes, compare with the expected
  original, apply, and record the handle for revert. Never write without the comparison.
- `remove_all` runs in reverse install order so a later hook never sees a half-removed chain.

## 5. RAII guards: restore in the destructor

```cpp
struct ColourGuard {
    void *a{}, *b{};
    Colours old_a{}, old_b{};
    explicit ColourGuard(void *a_, void *b_);      // snapshot both
    ~ColourGuard();                               // restore both, main then dark
};

struct MatrixGuard {
    void *owner{};
    void *top{};
    ~MatrixGuard();                               // pop through the guard
};

struct ScopedCurrent {
    T *previous;
    explicit ScopedCurrent(T *next) : previous(current) { current = next; }
    ~ScopedCurrent() { current = previous; }
};
```

- Guard objects live on the stack; early returns and exceptions still unwind them.
- Restore in reverse order of acquisition; never restore only the first of a pair.
- A guard that captured a null target must be a no-op, not a crash.

## 6. Identity checks and fail-open shape

```cpp
if (!client || vtable_of(client) != base() + kClientVtableRva) { report_once("client"); return; }
if (!in_code(target)) return;
if (!std::isfinite(v.x) || std::abs(v.x) > kWorldLimit) return;
```

- Identify an object by its vtable **address point** first; only then read fields or call slots.
- Re-derive scene pointers each frame/sample; do not cache an engine pointer across frames.
- Keep one deduplicated error line per failure (`lastFailure` compare) so logs stay readable.
- On any doubt: return the original result and draw nothing. A missing feature is recoverable.

## 7. Threading idioms

- Flags the hot path reads: `std::atomic<bool>` with acquire/release; data: one mutex.
- Tick side never waits for IO: `std::unique_lock lock(mutex, std::try_to_lock)` and skip the frame
  when the lock is busy.
- Worker side: condition variable for "work available", timer for polling, IO outside the lock,
  results moved in under a short lock.
- Register process-wide callbacks once (`std::once_flag`); the host often has no unregister, so
  gate behaviour on your own flag instead.
- Shutdown order: stop and join workers **before** removing hooks; flush final state.
- Snapshot shared state under the lock, release, then call host/engine APIs — never the reverse.
- **JNI polling worker on a native thread**: obtain `JavaVM*` from the host lifecycle argument
  (never from a random thread-local JNIEnv lookup). Inside the worker call
  `AttachCurrentThreadAsDaemon(&env, &args)` once and `DetachCurrentThread()` once at exit;
  loop until an atomic `stop` flag is set (sleep ~50–100 ms between iterations, never hold a
  mutex across JNI calls or sleeps). Guard every JNI lookup with `ExceptionCheck()` →
  `ExceptionClear()` (plus `DeleteLocalRef` on local refs you don't promote via
  `NewGlobalRef`); cap class/method resolution retries (e.g. 16 attempts total) so a missing
  optional host class cannot spam the log or retry forever. Cache the `jclass` global ref and
  `jmethodID`/`jfieldID`s once, store polled booleans into `std::atomic<bool>` flags read by
  render/game hooks, and in `disable()`/`unload()` set `stop = true` then `join()` the thread
  **before** releasing global JNI refs from an attached thread. Use it to detect the host's
  own HUD editor / mod menu open flags so custom touch controls and HUDs pause or yield to
  the host instead of drawing on top and swallowing taps meant for the editor.

### 7b. Input safety: paired swallowing, edge+level capture and epoch-scoped action queues

Input hooks run on input/UI callback threads while gun/game logic runs on game or render
threads. Three tiny pure-C++ components prevent most stuck-button and ghost-click bugs.

1. **Paired press/release swallowing latch.** Never decide whether to swallow an *up/release*
   event independently from whether its *down/press* was swallowed:
   ```cpp
   struct SwallowDecision { bool cancel; bool pressSwallowed; };
   // Caller stores pressSwallowed per button between events and feeds it back in:
   inline SwallowDecision swallowDecision(bool down, bool swallowPress, bool pressWasSwallowed) {
       if (down) return {swallowPress, swallowPress};
       return {pressWasSwallowed, false};
   }
   ```
   If the player pressed with empty hand (press went to vanilla) and switched to your custom
   mode before releasing, swallowing the release leaves vanilla believing the button is still
   held — causing endless attack/use repetition. Keep the decision pure and unit-test all
   `(down, swallowPress, pressWasSwallowed)` combinations.
2. **Edge + level state cell (`HeldInput`).** Input callbacks only write; game loop consumes:
   - `set(down)`: under a small mutex, if `down && !state.down` increment a rising-edge tap
     counter `taps = min(4u, taps + 1)`; set `state.down = down`.
   - `take()`: under lock copy `{down, taps}` out and reset `taps = 0` (keep `down`), return.
   - `reset()`: clear `{down=false, taps=0}` (call on screen open/close, focus loss, domain
     change and disable).
   A single-frame polling loop thus never misses rapid taps between frames (`taps`) and still
   knows whether the button is held for continuous fire (`down`).
3. **Epoch- and domain-scoped action queue (`InputDispatch`).** For discrete actions coming
   from HUD panels or custom overlay screens and executed on the game/render thread:
   - Each entry holds `{ fn, domain, epoch, key, timestamp }`. Define a small domain enum
     (e.g. `Gameplay`, `PanelA`, `PanelB`, `Weapon`, `System`).
   - **Generation (`epoch`) counter**: on screen/mode switch or cancel call `invalidate()`,
     increment `epoch_` and drop every queued non-`System` action. `push` accepts an optional
     `expectedEpoch`: if non-zero and not equal to current `epoch_`, drop immediately as
     stale and return success (caller treats already-obsolete clicks as handled, not as
     queue overflow). Result: a click queued on a panel that the player closed two frames
     ago never executes after closing.
   - **Domain matching on pop (`pop(currentDomain, allowed)`):** pop from front in a loop,
     discarding stale entries as you go: `System` actions always pass regardless of epoch,
     TTL or `allowed`; other domains require `epoch == epoch_ && allowed && fits` where
     `fits` is exact `domain == currentDomain` or a shared domain like `Weapon` allowed in
     both gameplay and equipment-panel states.
   - **Per-domain TTL**: gameplay actions expire after ~350 ms, panel/UI actions after
     ~1000 ms, `System` actions after ~10 s (compare against `steady_clock::now()` at pop
     time — never execute a delayed fire/attack click 2 seconds late).
   - **Coalescing (`replace` flag + `key`)**: for continuous/repeated adjustments (sliders,
     steppers, rapid tab clicks), if `replace` is true and the queue tail has the same
     `epoch_`, `domain` and `key`, replace `tail.fn` and `tail.timestamp` in place and count
     it as `coalesced` instead of growing the queue.
   - **Bounded capacity + failure signal**: fixed capacity (e.g. 32). When full on a
     non-replace push, increment `dropped` and return `false`. Have the caller respond to
     `push` returning `false` by setting an atomic `resetInputRequested` flag that the game
     loop services by resetting all `HeldInput` cells and cancelling input state — overflow
     degrades to *all buttons released* (fail-safe) rather than stuck buttons held down.
   - Maintain a small stats struct (`depth`, `peak`, `dropped`, `stale`, `coalesced`)
     retrievable under lock for diagnostics.

### 7c. Calling UI context virtual methods safely and replacing 2D GUI slot icons

When hooking the engine's GUI item renderer to draw your own 2D slot icon (custom item art
extracted from a pack):

- **Cross-check multiple vtable slots before using the context.** Cache the active UI
  render context pointer on the thread (`thread_local void* activeUiCtx`) inside your outer
  UI render hook. Before calling `drawImage`/`flushImages`/`getTexture` slots, verify that
  the context pointer is readable, its vtable is readable, **and** the addresses at three
  expected slots (e.g. slots 9, 11 and 33 in one known layout, confirmed by signature/disassembly
  on your pinned build) all equal your resolved anchor function addresses. Checking three
  slots proves this object really is that render context class, not another renderer sharing
  one slot index.
- **Only swallow the original draw once your replacement texture handle is ready.** Resolve
  your custom texture through the context's own texture-getter slot (pass a constructed
  engine resource-location object by value/reference matching the real ABI signature).
  Then check that the returned texture wrapper actually holds a non-null underlying client
  texture handle. **If it is null (texture not loaded yet) or the path lookup failed, fall
  through and call the original item-renderer function** so vanilla draws the standard item
  icon. Only when your texture is valid do you enqueue your draw and return early from the
  original without drawing it (also return early on foil/glint if you don't want vanilla
  enchantment glint drawn over your icon, or replicate foil intentionally). Never leave an
  item slot blank while a texture loads.
- **Batch by alpha and flush between groups**: iterate the queued icon list, draw icons
  consecutively with `drawImage` using full texture UV `(0,0)`–`(1,1)` and item position/size
  (`baseSize * scale`), track the running alpha; when the next icon's alpha differs from
  the running alpha by more than a small epsilon (~`0.02`), call `flushImages` once and
  start a new alpha batch; call `flushImages` once after the loop. Clamp alpha to `[0, 1]`
  and reject non-finite `x`/`y`/`scale` or absurd scale values (`scale <= 0.05` or `> 32`)
  before queuing.
- **Nested renders and frame scoping**: use a `thread_local` `renderDepth` counter and
  record `batchStart = queued.size()` on entry to the outer UI pass. When a nested icon
  renderer returns inside an outer draw, flush only icons `[batchStart, end)` (or let the
  outer frame's flush handle them in queue order — just pick one convention and don't flush
  twice or clear another layer's queued icons). At outermost exit resize the queue back to
  0. Cap icons per frame (e.g. 128) so corrupted UI loops cannot grow the vector unbounded.

## 8. One settings table

```cpp
struct SettingDef {
    const char *key;
    const char *title;
    SettingType type;
    const char *default_value;
    float min, max;
};
constexpr SettingDef kSettings[] = { /* one row per setting */ };
```

- `defaults()` derives the persisted map from the table (buttons excluded).
- `schema()` emits the host's control tree from the same rows; add a setting in one place.
- `apply_values()` parses, clamps to `[min,max]`, writes the canonical string back, and falls back
  to the default on invalid input.
- Persistence: `"key" "value"` lines, unknown keys dropped, missing keys defaulted,
  save through temp file + rename.
- Migration: a marker file forces a one-time default change without touching other values.

## 9. Protocol and text

- Tuple protocol: one action word, then strictly parsed fields, then the payload text as the rest.
- Parse numbers with `from_chars`/classic locale and reject trailing characters; colours as six hex
  digits plus forced alpha; ids as unsigned decimal; booleans as `"1"`/`"0"` (accept `true`/`false`).
- Replies are hand-built JSON with an escape helper (`"`, `\`, control chars) and a fixed error
  shape; never string-concatenate unescaped user text.
- JNI strings are modified UTF-8: they cannot carry supplementary characters. Move documents as
  byte arrays, or convert UTF-16 ↔ UTF-8 yourself with length bounds.

## 10. C++ habits worth keeping

- `std::string_view` in, owning type out; `[[nodiscard]]` on lookups; `std::optional` for
  "not available" instead of sentinel pointers.
- `std::exchange` for one-shot actions; `try_emplace` for caches; `std::clamp` for every user
  value; `std::array` + `constexpr` for tables.
- `static_assert` on every structure shared with the engine (size, alignment, offsets) — it is the
  cheapest ABI check in the project.
- Designated initialisers for command/config structs, so a new field cannot silently shift others.
- Export discipline: `-fvisibility=hidden` plus a version script that keeps exactly the host entry
  point global; link with `--no-undefined`, and use `-z nodelete` when a game thread may still be
  inside a detour at unload.
- **Floating-point `std::from_chars` on NDK libc++**: some NDK libc++ versions do not ship
  `from_chars(const char*, const char*, float/double, chars_format)`, which breaks
  `nlohmann::json` compilation. Supply a tiny compatibility header force-included with
  `-include <header.hpp>` on every translation unit (`target_compile_options` with
  `SHELL:-include ...` or xmake `add_cxxflags("-include", path, {force=true})`) guarded by
  `#if defined(__ANDROID__) && defined(_LIBCPP_VERSION)` that adds `std::from_chars` overloads
  for `double` and `float` inside `namespace std { inline namespace __ndk1 { ... } }` (note
  NDK libc++ puts symbols in inline namespace `__ndk1` — omitting `inline namespace __ndk1`
  declares `std::from_chars` in `namespace std` where nlohmann/json's lookup does not find
  it). Implement with `newlocale(LC_ALL_MASK, "C", 0)` cached in a function-local static
  `locale_t` and `strtod_l` into a stack buffer (up to 128 bytes, heap fallback for longer
  slices, always NUL-terminated). Reject leading whitespace and `+` like real `from_chars`,
  return `errc::invalid_argument` when `end == begin` and `errc::result_out_of_range` on
  `errno == ERANGE`, and for `float` parse via `double` then `static_cast<float>`.
- Hot path: no allocation, no file IO, no locks held across engine calls; reserve vectors once and
  reuse them.

## 11. Tests that catch real mod bugs

- Host-test the pure core: exact vertex counts for known inputs, winding, byte counts, layout
  round-trips, migrations, protocol parse errors, clamp behaviour, edge cases (NaN, empty,
  out-of-range) as first-class tests.
- Stub the SDK headers for host builds of lifecycle/worker units; single test binary per concern.
- Assert contracts rather than implementation: "unique hit at the expected address", "exactly N
  vertices", "packed archive equals the build output".
- Package self-audit: build the archive, reopen it, compare entries, hashes and the manifest.
- State explicitly what was not tested (device, GPU lifetime, WebView) in the release notes.

## 12. Checklist

1. One raw-memory unit; every other unit is testable on the host.
2. Profile resolved once; gate fails closed; no runtime scanning.
3. Hook table installs all-or-nothing and removes in reverse order.
4. Detours call the original first, never throw, and gate on an atomic flag.
5. Guards restore matrix/colour/current state in destructors, in reverse order.
6. Every object read is vtable-identified; every call target is exec-range-checked.
7. Failure is one deduplicated log line; the feature draws/does nothing.
8. Settings come from one table; persistence is temp+rename; values are clamped.
9. Tick never blocks on IO; workers joined before unhook.
10. Protocol input is strictly parsed; output is escaped; JNI text moves as bytes.
11. `static_assert` the layouts you share with the engine; export only the host entry.
12. Host tests assert exact counts and contracts; packaging verifies itself.