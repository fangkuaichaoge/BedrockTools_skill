# Planar reflections and second views by recording and replaying world draw calls

How to turn a flat surface in the world (a glass pane in a frame, a portal face, a wall of
tiles) into a live planar reflection — including tiled joins, arbitrary cut-out shapes,
floors and ceilings, nested reflections in other mirrors, and the first-person player's own
body — by recording the draw calls the engine already issues for its main world pass and
issuing them again under a reflected camera.

This note is deliberately abstract: it carries no mod or product names, no engine function or
shader-uniform names, no addresses and no build-specific constants. Refer to APIs by role.

Pair it with `projective-remote-world-rendering.md` (which reprojects CPU-built meshes of a
remote region without rendering a second camera and does not recurse) and
`render-pipeline-hooks.md` (which changes how a pass looks via shader text or a second shell).
Use this note instead when the picture must be **the full scene from another viewpoint,
including entities, shaders, particles and nested mirrors**. Pair it with
`build-locked-abi-profiles.md` (pinned build gate) and `host-side-verification-harnesses.md`
(proof without a phone).

## 1. Capability contract and explicit exclusions

A planar reflection is a second view of the same world from a mirrored eye. Before building,
prove the pipeline can support it and state the boundaries in the player-facing docs:

- **Supported graphics path**: the world renders to one colour target (forward / single-pass
  colour output), with a single camera whose view and projection you can recover at the
  graphics-API boundary. Simple and enhanced/fancy forward modes qualify.
- **Unsupported graphics path — refuse, do not approximate**: deferred or multi-target modes
  write the world into several colour attachments at once and run later lighting passes that
  read the main camera's matrices and depth. Replaying only the geometry pass from a second
  camera yields an unlit or wrongly lit picture. Detect this at runtime: query the world
  framebuffer's colour attachments and refuse when a second attachment is present, or when
  the frame builder's render-mode word says deferred/ray-traced. On refusal leave every frame
  and pane looking completely vanilla and say why in the status surface.
- **Known approximations to state up front**:
  - Flat billboards that turn toward the camera (particles, name tags, some effects) keep
    facing the real eye unless their shader reads the view matrix you rewrite.
  - The engine's own fog computed inside its terrain shader uses the real eye's distance;
    add a depth-based distance-fog pass over the reflection picture if you want distance
    from the reflected eye instead.
  - Translucent media (water, smoke) sitting *between* the real eye and the mirror are drawn
    before the reflection exists; compositing order (§7.5) keeps them visible, but subtle
    refraction/reflection *seen through* moving water may lag a frame.
  - Content the engine never prepares for rendering (chunks or entities not loaded on the
    client or outside upstream visibility lists that your hooks do not widen) cannot appear
    in a reflection. Be honest about this boundary.

## 2. The creative mindset: borrow the carrier, borrow the renderer

Three decisions make this feature small and server-safe:

1. **Choose a vanilla carrier instead of a custom block.** A custom mirror block needs a
   block type, a block entity, a recipe, registration, placement rules and networking, and
   servers or other players see something different (or reject the placement). Instead, pick
   an existing vanilla object pair that already has every property you need: a wall-mounted
   frame item that stores one item-stack object, has a six-way facing block-state property, comes
   in normal and light-emitting variants, supports coloured glass-pane variants, and already
   breaks, drops and re-syncs cleanly. Putting a glass pane into an ordinary item frame is the
   entire activation gesture: the server sees an ordinary item frame with a pane in it, sends
   no special packets, and other players without the mod see a normal frame. Removing the
   pane or breaking the frame tears the mirror down through vanilla logic.
2. **Port the design by mapping roles, not by copying code.** If a working reference
   implementation exists (for example a desktop/modded version of the same idea), build a
   one-table correspondence *before* reverse engineering: reference concept → this engine's
   subsystem/hook → pure core data structure → what is deliberately unsupported. Map the
   reflection plane/surface merger to a pure geometry module, the recursive renderer to a
   pass planner, mixins on frustum/section culling to visibility hooks, mixins on camera/FBO to
   graphics-API recording and replay, and config screens to the host's mod menu. Every engine
   function you touch then has a stated job in that table.
3. **Keep the mod thin and push hard things to two existing producers.** Geometry merging,
   recursion planning, clipping and culling are pure double-precision CPU math in your own
   module; drawing the world (meshes, textures, lighting, skinning, materials) is the engine's
   own GL command stream. Your code only owns the camera matrix change, the replay driver and
   the mirror compositor.

## 3. Layered architecture

Split the codebase along test boundaries, not by convenience:

| Layer | Dependencies | Owns | Host-testable by |
|---|---|---|---|
| Pure core | standard C++ only, `double` math | matrices/inversion, oblique near plane, tile→surface grouping, border mesh, BFS mirror tree, folded-space cull paths, adaptive quality controller, settings table | unit/property tests with sanitizers |
| Engine adapter | game image, offsets, loader hook API | build gate, frame discovery, culling widening, first-person body injection, hiding vanilla surface item | emulator running real game routines |
| Graphics recorder / renderer | GLES headers, driver pointers | GL pointer takeover, world-pass recording, state diffing, reflected matrix rewrite, offscreen targets, compositor shaders, fog and occlusion queries | real middleware GL backend on desktop |
| Host / lifecycle | preloader headers | mod menu schema, worker thread, atomic file persistence, crash sentinel, status/diagnostic files | fake host modules + TSan |

## 4. Engine-side hooks: few, narrow, fail open

You need only a small, well-separated set of engine entry points (around a dozen in a real
implementation). Install them all-or-nothing behind an exact build-id gate and per-function
code checks (see `build-locked-abi-profiles.md`).

