# Projective remote-world rendering with incremental snapshots

How to make the real contents of another world region or dimension visible inside a bounded aperture in the current frame, without moving the observer, capturing an image, or writing a second renderer. This note is deliberately abstract: it carries no product names, engine symbols, addresses, or build-specific constants.

Read this when a feature must project live terrain from a separate region into a bounded viewport, mirror, or aperture, or when remote geometry must feel present in the current frame. Pair it with the existing notes on world-space geometry submission, build-locked bindings, native code structure, and crash safety.

## 1. Functional model

The useful result is a set of independently switchable capabilities, not one monolith:

- **Live remote view** — an aperture shows the actual terrain of a remote region, including its models, textures, tint, shading, and transparency.
- **Correct parallax** — the picture moves with the observer, and the remote frame turns when the two apertures face different axes.
- **Remote atmosphere** — sky, fog, sun or moon position, local light levels, and the user's brightness preference come from the remote region.
- **Load without entering** — when enabled, the remote region is created or loaded and kept active only while observed, without requiring an earlier visit.
- **Live updates** — edits on the far side appear while the observer waits; the view is not a cached image.
- **Optional timing assistance** — shortening a required wait or clearing a cooldown after leaving a trigger are separate convenience rules, not part of rendering.
- **Graceful partial states** — show the remote sky first, then fill in terrain; report loading or unsupported states in plain language.

State the exclusions just as clearly. The reference design shows terrain blocks and sky only. It excludes mobile entities, block entities with their own models, clouds, apertures inside apertures, and blocks whose geometry comes from external add-ons. Entering the region still uses the normal loading transition. A narrow contract keeps the first working version achievable and makes later expansion deliberate.

## 2. Creative approach: reuse the world, solve only the presentation

The central insight is that the game already knows how to build and draw terrain. The new problem is not "render blocks"; it is "make geometry from another place appear through a bounded aperture in this frame". Split those two problems and most of the implementation becomes reusable.

| Problem | Route that creates avoidable work | Route used here | Why it wins |
| --- | --- | --- | --- |
| Fidelity of remote blocks | Reimplement block models, atlas lookup, tinting, ambient occlusion, and lighting | Ask the engine's own block-mesh generator for the geometry, then read it back | Models, textures, colour rules, and engine lighting match without a second renderer |
| Remote region not instantiated yet | Copy the world, synthesize a stand-in, or force normal entry | Ask the simulation side to create or load the target region and hold a temporary active region | The source is real, mutable world state |
| Compositing a remote scene into the current frame | Move the main camera, render to an off-screen target, or require a stencil buffer | Keep the camera fixed, transform remote geometry into its view, clip to the aperture, and compress depth behind the aperture | One pass, no recursive scene render, no stencil dependency |
| Simulation-only chunks are unlit | Draw them black or borrow the current dimension's light | Recompute a bounded light field from block material properties and inject it into mesh generation | Remote terrain looks lit without requiring a full client-side world |
| Integration surface | Hook many rendering and world functions | Intercept only discovery/tick work, optional timing, and the end of the normal world render | Few targets, easy all-or-nothing install, original path always runs first |

Four habits recur:

1. **Start from what the user should see, then reuse the highest-fidelity producer already present.** Reimplement only the thin layer the engine does not expose.
2. **Change the question when the direct route needs missing machinery.** "Render a second world" becomes "reproject a mesh of the remote world into the current view".
3. **Separate slow state from fast state.** World loading and meshing are coarse and asynchronous; projection and submission are per-frame and cacheable.
4. **Deliver fidelity in stages.** A sky-only snapshot is valid while terrain loads. Each optional behavior has its own switch. Scope is spent on the visible core first.

## 3. Data flow

```text
simulation side, periodically
  discover apertures
    -> choose remote anchor and orientation
    -> hold a temporary active region
    -> scan changed sections
    -> recompute light off-thread
    -> regenerate only dirty meshes
    -> publish an immutable scene snapshot
                              |
                              v
render side, per frame
  take nearby snapshots
    -> build projected geometry only on cache miss
    -> clip to aperture, compress depth, order faces
    -> submit batches through existing engine materials
```

