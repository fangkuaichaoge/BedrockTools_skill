# Porting to a Build That Stripped RTTI Class Names

A build can ship with the RTTI **name strings removed**. The typeinfo *pointer* at
`[address point - 8]` is then zeroed for every game class, so a resolver that finds vtables by
mangled class name finds nothing — not "something different", nothing. Everything that depends on
that path silently returns 0 and the mod installs no hooks, draws no panel, and logs no error.

This document is the method for that case: how to recognise it, how to keep finding functions and
vtables without names, and how to derive a new signature when the old one no longer matches. It
extends `runtime-build-resolution.md` (whose §2 assumes RTTI names exist) and
`signature-forensics.md` (identity evidence). Every number below is a placeholder.

---

## 0. Recognise it before reversing anything

Three checks, cheapest first. Do all three before concluding "RTTI is gone".

1. **Search the image for a known class name.** Pick a class that certainly exists (a core engine
   type, not an ICU or STL internal). `data.find(b"\x00<len><Name>\x00")` over the whole file. Zero
   hits for several such names is the first sign.

2. **Count what the vtable address points carry.** Walk every writable `PT_LOAD` segment for
   positions `P` where `q[P-16]` is 0 or -1 (offset-to-top) and `q[P]` is code. For each, read
   `q[P-8]` and classify:

   | `q[P-8]` | meaning |
   |---|---|
   | 0 | the typeinfo pointer was zeroed in place |
   | a pointer inside the image | typeinfo still exists |
   | a pointer inside the image **and** `typeinfo+8` is a readable name | fully intact |

   A stripped build shows tens of thousands of address points with `q[P-8] == 0`, and the few that
   keep a typeinfo are library code (ICU, STL), not game classes.

3. **Read the header layout, not just the pointer.** The Itanium header is still intact even when
   the typeinfo word is zeroed: `[P-16]` is 0, `[P-8]` is 0, `[P]` is code. A naive
   "`[P-8]` must be a pointer" test rejects every address point and looks like "no vtables at all".
   Accept a zeroed typeinfo word as valid, and reject only a typeinfo word that holds **code** or a
   pointer outside the image.

**The consequence that matters:** a resolver keyed on class names cannot work on this build, ever.
Do not try to repair it. That build needs a **baked column** selected by build-id, exactly like the
builds you already ship (`porting-a-live-mod.md` §0). Say so in the report, and make the runtime
path skip this build explicitly rather than letting it fail open.

---

## 1. What still works when the names are gone

| Anchor | Works without RTTI names? | How |
|---|---|---|
| vtable address point | yes | Itanium header (`[P-16]` in {0,-1}, `[P-8]` not code, `[P]` code) — identity comes from **slot bodies**, see §2 |
| vtable slot index | yes | compare the slot function's body against a build you have |
| function by signature | yes | a pattern that is unique on the new image |
| global data | yes | the `ADRP`+`ADD`/`LDR` site that addresses it, decoded |
| struct field offsets | yes | displacements inside a **class's own** functions |
| class name | **no** | never, on this build |

The only thing lost is the name. Everything else is reachable through code.

---

## 2. Identify a vtable by what its slots do

Without a name, a vtable is identified by the bodies of its slot functions. This is the workhorse.

**Pair slot functions between builds.** For each slot of the reference table, score every slot of
the candidate table by how many leading instruction words agree with branch targets and page
addresses masked (`loose_equal`, see `scripts/vtable_slot_map.py`). Take the best; require it to
beat the runner-up clearly.

**What the pairing gives you, all at once:**

* **the slot map** — a consistent shift (`N -> N-1`, `N -> N+1`) across many slots means a virtual
  was removed or inserted before that point. Use the *majority* shift; a shift that shows at only a
  few slots is noise from two similar functions.
* **the class identity** — if 30+ slots pair with high agreement, it is the same class. If only 2
  pair, it is a different class that happens to share a destructor pair.
* **the field offsets** — walk each paired pair in lockstep while the instructions agree, and record
  every `ref_disp -> tgt_disp` off a register that still holds `this`.

