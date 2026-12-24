# Host-side verification harnesses for native mods

Device testing is expensive, hard to observe, and often unavailable while developing. Three complementary harnesses turn most of a native mod into something a normal computer can execute and measure: a fake engine at production offsets, a software rasteriser checked against an independent reference renderer, and an instruction-level emulator running selected real engine routines. Each answers a different risk. None replaces the final device check.

Read this when a feature depends on projective geometry, world orchestration, raw object layouts, calling conventions, or engine formulas. Also read it before accepting "it compiles and the offsets look right" as evidence.

## 1. Match the harness to the risk

| Risk | Harness | What it genuinely proves | What remains unproven |
| --- | --- | --- | --- |
| Projection, clipping, depth mapping, draw order, fade | Production draw lists rendered by a small software rasteriser, compared with an independent reference renderer | The emitted geometry and ordering produce the intended image over many viewpoints and edge cases | Real GPU precision, real shaders, real materials, phone performance |
| Multi-step orchestration, lifecycle, cleanup, incremental updates | Unmodified production world-side code linked on the host against a fake engine placed at production offsets | The real state machine works end to end against controllable services and records | The real engine behaves like the fake in every corner |
| Calling convention, return registers, hidden result pointers, struct offsets, exact engine formulas | Selected real engine routines executed in an instruction-level CPU emulator with synthetic objects and stubbed imports | The instructions really read the arguments, write the fields, and return the values the design assumes | Full application context, real services, threads, GPU |
| Pure rules and data transforms | Ordinary host unit tests | Exact behaviour on chosen and randomized inputs | Integration with the engine |

Prefer the cheapest harness that can falsify the claim. A pure rule does not need an emulator; a register-return bug cannot be settled by a pure rule.

## 2. Executable fake engine at production offsets

The strongest host harness for orchestration keeps the production raw-memory helpers and the production feature code unchanged. Only the thing behind those addresses becomes fake.

### 2.1 Make the production addresses resolve to host code

- Reserve one large executable anonymous memory region in a host-only test process. Pick its base, then treat that base exactly as the module load base used in production.
- For every engine entry the production code calls by offset, write a short host-specific absolute-jump trampoline at that exact offset. On a 64-bit host this is typically a register load of the 64-bit target address followed by an indirect jump.
- For virtual calls, build fake tables at the production table offsets and fill the slots the code uses with host callback addresses. Fake objects place their first word at the matching table address.
- Keep the fake memory layout large enough to cover every offset referenced by production helpers. Guard the host architecture and OS: this harness is intentionally platform-specific and lives only in test code.

This catches a wrong offset in the mod that a normal mock would hide. If the production code reads a field at the wrong displacement or calls the wrong slot, it reaches an empty or invalid fake and the test fails.

### 2.2 Keep expected constants independent of the implementation

Do not import the expected table address, slot number, or size from the same declaration table the production code uses. Write the independently recovered value into the test, with a comment naming its evidence. A typo in the production table must fail the test, not silently define the expectation.

The same rule applies to fake object layouts: mirror the independently established field positions and add compile-time size/offset assertions for the fake side.

### 2.3 Model state, not just return values

Give the fake services enough state for the whole loop to be exercised:

- A registry of fake blocks keyed by engine-shaped names, created on demand so pointer identity stays stable.
- A loaded-region predicate driven by fake temporary areas, with activation delayed by a few ticks and an explicit removal path.
- Mutable world edits that override generated terrain, so live rescan and remesh can be observed.
- Toggleable linked counterparts, time, spawn position, and player/level identities so replanning and edge cases are deterministic.

Then run the actual production tick loop for enough iterations. Inspect published snapshots, counters, and notices rather than private internals wherever possible.

### 2.4 Let the fake enforce call order and contracts

A fake that only returns plausible data misses many ABI mistakes. Make it abort or increment an error counter when a contract is violated:

- A vertex buffer is begun again while already active.
- Meshing uses a region other than the one most recently bound.
- A render layer was never selected, or a light-cache lookup falls outside the expected window.
- A cache cell still carries its "not filled" sentinel.
- A temporary-area request receives the wrong lifetime flags or radius.
- A callback meant never to touch persistent storage fires unexpectedly.

Also test rejection paths. Present an object with a foreign table and require an explicit unsupported result; present a sibling class with the same characteristic slots and require acceptance. Both halves of a type check matter.