Optional timing rules may run on the simulation side, but they never drive the picture. Keeping these flows independent makes each one testable and lets either be disabled without corrupting the other.

## 4. Aperture discovery and anchor selection

- Scan a bounded local volume frequently, a much larger volume incrementally, and optionally ask the engine's own paired-link lookup for distant known connections. Bound the number of tracked links and visible links.
- Model vertical rectangular apertures as axis-aligned rectangles. Model irregular horizontal apertures as a connected-component flood fill at one level, then store the occupied cells in a compact bit mask. Greedy rectangle decomposition turns that mask back into drawable regions.
- Revalidate an aperture's cells periodically; erase it when broken, too far away, or replaced.
- Map coordinates between dimensions with the game's own scale rule. Prefer a real paired counterpart when one exists. Align the remote anchor and compute the quarter-turn needed to map the source frame onto the counterpart frame.
- When no counterpart exists yet, simulate the game's placement search read-only: test ground support, clearance, width, and distance, but do not place blocks. This predicts where normal entry would create the counterpart and keeps views useful before the first entry.
- Some remote views are special compositions rather than a linked aperture. Support explicit anchor choices such as an overview above a landmark or a view over a landing platform. Keep them as configuration-driven plans, not scattered special cases.
- Re-query the real link periodically. If its position moves enough to invalidate the loaded region, release the old region and plan again.

## 5. Loading only what is watched

A view of an uninstantiated remote region needs the simulation side to own that region. The reference approach creates the target dimension on demand and registers a temporary active region around the planned anchor.

The important properties of that region are:

- **Temporary** — not persisted into the save.
- **Outside the normal resident-area quota** — views do not consume the player's limited allocation.
- **Preloaded and ticking** — the simulation side advances and serves chunks to the mesh reader.
- **Retried, not spun** — distinguish queued, not-ready, and failed results; retry with a delay.
- **Explicitly released** — on toggle-off, view-distance change, remote replan, idle timeout, world leave, or teardown.
- **Optional** — with automatic loading off, only a region already present in the session can be displayed; explain that state to the user.

Evict unused links by age and cap total links. Keep a visible subset so background apertures cannot multiply memory and simulation work without bound.

## 6. Turning real terrain into reusable meshes

Treat the engine's block-mesh generator as a compiler from world state to vertices.

- Divide the remote region into cubic sections. Read each section with a one-block border so face culling at section edges is correct; require neighbor chunks to be present before meshing.
- Follow the same preparation order as the engine's own chunk meshing path: bind the source region, pass current graphics options, prepare biome tint where required, select each render layer, reset per-section caches, then mesh blocks in world coordinates.
- Let the engine produce positions, atlas coordinates, packed vertex colour, and light coordinates. Read those arrays back into a compact CPU-side representation; do not keep engine scratch buffers as the long-lived scene.
- Group generated quads by the engine's render-layer semantics, then map those groups onto existing terrain material families. Handle liquids and secondary blocks stored in a second layer explicitly.
- Omit air, helper blocks, the aperture's own visible surface, and hidden geometry. Skip blocks whose geometry is supplied by external data because they use another engine path. Culling of solid cubes may be conservative and name-based; when uncertain, emit the face.
- Do not hard-code which winding the generator uses. Sample generated cube faces and let a running vote tell the projector which side is outward. This absorbs a convention change with the build.
- Hash the block content read for each section. Re-scan a few near sections often and the rest in rotation. Mark a section dirty only when content or light changes, and rebuild only dirty sections whose new light is already available.
- Publish a new immutable scene only after a batch of changes. Sections and the scene are shared by read-only pointers, so the render side can keep using an older complete snapshot while the simulation side prepares the next one.

Work is incremental: scan, light, and mesh each get a slice of the simulation tick. Build nearest sections first so the aperture becomes informative quickly.

## 7. Lighting a region the client never loaded