1. **Collecting carrier tiles — scope bracket + per-item callback.**
   - Hook the per-frame camera render-list collection entry as an *open/close bracket*:
     verify the caller camera's vtable address point equals the expected camera class, clear
     a thread-confined `collecting` context, call the original, then close the context and
     run `finish()` (publish snapshot and cull paths). A re-entrancy flag on the context
     ensures nested calls do not restart collection.
   - Inside that scope, hook the per-block-entity visibility callback (it runs for every
     block entity in range *before* visibility filtering and its original always runs for
     every candidate). Identify the candidate by its render interface's **vtable address
     point** against the exact plain and light-emitting frame interface tables — never by
     guessing what pointer arrived. Recover the block-entity pointer from the interface
     sub-object offset.
   - Read the item in the frame through its shared reference block (null → empty); check
     emptiness with the engine's own helper before touching fields. Read the item's name
     string through its hash/string-or-view struct (handle both owned-string and
     string-view representations, return a non-owning view consumed immediately on the same
     thread). Match only vanilla item names (strip the default namespace, reject other
     namespaces with a colon, accept plain and named colour glass panes).
   - Read the six-way facing property from the block's packed state word: locate its state-key object
     in the block type's state map (compare keys, bounds-check bit width `1..16` and shift
     `0..15`), extract `(data >> shift) & mask`. If the key is not in the static map, call
     the engine's own state getter fallback (check its success flag in the packed return).
     Reject facings outside `0..5`. Confirm support by block position through the camera's
     block-source vtable slot, and sample sky/block light levels once per tile.
2. **Widening engine visibility so mirror-visible objects exist in the frame.**
   - Hook the engine's sphere and box frustum tests used for terrain sections and entities.
     **Always call the original first; if it returns true, return true.** Only when it says
     "not visible" do you consult your mirror visibility set — and only when the frustum
     pointer (or camera pointer) passed in **equals the one captured from the same camera**
     that owns this frame's paths. UI frustums or secondary cameras never get widened.
   - Convert a section's bounding sphere back to a cube half-edge with `r / sqrt(3)`
     (`r * 0.5774`) to form a conservative box. Add world coordinates to the box's
     camera-relative coordinates by reading the origin vector at its fixed displacement
     relative to the six frustum planes (`origin` displacement minus `frustum` displacement).
   - Compute the paths themselves on the game thread with `cullPaths(eye, surfaces, maxDepth,
     maxPaths, maxDistance, engineBoxVisible)`: breadth-first by bounce depth, depth 1 tested
     against the game's own frustum test on the box (or the path's image box for deeper
     bounces), bounded by a max path count. Publish a non-null pointer only while paths are
     non-empty and the feature is active.
3. **Hiding the vanilla item on covered frames — gated on actual drawing.**
   - Hook the frame's item render routine; when active, the renderer is genuinely drawing
     mirrors *right now* (`drawing()` flag), and the frame's block position is in the
     current `mirrored` set, return early; otherwise call the original.
   - Maintain that `mirrored` position list under a small mutex and populate it **only when
     `drawing()` is true**. Never hide vanilla geometry based on intent or on "hooks are
     installed": intent fails, vanilla appearance survives.
4. **Showing the first-person body in mirrors (when first-person hides it).**
   - At the entity render-stage entry (which receives the camera as its first argument), check
     active flag, body setting, matching camera and renderer `drawing()`. Resolve the local
     player actor through camera → level renderer → client object → virtual camera-actor
     getter (check non-null at each hop). If the player is *already* in the stage's actor
     list (third person) or the two parallel arrays (actor pointer span and per-actor byte
     flag span) have mismatched lengths, pass straight through.
   - Otherwise copy both spans into reusable vectors, append the player pointer and its flag
     byte (use the ordinary drawn flag value observed in the existing flags), temporarily
     point the two `begin/end` pairs at these copies, call the original stage routine once,
     then restore the original spans immediately.
   - Keep a `currentBody` pointer set only around this original call. Two companion hooks:
     - *Batched submission hook*: if `actor == currentBody`, return 0 so the body is not
       folded into batched geometry (batched vertices bake their world position once and
       cannot be lifted per pass); pass everything else through.
     - *Individual actor render hook*: if `actor == currentBody`, pass a copy of its position
       vector with `+kBodyLift` (e.g. `4096` blocks) added to Y into the original, so the main
       camera never sees a duplicate body floating in the world.
   - In the recorder/replay layer (§7), draws whose model translation Y exceeds half of
     `kBodyLift` are classified as `Body` and have the lift subtracted back out of their
     matrix uniforms during reflection passes. Because the lift is baked into their model
     translation for this frame, reflections place them at the true position while the main
     view discards them by position/frustum.
5. **Frame boundary hook: hook the common upstream present routine, not only buffer swap.**
   - Hook the renderer middleware's internal frame-present function (the common entry that
     both direct window-system buffer swaps and frame-pacing library presentation call).
     Filter to the main window (its window handle argument is null/zero) and require a current
     GL context from the driver. Call the graphics `beforeSwap(context, now)` step **before**
     invoking the original present routine, and pass the original its exact arguments.
     (See `render-pipeline-hooks.md` §2 for why hooking only the buffer-swap symbol misses
     frame-paced presentation.)

## 5. Taking over graphics entry points without patching driver code

The engine renders through a middleware that caches driver entry points. Patching the shared
GLES driver `.so` text affects every process/library user and fights other mods; instead
replace the **pointers the caller uses**. Full general principles are in
`render-pipeline-hooks.md` §2; the concrete plan is:

1. **Find all three kinds of slots:**
   - *Import relocation slots (GOT/PLT slots)*: walk the mapped image's `PT_DYNAMIC` segment
     for `DT_JMPREL` / `DT_PLTRELSZ`, `DT_SYMTAB` and `DT_STRTAB` (Android's dynamic entries
     may be stored relative to load base: if value `< base`, add `base`). Match each `Elf64_Rela`
     symbol name against the function name and return `base + r_offset` after checking it
     lies in a readable load segment.
   - *Middleware cached function pointers in writable data (`.bss` / `.data`)*: offline,
     inspect the middleware's own GL import/init routine in the target binary and extract the
     image-relative addresses of the global pointer variables it stores procedure-address
     lookup results into (typically extended entry points: instanced draws, VAO binds/deletes,
     vertex attrib divisors/integer pointers, sampler binds, buffer range/base binds,
     indirect/multi-draw entry points, discard/invalidate, program binaries, clip control).
     Bake this RVA list per build; at runtime only touch a slot whose current non-null value
     **equals** the driver's own resolution of that name (via the real get-proc-address or
     `dlsym`). Leave null slots alone: lazy loading will fetch them through your query hook.
   - *The procedure-address query entry point itself* (the EGL get-proc-address import slot):
     replace it so later lookups by name return your detours.
2. **Handle core/extension aliases.** Map extension suffix variants (`OES`/`EXT`/`KHR` forms
   of instanced draw, VAO, divisor, invalidate/discard, multi-draw indirect, program binary)
   to the canonical name both when resolving slots and when answering a get-proc-address
   query, so an object looked up under either spelling gets the same detour.