### 2.5 Respect background threads and sanitizer timing

Real worker threads make host tests asynchronous. Poll for the expected published state with a bounded deadline rather than assuming one tick is enough. When an address or undefined-behaviour sanitizer slows the worker dramatically, increase the simulated tick pause and work budget under those builds; do not copy sanitized timings into performance conclusions.

Prefer a condition variable or completion flag over fixed sleeps when extending the harness. If a fixed sleep is unavoidable, keep it a test-only timing aid and make the assertion about eventual state.

## 3. Software GPU model versus an independent reference renderer

For geometry-heavy rendering, compile and execute the production projection and draw-list builder on the host. Feed the actual emitted vertices and batches into a tiny software rasteriser. Compare the image with a separately written reference renderer that computes the same scene by another method.

### 3.1 Render the artifact under test

The software rasteriser must consume the real vertex buffers, colours, texture coordinates, depth values, and batch order emitted by production code. Do not rebuild the geometry inside the rasteriser. Model the GPU features the result depends on:

- Perspective-correct interpolation of attributes using reciprocal depth.
- Quantized depth with a less-or-equal comparison, so draw order and coincident surfaces matter.
- Textured and plain batches, opaque replacement, alpha blending, additive blending, cutout discard, and double-sided layers.
- A fixed near/far depth mapping and viewport transform.

The rasteriser can be small and approximate graphics details that do not affect the claim. Its job is to execute the submitted draw list, not to reproduce a commercial GPU.

### 3.2 Use an algorithmically independent oracle

The reference renderer should not share the production projection, clipping, subdivision, or depth-compression code. For a geometric visibility claim, trace rays from the observer through each pixel into the synthetic remote world and shade the first hits independently. For other claims, use an equally independent formulation.

Independence is the point: a second call into the same projection helper repeats the same bug. A ray trace answers "what should this pixel see if the aperture were a real hole into the other region?" without constructing a compressed depth slab.

### 3.3 Generate deterministic fixtures

Generate textures, terrain, and structures procedurally from fixed seeds. Include only the material classes needed to exercise the claim: opaque, cutout, blended, tinted, emissive, double-sided, transparent liquids, and background sky. No proprietary game assets are needed, and deterministic fixtures keep failures reproducible.

Cover distinct geometry cases as separate scenarios: normal viewing, rotated frames, grazing angles, close observers, far observers, irregular opening masks, and each special remote composition.

### 3.4 Assert both tolerance metrics and hard invariants

Pixel comparisons need tolerances because two correct renderers differ at edges. Use separate metrics for different questions:

- **Outline agreement** — symmetric difference between pixels that see the opening in each renderer, divided by reference area. A tiny threshold catches clipping errors without flagging edge sampling.
- **Interior colour agreement** — fraction of commonly hit pixels whose summed channel difference exceeds a chosen threshold. This catches wrong texture coordinates, winding, blend order, and missing layers.
- **Hard geometric invariants** — for example, every emitted vertex must remain in front of the physical surface that the picture replaces. Assert these with no tolerance; a single violating vertex is a bug.

Save both rendered images and per-case statistics on failure. Host build time is useful diagnostic data, not a device performance prediction.

### 3.5 Sweep parameters; do not test one flattering camera

Small seam and rim defects appear only at oblique angles. Sweep an explicit matrix of facing direction, observer side, distance, lateral slide, height, and offset setting. For each view, analytically project the physical surface pixels and require that no pixel of the original surface remains uncovered. A worst-case metric of exactly zero is appropriate for "no rim anywhere".

### 3.6 Model the numerical failure you fear

To test distant flicker, perturb the camera by a sub-millimetre step per frame and add deterministic noise of roughly one depth step at each vertex, modelling reduced effective depth precision. Rasterise consecutive frames and count large colour jumps on pixels visible in both. Assert both that the view is present in every frame and that the jump fraction stays tiny. This reproduces a temporal failure without needing the device.

### 3.7 Know the boundary

The software rasteriser proves the mathematics of the draw list under its own model. It cannot prove that real engine materials compile, that the GPU uses the assumed depth precision, that state restoration matches the driver, or that the frame cost is acceptable on the target. State those as device-only checks.

### 3b. Real graphics middleware + real GLES driver backend with an independent pixel oracle