Simulation-only chunks may provide geometry but no usable client light. The fix is a small, self-contained light solver over the bounded remote volume.

- Store two properties per block: how much light it absorbs and how much it emits. Derive them from the engine's block data rather than a hand-maintained table.
- Sky light enters at full strength straight down through transparent cells. Lateral propagation loses at least one level per step, more through absorptive material. Block light starts at each emitter's level and propagates with the same attenuation.
- Propagate levels in descending buckets. A cell reached again with a weaker level is ignored, so each cell settles once per source type. Keep sky and block light in separate nibbles.
- Treat never-loaded cells as opaque and non-emitting. Outside the computed volume, open sky above the top is full light; elsewhere clamp to the nearest known boundary cell. This keeps border meshing deterministic.
- Run each pass on a copy of the material field on a worker thread. When finished, compare the new light with the previous result around each section, including its one-block border, and mark only sections whose lighting actually changed.
- Inject the result into every cell of the mesh generator's local light cache, including its border neighborhood, before asking it to mesh. Then the engine itself turns light levels into vertex shading.

Separately rebuild the remote region's colour lookup for sky versus block light, including the darkening and ambient rules of each dimension. Follow the user's brightness setting. Fog and sky colours can come from dimension, biome votes, and time of day. This is an approximation owned by the feature; label it as such rather than claiming access to authoritative client lighting.

## 8. Projective composition of a remote scene

This is the geometric replacement for a stencil and a second camera.

### 8.1 Keep the observer still and transform remote geometry

Build an orthonormal frame on the aperture: right, up, and forward pointing into the remote scene. Express every remote vertex in that frame. The remote origin is shifted by the anchor point plus the observer's offset from the source aperture, rotated by the frame mapping. Moving the eye therefore changes the projected view exactly as if the observer looked through a real aperture.

### 8.2 Compress depth with a projective map

Let `d` be the distance from the eye to the picture plane, `z` the vertex depth along the aperture normal, and `epsilon` a small positive slab thickness. Scale the projected lateral coordinates by

```text
s = (d + epsilon) / (z + epsilon)
```

and scale depth by the same factor:

```text
z' = z * s = (d + epsilon) * z / (z + epsilon)
```

At the reference plane, depth stays at the aperture. As `z` tends to infinity, depth tends to `d + epsilon`. The map is projective, so planes remain planes, relative depth order is preserved, and the reciprocal-depth interpolation used by rasterizers stays coherent. Lateral coordinates receive the same perspective scaling, so the image matches looking through the aperture, while every remote fragment now sits in a thin layer behind the aperture plane. Nearer local geometry can no longer incorrectly occlude the composed scene.

An optional multiplier slightly smaller than one biases overlays toward the eye without changing the main geometry.

### 8.3 Clip to the visible aperture

Clip each remote polygon against five half-spaces:

1. The reference plane: discard geometry behind the remote anchor.
2. Four side planes through the eye and the four edges of the visible aperture.

Sequential polygon clipping with attribute interpolation gives the same surviving outline a stencil mask would. Compute a section's bounding sphere against the clip volume first; reject whole sections before touching their quads. For each quad, classify all vertices against the five planes and skip immediately when all fail.

### 8.4 Preserve interpolation, winding, and order

- Subdivide quads whose near-to-far depth ratio is large. Perspective-correct texture coordinates cannot be recovered from a heavily compressed thin slab if only the corners are emitted; a small adaptive grid fixes the distortion.
- Cull back faces using the winding learned from generated cubes, unless the render layer is inherently double-sided or blended.
- Bucket polygons by logarithmic depth and counting-sort them far to near. Emit opaque layers first and blended surfaces last. This is cheap and stable enough for translucent terrain.
- Draw every surface once. Encode distance fog and edge fade into vertex colour and alpha instead of drawing a second transparent haze layer over the same depth; two coplanar layers flicker and double-blend.

### 8.5 Match the physical surface, not an idealised rectangle