3. **Commit all pointers atomically per slot, with whole-set rollback.**
   - Resolve and validate every candidate slot and its original function into a change list
     **before modifying any slot**. Require `found + allowedOptional >= wanted` (allow at
     most the explicitly optional entry point to be missing; the middleware's own routine
     supplies a fallback or you never depend on it unconditionally).
   - Resolve a private `real.*` function table of all driver functions your own passes call,
     via `dlsym` on `libGLESv3.so` first and the real get-proc-address as fallback; fail
     installation if any required driver function is missing. **Your own passes call only
     this private table**, never the game's hooked pointers — no self-recursion.
   - Set each `original` pointer from the slot's current value, make page writable with
     `mprotect` (note: RELRO pages are read-only on disk; decide and document whether you
     leave pages RW to tolerate other mods sharing the page or restore RX/RO — if leaving
     RW, say so in the safety doc), write with atomic release stores, and if any write fails
     roll back every slot already changed to its previous pointer.
   - To make the query hook safe for pointers fetched *later*, its detour calls the original
     get-proc-address, looks up the canonical name in the detour table, updates
     `*d.original = f` when the driver returned a different address than an earlier lookup,
     and returns `d.detour` (otherwise returns `f` untouched).
4. **Cheap thread gating.** Record the calling thread's pointer (`__builtin_thread_pointer()`)
   once in `beforeSwap`. Every GL detour starts with an inline `on()` check:
   `threadPointer == renderThread && renderer.following()`. Calls from other threads do only
   one relaxed atomic load and jump straight to `o_fn`. A global `bypass` flag (set on fatal
   failure) clears `renderThread` and turns every detour into a pure trampoline.

## 6. Recording the world pass (no GPU-buffer copying)

### 6.1 Shadow state, pools and uniform deltas

Track only state a draw depends on, and deduplicate aggressively:

- **Context state** (read from the driver once via state-parameter queries when tracking starts at a frame
  boundary): draw/read framebuffer ids, current program, bound VAO, generic array/storage/
  uniform buffer bindings, active texture unit, per-unit texture bindings across target slots
  (2D, cube, 3D, 2D-array, multisample, cube-array, external — tolerate optional targets via
  driver error queries checking unsupported enum names) and per-unit sampler bindings plus last-bound texture target per unit
  (an unbind of one target to 0 does not change which target is sampled if another target on
  that unit is still bound — track target-slot occupancy carefully), full raster state
  (blend, cull, depth test/mask/func, stencil per front/back side func/ref/mask/op, scissor
  box/enabled, polygon offset, colour mask, blend func/equation/colour, viewport, front-face
  winding, alpha-to-coverage), clear colour, and clip-depth convention (`0..1` vs `-1..1`
  from clip-control / driver query).
- **Vertex state per VAO**: element buffer binding plus, for each of 16 attribute slots:
  enabled flag, buffer binding, component count/type/normalized/integer, stride, pointer
  offset and divisor. The first time you see an unfamiliar VAO id while tracking, bind it to
  read its real attribute state via vertex-attribute queries (integer and pointer variants, the
  surrounding hook calls the original afterwards anyway, so binding twice is harmless).
  When a buffer is deleted, the driver unbinds it from generic and VAO slots — mirror that in
  your shadow VAO immediately.
- **Pools on every draw**: push `{vertexState, rasterState, textureState, bufferRangeState}`
  into per-category vectors only when their `dirty` flag is set (and, for raster/texture,
  only if not identical to the pool's last entry). Store four indices on the recorded `Draw`.
- **Uniforms — model middleware's ABI, not all of GL**: a batched graphics middleware uploads
  most uniforms as 4-float vectors, 3x3/4x4 matrices, and 1-int/sampler values. Hook only the
  upload overloads the middleware actually calls (4-float vector array, 1-int scalar,
  1-int array, mat3, mat4). Enumerate active uniforms once per program via program/uniform
  introspection, map location → compact slot descriptor `{location, type, wordOffsetInNow,
  wordsPerElement, count, driverUsedWords, index, role}`. Treat unknown/other uniform types
  (e.g. uniform-block members with no direct location) as `words = 0` and skip them — they
  travel via uniform buffer bindings, which you already record. Keep an integer location
  lookup table sized up to a generous cap (e.g. 8192) with `-1` for unmapped locations.
  When matrix uploads arrive, note the middleware always uses non-transposed matrices; if a
  different caller could pass transpose, normalize or skip accordingly.
  - For each frame a program is first used or receives a uniform write, snapshot its entire
    last-known uniform array `now[]` plus per-slot `used` word counts once into a flat `arena`
    (`program.frame == currentFrame` check).
  - Each subsequent uniform upload appends `{program, slot, arenaDataOffset, words}` to a
    single `deltas` vector and updates `program.now` in place. Before diffing the first
    partial write to a slot whose current value is unknown (`used == 0`), read that slot's
    current value from the driver via uniform value readback (float or integer variant,
    querying array element locations for `i > 0`) and patch `arena` base if this program was
    already touched this frame. Ignore `memcmp`-identical re-uploads to keep the delta list
    tiny. Track `unknownUniforms` (writes to locations you did not model) and surface the
    count in diagnostics.
- **Object death invalidates the recording:** when a program is deleted, relinked or given a
  new binary, retire its cached `Program` descriptor into a graveyard list (so pointers held
  by `Draw`s earlier in the frame stay valid — do not free memory in place!) and call
  `drop()` if that program was used in the current frame's recording. Likewise, if a deleted
  texture or buffer id appears in any pool entry referenced by an already-recorded draw,
  `drop()` immediately: GL object names are recyclable integers, and replaying with a reused
  name draws the wrong object. Retire pools/draws with a monotonic frame counter on `drop()`.

### 6.2 Recognising the world camera and the world pass

- **Terrain program fingerprint**: a program whose active uniforms include the engine's
  terrain fog-alpha uniform is terrain. For shader packs that rename it, use a **geometric
  grid-alignment heuristic**: for programs that have camera + model uniforms and no fewer
  than 9 off-grid misses yet, test `modelTranslation + candidateCameraPos` (try several recent
  camera positions from the cross-thread snapshot ring) against multiples of the section size
  (16 blocks) within tolerance `0.02 + length(cameraPos) * 5e-7`. Count consecutive distinct
  translation draws that land on-grid; after ~12 on-grid hits mark the program as terrain.
- **World clip matrix**: from the first perspective terrain draw (`|row3.xyz| > 1e-6`), record
  its combined clip-from-camera matrix (from the combined view-projection uniform if present,
  otherwise compute `proj * view` from the separate uniforms once per update and cache it),
  its inverse, `worldFbo` (the current draw framebuffer), the fog colour uniform (lazy-read
  from driver if not yet seen), and the index of the first terrain draw. Classify later draws
  using the shader's uniforms (fog-alpha → terrain vs terrain-blend by raster blend flag;
  sky colour / celestial keywords or depth-mask-off draws before terrain → sky; cloud
  colour keyword → cloud; overlay/skinning/bone uniform keywords or non-blended → entity;
  body-lifted model translation → `Body`; remaining blended → effect).