When your feature hooks **graphics-API calls** (recording draws, replacing GL pointers, or replaying with rewritten matrices), a software rasteriser cannot catch GL state leaks, shader compiler differences, VAO/element-buffer aliasing or middleware caching quirks. On an x86-64 Linux host with Mesa's software OpenGL ES 3.1 driver (`libEGL` surfaceless platform + pbuffer surface), build and run against the **real rendering middleware** itself:

- **Build the middleware from pinned commits.** Fetch the graphics middleware and its two support libraries (core utilities and image loading) at exact commit hashes via shallow detached git fetches. Compile its amalgamated sources into a static library configured for **only its GLES 3.1 backend** and **single-threaded mode** (disable its worker render thread and disable other backend renderers in preprocessor config so there is exactly one thread touching GL and draws execute synchronously in submission order). Set debug config defines on so assertions catch invalid state, and disable strict aliasing if the middleware's own flags require it.
- **Install hooks exactly like production, but through the middleware's pointer globals.** Compile your production GL recorder/renderer/detour sources directly into the host test binary, link against `-l:libEGL.so.1` and `-ldl`, and load your driver function table from the context's real get-proc-address. Then find the middleware's global GL function-pointer variables by name (they are exported data symbols with predictable mangled names composed from the function name and its length — look them up with `dlsym` on `RTLD_DEFAULT`), and for each of your detour entries overwrite that global pointer with your detour and store the old pointer in `original`. This exercises real middleware command encoding, state caching, uniform uploads and draw calls end to end.
- **Model the game's frame graph, not just isolated triangles.** Build a synthetic block world (boxes cut into 16-block sections, distinct face shading and per-block checker colours so wrong UV/position/winding is visible in pixel values) plus small test shader programs compiled to the middleware's binary shader format with controlled uniform names — including:
  - a terrain shader with your chosen terrain-marker uniform, and variants that use a **separate view matrix, separate projection matrix and a sub-pixel jitter uniform** (with jitter added into a projection row inside the shader, the way real anti-aliasing shaders do it), a variant with a combined view-projection uniform, and a shader-pack variant where the terrain-marker uniform is **renamed** so only geometric section-grid heuristics can find it;
  - an entity shader with skinning/bone vector uniforms, plus a model-view-projection-only entity variant, and sky/sun/cloud/effect shaders whose colour words match your recorder's uniform vocabulary heuristics;
  - a multi-view submission per frame: offscreen render target pass then blit/quad back to screen (to test non-zero world FBO), sky, terrain sections, stray off-grid moving blocks using the terrain shader (proves majority voting rejects them), entities, an optional transparent screen-sized quad under a stencil test in the middle of the world (mob-shadow pattern — tests your world-boundary guard not closing on it), a separate translucent pass (water planes that write depth and smoke/panes that do not), then a depth clear and a hand quad with a **different field of view**, then 2D UI bars on top. Use those fixed UI/hand screen rectangles as explicit non-regression sentinels checked every scene.
