# Bridging a native mod with a behavior-pack add-on

How to combine a preloader native mod with a Script API behavior pack and resource pack so that:

- game-authority rules (damage, ammo/inventory consumption, crafting, permissions) run in the
  behavior pack's server-side script engine;
- presentation and feel (custom HUD, native interfaces, sounds, timing, camera feel) run in
  native code at frame rate;
- both directions talk over **existing engine command mechanisms** instead of a reverse-engineered
  script-VM binding;
- the feature **degrades gracefully** when the native mod is absent, disabled, on an unsupported
  build, or mid-reconnect, and plain clients without the native mod can still see essential
  visual feedback (hit markers, display models, sounds).

This note is deliberately abstract: it carries no mod or product names, no engine internal class
or function names, no addresses/offsets and no build-specific constants. Script API public method
names and JSON-UI format keys are given because they are official extension contracts.

Read it before combining a native mod with a behavior/resource pack, adding custom commands or
`/scriptevent` links, or shipping variants of one add-on over a shared native binary.

---

## 1. Split authority from presentation first

| Layer | Owns | Why |
|---|---|---|
| Behavior pack script (`@minecraft/server`, optional `@minecraft/server-ui`) | Server-side rules: hit/area checks, applying damage and knockback, consuming ammunition and items from real inventories, crafting recipes and material consumption, attachment/item exchanges, target/block interaction state, preferences for game rules, third-person sound/particle broadcasts | Runs on the logical server. Cheat-safe (client commands cannot conjure items or deal unvalidated damage), multiplayer-aware, and naturally persisted or owned by game rules |
| Native mod `.so` | Client-side feel and UI: frame-level input interpretation, trigger timing decisions, camera recoil/zoom/FOV/sensitivity, native HUD and custom workbench/refit-style panels, high-fidelity local audio playback, native-only visual enhancements | Script API ticks at 20 Hz with cross-VM overhead and cannot draw high-rate custom 2D HUD or low-latency client effects alone |
| Resource pack + JSON-UI | Vanilla-usable fallback UI (`ui/hud_screen.json` overlays), particle definitions, sound definitions for server-side broadcasts, non-native client visual feedback, and optionally **large binary/data archives that the native mod reads from disk** | Loads into every world that enables the behavior pack (via pack dependency), including clients without the native mod |

Core design rules:

1. **The behavior pack must remain playable without native.** Gate native takeover behind an
   explicit `nativeConnected` flag in per-player options that defaults to `false`. Whenever it
   is `false`, open standard Script API forms and run ordinary fallback logic; never make
   items uncraftable or blocks dead just because native is missing.
2. **Native UI is a view; the script is the judge.** Never trust a command's claimed item ID,
   target slot or crafting recipe. The script re-reads the sender's real inventory, held item,
   position and session on every command.
3. **State and ownership belong where the game already persists them;** keep cross-layer runtime
   chatter limited to *commands* (native asks script to perform an action) and *signals/tokens*
   (script notifies native of an outcome or event). For pure engine-persisted visual state on
   non-native displays, prefer the engine's own synced entity/block properties over native
   network synchronization.

---

## 2. How the two packages associate

### 2.1 Distribution: two installable packages, UUID pack dependency

- Ship the native part as a standard `.levipack` with **root-level** `manifest.json` and the
  native `.so` (see `build-deploy.md` §5d/§6 for verified root layout).
- Ship the add-on part as one `.mcaddon` zip containing two top-level pack folders (e.g.
  `<addon>_bp/` and `<addon>_rp/`). In the behavior pack's `manifest.json`, declare the
  resource pack's header `uuid` (and matching version array) inside `dependencies`, plus the
  script module dependencies on `@minecraft/server` (and `@minecraft/server-ui` if using forms)
  with exact pinned versions supported by your target engine, and a `modules` entry of type
  `"script"` with `"language": "javascript"` and `"entry"` pointing at your main script. Also
  include a `"data"` module in `modules` if the pack carries block/item JSON data.
- Because BP declares a dependency on RP's UUID, activating the behavior pack on a world pulls
  in the matching resource pack automatically. Users never pair UUIDs manually.
- Keep native's `manifest.json` `minecraft_versions` broad enough to load, and put the real
  compatibility decision in native code via exact build-id verification before installing hooks.

### 2.2 Shared item identity space

Behavior-pack custom items get clean string identifiers (for example one item identifier per
weapon/item in the pack namespace). Native must recognize exactly the same IDs and also map
them to its internal feature data entries:

- **Dynamic canonical ID maps built from data, not a hand-maintained list.** When native loads
  its data catalog, populate hash maps from both full `namespace:name` and bare `name` to the
  canonical `namespace:name` form for each category (items, ammo, attachments, blocks). Guard
  the maps with a small mutex when one thread registers them at pack load and render frames
  read them, or build the map completely and publish it once before hooks become active.
  Variant packs that contain fewer items then automatically register fewer known IDs without
  code changes.
- **Also accept legacy generic-carrier items plus NBT tags** for compatibility with older
  add-on editions: read the item's `userData` compound tag and look up known string tags
  (such as an item-subtype ID key) and numeric/boolean state keys. Read compound-tag trees
  with node-type validation before casting node payloads (`byte`/`int`/`string` type tags
  checked by integer enum value).
- **Harden every item-stack read** with mapped-page checks and structural sanity checks:
  validate stack pointer, shared item-ref pointer and inner item pointer non-null and inside
  readable memory; check stack count byte `> 0` and item valid flag byte non-zero before
  calling the item raw-name getter; treat a raw name without `:` as belonging to the default
  namespace when matching vanilla-style IDs and as your namespace only when explicitly mapped.

---

## 3. Native → Script API: command-request packets driving custom commands

### 3.1 Why custom commands instead of calling script functions

