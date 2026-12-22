# Adding extra slot cells, tabs and buttons to a vanilla container screen

Distilled from a shipping reference mod (`InventorySlots++`) that widens the inventory to 117 native
slots, adds its own left tab, an extra scrollable slot grid, and two native text notebooks — all
inside the vanilla inventory screen, with no custom renderer. Read this before any "add another
row / tab / button to the chest or inventory screen" request.

Companion files: `engine-ui-buttons-and-overlays.md` (drawing with `MinecraftUIRenderContext` when
the screen is **not** JSON-UI), `container-item-moves-and-sorting.md` (moving items with the
controller's own verbs), `build-locked-abi-profiles.md` (the `{name, address, pattern}` tables and
the gate), `coexistence-and-crash-safety.md` (hook invariants), `native-mod-code-patterns.md`
(project layout, all-or-nothing install).

---

## 1. First decision: is this screen JSON-UI or engine-drawn?

Almost every **container screen** in Bedrock (inventory, chest, crafting, furnace, and the creative
inventory tabs) is defined by a **UI JSON asset** (`ui/inventory_screen.json`,
`ui/inventory_screen_pocket.json`, …) that the engine parses when the screen opens. Controls,
tabs, buttons, grids and slot cells are all declared there; the engine instantiates and renders
them.

| If the screen is… | Do this |
|---|---|
| a vanilla **container/inventory** screen (JSON-UI) | **compose the asset** (§3–§5) — cheapest, inherits the vanilla look, touch handling and layout |
| your own panel over the HUD / world | engine-UI drawing (`engine-ui-buttons-and-overlays.md`) |
| a launcher HUD button | `hud-buttons-and-icon-art.md` |

Composing the asset is a fraction of the work of hand-drawing a panel, and the result moves and
scales with the game UI automatically. Go to the drawing route only when there is no JSON asset to
compose (or the asset is generated at runtime in a way you cannot intercept).

## 2. The feature is two halves — never ship one without the other

- **UI half**: insert the tab / grid / button into the JSON asset (§3–§5).
- **Behaviour half**: widen the native container so the new cells hold real items, and wire the
  screen controller so a tap on the new tab/button changes state (§6–§7).

A JSON-only patch gives you a beautiful panel whose cells are empty forever (or duplicate the
vanilla collection); a native-only patch gives you slots the player can never see. Plan both, in
one change, with one build gate.

---

## 3. Hook the asset provider, and *compose* — never replace

### 3.1 Where the bytes come from

UI assets reach the engine through a small family of **asset-read functions** (one per storage
strategy: baked/pack data, zip archive, loose directory). The ABI that matters is:

```
bool readAsset(void* self, const void* path, std::string* out, bool a4);
//   self  : the strategy object
//   path  : requested asset path (engine string type)
//   out   : destination buffer — fill it to substitute the asset
//   a4    : strategy-specific flag
//   ret   : whether the asset was found
```

Two of them are what you need; both are reachable from the strategy **vtables** (slot ~9) and each
is called from a couple of driver functions, so `a64.py ptr <so> --addrs <fn>` gives you the vtable
slot and `a64.py callers` gives you the drivers. Confirm the ABI by reading the driver: it loads
`path` and `out` before the `BL`, and tests the returned `w0` byte.

### 3.2 The detour shape

```
readAssetDetour(self, path, out, a4):
    if (!origCall(self, path, out, a4))          // let the engine load it first
        return false                              // fail open: nothing to compose
    if (!pathIsOneOf(path, "ui/inventory_screen.json",
                           "ui/inventory_screen_pocket.json"))
        return true                               // untouched: packs and other mods keep working
    return composeInto(*out)                      // parse → insert → reserialize
```

Three rules, each of which is a bug if broken:

1. **Always call the original first.** Its bytes may already contain another pack's or mod's
   changes; composing on top is what makes you coexist. Never synthesise the asset from scratch.
2. **Match the path exactly.** A suffix/prefix match on `inventory_screen.json` is fine; matching a
   directory is not — you will swallow unrelated screens.