- **Matching shaders without a view-projection uniform**: for the combined view-projection uniform compare against
  `worldClip` with a comparison that **ignores the depth row and translation wobble**
  (compare rows 0, 1, 3 with relative tolerance `2e-3`). For programs providing only
  model-view-projection (or `proj * modelView`), compute `model = inv(worldClip) * full` and
  require its bottom row to be affine (`|x|+|y|+|z| < 1e-3`, `|w-1| < 2e-2`): any model
  transform composed with the same world camera satisfies this, a different camera does not.
  Only draws into `worldFbo` with `matched` camera belong to the replayable world pass.

### 6.3 Pass boundaries and the two callbacks

The listener interface has two events and replay happens mid-frame, not at swap:

- `firstBlend()` — fired once on the first blended draw belonging to the world pass after
  terrain. The renderer prepares resources and does the **early composite** (§7.5) into
  `worldFbo` so translucent objects in front of mirrors blend over them later.
- `worldEnd(forced)` — fires on a boundary of the open world pass:
  - *Hard / forced boundary*: colour or depth clear on `worldFbo`, framebuffer invalidation
    on `worldFbo`. Also end observing immediately.
  - *Soft boundary*: a draw on `worldFbo` (or another FBO switch) that does not match the
    world camera and is not protected by stencil testing. Switch from recording to
    observation mode (`mRecording=false, mObserving=true`) — keep tracking state changes and
    calling `observe()` on each subsequent draw to re-open `mOpenWorld` if another matching
    world draw follows, or end optimistically when a non-world draw or clear confirms it.
  - *Boundary hysteresis*: the renderer remembers `mExpectedEnd` from the previous frame's
    `worldEnds` count (minimum 1). Non-forced `worldEnd` events only trigger `process()`
    once `worldEnds >= mExpectedEnd`; a forced boundary triggers immediately. A draw with
    another camera/FBO *before* terrain is known resets pre-world recording (`drop()`).
- All passes (`early` and final `process`) wrap their GL work in a scoped device state guard
  (`dev.begin(rec.ctx, ownVao)` … `dev.end()`), never throwing and restoring on every exit.

## 7. Matching snapshots, planning and replay

### 7.1 Matching a game-thread frame snapshot to the GL frame on the render thread

The item-frame list is collected on the game thread (tick/render prep) while GL draws arrive
on the render thread one or more frames later; you must know *which* game frame this GL frame
belongs to so mirror positions match the terrain's origin.

- Keep a small mutex-protected ring of the last ~6 immutable `FrameSnapshot` shared pointers
  (`tiles`, `camera` position in game units, `time`, `plateOffset`). Ignore snapshots older
  than ~1 second.
- Pick up to ~24 distinct section-origin translations `at` from recorded, matched terrain
  draws (`model` uniform translation, which is relative to the game's drawing origin). Score
  each candidate snapshot by the maximum residual of `at[i] + snapshot.camera` from multiples
  of 16 across all axes and probes. Pick the candidate with the smallest residual.
- Convert the game's camera to drawing-origin coordinates: decompose `worldClip` (via inverse
  and homogeneous point mapping — `makeView` rejects orthographic matrices by checking the
  fourth row and extracts the eye as the homogeneous point mapping to `(0,0,1,0)` from the
  inverse matrix) and adjust camera by eye offset when non-trivial.
- **Refine the absolute origin from the section grid by majority vote**: terrain sections
  are exact multiples of 16 in world coordinates, while moving blocks that share the terrain
  shader (e.g. piston blocks) sit off-grid. For each probe compute its fractional offset
  `rest(i) = (at[i] + camera) mod 16`, count how many other probes agree within `close =
  0.02 + reach * 5e-7`, take the modal cluster's winner and require `votes >= 2` and
  `votes * 2 > probes` and `|shift| < 3` blocks. Set `cameraMatched = true` only then, and
  subtract `shift` from `camera` so terrain translations map to exact world coordinates.
  (Only do CPU section frustum culling during replay when `cameraMatched` is true.)
- **Rebase world coordinates**: round the eye's world position down to a coarse multiple of
  64 blocks (`mBase`); store all tile positions, surfaces, eye positions and matrices relative
  to `mBase` so 32-bit floats stay precise thousands of blocks from the world origin. Rebuild
  surface meshes only when tiles, `mBase`, border style or plate offset changes, and reuse a
  direct-mirror target cache keyed by `{axis, sign, blockLayer}`.

### 7.2 Mirror surfaces, exterior borders and folded-space culling

- **Grouping**: group tiles by `(axis, sign, blockLayer)`. Keep tiles sorted by `(v, u)` with
  duplicates removed and binary-search lookup (`std::lower_bound`). The physical mirror plane
  sits at `wall + sign * offset` where `wall = layer` for positive normal and `layer + 1` for
  negative normal, with `offset` configurable around a little over a texel (~`1.2/16` block) so
  the pane stands clear of the wooden frame backplate (expose this offset as a setting — when
  wood shows through glass, raising it is the fix).
- **Mesh**: one quad per occupied cell for the mirror glass (with per-cell light RGB from the
  light lookup table — convert `(block, sky)` 4-bit levels to RGB lazily through the engine's
  light-colour function cached in a 256-entry table — and pane tint RGB). Border bars exist
  **only where a cardinal neighbour is absent**: vertical bars span full cell height and skip
  overlap at ends occupied by horizontal bars; horizontal bars shorten to fit between vertical
  bars; fill **inner corners** (both orthogonal neighbours exist but the diagonal is missing)
  explicitly. Set outer side faces of border bars from the wall to `offset + lip`, inner side
  faces only above glass height. Compute winding per quad from cross product vs outward normal
  so all faces wind consistently regardless of axis/sign permutation. Emit quad mesh and border
  mesh ranges (`first`, `count`) into one vertex buffer.