The game's actual aperture surface can sit in front of the aperture's logical centre. The picture plane is raised slightly toward the observer to avoid depth fighting, but the visible outline must be projected from the real surface position, then scaled onto the picture plane. If the outline is cut to the raised plane instead, slanted views leave a strip of the original surface showing. A tiny overlap under the frame hides the seam on vertical apertures. Optional glow strips are separate additive geometry placed just in front of the picture plane.

## 9. Submitting through existing materials

- Look up the engine's existing terrain materials by name once. Map opaque, double-sided, cutout, single-sided cutout, seasonal, seasonal cutout, and blended groups to the corresponding material families.
- Use plain-colour overlay materials for the sky backdrop and additive glow; use textured overlay materials for sun, moon, and the blocky alternate sky. These let the projector draw its background without inventing a shader.
- Feed vertices through the engine's tessellator and submit the resulting mesh through the engine's textured or plain mesh path. Split batches at the tessellator's vertex cap and start a new batch when the material group changes.
- Guard process-wide shader colour: save it, force neutral white while vertex colours carry the intended tint, and restore it in a destructor. Restore tessellator state as well.
- Cache the projected geometry per visible slot. Rebuild only when the aperture, eye position, scene snapshot, environment stamp, offset, range scale, or glow setting changes. A still camera over unchanged content should do almost no geometry work.

Two independent budgets keep the feature playable:

- **Simulation budget** — cap scanning, lighting, and meshing time per tick; build nearest first; divide the available budget across multiple visible links.
- **Presentation budget** — track an exponential moving average of draw time. Above a high threshold, reduce remote draw range slowly; only after a long calm period below a low threshold, restore it gradually. Reacting to single frames makes distant terrain pulse between visible and invisible.

## 10. Optional timing rules are a separate state machine

The convenience rules are tiny but easy to get wrong:

- While the observer is inside the triggering volume and no cooldown is active, set elapsed time equal to the required wait. Conditions whose required wait is already zero are untouched.
- After a transition, the cooldown is re-armed while the observer remains inside the triggering volume. Never clear it there: doing so immediately sends the observer back.
- Once outside that volume and in the same region for a short quiet streak, clear the cooldown. Changing region resets that streak.

Express these as pure rules over a small timer record so they can be exhaustively unit-tested without an engine. Resolve the timer component through a checked lookup and do nothing when absent.

## 11. Lifecycle, safety, and observability

### Thread ownership and session lifetime

- Keep each session's mutable world-side state attached to the simulation thread that owns it. One world runs one state machine, so its maps, scan cursors, budgets, and pending work need no cross-thread locking. The render side owns its own materials, caches, and adaptive counters separately.
- Make the only cross-thread handoff a narrow value channel: a mutex-protected immutable snapshot plus atomic enable/ready flags and a generation counter. Increment the generation on clear or disable so a late producer cannot republish stale work.
- Hand background light passes immutable copies or shared read-only inputs, and return a new immutable result. Never let a detached worker hold a reference to mutable session containers.
- Bind transient user-facing cleanup to lifetime with a destructor guard. A small thread-affine guard can clear the progress line when the owning world thread exits; destroying session state then cleans both memory and UI without another hook.
- Detect a world identity change or a long pause as a new session: release anything the old session still owns, reset all caches and counters, and start clean. Release temporary regions explicitly rather than depending only on process teardown.

The architecture is compact, but it still touches raw engine memory. Apply the existing skill rules rather than trusting this feature's happy path.