- **Independent ray-tracing oracle.** Write a small CPU ray tracer over the scene's axis-aligned boxes, surface quads, border triangles and ordered translucent panes. It must **not** call your production matrix/culling helpers — give it its own slab intersection, triangle intersection, plane reflection and recursive mirror bounce logic (stopping at recursion depth with a sentinel `skip` id for end-plate pixels). Compute expected colour per pixel by unprojecting the main camera's view-projection inverse (the test may compute that inverse once for ray setup, independently of your draw replay).
- **Metrics and hard assertions per scenario:**
  - Compare only **interior pixels**: classify each pixel by a surface-id key computed by the ray tracer, and skip any pixel whose 3×3 neighbourhood contains a different surface id (excludes geometric edge anti-aliasing/rasterization rounding differences between ray tracing and rasterization) plus UI/hand sentinel regions and end-plate `skip` pixels.
  - Assert three separate metrics with explicit budgets per scene: fraction of compared pixels whose worst RGB channel error exceeds a small quantization tolerance (e.g. `6/255`), minimum compared-pixel coverage (e.g. > 40% so a blank or tiny mirror can't "pass" trivially), and maximum end-plate `skip` fraction. Track worst error for diagnostics. Also check hard invariants: UI bars and hand pixels unchanged, `cameraMatched` true, no recorded renderer problem, and hooks idle when no mirrors are in range.
  - **Bit-identical no-op check**: render a plain scene with hooks not yet installed and save the full pixel buffer. Install hooks and render again with the feature inactive or no mirrors present: assert the pixel buffer is **byte-for-byte identical** and the recorder never started following.
- **Exact driver-vs-shadow state comparison after every pass.** Install a test-only callback invoked right after your renderer's device-state restore (`end()`). In it, read the **real driver state** (integer/boolean/float parameter queries, capability-enabled query, vertex-attribute integer and pointer queries) into a fresh context struct and compare every field against the recorder's shadow state: framebuffers, program, VAO, array/storage/uniform buffers, active texture unit, every unit's textures and samplers, raster state, storage/uniform binding ranges, clear colour, VAO element buffer and all 16 vertex attributes. Also call float and integer uniform readback on every slot with non-zero `used` words and `memcmp` against the recorder's last-known uniform array. Fail on the first mismatch with a field label — this catches state leaks that a pretty picture completely hides.
- **Scenario matrix to sweep:** flat wall and borderless; offscreen world FBO; reversed depth; combined vs split view/projection with sub-pixel jitter; world-absolute vs camera-relative model coordinates; camera origin 20,000 blocks from world origin (both signs); rotated corner mirrors with 2+ bounces; two facing mirrors at recursion depths 1, 2, 3, 5 and 8; irregular non-rectangular surfaces with holes and offset neighbouring planes; floor and ceiling surfaces; water/smoke in front of, inside and straddling the mirror plane both with and without depth writes; a shader pack without the terrain marker uniform after 300 idle frames (so cached program knowledge is cold); **moving camera where the game thread publishes snapshots 2 frames ahead of the GL frame**; adding/removing a single tile or clearing all tiles and placing them back (takes effect next frame); hidden mirror behind an opaque wall (verify pass count drops to 0 from occlusion queries, then returns when wall removed); half-resolution scale; fog and render-distance cutoffs; budget/adaptive settings running 30 frames without error; and a single-frame trace dump assertion that draw-order stages (`clear` < sky < terrain < blend < mirror marker < hand/own-matrix) appear in the expected order.
- **Failure artifacts and honest scope.** With an environment variable set, dump raw binary PPM files for every scene (actual, expected and a red-highlighted wrong-pixel overlay). CI can run all of this headlessly on Ubuntu with Mesa installed. State clearly what it still does not prove: real phone GPU tile-driver behaviour, thermal/sustained performance and shaders the synthetic programs did not model.

## 4. Instruction-level emulator for real engine routines

When a claim concerns what actual engine instructions do with registers and memory, run the real routine in a CPU emulator on the host. This sits between static disassembly and a full device: slower to build than reading code, much faster to iterate than a phone test.

### 4.1 Build the smallest useful process image

- Map the executable's loadable segments at a chosen base. Apply relative relocations to the loaded copy; otherwise tables and pointers stay zero.
- Provide separate heap, stack, thread-local storage, and a stub page. Enable floating-point/SIMD execution and set the thread pointer the way the routine expects.
- Fill the stub page with return instructions. Reserve one stub per unresolved import and hook execution there to emulate allocation, memory copy/fill/compare, string length, C++ allocation/deallocation, TLS lookup, or any runtime helper the routine reaches.
- Log unhandled import names instead of silently returning zero; they tell you which next stub is needed.

### 4.2 Call with full control of the ABI

Set integer argument registers, floating argument registers, an optional hidden result pointer register, and stack arguments. Set the link register to a return sentinel, start execution, require it to stop at the sentinel, enforce a timeout, and read the return register. This makes hidden structure returns, mixed integer/floating calls, and stack arguments testable instead of guessed.

Patch nondeterministic globals and external services only as needed for the routine under test: a random generator becomes a fixed-id stub, startup-populated limits become a tiny fake table, and a virtual callback becomes a host handler. Keep every such patch named in the harness.

### 4.3 Assert raw layout and observable effects

Read the emulated process memory directly. Useful assertions include:

- After feeding known colours, coordinates, texture coordinates, and light values into the real vertex builder, the four arrays have the expected element counts, order, packed colour layout, and values relative to the chosen origin.
- The active counter and clear operation restore the state required for the next begin.
- A real lookup routine given a hand-built container returns the expected nearest entry, misses for the wrong category, and misses beyond the search radius.
- A real allocation routine returns the queued code, and the save callback is never invoked for a non-persistent request.
- A real consumer reads the exact sky/block packing from an injected cache.
- A reproduced colour/light table sampled across time and brightness matches the real builder's output within one 8-bit step.

These checks settle ABI and layout questions that neither a mock nor a compiler can settle. They do not prove that the rest of the engine calls the routine in the same context or that the stubs match every production side effect.

### 4.4 Compare implementations, not just golden numbers

When the mod reimplements an engine formula, drive both implementations over a parameter grid and compare their outputs directly. When testing a helper that fills a cache consumed elsewhere, feed its output into the real consumer and assert the consumer's reading. Chaining producer to real consumer catches packing and indexing mistakes that isolated golden tests miss.

### 4b. Full-mod hook-chain harness: running your own arm64 `.so` against the real game `.so`

The single-function emulator harness in §4 answers ABI questions. A harder class of bugs — the mod's own installation logic, GOT/pointer rewriting, detour-to-original chaining, or an assumption about which branch a real engine function takes — needs to run **the finished arm64 mod library itself** alongside the real game library on an emulator. This harness caught a real release-blocking frame-pacing failure before device re-test.

**What is real vs imitated:**
- Real: the compiled arm64 mod `.so` (use the **unstripped build-tree `.so`** so symbol lookup works; verify the stripped package separately), the real `libminecraftpe.so`, the device's real `libc++_shared.so` (so C++ ABI calls from the game execute against real libc++), and every real engine instruction outside explicitly hooked/emulated functions.
- Imitated: libc/POSIX services, dynamic loader calls, `dl_iterate_phdr`, EGL/driver calls (a Python GL model), and synthetic world/camera objects around the hooked entry points.

**Building the process image:**
1. Map three large fixed virtual base addresses for game, libc++ and mod. For each ELF file, parse its `PT_LOAD` segments into a zero-filled byte array image (so BSS is zeroed), parse `PT_DYNAMIC` entries and **apply relocations to the in-memory image** before mapping into the emulator:
   - Relative relocations (`R_AARCH64_RELATIVE` type `0x403`): vectorize with numpy — extract all matching `r_offset` and `r_addend` rows, compute `addend + base` for all of them at once, and write them into a `uint64` view of the image at aligned offsets (assert offsets are 8-byte aligned).
   - Symbol relocations (types `0x101` `ABS64`, `0x401` `GLOB_DAT`, `0x402` `JUMP_SLOT` — verify this set explicitly and assert on unexpected relocation types rather than ignoring them): resolve symbol index (`r_info >> 32`) via `DT_SYMTAB`/`DT_STRTAB` from the loaded image; if `st_shndx != 0` it's a local/defined symbol → `libBase + st_value`; otherwise search previously loaded libraries' export tables; if still unresolved, point it at a **unique `RET`-filled stub address** from a reserved `STUBS` memory region and register `stubAddress → symbolName`.
   - Collect exported symbols for lookup from the ELF section headers (`.symtab`/`.dynsym` entries with non-zero `st_shndx` and `st_value`) — section headers exist on your unstripped build artifact and on the game library; you only need `PT_LOAD`+`PT_DYNAMIC` for loading and relocation.
   - Map all three images into Unicorn at their bases, set up heap (16-byte aligned bump allocator tracking sizes), stack, and a TLS block pointed to by `TPIDR_EL0`, and run the mod's `DT_INIT_ARRAY` constructors (skipping null and `-1` sentinel entries) via your call helper.
2. **Keep code hooks narrow for speed.** Fill the entire `STUBS` region with `RET` instructions (`0xd65f03c0`) and attach your `UC_HOOK_CODE` callback **only over the `STUBS` address range** plus explicitly added 1-instruction ranges at the specific game functions you hooked (and real engine functions you call directly through hook detours). Outside those ranges the emulator runs real machine code at full JIT speed with no per-instruction Python callback. The code callback calls `emu_stop()` unless the address is in a `passThrough` set (in which case it removes it from `passThrough` and lets execution continue).

**Emulating the loader's inline-hook manager and call chaining:**
- Implement the loader's inline-hook symbol as an emulated import handler (one registration table `hooked[targetAddr] = detourAddr`):
  - record `hooked[target] = detour`, write a fresh unique stub address labelled `"original <rvaHex>"` into `*originalOut`, and return `0` (success). Count how many functions got hooked and assert the expected number.
  - When execution stops at a `STUBS` address: if it is a normal emulated import with a Python handler, run the handler (it may recursively call real game or mod functions via `call()`) and write its return value into `X0` if non-None, then continue at link register `X30`.
  - If it is an `"original <rva>"` stub: if `rva` is in a `plainBodies` dictionary (a small Python stand-in for the surrounding engine function body, used for functions you don't want to execute wholesale), run that Python body; otherwise jump back to `base + rva` after adding `base + rva` to `passThrough` so the very first instruction of the real function passes your code-hook filter once and its body executes for real. When that real function calls through hooked addresses or PLT stubs it naturally lands in detours or handlers again — giving you real detour → original → real body → nested hook chains.
- Write a re-entrant `call(funcAddr, *intArgs, fargs=...)` helper for invoking emulator code from Python (and from inside handlers): save all `X0..X30`, `SP` and `PC`, set `SP` to a fresh non-overlapping per-depth stack window (`base - depth * stackSlice`), place integer args in `X0..` and float args in `S0..` (float bits packed from Python float), set `X30` to a dedicated `STOP` sentinel address, loop `emu_start(pc, STOP)` → on stop read `PC` and feed it through the same `step()` dispatcher used for stub hooks until `PC == STOP`, capture `X0`, restore saved registers. This makes callbacks into guest functions (`dl_iterate_phdr` callbacks, virtual table slots in fake objects, `pl::memory::hook` targets) exact and nestable. Install a `UC_HOOK_MEM_INVALID` hook that prints fault address, PC and LR (mapped to library+offset+nearest export name) and aborts — never silently return from a memory fault.

**Minimal C library and loader emulation:**
- Implement `malloc`/`calloc` on the bump allocator (`free` no-op with leak check disabled — short-lived test), `memcpy`/`memmove`/`memset`/`memcmp`/`strlen`/`strcmp`/`strncmp`/`strstr`/`strchr` (including `_chk` fortified variants mapping to the same handlers), no-op mutex functions and `__cxa_atexit`/`__register_atfork`, constant `sysconf` page size and stubbed `mprotect`/`getauxval`/`syscall`, a controllable virtual `clock_gettime` value advanced by `1/60` per simulated tick, and `__system_property_get` returning a controlled locale string. Provide a Python `dl_iterate_phdr` that constructs an `Elf64_phdr` array copy for a chosen loaded library, a fake `dl_phdr_info` struct (`dlpi_addr`, `dlpi_name` pointer, `dlpi_phdr` pointer, `dlpi_phnum`), and calls the guest callback via `call(callback, infoPtr, 64, dataArg)` so your mod's **real `findImage` / build-id / segment parsing code runs unmodified against real ELF program headers**. Handle relative dynamic table addresses the way Android's linker leaves them.

**Testing graphics pointer takeover end to end:**
- Pre-fill the game's real GL/EGL relocation slots from `DT_JMPREL`/rela tables with stub addresses labelled `"driver <glName>"`. For the middleware `.bss` function-pointer RVAs from your production generated table, pre-populate **every second slot** with the matching `"driver <name>"` stub and leave the others null — simulating a mod installed after middleware startup where half the extensions were loaded and half were not.
- Model the GL driver in a Python handler dictionary with lazy fallback: any `"driver <name>"` call is dispatched to a generic recorder that logs the call name and implements just enough behaviour: integer parameter queries returning version 3.1, viewport size, texture unit count and zero defaults; uniform enumeration and location lookup serving a fixture uniform table (including separate view and projection matrices plus a sub-pixel offset vector uniform); shader/program link status returning success; object-name generators allocating unique non-zero handles; matrix-uniform uploads capturing values per `(program, location)`; and indexed/non-indexed draws appending `(callName, currentProgram, uniformValuesSnapshot)` to a frame list. For unknown driver names return sensible zero/no-op defaults rather than crashing so non-hooked GL calls still flow through.
- Assertions this setup proves without a phone:
  - Installation succeeds on the real binary's code and returns the exact expected build id; expected number of game functions hooked; all N graphics detours found (e.g. 52 of 52).
  - Every game import slot for hooked GL functions now points into **the mod's own mapped memory**, and pre-filled `.bss` cached slots also point into mod memory. Simulate later lazy loading by calling through the (now hooked) procedure-address slot for the remaining null `.bss` slots and assert they also land on detours inside the mod, while extension alias names resolve to the same detour and unrelated GL names (for example sync-object queries) return untouched driver stubs.
  - **Real present routine with frame pacing both ways**: call the real game's middleware frame-present routine address through `call()` with a synthetic context struct whose pacing byte toggles `1` (frame-pacing library path) and `0` (direct window-system swap path). Stub the pacing library call and record both; assert your frame-present detour's pre-present callback ran and produced mirror draws in **both** modes (the regression test that fails on builds that hooked only the window-system swap symbol).
  - **Culling hooks against real game instructions**: drive the real original section-collection and block-entity callbacks on synthetic block-entity/frame objects (building fake vtables at computed offsets into real address space, real block-position structs, fake item-stack structs with owned-string and string-view variants of the hashed-name struct and a bit-packed block-state facing property), and assert the original per-item callback still ran for every frame; call the real sphere/box frustum routines through their addresses to confirm objects behind the camera are kept when a mirror sees them, far-side objects are still culled, and toggling off or switching to unsupported graphics mode restores exact vanilla behaviour.
  - **Reflected matrix correctness on replay**: feed camera-rotated and slightly swayed split view/projection matrices, submit 4 terrain section draws (one behind the mirror) and a depth clear through the hooked GL pointers, and inspect the draw calls that reached the Python driver model: count how many were replayed (culled sections excluded), check the uploaded `view` matrix is still a pure rigid view (bottom row `[0,0,0,1]`), check only the depth row of `proj` changed, check a point lying on the mirror plane projects to the same NDC `(x, y)` under original and reflected matrices while a point behind the camera appears ahead as its mirror image, and check the game's original program and camera uniform values are restored afterwards.
  - **Body injection and pane hiding**: build two parallel span arrays on the camera, run a Python `plain` body for the stage entry that calls the hooked batch and actor-render functions on each listed actor, assert only the added player is lifted by exactly `kBodyLift` and leaves the batch, and assert the camera's original `begin/end` pointers are restored to the exact original addresses afterwards; test third-person (player already in list) adds nothing; test vanilla item-frame draw suppression hides only covered panes and never maps, empty frames or invalid-facing frames.

## 5. Cross-cutting discipline

- **One claim, one independent oracle.** Hard-code expected offsets or values recovered from evidence, not values imported from the code under test.
- **Test call order as well as results.** Stateful engine APIs fail when preparation order is wrong even if every individual call returns success.
- **Keep fixtures deterministic.** Fixed seeds, fixed time, fixed identifiers, bounded polling. Save rendered images and counters as failure artifacts.
- **Separate sanitized correctness runs from timing claims.** Sanitizers change pacing and worker latency; that is acceptable for logic tests and misleading for performance tests.
- **Never ship harness code.** Fake mappings, trampolines, emulator hooks, and software rasterisers belong in host-only tests and tools, excluded from the device artifact.
- **Record the proof and the gap.** For every risk, write which harness covers it, what assertion passed, and what remains device-only.

## 6. Harness selection checklist

1. Can the pure rule be extracted and unit-tested without a binary?
2. Does the orchestration risk need a fake engine at production offsets with independent expected constants?
3. Does the rendering risk need a software rasteriser consuming the real draw list plus an independent ray-traced oracle?
4. Does the ABI/layout risk need selected real routines executed under an instruction-level emulator with explicit register and memory assertions?
5. Do the fakes enforce call order, cleanup, rejection paths, and background completion?
6. Are deterministic seeds, tolerances, hard invariants, and failure artifacts all defined?
7. Is the device-only remainder stated plainly rather than hidden behind green host tests?
8. For GL-interception features: have you run against the real rendering middleware on a desktop GLES driver with an independent pixel oracle, exact driver-vs-shadow state checks after restore, and a bit-identical inactive-pixels test (§3b)?
9. For hook-heavy features with pointer-slot or callback-path failures on device: have you loaded your actual arm64 `.so` plus the real game library in an emulator with scoped code hooks and tested detour → original → real-body chains (§4b)?