3. **Fail open.** Any parse/serialise failure returns the original bytes unchanged and logs one
   line. A half-composed asset is a crash on screen open, not a missing feature.

### 3.3 Idempotency

Insert one tiny marker control (e.g. `"<mod>_marker": {type:"panel", size:[0,0], visible:false}`).
`compose()` must (a) return immediately if the marker is present, and (b) produce **byte-identical**
output on a second pass. The engine may parse the same asset more than once; a composer that
appends twice doubles every control and eventually overflows the parent.

---

## 4. Composing the JSON

### 4.1 Pipeline

```
compose(bytes) -> bytes:
    doc = ordered_json::parse(bytes)         // ORDERED: control order = draw order
    if (doc has marker) return bytes
    ns  = doc["namespace"]                   // "crafting" or "crafting_pocket"
    root = doc["<screen content def>"]       // e.g. recipe_inventory_screen_content[_pocket]
    ... insert tab / grid / button / panels ...
    doc[marker] = {...}
    return doc.dump()
```

- **Use an order-preserving JSON type.** `nlohmann::ordered_json` (or any ordered map). A plain
  `json` reorders keys and the UI will look shuffled — panels drawn under the background, tabs in
  the wrong place.
- **Address definitions by name and by role, not by index.** Never `controls[3]`. Walk the tree,
  find the node whose key is `tab_navigation_panel_layout` / the control that references
  `crafting.recipe_book` as its base, and insert next to it. Vanilla layouts shift between builds.
- Keep the composer **pure and dependency-free** (no engine calls). That is what lets it run under
  a host compiler in tests (§8).

### 4.2 Adding a tab

Copy a vanilla tab definition and rename through `@`-inheritance, then override only the toggle
arguments:

```
"<mod>_tab@crafting.top_tab": {
   "$toggle_group_forced_index": 140,            // unique index in the screen's toggle group
   "$toggle_binding_type": "global",
   "$toggle_state_binding_name": "#<mod>_main_selected",
   "$tab_icon": "<mod>.<mod>_icon",
   "$focus_id": "<mod>_tab",
   "$focus_override_left": "...", "$focus_override_right": "...",
   "$toggle_tts_header": "<mod>.tts.tab"
}
```

Mount it **into the existing navigation stack panel's `controls` array**, wrapped in a sizing
panel, exactly like the vanilla tab panels:

```
"<navigation stack_panel>.controls" += {
  "<mod>_tab_panel": { type:"panel", size:[25,"100%"], controls:[{"<mod>_tab@crafting.top_tab":{}}] }
}
```

The tab's selected/unselected art comes free from the template (`TabTopBack/ Front…`), so it looks
native without any texture work.

### 4.3 Silencing the vanilla tab state (the step everyone forgets)

Vanilla tabs are lit by the controller field that holds the selected tab enum, read through tiny
getters shaped like `ldr x,[x0,#8]; ldr w,[x,#OFF]; cmp w,#K; cset w0,eq`. If you add a tab but
leave those bindings alone, the vanilla tab under your new one stays highlighted and clicks fight
each other.

Fix it in the asset, not in C++: for every definition whose `$toggle_state_binding_name` is one of
the six vanilla `#is_left_tab_*` bindings, rewrite it to a private name and force it always-on:

```
node["$toggle_state_binding_name"] = "#<mod>_vanilla_tab_" + N
node["$toggle_binding_condition"]  = "always"
```

Now the vanilla tabs render as plain navigation and *your* tab owns the visual state. (Keep the
vanilla getters as a *build-time* cross-check: their comparison immediates prove where the selected
tab enum lives, which is what your nav hook must read — §6.)

### 4.4 Adding real slot cells

The cells must be **the engine's own collection slots**, not painted squares:

- a scroll panel reusing the vanilla template:
  `"<mod>_scroll@common.container_scroll_panel"` with `$scrolling_content: "<mod>.<mod>_grid"`,
  `$collection_name: "inventory_items"`;