Registering custom commands in the behavior pack and sending them as ordinary client command
requests gives you, for free:

- real command-origin metadata construction on the server — `origin.sourceEntity` is the
  actual sending player entity, with zero manual construction of engine origin structs;
- automatic parameter parsing and type checking (`Integer`, `Float`, `String`) by the
  engine's command parser;
- execution through the engine's own server network handler — so you can verify transport
  by counting calls to the command-packet server handler separately from commands sent;
- **no requirement that world cheats are enabled**, provided you set the Script API custom
  command registration fields `permissionLevel` to the open/any-player level and
  `cheatsRequired: false` (`cheatsRequired: false` is essential for normal survival worlds).

### 3.2 Native command queue and pump

Use a small mutex-guarded `std::deque<std::string>` of pending command strings with bounded
size and rate:

- Capacity cap around 32 entries: when full, drop the oldest entry before pushing the new one
  (a fresh action matters more than a stale queued shot).
- Drain at most ~6 commands per frame on the frame pump.
- Run the pump from your outermost frame/render hook on the main/render thread (serialize with
  `std::try_to_lock` on a dispatch mutex so re-entrant renders do not double-pump).
- **Drop the pending queue whenever gameplay conditions fail.** Check `inWorld && !inMenu`
  (and player pointer valid) right around the flush; if in a menu or not holding a valid state,
  clear both pending commands and pending recoil/look deltas instead of letting them fire
  later when the player closes a screen.
- Keep atomics for `commandsSent`, `serverCommandPacketsHandled`, and `scriptEventsExecuted`
  and surface them in diagnostics — the three numbers immediately tell you which hop broke.

### 3.3 Constructing and sending the command packet

Do not hand-construct an engine packet from raw stack bytes (its string member has a non-trivial
constructor and destructor). Instead:

1. Resolve three engine functions from your pinned build profile (verified by build id + masked
   prologue bytes; call only from the render/main thread):
   - the **packet factory** that takes a packet ID integer and returns a smart pointer
     (`std::shared_ptr<void>` by value — match the ABI: return-by-value of a 16-byte pair uses
     `x8` sret on arm64 if your compiler's typedef hides it; declare the C++ function pointer
     signature as returning `std::shared_ptr<void>` so the compiler emits the sret call for
     you);
   - the client-instance method that returns its **packet sender pointer**;
   - the sender method that **sends a packet to the server** given sender `this` and a pointer
     to the packet object (verify exact parameter list from callers/disassembly).
2. Before building any packet, decompile the packet's **serialization (`write`) method** to
   confirm the in-object field layout for your exact build:
   - offset from the packet base pointer to the start of its derived-class payload (past the
     engine packet base/header fields);
   - within payload, offset of the command `std::string` field, offset of the origin-type
     byte field, and offset of any internal-source boolean flag.
   Never hardcode these offsets blindly across builds; store them in the same version-pinned
   layout table as your other offsets and bound-check them against a sane maximum struct size.
3. Per command in the batch:
   - call the packet factory with the command-request packet ID (obtain the ID for the build
     from network packet registration code rather than assuming an integer);
   - check the returned smart pointer non-null; the factory already ran the real constructor,
     so the `std::string` member at the confirmed payload offset is constructed and can be
     assigned to via `*reinterpret_cast<std::string*>(payloadPtr + cmdStrOffset) = command;`
     (assignment reuses/frees old allocation safely — do not placement-new over it without
     destroying first);
   - set origin type byte to the player-origin enum value (typically `0`, confirm in engine's
     own client-originated command send path);
   - set the internal-source boolean field to `false` so the server treats it as an external
     client command;
   - call the send method on the packet sender and keep the `shared_ptr` alive until after
     `send` returns. Log the first successfully dispatched command at `INFO` once per session.

### 3.4 Behavior-pack custom command registration and callback safety shell

Register all commands in `system.beforeEvents.startup.subscribe(ev => ...)` using
`ev.customCommandRegistry.registerCommand`. Common definition fields:

- `name`: `"<namespace>:<verb>"` (namespace required, lowercase).
- `permissionLevel`: open permission level enum (any player), and `cheatsRequired: false`.
- Parameters: mandatory or optional arrays built from
  `CustomCommandParamType.Integer` / `Float` / `String` with `{ name, type }` objects. Use
  `optionalParameters` when some trailing arguments can be omitted by older callers and give
  defaults in the callback.

Wrap every command callback in one shared registrar function so every command gets identical
guards before your handler runs:

```text
callback(origin, ...args):
  player = origin.sourceEntity
  if player invalid or player.typeId != player type id: return
  if requiresHeldItem and held item type not in your feature's profile map: return
  system.run(() => {                    // defer from command-parsing phase to safe tick phase
      if player invalid or spectator game mode: return
      if requiresHeldItem: re-read main-hand item NOW and re-check it is still the expected type
      try { handler(player, currentHeldItemTypeId, ...args) } catch { /* never throw out */ }
  })
```

Notice the **double check of held item** (once synchronously to reject obvious junk, once inside
`system.run` because several ticks may elapse before the deferred body runs).

Rules inside the handlers:

- **Derive target items from server state, never from command strings alone.** Look up the
  player's inventory component container and read `container.getItem(player.selectedSlotIndex)`
  on the server; check its `typeId` equals the expected ID before applying the action. For gun
  stats read the profile from that `typeId`, not from client-supplied damage numbers.
- **Rate-limit actions server-side per player ID with a token/time budget, not a naive fixed
  tick counter.** Compute theoretical step interval (e.g. `max(minInterval, referenceTicks *
  20 / rpm)` scaled to your tick units), accumulate budget capped at a small burst allowance
  (e.g. `min(cap, prevBudget + elapsedTicks)`); allow a shot when budget >= cost and subtract
  cost. Network jitter can release a small burst, but sustained fire cannot exceed the item's
  configured rate. Key the limiter map by `player.id` and clean entries on `playerLeave`.