**A pure-getter census is the sharpest slot evidence.** A function of the shape
`LDR X0,[X0,#imm] ; RET` returns exactly one field, so pairing getters by slot gives
`ref field -> tgt field` with no ambiguity at all. Use it first where the class has getters.

**Verify the address point itself.** Dump the words around each candidate: `[P-16]` must be 0 or -1,
`[P-8]` must not be code, and every word from `P` upward must be code until the table ends. A
candidate that is one slot off passes a naive "first word is code" test and silently shifts every
slot index — that is a wrong-function call, i.e. a crash.

---

## 3. Find the accessor that proves a field

A displacement vote over the whole `.text` **cannot tell which class an offset belongs to**, and
that is exactly the mistake that costs the most time. Two different classes legitimately use the
same displacement, and a class that grew will reuse its old offsets for new fields. A vote can
report "unchanged" for a field that moved.

The reliable form is: **find the function that reads the field, in the class that owns it, and read
the displacement there.**

1. Find a *pure getter* in the owning class's vtable that returns the field. Its displacement is the
   field, with no interpretation.
2. When there is no getter, find the **accessor**: a function in the owning class that loads the
   field and then *uses the result as an object* (dereferences it, or calls through it). Port that
   function by masked pattern and read the displacement at the aligned instruction. Requiring
   "used as an object" filters out pointers that are merely loaded and stored.
3. Cross-check with a **second, unrelated consumer** of the same field. Two consumers that both
   land on the same displacement is evidence; one is a coincidence waiting to happen.

**Worked shape of the trap.** A field was reported "unchanged" by a whole-text vote (4/4 sites), and
a later vtable-based check confirmed it. The class had moved other fields in the same build, so the
vote was measuring a different class's use of that offset. The accessor — the class's own virtual
that hands the object out — read a different displacement on the new build. **Trust the accessor.**

---

## 4. When the old signature no longer matches

A rewritten function keeps its *address role* but not its bytes. Derive a new signature from the new
build, and keep the old one for the builds that still match.

**Generate per build, not by intersection.** The cross-build generator that wildcards every byte
that differs between builds produces a pattern that is unique on none of them. A single-build pattern
keeps struct displacements and only wildcards what is genuinely PC-relative:

| Instruction | Wildcard |
|---|---|
| `B` / `BL` | the 26-bit target |
| `B.cond`, `CBZ`/`CBNZ` | the 19-bit offset |
| `TBZ`/`TBNZ` | the 14-bit offset |
| `ADR` / `ADRP` | the page immediate |
| `LDR` literal (W/X/SIMD), `PRFM` literal | the 19-bit offset |
| everything else | keep, **including struct displacements** |

Walk a **mask ladder**, loosest first — PC-relative masked, then branch targets kept, then exact —
and take the first mask that yields a unique pattern. A pattern that ignores call targets survives
more than one that pins them, so prefer it when it is unique.

**Two functions that differ only in which sub-function they call** (a getter pair is the classic
case) cannot be told apart once the call target is wildcarded. The ladder handles this: the looser
mask finds both, so the next mask up — which pins `BL` targets — is selected automatically. Say in
the report which byte distinguishes them; it is usually one low byte of a `BL` immediate, and it is
only as stable as the distance to the callee.

**Uniqueness is a hard requirement, measured on the whole image.** Not `.text` only: a pattern that
is unique in code can still hit a literal pool. Scan the entire file and require exactly one hit, at
the function's own address.

---

## 5. A rewritten function may have a different ABI

Finding the address is not enough. Read the prologue and the return path before declaring a
prototype, because a rebuild can change how the result is returned.

**The sret trap.** A function that returns a large struct takes the destination in **X8**, not as a
trailing argument. The signature is `MOV X19, X8` somewhere in the prologue, and the buffer is then
handed to a constructor as its first argument. A prototype written as `f(this, out)` puts the buffer
in X1 and leaves X8 as garbage, so the engine writes through a wild pointer. The symptom is an
immediate crash on first call.