- a grid definition whose rows are horizontal `stack_panel`s of slot controls, each:
  `"<mod>_slot_<i>@<ns>.<mod>_live_slot"` with
  `collection_name: "inventory_items"` and an explicit **`collection_index: <i>`** starting past
  the vanilla range (e.g. 27, 28, … up to nativeCapacity-1).

Because the index is the engine's real slot index, item rendering, stack counts, durability bars,
drag and quick-move all work with zero extra code. What you must get right is the arithmetic:

- `max_size[0] = columns*18 + inset` (18 UI units per cell; add the scrollbar rail as a separate
  inset);
- `max_size[1] + offset[1] <= parent height`, or the panel is clipped by the screen;
- grid height = `18 * ceil(extraSlots / columns)` for the expanded state, `0` when collapsed;
- the viewport width is fixed to `columns*18` and its offset stays 0 — let the scroll view scroll
  vertically only.

Write these as **assertions in the host test**, not as comments (§8). Off-by-one on the last row is
the most common visible bug (a dead strip or a clipped row).

### 4.5 Adding a button

A vanilla tab is just a toggle button; the same anatomy gives you any button:

- **toggle / selectable button**: template with `$toggle_name`, `$toggle_group_forced_index`,
  `$toggle_binding_type:"global"`, `$toggle_state_binding_name:"#<mod>_x"`, plus `$focus_id` and
  `$focus_override_{left,right,up}` so controller focus flow stays coherent;
- **plain tap button**: a `type:"button"` control (copy a vanilla one for the right textures and
  `$pressed_button_name`/button-mapping block), visibility driven by a binding:
  `bindings:[{binding_type:"global", binding_name:"#<mod>_visible", binding_name_override:"#visible"}]`;
- **icon**: reuse `common.tab_icon_image` with an `$tab_icon` that points at a `textures/ui/...`
  path, or at a control whose `property_bag` carries `#item_id_aux` to render a real item icon.

Never invent texture paths — copy a vanilla `$tab_icon` that already exists in the same namespace,
or ship your own texture and add its path to a resource pack the mod loads.

### 4.6 Text fields (notes / search / rename)

If you need editable text, reuse the vanilla text-edit control
(`common.scrollable_multiline_text_edit_box`) **and** register the three events its controller
expects (change / commit / focus) in C++ — the asset alone produces a box that never receives
keystrokes. See §7.3.

### 4.7 Narrow / pocket variants

Pocket and "split" layouts are a **different namespace and screen content** (e.g.
`crafting_pocket` + `recipe_inventory_screen_content_pocket`) with their own navigation panels
(`left_tab_navigation_panel_pocket`, `right_tab_navigation_panel_pocket`) and a smaller cell grid
(27 capped). Compose each variant separately; do not reuse wide-layout sizes. If the width cannot
hold your panel, ship the storage without the panel there and say so — a cramped, overlapping panel
is worse than no panel.

---

## 5. Layout rules that decide whether it looks right

| Want | Use |
|---|---|
| cell grid that never scales | `size:[columns*18, 18*rows]`, cell template at fixed 18×18 |
| panel that hugs its content | `"100%c"` (content-relative), not `"100%"` (parent-relative) |
| fill leftover space | `"fill"` in a stack panel child |
| keep the vanilla viewport width while adding a rail | fixed `$scroll_view_port_size[0]`, scrollbar in its own 8-unit inset panel |
| align to the screen edge | `anchor_from`/`anchor_to` pairs, then `offset` in `px` strings for nudges (`"−7px"`) |
| draw order | `layer` per control; background lowest, slots above it, overlay/labels highest |

Units are **UI units**, not pixels: at default UI scale 1 unit ≈ 1 px, but the whole screen scales
with the player's UI-scale setting. Anchor, don't hard-code absolute offsets.

---

## 6. Making the new tab/button actually do something

### 6.1 Read the selected-tab field from the navigation handler

The screen controller's navigation handler has the shape:

```
uint32_t nav(controller*, Request* req)
//   controller*  : the screen controller (the object whose +8 is the real controller)
//   req + 4      : requested tab index
//   req + 8      : bool, animate
//   [ctl + OFF]  : currently selected tab enum
```