- **Sanitize numeric parameters**: check `Number.isFinite`, clamp to `[min, max]`, round where
  integers are required, and enforce max counts/caps (pellets per shot, batch count, slot
  index bounds).
- **Don't blindly trust client aim or positions.** When native passes precise aim pitch/yaw
  for tight shots, verify ranges (`|pitch| <= 90`) and compare the direction vector computed
  from those angles against the server's `player.getViewDirection()` via dot product; adopt
  the client direction only when cosine similarity is high (e.g. `>= 0.9975`, ~4 degrees),
  otherwise fall back to the server's view direction.
- **Batch multi-hit damage within a tick.** When one shot or effect can hit the same target
  multiple times (e.g. shotgun pellets), accumulate per-entity damage, knockback and feedback
  flags into a `Map` and flush once at the end of the tick, so a 9-pellet shot applies damage
  in one or few applications rather than 9 stacked knockback impulses.
- **Session-bound actions must validate server-side sessions.** Before performing an action
  opened from a world block interaction (crafting, machine use), verify a server-side session
  record stored in a `Map` keyed by `player.id`:
  - player valid and not spectator;
  - session's recorded action kind matches the command's kind parameter;
  - same dimension (`player.dimension.id === session.dimension`);
  - session age `system.currentTick - session.tick` below a cap (e.g. 6000 ticks = 5 minutes);
  - Euclidean distance from player location to block center `<= 8` blocks;
  - `dimension.getBlock(session.position)?.typeId` still equals the expected block type (wrapped
    in `try/catch` in case the chunk unloaded).
- **Item-exchanging actions check and consume atomically in inventory terms.** Before consuming
  an ingredient (attachment part, recipe material), locate a real stack in the player's
  container whose `typeId` and item tag (`stack.hasTag(...)`) match requirements. Mutate by
  cloning the target item stack before attaching data, deduct ingredient stacks (set empty
  slot to `undefined` when amount reaches 0, else set reduced amount back), and when writing
  the result back to hand with `setItem` use `try/catch` that restores the deducted ingredient
  stack on failure. Return the previously installed item to inventory via an `addItem` loop
  that drops leftovers at the player's feet with `dimension.spawnItem` if inventory is full.

---

## 4. JS → Native: `/scriptevent` tokens intercepted at command execution

### 4.1 Sender pattern on the script side

Define one small helper and use it for **every** message from script to native:

```text
function notifyNative(player, token, channel = optionsFor(player).channel):
    if !channel or not /^[a-z0-9_-]+$/.test(token): return false
    try:
        return player.dimension.runCommand(`scriptevent <ns>:client_${channel}_${token} 1`).successCount > 0
    catch:
        return false
```

- **Token whitelist regex is a security boundary.** The token is interpolated into a command
  string. Restricting it to `[a-z0-9_-]+` (lowercase letters, digits, underscore, hyphen)
  makes quotes, spaces, command chaining and escape sequences impossible.
- Require `channel` to be non-zero (channel `0` means unassigned/unconnected — never emit
  bridge traffic before configuration arrives).
- Wrap `runCommand` in `try/catch` and return `successCount > 0` so callers can detect command
  failure and fall back to native-independent behavior.

### 4.2 Native interception of the script-event command

Hook the native C++ execution method of the `/scriptevent` command (located for your pinned
build profile). Do not unhook or block `/scriptevent` globally — other add-ons rely on it.

Inside the detour:

1. Read the command object's message-ID `std::string` member at its build-confirmed member
   offset (field layout confirmed from the command's constructor/serialization) using a safe
   reader for libc++ `std::string`:
   - Guard the string slot pointer with readable-page mapping checks.
   - Libc++ short-string optimization (SSO): byte 0's lowest bit `0` means short string; length
     is `byte0 >> 1`. Accept only lengths `1..22` (your prefixed tokens exceed 22 chars so they
     use the long layout anyway, but short handling makes the reader complete and self-testable).
     Read `len` bytes from `slot + 1`.
   - Bit `0` means long string: read `size_t` length from `slot + 8` and `char*` data pointer
     from `slot + 16` (using `memcpy` to avoid unaligned/type-aliasing UB). Accept length
     `1..96` only (tokens are short by design — a tiny max length bounds the copy and rejects
     garbage fields), verify the data pointer is readable for `length` bytes via a map check,
     and construct the local `std::string` from `(ptr, length)`.
2. Build a `static const std::string` prefix once per process:
   `"<ns>:client_" + std::to_string(sessionChannel()) + "_"`. **Filter on this prefix first.**
   - If the message ID does not start with this exact prefix: call the original method with
     the exact original arguments and return immediately. Zero interference with vanilla
     scripts, other add-ons, or other sessions.
3. For a matching message, work on a **local copy** of the string — never write into the
   command object's own string buffer. Replace the long prefix in the local copy with the
   canonical short prefix (e.g. `"<ns>:"`), then dispatch by prefix/lookup:
   - **Simple state flags**: set a `std::atomic<bool>` (`release` store) for handshake events
     such as `ready`, consumed later on the main thread with `exchange(false, acq_rel)`.
   - **Enum tokens via fixed table**: map strings (`"open_gun"`, `"open_ammo"`, `"hit"`,
     `"headshot"`, `"kill"` etc.) to small integer IDs; store the latest pending kind into an
     atomic (`store`) or increment per-kind atomic counters (`fetch_add`) for multi-occurrence
     events (hits/kills between HUD refreshes).
   - **Compact integer tuples for numeric data**: avoid shipping JSON strings over a hot
     script-to-native channel. Encode floats as milli-units integers joined by `_` (for
     example `<sx>_<sy>_<w>_<h>` for normalized screen boxes, or `<dim>_<x>_<y>_<z>_<face>`
     for world positions). Parse on the native side with `sscanf` (safe on fixed local C
     buffers since input is already whitelist-validated to no spaces/quotes) and **require the
     exact expected conversion count** (`== 4` or `== 5`), then scale back (`abs(v) * 0.001`)
     and clamp each dimension to safe bounds (`0.01..0.5`). Push into a small fixed-capacity
     ring buffer protected by a mutex for the consumer thread.
4. **Always call the original command execution at the end** for both matching and
   non-matching messages:
   - Original execution populates the command `output` normally, so `runCommand(...).successCount`
     on the JS side reflects genuine command success.
   - Original execution also fires the engine's script-event notifications, so you do not
     starve any legitimate `scriptEventReceive` subscribers.
   - Note that your local prefix rewrite does **not** affect what original sees — original
     still sees the full unique `<ns>:client_<channel>_<token>` ID, so native's internal short
     names never collide with vanilla's script-event ID validation.

### 4.3 Scope boundary you must state

The `scriptevent` hook intercepts `/scriptevent` **executed in the local process**. That works
seamlessly in single-player worlds and when hosting an integrated server inside the client
process. It **cannot** intercept `/scriptevent` run on a remote dedicated server process.
For a remote-server design, native→server commands over real packets still reach the server's
scripts, but server→local-native push over `/scriptevent` will not arrive at the local client
unless routed back via a client-visible packet or state the native client can observe (such as
title strings — §6). Document this boundary instead of assuming universal multiplayer reach.

---

## 5. Handshake, channel binding and dual-track UI takeover

### 5.1 Session channel and four-step challenge–response handshake

Generate one random positive session `channel` integer per native process lifetime (e.g.
`(randomValue & 0x3FFFFFFF) | 1` via `std::random_device`, yielding an odd positive integer
below `2^30`). It acts as a session nonce that separates this native instance from old instances,
other clients and random commands.

Protocol flow:

```text
Native                                              Behavior-pack script (server)
  │                                                     │
  │ 1. send custom command <ns>:preferences <ch> <flags> <n1> <n2> <n3> │
  │ ──────────────────────────────────────────────────> │ optionsByPlayer[player.id] = {
  │                                                     │   channel: ch,
  │                                                     │   native: old?.channel === ch && old.native,  // false on new ch
  │                                                     │   ...clamped flags & numeric params }
  │                                                     │
  │                                                     │ 2. since !cfg.native:
  │                                                     │ notifyNative(player, "ready", ch)
  │                                                     │ -> runCommand("scriptevent <ns>:client_<ch>_ready 1")
  │ 3. native hook sees <ch>_ready matching its own ch  │
  │ <────────────────────────────────────────────────── │
  │ sets atomic clientReady = true                      │
  │                                                     │
  │ 4. next main-thread frame pump consumes clientReady │
  │    -> queues /<ns>:ready <ch> custom command       │
  │ ──────────────────────────────────────────────────> │ ready handler:
  │                                                     │ if cfg?.channel === ch: cfg.native = true
```

Why each detail matters:

- **Only proves online after both directions are proven.** Step 1→2 proves script received
  native's command and native received script's event. Step 4 proves script can receive
  native's command *specific to that channel* again. Until step 4 completes, `native` is false
  and script stays on fallback behavior.
- **Automatic invalidation on process restart / reconnect.** When native restarts with a new
  random channel and sends `preferences`, `old?.channel === channel` evaluates false, so JS
  immediately drops `native` back to false. Native interfaces stop opening from script events
  (the old native process no longer runs anyway), and fresh handshakes re-establish `native=true`.
- **Throttled burst config sync.** Trigger sync whenever relevant settings change (flag a dirty
  boolean). In the main tick/send path, send `preferences` no more often than ~1.2 seconds
  apart, with a short burst budget (send 2–3 consecutive updates before clearing the dirty
  flag) so a dropped early packet doesn't leave script on old rules. Pack boolean options into
  one bitmask integer (`1, 2, 4, 8, ...`) and numeric options into small bounded integers; clamp
  identically on the JS side in a `arg(value, low, high, fallback)` helper.

### 5.2 Dual-track UI takeover (native panel vs Script API forms)

When the player interacts with a feature block (workbench, crafting station, refit station):

1. **Register interaction handlers both ways and deduplicate.** In `system.beforeEvents.startup`:
   - use `ev.blockComponentRegistry.registerCustomComponent("<ns>:<comp>", { onPlayerInteract(...) })`
     for custom block component keys written into block JSONs (any non-`minecraft:` component key
     in the block JSON `components` object triggers lookup of your custom component);
   - use `ev.itemComponentRegistry.registerCustomComponent("<ns>:<item_comp>", { onUse(...) })`
     for custom item components.
   Additionally subscribe `world.beforeEvents.playerInteractWithBlock` (set `ev.cancel = true`
   for non-sneaking interactions you want to suppress vanilla behavior on) and an
   `afterEvents` interaction subscription as a fallback. Because multiple subscriptions can
   fire for one tap, guard your shared `handleInteract(player, block)` with a `Map<playerId,
   lastTick>` cooldown (ignore if `currentTick - prevTick < 6` ticks). Check `!player.isSneaking`
   where sneaking means a different action.
2. **In the script's interaction handler** (scheduled inside `system.run` after guard checks):
   - Record the server-side session `{ kind, dimension, position, typeId, tick: currentTick }`
     in `workbenchSessions.set(player.id, session)`.
   - Decide UI route:
     ```text
     if (!optionsFor(player).native || !notifyNative(player, "open_" + kindToken)) {
         void openScriptFormRoot(player, session);   // full Script API fallback UI
     }
     ```
     When native is connected and `notifyNative` succeeds (command reached native's hook and
     executed), script opens **nothing** — native's hook recorded the pending kind atomically.
     When native is absent or disconnected, script opens its complete native-independent
     `ActionFormData` / `ModalFormData` forms.
3. **Native consumes `pendingKind` on the main-thread frame pump:**
   - Before opening the native panel, reset transient input state: invalidate the cross-thread
     input queue (increment epoch), reset held fire/aim/sneak inputs to up, stop recoil/look
     accumulation, and set local look input acceptance false until panel closes. Otherwise the
     tap/press that opened the panel keeps firing the gun behind the UI.
   - Open the native panel for that kind and trigger a UI redraw. Close the native panel
     automatically when the outer frame pump detects `inMenu` or invalid gameplay state.
   - Any "craft / equip / apply" click in the native panel sends a custom command to script
     (`<ns>:craft`, `<ns>:refit` etc.) — script validates the server session (§3.4) before
     applying anything.
4. **Make Script API forms resilient to form-busy and cancellation:**
   - `form.show(player)` rejects or resolves `{ canceled: true, cancelationReason:
     FormCancelationReason.UserBusy }` when another form is still open or closing. Wrap form
     display in an async helper that retries up to a bounded attempt count (e.g. 10) and waits
     between attempts with `await new Promise(resolve => system.runTimeout(resolve, 3))` (a
     small tick delay via Script API run-timeout, not a busy loop). On other exceptions return
     `undefined` and exit cleanly.
   - Always check `!res || res.canceled || res.selection === undefined` before indexing
     `res.selection`, and check `isEntityValid(player)` after every `await` because the player
     may have left or died while the form was open.
   - Structure multi-level forms (root categories → recipe list → detail/materials view → craft)
     with explicit `onBack` callbacks or closures and keep the current session context
     re-validated at the start of each level.
   - Show live readiness in button labels (e.g. `§aN/M ready` green badge vs `§7` grey, `§bFREE`
     in creative, material have/need lines) computed from `container.getItem` scans — these
     forms then look polished without any native code.

### 5.3 Per-player cleanup

Subscribe `world.afterEvents.playerLeave` and delete that player's keys from **every**
player-keyed `Map` in your script (rate limiters, melee cooldowns, option records, workbench
sessions, interact-tick cooldowns). Use `playerId` from the event rather than the invalid
entity object.

---

## 6. Third channel: invisible-Unicode title codes driving JSON-UI on every client

When you need a tiny visual signal on screen (hit crosshair flash, headshot vs kill color, brief
indicator) that must work **even on plain clients that do not have your native mod**, use the
vanilla title-text pipeline as a data bus.

### 6.1 Signal encoding via `setTitle`

- Choose a set of short strings made only of **invisible Unicode format characters** — for
  example combinations of two characters drawn from `U+2063` (invisible separator) and `U+2064`
  (invisible plus), giving 4 distinct 2-character codes: `U+2063 U+2063` (normal hit),
  `U+2063 U+2064` (headshot), `U+2064 U+2063` (kill), `U+2064 U+2064` (headshot kill).
  Do **not** include `§` formatting codes in these marker strings — `§` has special meaning
  in Bedrock text rendering and string comparisons.
- Trigger with `player.onScreenDisplay.setTitle(code, { fadeInDuration: 0, stayDuration: 0,
  fadeOutDuration: 6 })`: zero fade-in and zero hold make the title appear immediately, and the
  6-tick fade-out gives a short natural decay (which you will map onto an animation in JSON-UI).
- Because the characters themselves are invisible format characters, even if no resource pack
  is active they render no visible glyph text on screen.

### 6.2 Receiving them in `ui/hud_screen.json`

In Bedrock, a resource-pack file named `ui/hud_screen.json` overrides the vanilla HUD screen by
name **without** needing to be listed in `_ui_defs.json` (`_ui_defs.json` is only for extra,
non-vanilla screen files). Use `json-ui-extra-slots-and-buttons.md` style ordered composition
(`"namespace": "hud"` and root `modifications`) or ship the composed overlay cleanly so other
HUD tweaks merge cleanly (`insert_front` avoids reordering existing vanilla controls).

Technique details:

- **Reuse vanilla's own title animation and factory.** Vanilla's HUD creates title text through
  a named factory (the title factory name used in `hud_screen.json`). In your `hud_screen.json`,
  define a custom control and attach it via the engine's title factory pattern: set `"factory":
  { "name": "<vanilla_title_factory_name>", "control_ids": { "<vanilla_title_control_id>":
  "<your_panel_id>@hud.<your_panel_name>" } }` and insert a panel mounting it at the start of
  `root_panel.controls` via `"modifications": [{ "array_name": "controls", "operation":
  "insert_front", "value": { "<id>@hud.<your_layer>" : {} } }]`. Confirm exact factory and
  control id strings against the game's vanilla `ui/hud_screen.json` asset for your version.
  Set on your marker panel:
  `"alpha": "<vanilla_title_alpha_animation_binding>"` (read the vanilla title panel's `alpha`
  binding reference from the vanilla asset and reference the same animation name with `@`) and
  `"propagate_alpha": true`. Your marker now fades out automatically with vanilla's title alpha
  curve and you write zero timer code.
- **Visibility expressions bound to the global title string.** On each colored marker variant
  panel (`size` around 32×32 UI units, anchored center-to-center, `layer` above vanilla HUD
  elements):
  ```json
  "bindings": [
    { "binding_type": "global", "binding_name": "#hud_title_text_string" },
    {
      "binding_type": "view",
      "source_property_name": "(#hud_title_text_string = '<your two-codepoint string>')",
      "target_property_name": "#visible"
    }
  ]
  ```
  Put four rotated/offset corner images inside one panel for a crosshair flash, and tint each
  corner image via `"color": [r, g, b]` on its control reference instance (`{ "corner_0@...":
  { "color": [1, 0, 0] } }`) so one white-textured corner asset serves both white and red states.
- **Hide the vanilla text frame for your marker codes.** Override the vanilla `hud_title_text`
  title and subtitle frame controls in your `hud_screen.json` by adding the same pair of
  `bindings` where `source_property_name` is the negated disjunction of all your codes:
  `"(not ((#hud_title_text_string = '<c0>') or (#hud_title_text_string = '<c1>')) ...)"` →
  `#visible`. This stops vanilla from rendering invisible characters as a blank space gap in
  the title line or subtitle.

**Layering decision with native HUD:** this JSON-UI flash is your fallback and non-native-client
channel. A native HUD can also draw its own custom crosshair and kill-feed via scriptevent
tokens (§4). If both would draw a hit crosshair on top of each other, either use the native
crosshair for native clients and keep JSON-UI flash for non-native clients (suppress native's
duplicate crosshair when native hit-markers are active, or vice versa — explicitly pick one),
or assign them distinct jobs (e.g. native draws ammo/HUD panels while JSON-UI handles the tiny
center hit flash). Do not ship both drawing overlapping crosshairs by accident.

---

## 7. Resource pack as shared data repository + build-time variants

### 7.1 Put big engine-independent assets in the RP once; native reads them from disk

A Java-style data/asset archive (models, textures, sound files, data JSONs, logic scripts) can
be placed inside the resource pack (e.g. `gunpacks/<pack_name>.zip`) and packaged uncompressed
with `ZIP_STORED`. Then:

- `.mcaddon` carries the heavy data for both Script/RP users and native users — the `.levipack`
  stays tiny and contains only native code and UI icons/fonts.
- Native locates the archive on disk by scanning pack directories, then parses the zip itself
  (no dependency on engine asset-file callbacks or zip mount internals).

**Safe C++ zip reading rules for native:**
- Support standard zip central directory and ZIP64 end-of-central-directory locators when
  archives exceed 4 GB/65535 entries, reject multi-disk archives (`disk != 0` or
  `totalDisks != 1`), and reject offsets/sizes that point outside the file buffer before every
  pointer cast.
- Per entry, enforce a hard uncompressed size cap (e.g. 256 MiB) to block zip bombs, validate
  compressed size against uncompressed algorithm support, decompress with a fixed expected
  output size (`uncompress`/inflate to exact buffer length) and **verify CRC32** against the
  central directory entry before returning text to your parser.
- Normalize every lookup path to forward slashes, reject embedded NUL bytes and any path
  segment equal to `".."`, and ignore trailing-slash directory entries.
- Use lenient JSON parsing for upstream/community JSONs that contain comments or trailing
  commas. Strip comments with a combined regex token pass — `"(?:[^"\\]|\\.)*"|//[^\r\n]*|/\*[\s\S]*?\*/`
  replacing matches that start with `/` by empty string and keeping quoted strings intact —
  never strip `//` with a naive line split that cuts `https://` inside JSON string values.
  Handle UTF-8 BOM (`utf-8-sig` equivalent).

**Multi-root path search in native (survives launcher-specific storage layouts):**
Build a deduplicated ordered list of candidate directories (`std::vector<std::filesystem::path>`
plus a `std::set<std::string>` of `lexically_normal()` path strings, using `std::error_code`
overload of `std::filesystem` calls everywhere so permission denials never throw into game
threads):

1. Highest priority — user override folders: `<nativeModRoot>/gunpacks`, public shared folders
   like `<storage>/games/com.mojang/<ns>/gunpacks` or a downloads subfolder. These give users
   a clean way to drop a custom pack override without touching game packs.
2. Launcher-specific roots for **both** the current process package name (read via `JNI` /
   application info or `/proc/self/cmdline` package prefix before colon — take substring before
   `:` of process name) and the default launcher package name (in case mod runs inside game
   process while packs live in launcher media dir):
   - `.../Android/media/<pkg>/minecraft` — walk at most 4 directory levels down, stopping a
     branch as soon as `games/com.mojang` is found, and skipping heavy/irrelevant directories
     named `worlds`, `minecraftWorlds`, `cache`, `backups`, `crash_logs`, `mods`;
   - `.../Android/data/<pkg>/files/games/com.mojang` and `/data/user/0/<pkg>/games/com.mojang`;
   - standard public `.../games/com.mojang` roots as fallback.
3. For every `com.mojang` root, scan `resource_packs`, `development_resource_packs`,
   `behavior_packs` and `development_behavior_packs` directories: add both the container
   directory itself (in case packs are loose folders directly holding asset subfolders) and
   each immediate child directory's `<asset_folder_name>` subfolder that exists and is a
   directory (`is_directory(..., ec)`).
4. Pick the **first** candidate that actually contains a valid asset zip file (existence check
   via `is_regular_file`/`exists` on `<dir>/<expected>.zip` or non-empty pack index, not merely
   `is_directory`). If none is found, log the count and every candidate path at `INFO` so a
   user logcat tells you immediately where it looked. Expose a "reload packs" action from the
   native menu that re-runs the search and reloads registries (queued onto the game thread).

### 7.2 Build-time content variants from one binary (dependency-aware pruning)

Shipping several editions (small download vs medium vs full catalog) over **one** native `.so`
works cleanly if one Python packaging script generates each `.mcaddon` deterministically from
one master data archive:

1. **Pick retained items by category metadata, not filename order.** Read each item's index
   JSON (`data/<ns>/index/.../*.json`) with the lenient comment-stripping parser, group by
   its category field (e.g. `type`), sort within each category by `(sortWeight, id)`, and keep
   the first `N` per category for that edition (`N = None` means keep everything).
2. **Prune archive entries by reference closure, not by name prefix alone:**
   - Compute `removed` and `kept` item sets. Walk item display/data reference fields in the
     index JSONs: collect resource IDs referenced by kept items (`keptResources`) and by removed
     items (`removedResources`), then compute `onlyRemovedResources = removedResources -
     keptResources`. Shared models/displays used by both are never deleted.
   - Drop index/data/display entries whose item name belongs to `removed` or whose resource
     reference belongs to `onlyRemovedResources`.
   - **Animations**: collect animation IDs referenced by display files that survive vs display
     files being dropped; drop an animation file only if it is referenced by dropped displays
     and **zero** surviving display files.
   - **Sound folders**: after choosing files to drop, scan **all surviving `.json` and `.lua`
     files** for sound path references with a regex matching namespace-prefixed and bare sound
     resource IDs (case-insensitive hex/alpha/digit/`_`/`.`/`-` path segments), build the set
     of referenced sound identifiers, and only delete a removed item's sound directory if no
     surviving file references that sound stem.
3. **Keep behavior-pack files consistent with the archive:**
   - Skip per-item JSON files belonging to removed items (filter by exact stem mapping so
     filenames with or without a prefix don't mismatch — define one canonical mapping from
     item path stem to item ID in one place and use it everywhere).
   - For generated recipe JS modules that are pure constant exports (`export const X = [...]`),
     split on the exact prefix string, parse the JSON array via `json.loads`, filter recipe
     objects whose IDs belong to removed items, and re-emit with `json.dumps(..., indent=2)`.
   - For the pack's crafting catalog JSON (`item_catalog/crafting_item_catalog.json`): remove
     excluded item IDs from every group's `items` array; for each group whose `group_identifier`
     icon is no longer in `items`, replace `icon` with `items[0]` when `items` is non-empty;
     then remove groups whose `items` became empty and remove categories with no groups.
4. **Generate RP sound definitions for server-side sound playback:** from the retained item
   display definitions, read their sound map and extract primary and fallback sound paths
   (for example shot sound fallback from third-person `shoot` to `shoot_3p`, and silenced shot
   to `silence_3p`), locate the `.ogg` bytes inside the master archive, write them into RP
   `sounds/...` with `compress_type=ZIP_STORED`, and write entries into `sounds/sound_definitions.json`
   with a stable deterministic key like `<ns>.<purpose>.<item>` and `category`/`sounds` entries
   (`"stream": False` for short clips). Use `ZIP_STORED` for the master zip inside `.mcaddon`
   and for `.ogg` media so audio/pack readers never pay double-decompression or random-access
   overhead.

### 7.3 Dual-track audio and particle presentation

Coordinate native-local effects and server-broadcast effects so everyone gets a good result
without duplicate stacking on the local player:

- **Shooter's own weapon sounds**: play full-quality raw OGG files directly in native (a small
  worker queue feeding an audio stream opened via dynamically loaded system audio API, PCM
  decode through a single-header decoder into an LRU-cached clip pool, bounded voice count with
  round-robin or oldest-voice stealing, per-sound minimum retrigger interval to stop loop
  stacking, and automatic stream reopen on driver error callback). Because native plays this
  locally, the shooter hears crisp, immediate gun/attachment/reload sounds with zero network
  lag.