**Read the return path, not the declaration.** The disassembler's inferred prototype is a guess.
Decode the instructions that set X0/X1 before the `RET` or tail call.

**Prefer the helper over the wrapper.** When the new function is a thin wrapper around a helper —
for example `construct string through sret` wrapping a `return {pointer, length}` accessor — call
the **helper**. It needs no buffer, constructs nothing, allocates nothing, and cannot leak. Verify
that nothing writes X0/X1 after the helper's own call before relying on that pair; a 16-byte
composite return is passed in X0/X1, so a declared struct return matches the engine exactly.

**A dispatch on a stored kind word is a crash gate.** If the function reads a small integer and
indexes a function table with it, check what the table holds before calling: a sentinel value may
trap, and some entries may be null. Guard on that word first, and allow only the indices whose entry
is real code. When the table is small, exclude entries that call further functions — they may
allocate, and you do not want a leak in a hook.

---

## 6. Gate and verification for a stripped build

* **Select the column by build-id**, read from the loaded image's `PT_NOTE` (`runtime-build-resolution.md`
  §0b). Filename and version string are not identity.
* **Exclude the build from the runtime resolver's profile list.** A profile is identified by
  resolving vtables by name, which this build cannot do. Leaving it in the candidate list means the
  resolver may try, fail, and report a confusing reason.
* **A release gate that checks the baked column against the binary**: every vtable address point
  against the Itanium header, every relied-on slot against the function it must hold, every signature
  for uniqueness on the whole image, every data address against a **mapped segment** (a `.bss` global
  has no file offset — "inside the image" is a statement about `PT_LOAD`, not about the file).
* **Prove the legacy builds were not touched.** Compare the first columns of every per-build
  declaration against the pre-port backup, and replay the runtime resolver on the old libraries: each
  must still resolve to its own profile with every value equal to the baked column. A port that
  changes a legacy value breaks a build the user already has working, and nothing in the new build's
  verification would notice.

---

## 7. RTTI-derived reads become unsafe

A function that reads a class name at run time — `typeinfo+8` copied as a C string — is now reading
memory that may hold zero, or a pointer outside the image. Copying it until a NUL runs off into
unrelated memory: a crash, not a wrong name.

Guard every step before the read: the typeinfo must be readable, the name pointer must be a plausible
pointer inside a readable mapping, and the **whole bounded window** must be readable with a NUL
inside it. Cap the length, and reject bytes outside printable ASCII — a mangled Itanium name is
printable, so anything else means this is not a name. Return an empty string on any failure and let
the caller fall back to another name source.

---

## Pitfalls

* Concluding "no RTTI" from a `typeinfo` pointer being zero, then rejecting the address points too.
  The header is intact; accept a zeroed typeinfo word.
* Repairing the name-based resolver for a build that has no names. It cannot work — bake the column.
* Trusting a whole-`.text` displacement vote for a field. It cannot tell which class an offset
  belongs to, and a class that grew reuses old offsets for new fields.
* Accepting a vtable candidate that is one slot off. Check the header and the whole slot range.
* Generating a single signature by intersecting several builds. Unique on none of them; generate per
  build and walk a mask ladder.
* Declaring a prototype from the inferred signature instead of reading the return path. An sret
  result arrives in X8.
* Calling a function that dispatches on a stored kind word without checking that the index is live.
* Reading `typeinfo+8` as a C string on a build that stripped the names.
* Leaving a stripped build in the runtime resolver's profile list.
* Verifying only the new build. Replay the old ones and diff their columns against a backup.

## Tools referenced

`scripts/rtti_vtables.py`, `scripts/vtable_walk.py`, `scripts/vtable_slot_map.py`,
`scripts/getter_census.py`, `scripts/disp_census.py`, `scripts/sigscan.py`, `scripts/mksig.py`,
`scripts/elf_facts.py`, `scripts/ida_mcp_client.py`, plus the IDA workflow in
`references/ida-workflow.md`.