Detour: if `req->index` is one of *your* indices (e.g. 140/141), set your state, return "handled"
without calling the original; otherwise call the original untouched. Reading `[ctl + OFF]` also
tells you the real selected tab when you need to sync the vanilla getters' view.

### 6.2 Register your own global bindings — through the engine's own function

`#<mod>_*` bindings do not exist in the engine's binding map until you register them. The generic
bool/string/int binding-registration functions are the same ones every vanilla control uses; hook
one (or call it) and let it insert into the controller's hash map. Two hard facts:

- Binding/event names are hashed with **FNV-1a 32** (verify against constants the game embeds for
  well-known names, e.g. a vanilla tab binding and `navigation_tab`); item full-names use **FNV-1
  64**. You can compute the key, but you must still go through the engine's insert so the node
  layout and the callable's `std::function` ops line up.
- The callable the engine stores is a **64-byte object**: `{const void* const* ops; void* capture[7];}`
  with `ops[0]` = move-into, `ops[1]` = destroy, `ops[2]` = invoke (confirm the three ops by reading
  the three relocations the registration site stores into the object). A wrong layout here is a
  crash, not a no-op.

### 6.3 Text fields

Register change / commit / focus with the same three registration entries the vanilla search box
uses, and read the payload with the engine's own property-string helper: the event payload pointer
is at `event+0x10`, the JSON bag at `payload+8`, and the value is `propertyString(bag, "#property_field", …)`.
Cache the helper once; do not re-resolve per keystroke.

---

## 7. Widening the native container (the behaviour half)

The slot indices in the asset only mean something if the container really has them.

1. **Find the capacity constants.** They compile to `mov wN,#imm` immediates on the
   allocation/reset/resize paths and on the add/merge bounds; search for the small ints (9, 27, 36,
   45) in the container/reset constructors, and read which one feeds `operator new`/the vector
   reserve.
2. **Patch the whole set, not one word.** A working widening needs, at minimum: the allocation
   size, the reset size, the resize-restore size, both non-hotbar collection constructors, both
   combined constructors, and the two add/merge bounds (bound = capacity-1). Miss one and a
   transaction silently drops the highest slot.
3. **Respect the serialisation bound.** The player NBT item `Slot` field is a **signed byte**:
   capacity must stay ≤ **127**. Pick your number, assert it (`static_assert`), and document that
   the bound is necessary but *not sufficient* — every transaction and serializer path still has
   to be exercised (§9).
4. **Verify every word.** For each patch store `{name, rva, oldWord, newWord, anchorRva, maskedSig}`
   and, before installing, assert (a) the word currently equals `oldWord`, (b) the masked signature
   at the anchor matches, (c) the immediate in `newWord` equals your target capacity. All-or-nothing
   install with rollback on any mismatch (`build-locked-abi-profiles.md`).

The asset's `collection_index` values and the patched capacity must be derived from **one constant**
in your source (e.g. `nativeCapacity`) so they can never disagree.

---

## 8. Verification without a device

This feature is testable to a high standard on the host, because the composer is pure:

1. **Host composition test** (`g++ -std=c++20 tests/compose.cpp`): feed it the **real vanilla
   asset** as a fixture (grab `ui/inventory_screen.json` + `inventory_screen_pocket.json` from a
   resource pack or dump), plus fixtures that another mod already modified. Assert:
   - the marker exists after one pass;
   - a second pass is byte-identical (idempotency);
   - every grid row's `collection_index` is monotonic 27…N-1 with no gaps or duplicates;
   - `max_size[1] + offset[1] <= height` and the grid height matches `18*ceil(n/cols)`;
   - the vanity tab definitions all carry the masked binding;
   - a non-matching namespace returns `false` and leaves the input untouched.
2. **Signature/binary verifier** (Python): check the shipped `.so` against the recorded
   build-id + SHA-256, every target signature byte, every patched original word, and the
   instruction encodings at the ABI call sites you depend on (e.g. the `ldr` that fetches the event
   payload, the sync byte read). Run it in CI and before packaging.