- **Oblique near plane** (Lengyel in clip space, `Math` pure helper): given `clipFromWorld`
  and plane `n·p + d = 0` (with `n` pointing toward the kept half-space), compute
  `planeClip = planeWorld * inverse(clipFromWorld)`; form corner vector `q = {sign(c.x),
  sign(c.y), zFar, 1}`, require `dot(c, q) > scale * 1e-9` (reject grazing planes); replace
  row 2 (depth row) of the original `clipFromWorld` with
  `zNear * originalRow3 + k * planeWorld` (component-wise: `k * planeWorld = k * {plane.x,
  plane.y, plane.z, plane.w}`), where `k = (zFar - zNear) / dot(c, q)`. Because `p` is in world
  coordinates, any point on the plane has `dot(planeWorld, p) == 0`, so its clip depth is
  `zNear * w_clip` and its NDC depth is exactly `zNear`. Unit-test mirror-plane points landing
  at NDC `zNear` and a point behind the mirror being clipped, for both `(-1..1)` and `(0..1)`
  clip ranges and both normal and reversed (`zNear`/`zFar` swapped) conventions. Return
  `false` on singular inverse or degenerate `dot(c, q)` so callers skip the mirror cleanly.
- **`View` extraction**: `makeView(clipFromWorld, width, height, depthConv, out)` rejects
  orthographic matrices by requiring `|row3.x| + |row3.y| + |row3.z|` of the fourth row of
  `clipFromWorld` to exceed a small epsilon (`1e-9`), inverts matrix, computes the centre of
  projection as the homogeneous point `inverse * (0, 0, 1, 0)` divided by its `w` (rejecting
  non-finite results), and stores `worldFromClip` and `depthConv`.
- **Mirror tree (`planMirrors`)**: pure BFS by recursion depth. Direct mirrors (parent = -1)
  first: check `facesPoint(surface, eye)` (point strictly in front of plane by margin), clip
  the 4-corner polygon in **homogeneous clip space before perspective divide** (`w - eps`
  near guard setting `touchesNear`, then `w±x`, `w±y` frustum planes, plus an optional parent
  `frontPlane` plane so a child mirror never projects through its parent mirror's back side),
  compute screen-space bounding rect with 1-pixel margin intersected with viewport and parent
  rect, reject below `minPixels` area. Per node compute:
  - `imageFromWorld = parent.imageFromWorld * mirror.matrix()` (accumulated reflection);
  - `clipFromWorld = view.clipFromWorld * imageFromWorld`, `eye = mirror(eye)`;
  - `flipped` = parity toggle (odd bounce count flips winding);
  - `clipOblique` = `clipFromWorld` with Lengyel near plane set to this mirror's front plane;
  - `clipSky` / `imageSky`: reflection with translation stripped, applied about `view.eye`
    (`T(eye) * linearReflection * T(-eye)`), so things at infinity rotate with reflection
    about the real eye and are never clipped by the mirror plane.
  Sort each level's candidates by screen pixel area descending; cap direct mirrors by
  `maxSurfaces`, per-parent children by `maxNested`, total nodes by `maxPasses`, depth by
  `maxDepth`. Skip surfaces flagged hidden by fresh occlusion results (`skipDirect[i]`).
- **Folded-space `CullPath`** for culling boxes (both engine widening and replay section
  culling): store the chain of up to `kMaxDepth` axis mirrors (last bounce first),
  `frontAxis/frontSign/frontC` of the last mirror, 4 aperture side planes through `eye` and
  the aperture corners (folded back through the mirrors *before* the last one into real-camera
  space, oriented so aperture centre is on the positive side), `maxDistance` and real `eye`.
  `sees(worldBox)` checks: (a) box has positive extent in front of the last mirror plane
  (`frontSign > 0 ? hi - c : c - lo > 0`), (b) folding the box through the mirror chain
  (component-wise min/max after applying axis reflection, so AABBs stay tight) gives an
  image box on the positive side of every aperture plane (using the supporting vertex of the
  box for each plane normal sign), and (c) closest-point squared distance from `eye` to the
  folded box is within `maxDistance` (when > 0). This is conservative, allocation-free and
  cheap enough to run per draw call.

### 7.3 Adaptive quality controller

Eight steps (`0` full quality → `7` lowest): step reduces resolution scale linearly (`1.0` down
to `0.4` by step 6), then pass budget (halved in integer powers above step 4, minimum 1), then
recursion depth (drops to 1 above step 5). Drive it from frame-to-frame `seconds` delta with an
exponential moving average (`alpha ≈ 0.08`); ignore intervals `<= 0` or `> 0.5s` (app pause).
When smoothed frame time exceeds `1.08 * budget`, step down immediately (with a 20-frame hold).
Only step up after frame time stays below `0.90 * budget` for a patience window (starting at
~90 frames) plus a 30-frame hold. Track whether you just raised quality recently: if you have
to step down again soon after raising, **double the patience window** (capped at e.g. 1800
frames) so oscillation converges instead of pumping.

### 7.4 Rendering passes: order, cropped targets and cache reuse

- **Order**: `planMirrors` returns parents before children. Render from the last node down to
  0 so a parent mirror always composites children that have already rendered this frame.
  Direct (parentless) mirrors own a persistent `mDirect[surfaceKey]` target; nested mirrors
  borrow from a reusable target pool marked used once per frame. Free targets unused for
  ~180 frames and queries unused for ~600 frames.
- **Cropped target trick**: compute target pixel size `w, h = ceil(node.rect.w/h * scale)` where
  `scale` is quality scale (`0.75x` for nested depth > 1, clamped by `maxTexture`). Allocate
  texture storage rounded up to multiples of 64 px (reuse existing allocation if it fits and
  isn't more than ~4x oversized), match the world colour format (RGBA8 by default; RGBA16F
  when world attachment component type is float; sRGB8-alpha8 when sRGB-encoded), and set the
  pass `viewport` to
  `{-round(rect.x*scale), -round(rect.y*scale), round(viewW*scale), round(viewH*scale)}`.
  The reflection pass therefore renders only the slice of the full screen view that lands on
  this mirror's screen rectangle — huge fill-rate savings. Later projective lookup maps a
  point on the mirror (which does not move under reflection!) by
  `r.clip = nodeOrParentViewClip * T(mBase - t.camera)` (see below) and fragment UV as
  `uv = ndc.xy / ndc.w * map.xy + map.zw` where
  `map = {vpW/(2*targetW), vpH/(2*targetH), (vpW/2 + vpX)/targetW, (vpH/2 + vpY)/targetH}`.
  Match `t.clip` to the *parent* node's `clipFromWorld` for a nested target (or `mView.clipFromWorld`
  for a direct target) and translate world coordinates by `mBase - t.camera` where `t.camera`
  is the absolute base of the pass that produced it. Check `stillCovers` when reusing a stale
  picture for low-update-rate distant mirrors: project surface with `t.clip` and require no
  near-plane crossing and the current projected rect to still fit inside `t.rect`.