- **Other players' sounds via server script**: when a shot occurs on the server, loop over
  `dimension.getPlayers({ location: eye, maxDistance: cfg.soundAlertDistance })` and call
  `viewer.playSound("<ns>.<purpose>.<item>" key from sound_definitions.json, { location: eye })`
  **skipping the shooter** (`if (viewer.id !== player.id)`). Players without native still hear
  a positional gunshot; the shooter does not hear the gunshot twice.
- **Impact particles with anti-spam caps**: instead of spawning marker entities per bullet hit
  (which bloat entity count and bandwidth), call `dimension.spawnParticle("<ns>:mark_" + planeSuffix,
  position)` with a tiny normal offset (`~0.0015` blocks out from the surface along the face
  normal so particles don't z-fight), and enforce three rate guards:
  1. **Spatial dedup key** rounded to 1/16-block resolution (plus dimension and face direction):
     skip if this key was spawned within ~100 ticks;
  2. **Per-tick sound cap**: track a counter reset whenever `system.currentTick` changes and
     only play block impact sound for the first ~4 hits per tick — a multi-pellet shotgun hit
     cannot stack 9 identical loud sounds into clipping distortion;
  3. **Bounded tracking table**: cap the dedup `Map` size (e.g. 96 entries), prune oldest
     entries older than a TTL (~180 ticks) on insert, and if still full skip marking rather
     than growing unbounded.
- **Clean up old-version leftovers on chunk load**: when migrating a feature away from entities
  (old impact markers, legacy visual entities), subscribe `world.afterEvents.entityLoad` and
  for entities whose `typeId` is in a small set of legacy IDs call `entity.remove()` inside
  `try/catch`. As players explore, every chunk's old entities get cleaned automatically with
  no migration script run.

---

## 8. Optional native-to-native capability APIs (clean interop boundary)

When your native mod benefits from an optional companion native library (for example custom
creative-inventory tabs supplied by another mod), integrate over a **versioned pure C ABI**,
not C++ classes from that library:

- **Probe without loading a second copy**: `dlopen("lib<Provider>.so", RTLD_NOW | RTLD_NOLOAD)`
  first; only if that fails, look up the API getter symbol with `dlsym(RTLD_DEFAULT, ...)`.
  Never `dlopen(path, RTLD_NOW)` by full path without `RTLD_NOLOAD` if another mod may already
  have loaded the same library at a different path — you would get two conflicting singletons.
  Close any handle you opened via `dlopen` with `dlclose` right after resolving the exported
  `dlsym` symbol address.
- **C-only header contract**: `extern "C"` getter returning a `const ApiV1*` table pointer from
  `GetApi(uint32_t requestedAbi)`. First fields `uint32_t struct_size; uint32_t abi_version;`.
  Caller verifies `api != nullptr && api->abi_version == EXPECTED_ABI && api->struct_size >=
  offsetof(ApiV1, lastRequiredFn) + sizeof(void*)` before calling any function pointer.
  Every struct passed across has a `struct_size` field initialized with `sizeof` and fixed-size
  arrays or `{ const char* const* values; uint32_t count; }` string spans.
- **Opaque provider handle + lifecycle**: create a provider token via `create_provider(ownerName,
  &outToken)` and reuse the same token for all `upsert_tab` / batch updates; provide bulk replace
  (`remove_provider_tabs(token)` then re-add) for atomic catalog refresh; expose a numeric
  status enum (`OK`, `INVALID`, `CONFLICT`, `NOT_FOUND`, `UNAVAILABLE`, `LIMIT`, `INTERNAL`)
  so callers can treat `UNAVAILABLE` as "capability not present — skip quietly" without
  logging error spam every frame.
- **Optional at runtime**: if the provider is missing or not yet loaded, retry on catalog
  sync attempts (e.g. retry when dirty) but keep every core feature of your mod working
  normally. In `disable()`/`unload()` call `destroy_provider(token)` and drop the cached table
  pointer.

---

## 9. Anti-patterns

- Calling internal Script API JS binding functions from native pointers instead of going through
  real command packets and `/scriptevent`.
- Registering custom commands with cheats required, then wondering why survival worlds reject them.
- Letting JS blindly execute item crafting/refit commands without re-checking player position,
  session age, held item, inventory ownership and material availability on the server tick.
- Running JS→native tokens on an un-namespaced `/scriptevent` ID that another add-on can trigger.
- Rewriting `self`'s string field inside the command hook so original command execution sees
  corrupted state, or swallowing original execution so `successCount` never becomes positive.
- Hardcoding packet struct offsets without checking the packet's serializer method on the
  exact build and writing into a non-constructed `std::string` slot.
- Leaving the native command queue populated while menus are open, so closing a menu fires a
  burst of queued shots or crafts.
- Using non-whitelisted strings inside `runCommand` string templates (command injection).
- Hiding vanilla item/block UI or opening native UI solely because native is installed, before
  the two-way handshake has succeeded — or leaving no Script API fallback when native is off.
- Shipping overlapping hit indicators from both JSON-UI title binding and native HUD without
  assigning each layer a non-overlapping role.
- Pruning variant packs by filename prefix only and deleting shared textures/sounds used by
  kept items.

## 10. Ship checklist

- [ ] `.levipack` root-level layout; `.mcaddon` has BP + RP top-level folders, BP `dependencies`
      carries RP `uuid` and pinned `@minecraft/server` (`server-ui` if used) versions, script
      module entry path exists and matches file name byte-for-byte.
- [ ] Native build-id and layout profile verified before hooking; command-packet field offsets
      confirmed against that packet's serialization code on the target build; factory signature
      matches `std::shared_ptr` return convention.
- [ ] Native command queue bounded (drop-oldest), batch-limited per frame, flushed only in
      active non-menu gameplay on main thread, cleared on menu/exit; command sent vs server
      received vs scriptevent executed counters logged.
- [ ] Custom commands use `permissionLevel: Any` (open) and `cheatsRequired: false`, typed
      parameters, and shared callback wrapper that checks sender validity, `system.run`
      deferral, spectator mode and held item both before and inside deferred tick body.
- [ ] Server-side action handlers clamp parameters, apply per-player token-bucket rate limits,
      sanity-check client aim against server view, validate server-recorded session distance/
      age/dimension/block type, and clean per-player maps on `playerLeave`.
- [ ] `/scriptevent` hook filters strictly on `<ns>:client_<sessionChannel>_` prefix, validates
      string lengths/pointers via safe readers, handles `sscanf` result counts and clamps,
      never mutates `self`, and always calls original. Token sender validates token regex and
      `channel != 0` and catches exceptions. Scope limitation for remote dedicated servers
      documented for users.
- [ ] Random positive session channel generated once per process; four-step challenge-response
      handshake gates `nativeConnected`; channel change resets `nativeConnected` to false;
      config sync uses dirty flag + min-interval throttle with short burst and packed bitmask.
- [ ] Dual-track UI works standalone in pure Script API forms with `UserBusy` retry via
      `system.runTimeout`, `await` validity re-checks, selection guard checks and back
      navigation; interaction handlers deduplicated with per-player tick cooldown; native UI
      open resets held inputs and pending commands.
- [ ] JSON-UI hit/signal overlay uses invisible codepoint strings, factory-mounted panel with
      vanilla title alpha animation binding and `propagate_alpha`, global+view string bindings
      driving `#visible`, vanilla text frame hidden for those exact codes, and does not
      double-draw with native HUD indicators.
- [ ] Data archive in RP stored uncompressed (`ZIP_STORED`); native zip reader enforces CRC32,
      uncompressed size cap and `..`/NUL path rejection; comment-stripping tokenizer keeps
      string literals intact; candidate path search uses non-throwing `std::error_code`
      filesystem calls, bounded depth, deduplication and candidate-list logging on failure.
- [ ] Variant packaging prunes shared resources by reference closure (data/display, animations,
      regex-checked sound references) and keeps BP items, recipes JS export, crafting catalog
      (icons & empty groups) and RP `sound_definitions.json` in sync across all editions.
- [ ] Shooter hears native local audio while nearby non-shooter players receive server-broadcast
      `playSound`; impact particles and sounds have per-tick rate limits, spatial dedup, map
      size caps and `entityLoad` cleanup for legacy entity IDs.