3. **State plainly what is unverified.** Host tests prove the JSON composition and the patch words;
   they do **not** prove on-device rendering, touch scrolling, or that the server accepts
   transactions on the highest new slots. Say so in the README and hand the user a checklist
   (put items in the first and last new slot, split/merge, quick-move, save & quit, reload, open a
   second world to prove isolation).

---

## 9. Failure modes → cause

| Symptom | Likely cause |
|---|---|
| panel appears but cells are always empty | grid built from painted panels, or `collection_index` not set / points into the vanilla range |
| cells show the same items as the vanilla inventory | duplicated the vanilla collection instead of indexing past it |
| items vanish on save, or the top slot is dropped | one capacity/a bound word left unpatched (§7.2) |
| screen crashes on open | composer emitted invalid JSON, dropped a required `$variable`, or appended twice (no idempotency) |
| vanilla tabs double-highlight, clicks fight | vanilla `$toggle_state_binding_name`s not masked (§4.3) |
| new tab does nothing when tapped | nav handler not hooked, or index not in your handled set, or binding not registered (§6) |
| tab lights up but content never shows | content panel lacks the `#visible` binding driven by your state, or wrong namespace for the layout |
| everything shifts/garbled | plain (unordered) JSON used, or hard-coded `controls[i]` indices |
| text box never receives input | text-edit change/commit/focus events not registered (§6.3) |
| works alone, breaks when another inventory mod is installed | you replaced the asset instead of composing it (§3.2) |
| layout clipped at the bottom | `max_size[1] + offset[1]` exceeds parent height |
| cramped/overlapping on phones | wide-layout panel composed into the pocket namespace (§4.7) |

---

## 10. Checklist

1. Confirmed the screen is JSON-UI, and found the exact asset path(s) for each layout variant.
2. Hooked the asset provider(s); detour calls the original first, matches the path exactly, fails open.
3. Composer is ordered-JSON, name-addressed, pure, and idempotent (marker + byte-identical second pass).
4. New tab mounted inside the existing navigation stack panel; vanilla tab state bindings masked.
5. Slot cells are real collection slots with explicit `collection_index` derived from the same
   capacity constant as the native patch.
6. Geometry asserted: per-cell 18 units, `max_size + offset <= height`, grid height formula.
7. Button/tab anatomy: toggle args + `$focus_id`/focus overrides, or a plain `type:"button"` with a
   visibility binding; icon path copied from an existing vanilla one.
8. Nav handler hooked: your indices handled, everything else forwarded; selected-tab field read from
   the offset the vanilla getters compare against.
9. Bindings registered through the engine's own function; 64-byte callable ops verified.
10. Native capacity: full patch set, `static_assert(capacity <= 127)`, per-word original check plus
    masked signature, all-or-nothing install with rollback.
11. Host composition test passes on the real vanilla fixtures **and** on another mod's modified
    fixtures; Python verifier passes on the built `.so`.
12. README states the unverified surface (device render, touch, high-slot transactions, cross-world
    isolation) and the user test checklist.

---

## 11. Reference implementation

`InventorySlots++` (in the workspace) is the whole pattern end to end:

- `src/Ui.hpp` — the pure JSON composer (tab insertion, vanilla-state masking, scroll grid of
  `collection_index` slots, notebook panels, idempotency marker, geometry asserts in `tests/ui.cpp`).
- `src/Profile.hpp` — the capacity patch table (`{name, rva, oldWord, newWord, anchor, maskedSig}`)
  and the asset-read hook entries.
- `src/TabProfile.hpp` — the tab/nav/getter target signatures, including the vanilla tab getters
  used to prove where the selected-tab enum lives.
- `src/NotesProfile.hpp`, `src/DbProfile.hpp` — text-edit event registration and LevelDB ABI.
- `src/Hash.hpp` — FNV-1a 32 (bindings/events) and FNV-1 (item names), with `static_assert`s against
  constants the game embeds.
- `tests/ui.cpp`, `tests/pages.cpp`, `tests/notes.cpp`, `tests/verify_profile.py` — the host and
  binary verification described in §8.