- **Per-pass depth buffer**: share one grow-only `DEPTH24_STENCIL8` texture across targets
  (resize only upward); attach to the target FBO at start of pass and check framebuffer
  completeness (fail closed on failure). Clear colour to the game's clear colour and depth to
  `1.0` or `0.0` matching reversed/non-reversed depth (using the combined depth-stencil
  clear entry point so depth and stencil are cleared together), and issue a framebuffer
  invalidation hint on depth/stencil at the *end* of a target pass to give tile GPUs a discard
  hint. Detach colour/depth attachments cleanly where
  needed (see fog pass below).
- **Inside `drawScene`**:
  - Iterate recorded draws with a running uniform-delta cursor (`rewind()` resets per-program
    scratch values to baseline `arena` snapshot and `mPending` flags, `advance(d.deltaEnd)`
    applies deltas up to this draw).
  - Filter by draw class and settings (`Foreign` never replayed; sky/cloud, entity, effect,
    water/terrain-blend, terrain each behind its setting). For terrain with `cameraMatched`
    and a model uniform, cull its section box (`at + [0..16]^3` computed relative to `mCamera`)
    against `node.cull.sees`.
  - Switch camera uniforms between `clipSky`/`imageSky` (for sky class) and
    `clipOblique`/`imageFromWorld` (for world geometry), calling `setCamera` only when the
    target camera kind changes.
  - Just before the first `d.afterTerrain && d.blended` draw (or at end of loop if no blended
    draw occurred), call `drawMirrorsIn`: draw other visible mirror surfaces (and all wood
    borders of nearby surfaces) using projective glass with the child picture if already
    rendered and facing the pass's eye, else plain silver plate fallback — bounded by `n.cull`
    frustum checks on padded surface boxes so hidden mirrors don't get drawn into the pass.

### 7.5 Compositing into the main frame and foreground translucency

- **Early composite (`firstBlend` time)** draws directly into `worldFbo` with viewport from
  the first terrain draw's raster state (and its scissor enabled): for each front-facing
  on-screen surface draw glass with best available picture (`fresh` this frame, or a cached
  direct picture younger than ~12 frames while a fresh one is pending) or silver fallback,
  wrapped in a conservative any-samples-passed occlusion query when issuing a query is
  warranted (on early pass and on frames where `!mStamped`, skip if query already `pending`).
  Draw wood borders in the early pass as well. Set `mStamped = true`.
  After early composite, the game itself continues drawing water, smoke and translucent
  geometry *on top of* this mirror on the main framebuffer — physically natural blending
  for anything between the eye and the mirror!
- **Final composite (after `process` renders all reflection targets)** draws back into
  `rec.worldFbo` with depth test enabled (`<=` or `>=` matching world depth func) and depth
  writes on: draws glass only (no wood, since wood was already drawn in early pass — or draw
  wood too if `!mStamped` because early composite was skipped) with fresh pictures.
- **Polishing foreground translucent overlap (`drawForeground`)**: before final composite
  replaces the mirror area on screen, make sure translucent draws that sit in front of the
  mirror and were already drawn (or will be drawn) appear correctly in/over the reflection
  picture. Build a list of post-terrain blended draws (terrain-blend behind the mirror plane
  and inside the mirror aperture planes are included by testing box extent against plane
  `axis` sign; non-water effects/entities/clouds included directly). On the target picture:
  clear depth only (not colour), draw the mirror glass quad **depth-only** (`colorMask=false`,
  `depthFunc <=/>=`, depth write on) with the main camera `view.clipFromWorld` to stamp the
  mirror's own depth into the target, then replay the foreground translucent draws in two
  stencil-partitioned passes using the main camera:
  1. `Mark` pass for depth-writing translucent draws: force stencil enabled with func
     `ALWAYS`, reference value 1 and op `REPLACE` on pass, and `colorMask = false` — marks
     stencil=1 wherever depth-writing water lies, without changing the picture's colour.
  2. For non-depth-writing translucent draws: if `Mark` drew anything (`marks == true`),
     enable stencil test with func `NOTEQUAL` and reference 1 so smoke/particles are drawn
     only where no depth-writing water was marked (keeping depth-writing water's own already
     blended result rather than double-blending over it); if `marks == false`, replay them
     with their ordinary pooled raster state (`Pass::Normal`).
  For each of the passes that actually replays draws, start from `rewind()` once and then
  `advance(draw.deltaEnd)` per selected draw in original stream order, so uniform state
  matches the stream position of every selected draw even when draws in between are skipped.

### 7.6 Distance fog post-pass over a reflection

If extra fog or a mirror render-distance cutoff is enabled, run a full-screen triangle pass
over the target colour texture using its depth texture:

- **Avoid a GL feedback loop**: sampling a depth texture while it is still attached to the
  bound FBO's depth attachment is undefined behaviour. Detach the depth attachment (set to 0)
  before the fog pass, then reattach it afterwards.
- Use a vertex shader needing **no vertex buffer** (`gl_VertexID` trick to emit three NDC
  corners covering the screen) with an empty attribute layout on the own VAO.
