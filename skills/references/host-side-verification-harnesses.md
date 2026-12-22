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