- **Strict build gate.** Verify the mapped image identity before any call or hook. Compare masked function-head patterns at known offsets. A mismatch confined to the first few instructions of a long pattern may be another component's entry hook; treat that as tolerated coexistence, not as proof for arbitrary mismatch. Verify object identity from a fixed table address or from characteristic slots, and reject unknown types.
- **Original first.** Every interception calls the original before feature logic. Gate feature work on both successful installation and the user's switch. On disable, remove hooks in reverse order, invalidate published state with a generation counter, and stop accepting stale publications.
- **Refuse duplicate providers.** If an older component with the same effect can still be loaded, detect it and disable rather than drawing every aperture twice.
- **Quarantine crash-prone stages.** Write a marker when entering world work, meshing, or drawing for the first time. Remove it after enough successful passes. If a previous session died with a marker present, clear it and disable only that stage for the next launch. The feature returns on the following launch; one bad stage does not repeatedly crash startup.
- **Report state, not just silence.** Keep a small key-value status file, a log tag, and an on-screen progress line. Record which validation failed, whether a temporary region was queued or rejected, how many sections are built, and draw cost. Progress and failure explanations belong in the same channel.
- **Remember the limit.** Hard-coded offsets, vtables, and call signatures remain the dominant risk. A crash guard reduces repeated failure; it does not make unverified addresses safe. Re-derive every binding for another build and verify on the device.

## 12. Verification ladder

The detailed harness recipes are in `host-side-verification-harnesses.md`. A project of this shape benefits from testing each abstraction at the cheapest level where it can fail:

1. **Pure rules on the host** — light propagation against a brute-force solver, timer transitions, setting parsing and clamping, block classification. No game binary involved.
2. **Software rasteriser versus an independent ray trace** — render the same synthetic remote region both ways. Compare aperture outline, visible pixel ratio, depth ordering, quarter turns, special viewpoints, and that no geometry escapes in front of the reference plane. Sweep many observer positions to prove no rim of the original surface survives. Sweep a distant camera with phone-like depth rounding to catch flicker.
3. **Stand-in engine at real object offsets** — compile the unmodified world-side code on the host against fake objects and services. Exercise discovery, remote-anchor planning, temporary-area creation and removal, linked-counterpart changes, live edits, lighting, teardown, and rejection of wrong object types.
4. **Generated binding audit** — for every engine function, mask position-dependent instruction fields, match the rest, and require the known address to hit. For virtual slots, read relocation addends rather than raw pointer words. For object types, prove the constructor actually stores the claimed table address; for call edges, decode direct branches. Record match counts and do not pretend every short pattern is unique.
5. **Instruction-level engine emulation** — run selected real engine routines in an ARM64 emulator with synthetic objects. Confirm argument order, tessellator array layouts, paired-link lookup, temporary-area flags, light-cache interpretation, and that the reproduced light lookup matches the engine's own builder at sampled inputs.
6. **Packaging audit** — inspect ELF type, page alignment, exported symbols, dependencies, embedded version, archive integrity, and that the packaged library is byte-identical to the standalone artifact.
7. **Device-only remainder** — real materials, real chunk meshing, real dimension creation, GPU behaviour, and sustained performance cannot be proved on the host. State that gap plainly instead of presenting host tests as device verification.

## 13. Transferable ideas

- **Use the engine as a content compiler.** Ask it for the expensive, fidelity-critical artifact, then own only the thin transformation it cannot perform.
- **Reproject remote geometry, not the camera.** The stencil-free result comes from changing geometry's coordinates and depth, not from rendering a second scene.
- **Depth is compressible without changing the picture.** A projective map keeps screen positions and ordering while moving all remote fragments into a thin slab behind the aperture.
- **Clip at the real surface.** The visual seam is a geometry problem; matching the actual mesh position removes the rim without a special mask.
- **Atmosphere belongs in vertex data when layers would fight.** One surface, one draw, with fog and fade baked into colour avoids flicker from coincident transparent layers.
- **Remote light is computable from compact local facts.** Absorption, emission, and flood propagation are enough to light terrain the client never loaded.
- **Immutable snapshots make concurrency simple.** The producer swaps complete scenes; the consumer holds read-only pointers and caches against a version.
- **Partial readiness is a feature.** Sky first, terrain later, with visible progress, feels responsive even when loading is slow.
- **Degrade on two axes.** Reduce what is built on the simulation side and how far it is drawn on the render side; both use bounded work and smooth hysteresis.
- **Quarantine the failing stage.** A persistent first-entry marker converts a repeatable crash into a one-launch feature outage with a clear status.