- Fragment shader fetches depth at `ivec2(gl_FragCoord.xy)` with nearest sampler; discards
  untouched sky pixels (`d == farDepth`, where `farDepth` is 0 for reversed depth else 1).
  Reconstruct world/drawing position via `worldFromClip` (`inverse(clipOblique)`) of
  `vec4(ndcMapped, depthToNdc(d), 1)` (convert depth to NDC with `d * 2 - 1` for `-1..1` or `d`
  for `0..1`), reject points behind camera (`p.w < 0`), compute Euclidean distance from pass
  `eye` to `p.xyz/p.w`, blend `fogColour` (prefer captured `FogColor` uniform from terrain,
  else world clear colour) with alpha `clamp((r - start)/(end - start), 0, 1) * strength` and
  standard `SRC_ALPHA, ONE_MINUS_SRC_ALPHA` blend, depth write off. Account for target crop by
  mapping full-screen NDC from local `vNdc` via `scale.xy` and `scale.zw` derived from
  `usedW/viewportW` and offsets.

### 7.7 Camera uniform rewriting rules

Per replay, maintain flat arrays indexed by program slot: `mCur` (logical uniform values as
the game set them at this point in the draw stream), `mDrv` (what this replay last uploaded to
the driver for that program/slot), and `mPending` (per-slot byte flags for values changed
since last rewind). Track a `cameraId` incremented in `setCamera` (plus a body flag bit) so
per-program camera transform caches invalidate only when camera or body changes.

Before each draw's replay, `applyUniforms(program, isBody)` uploads only slots that are
`pending` (game changed them since last use) **or** whose role is a camera matrix and camera
changed. Every upload goes through `mDrv` `memcmp` first: if the driver already holds these
exact bytes for that slot, skip the GL uniform call. Handle each matrix role as follows
(`mChange = clipFromWorld_pass * mView.worldFromClip`, `mImage = T(-mCamera) * imageTransform *
T(mCamera)`, `mExact = clipFromWorld_pass * T(-mCamera)`):

- **Combined view-projection**: if value equals recorded `worldClip` byte-for-byte, write
  `mExact`; else write `mChange * value`.
- **Separate view + projection (split shaders)**: when either `view` or `proj` is pending or
  camera changed, mark both dirty and compute once:
  - `turnedView = view * mImage` — stays a pure rigid view matrix (translation + rotation,
    last row `[0,0,0,1]`).
  - `proj' = mChange * proj * view * inverse(turnedView)` — carries the oblique near-plane
    depth row and any sub-pixel jitter the game baked into its `proj` without touching view.
  - The view uniform gets `turnedView` and the projection uniform gets `proj'`.
- **Model-view matrix**: with split shaders, multiply by `splitTurn = turnedView * inv(view)`
  on the left (`splitTurn * modelView = view * mImage * model`). With combined projection
  only, multiply as `inv(proj) * mChange * proj * modelView` (invert `proj` safely).
- **Model-view-projection**: write `mChange * value`; if `isBody`, pre-multiply by the lift
  removal `T(mCamera) * T(0,-kBodyLift,0) * T(-mCamera)` in world space via
  `view.clipFromWorld * T(mCamera) * T(0,-kBodyLift,0) * T(-mCamera) * worldFromClip * value`.
- **Model matrix (or array of model matrices)**: never rewrite except for `Body` draws — copy
  value words and for each 16-word matrix block subtract `kBodyLift` from element index 13
  (column-major translation Y) when it exceeds `kBodyLift * 0.5`. Leave other slots untouched.

Upload matrix/sampler/vector arrays with their proper word-count stride (`words` 1, 4, 9, 16)
and `count = used / words`. At `endReplay()`, walk all recorded programs and for every slot
where `s.used > 0` and `mDrv` differs from `p->now`, bind that program and upload `p->now`
back — **so no program is left with reflected matrices or perturbed uniforms for the game**.

In `issue(draw, view, flipWinding, passMode)`:
- Take raster state from pool; force `viewport = view.viewport` and `scissor = false` (keep
  `view.scissorBox` stored) for replay; if `flipWinding`, invert `frontFace` between clockwise
  and counter-clockwise.
- Apply pass-specific stencil/colour-mask overrides (`Mark` / `Unmarked` from §7.5).
- Set program via device cache; apply raster state diff, texture/sampler units (bind only
  non-zero texture bindings recorded, tracking last bound target per unit so restoring all
  target slots at `end()` unbinds everything you touched), indexed buffer range bindings
  (`storage` and `uniform` index slots, matching `size > 0` range bind vs whole-buffer bind
  and updating the generic buffer binding in `mCur` to mirror the driver's behaviour for
  indexed binds), and vertex attributes on the **own VAO** (`dev.vertices` applies attribute
  pointers, enable/disable, integer-vs-float pointers and divisors while own VAO is bound —
  never mutate attribute state on any of the game's VAOs). `dev.begin` binds own VAO once;
  `dev.end` restores the game's VAO, whose attribute and element-buffer state was never touched.
- Emit the draw by calling the recorded draw kind directly from your private driver table:
  four combinations of indexed (`type != 0`) vs non-indexed (`type == 0`) and instanced
  (`instances > 0`) vs plain, forwarding the recorded `mode`, `first`, `count`, `type`,
  `indices` (element offset pointer as recorded) and `instances` verbatim.

## 8. State restoration, context loss and fail-open discipline

- **Device diffing guard**: `begin(game, ownVao)` snapshots `game` into both `mGame` and `mCur`,
  binds `ownVao` if different, and resets `mTouchedUnits = 0`. Every setter updates `mCur` only
  after issuing the real GL call when `mCur` differs from desired. `end()` restores only
  touched texture units (all target slots + sampler on each touched unit), active texture unit,
  indexed buffer ranges, generic storage/uniform bindings, raster state (every field compared
  individually, including per-side stencil funcs and ops), program, `arrayBuffer`, the game's
  game VAO last among vertex/buffer bindings, and draw/read framebuffers last (issue one
  combined bind when game's draw and read FBOs are equal, else separate draw-framebuffer and
  read-framebuffer binds). Because element-buffer bindings are VAO state and all of your
  element-buffer changes happened while own VAO was bound, rebinding the game's VAO restores
  its original element buffer without touching it; only the generic array-buffer binding
  needs an explicit restore.
- **Context loss vs plain disable**: at every swap, check context loss when own VAO exists:
  `context != mContext` OR (`secondsSinceLastSwap > 0.5` OR `frameIndex % 64 == 0`) AND
  the driver's is-a-vertex-array check on `ownVao` returns false). On context loss **do not call delete functions on the old
  context's objects** — their names may already belong to someone else's new context; just
  zero handles and drop caches (`releaseResources(true)`). On normal idle/disable, delete own
  GL objects normally (`releaseResources(false)`).
- **GL error policy**: drain stale driver error codes only at well-chosen moments (before own passes,
  e.g. on first frames or after prior errors), and check errors after own passes. Tolerate one
  isolated error (it may be leftover from the game or another mod); if errors occur on 3
  consecutive checked frames, fail closed: set `mBroken = true`, `drawing = false`, record the
  error hex code in `status.problem`, and pass all hooks straight through until context change
  resets `mBroken`. Also fail closed if uniform arena exceeds a hard memory cap (e.g. 24M
  words per frame).
- **Anti-flicker grace window**: only show mirrors (`wanted`) while settings enabled, snapshot
  fresh (`< 1s` old) and tiles non-empty. Keep recorder `following()` alive until `now -
  lastMirrorTime > 4s` (`kStayActive`), and only clear `drawing` (`mDrawing`) immediately when
  leaving `follow`, or after a 30-frame grace check when frames were expected but not drawn.
  Keeping `drawing` true across a 1-frame recording hiccup (using a slightly stale cached
  direct picture younger than 12 frames) prevents vanilla glass pane from flashing in for a
  single frame.
- **Own resources**: require GLES 3.1+ by `MAJOR`/`MINOR` query; compile two tiny own shader
  programs (one for glass/silver/wood — procedural 16-texel silver tile pattern with edge bevel
  and hash noise, wood grain aligned along bar direction with direction-based shading, projective
  glass sampling `textureLod(..., 0.0)` mixed between darkened silver and scene by
  `reflectivity`, multiplied by `brightness` and `tint` — and one for fog); store uniform
  locations once at link time; own vertex buffer uploaded with `DYNAMIC_DRAW` on a dedicated
  VAO described once with hardcoded attribute strides/offsets; own samplers (one linear
  clamp-to-edge for reflection pictures, one nearest for depth textures) bound to units
  explicitly so game sampler state never leaks into mirror lookups.

## 9. Observability that diagnoses render features on a real phone

Write two small files from the worker thread (never on render or game threads):

1. **Human-readable status file** (rewritten every few seconds only when text changes):
   build id and whether it matched, driver vendor/renderer/version string, graphics mode name
   and whether supported, frame pacing on/off, qualifying frame count, mirrors/pass/depth
   counts, hidden-by-occlusion count and reused-from-cache count, largest picture size,
   approximate picture memory in MB (computed from current target dimensions and format byte
   size, not fixed per-pixel guesses), draw calls recorded vs replayed, `cameraMatched`
   yes/no, the three camera positions (`terrainProbe position | eye while drawing | game
   camera`), number of world boundaries seen in latest frame, indirect-draw and
   unknown-uniform counters, frames followed vs missed, CPU ms spent in mirror processing
   (exponentially smoothed), smoothed frame ms, effective scale and adaptive step, and a
   **current-stage enum string** (`"no frame seen yet"`, `"no terrain was recognised"`,
   `"own graphics objects could not be made"`, `"no list of item frames"`, `"the camera
   matrix is not usable"`, `"no mirror faces the camera on screen"`, `"mirrors drawn"`, plus
   explicit error text from shader compile/link logs or driver failures). Every early return
   in `prepare()` writes its specific stage string before returning — this turns a silent
   "no mirror" into a one-line diagnosis.
2. **Frame outline dump (on demand from a menu button, plus once automatically after warmup)**:
   a compressed log of one whole frame's GL stream: runs of identical draw descriptions
   (program id, program class flags, destination FBO, camera classification string —
   `world` / `other camera` / `own matrix` / `flat` / `no camera` — blend/stencil flags,
   depth test/mask/func, viewport size) with `... N more` counters instead of repeated lines,
   interleaved with `clear` and `into FBO` lines and a marker line where your own mirror
   composition happened; followed by each program's uniform-name list. Reading this dump
   is what settles disputes like "why did my frame callback never fire" (frame pacing bypass)
   or "why wasn't terrain recognised" (shader keeps view and projection in separate uniforms
   and adds a sub-pixel offset uniform).

## 10. Ship checklist

- [ ] Manifest uses a broad version-family wildcard; code enforces exact mapped-image build-id
      equality plus per-function masked pattern checks at fixed RVAs (tolerating prologue
      overwrites only within a bounded head window, see `build-locked-abi-profiles.md`) and
      vtable address-point slot values inside executable load segments before writing anything.
- [ ] Vtables and object pointers verified by exact vtable address point; item stack nullness
      and state-bit shifts bounds-checked; facing range checked `0..5`.
- [ ] Culling hooks call original first; extra visibility only for the matching
      `camera`/`frustum` identity and non-empty active path set.
- [ ] Vanilla item on covered frames hidden only while `drawing()` is true; every disable or
      failure path restores original calls and vanilla item appearance.
- [ ] GL pointer takeover swaps all slots only after finding and verifying the whole set,
      normalizes extension aliases, hooks the procedure-address lookup for lazy loads, rolls
      back on write failure, and never routes own passes through hooked pointers.
- [ ] Frame boundary hooked at the middleware's common present routine (main window only),
      verified both with frame pacing on and off.
- [ ] Recording stops at world boundary, state shadowing continues in observe mode, deleted
      buffers/textures/programs referenced by recorded draws drop the frame's recording, and
      program graveyard prevents dangling `Draw` pointers after program deletion.
- [ ] Oblique projection and depth clears tested for both depth directions and both clip
      depth ranges; odd-reflection winding flipped; uniform values and full GL state restored
      and verified against driver queries on the host.
- [ ] Depth texture detached from FBO before sampling in fog pass; own VAO only mutated during
      replay; feedback loops and game VAO element-buffer corruption absent.
- [ ] Crash sentinel and retry semantics per `mod-lifecycle-and-crash-safety.md` §6b; hooks
      never unhooked under live threads, feature gated by atomic flags.
- [ ] Deferred/multi-target graphics modes detected and refused with a visible status reason;
      known visual approximations written into README and status files.
- [ ] Host tests pass (pure core, settings/lifecycle with fake host and sanitizers, real
      middleware GL backend with independent oracle, emulator hook-chain run on the real
      binary, offline ELF release audit); device-only remainder listed explicitly.
