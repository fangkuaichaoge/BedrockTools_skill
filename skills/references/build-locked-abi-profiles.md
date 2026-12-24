# Build-locked ABI profiles: one mod, one game build

Anything that touches engine internals is tied to one exact game image. Pretending otherwise is
how a mod draws nothing, calls a wrong function, or crashes. This reference is the contract for
pinning a single build, proving the pin, and refusing every other build without drama.

## When to use it

- You hook or call engine functions, read engine objects by offset, or use vtable slots.
- You ship to users whose builds you cannot enumerate.
- You want a new build added later without risking the builds that already work.

## The profile

A profile is small and static:

| part | content | why |
|---|---|---|
| build identity | the image's build-id note (20 bytes) | cheapest authoritative gate; no scanning, no guessing |
| function table | `{name, address (RVA, image-relative), byte pattern}` per engine entry | the pattern *confirms* the address; it is not a search |
| vtable identity (optional) | `{class address point, slot, expected function}` per object you call | proves the object is what you think it is |

Keep the packaging manifest broad (a version-family wildcard) so the host will load the mod at
all; the real gate lives in code and rejects everything else. A manifest-only gate either blocks
valid builds or waves through unknown ones.

## Generating the table

1. Start from **behaviour, not from a search**: find the address by reading a caller, a vtable
   slot, or an argument setup; write down that evidence.
2. Take a fixed window (128–256 bytes) at the entry.
3. Mask only what legitimately moves between builds: PC-relative immediates by instruction class
   (direct branches, address-generation pairs, conditional branches, test-and-branch, literal
   loads). Keep register allocation, stack frame shape and call structure fixed.
4. Stop a short function's window at its first return, unconditional branch, or indirect branch:
   bytes after its end belong to unrelated code and make the pattern fragile.
5. Anchor on the longest fixed run and require the recorded address to match. Record the global
   hit count as diagnostic evidence. Require **exactly one hit** only when the pattern is also a
   locator for an unknown image; a confirmation pattern on an exact-build profile may occur in
   other short bodies because build identity and the baked address already select it.
6. Emit the table and an evidence file (window, masked bytes, hit counts) from the generator. A
   hand-edited table is already stale.

### Precise instruction mask rules and fast uniqueness check

For pinned function-head patterns starting at byte 0 of the function (arm64, 4-byte aligned
instructions), mask immediates that move without touching register allocation or opcode bytes:

- **ADR / ADRP** (`instr & 0x1f000000 == 0x10000000`): wildcard all 4 bytes, and **add `Rd` to a
  live `pageRegs` set**.
- **B / BL** (`instr & 0x7c000000 == 0x14000000`): wildcard all 4 bytes. On `BL`
  (`instr & 0xfc000000 == 0x94000000`) also clear all caller-saved registers `0..18` from
  `pageRegs`, because calls clobber them.
- **B.cond / CBZ / CBNZ** (`instr & 0xff000010 == 0x54000000` or `instr & 0x7e000000 == 0x34000000`)
  and **TBZ / TBNZ** (`instr & 0x7e000000 == 0x36000000`): wildcard only bytes 0, 1 and 2, keep
  byte 3 (which holds opcode and condition bit-field bits) fixed.
- **Page-offset consumers of a live ADRP register**: when `Rn` (`(instr >> 5) & 31`) is in
  `pageRegs` and the instruction is an `ADD (immediate)` (`instr & 0x7f800000 == 0x11000000`)
  or an unsigned-immediate `LDR`/`STR` family load/store (`instr & 0x3b000000 == 0x39000000`),
  wildcard bytes 1 and 2 (the page-offset immediate bits and adjacent register/size bits
  inside those two bytes — acceptable slack on a pinned confirmation pattern whose address
  is already fixed by build id) while keeping byte 0 (destination register and low opcode
  bits) and byte 3 (size/top opcode bits) fixed. After processing the
  instruction, if `Rd` is in `pageRegs` and this instruction overwrites its destination
  register (`instr & 0x0a000000 != 0x08000000` — excluding load/store forms that use a register
  as base rather than general data destination), remove `Rd` from `pageRegs` so a later
  unrelated use of that register number is not wrongly wildcarded.
- **Growing windows until unique**: start at 48 bytes and grow in 16-byte steps up to ~512 bytes
  until the pattern hits exactly one instruction-aligned location across all executable
  `PT_LOAD` segments (`p_type == 1`, `p_flags & PF_X == 1`, matching virtual address ranges
  from program headers rather than assuming file offset == vaddr without checking segment
  `p_vaddr` vs `p_offset` congruence). Strip trailing all-wildcard instruction groups before
  emitting text so patterns don't end on a trailing `? ? ? ?` token.
- **Vectorized search**: scan instruction-aligned offsets only — view each executable segment's
  bytes (aligned up so segment start is congruent to 0 mod 4) as a little-endian `uint32` numpy
  array; for each 4-byte group in the pattern compute its 32-bit mask and expected value, and
  filter the candidate index array (`hit = hit[(words[hit + wordIdx] & mask) == want]`) skipping
  all-wildcard words. That tests millions of offsets in milliseconds without a Python byte loop.
- **Runtime check against a mapped image**: use `dl_iterate_phdr` to find the library's `dlpi_addr`
  and build `Range{begin, end, writable, executable}` records from `PT_LOAD` headers (`end =
  dlpi_addr + p_vaddr + p_memsz`), and read `NT_GNU_BUILD_ID` (`type == 3`, `namesz == 4`, owner
  `"GNU"` with 4-byte-aligned note fields) from in-memory `PT_NOTE` segments — never from the APK
  file on disk. At confirmation time verify `ranges` contains `[addr, addr + patternBytes)` with
  `executable == true` and that `addr + n` cannot wrap (`addr + n >= addr`), then compare pattern
  bytes skipping the first `K` bytes (e.g. `K = 20`) so another mod's prologue inline hook is
  tolerated (§Runtime discipline). For expected vtable address points, verify the vtable's first
  slot pointer also lies inside an executable range of the same image before trusting it.

### Confirmation patterns are not search signatures

Keep the two jobs separate:

- A **search signature** chooses an address in an image whose layout is not known. It must be
  unique across the executable segments of every image where it is used to search.
- A **pinned confirmation pattern** checks that the bytes at an already chosen address still
  belong to the expected routine. The exact build identity fixes the layout; the address was
  baked from evidence. Short leaf or forwarder bodies may produce thousands of harmless global
  matches. That does not weaken a check at the known address, and forcing uniqueness by loosening
  the pattern would weaken it.

Never reuse a non-unique confirmation pattern as a portable locator. Never relax the build-id
gate because the pattern also happened to hit another image.

### One typed ledger, several proofs

Keep the declarations read by production code and parsed by the generator in one source rather
than maintaining parallel hand-edited tables. Give entries explicit kinds so each one drives the
right proof:

- **Callable entry** — name and image-relative address. Emit the runtime confirmation pattern.
- **Virtual slot** — table address, slot offset, and expected target. The generator checks the
  relocation addend at that table slot.
- **Object type** — table address and constructing routine. The generator decodes address
  materialisation in the constructor body and requires it to store that table address.
- **Direct call edge** — caller and expected callee. The generator decodes direct branch targets
  in the caller and requires the edge to exist.

The same rows can then emit runtime checks, generated constants, and a human-readable evidence
report. A stale slot or a wrong object identification cannot hide behind a green function-pattern
table, and a hand edit to one output cannot drift from the source ledger.

## Verifying it independently

A generator that shares code with the runtime proves nothing. Verify with a second pass that:

- re-derives its own mask sets and scans only executable load segments;
- asserts that every entry matches at its recorded address, and additionally asserts exactly one
  hit when that pattern is also used as a locator for an unknown image;
- proves **identity** where the binary keeps relocations: walk the relative relocations to show
  the function is reachable from the documented vtable address point and slot; where a typeinfo
  name exists, match it;
- for slots, object types, and recorded direct call edges, independently checks the relocation
  target, the constructor's stored table address, and the decoded branch target respectively;
- records the sha256 of the image the table was generated from.

At runtime the check is cheap: resolve the image base, confirm the address lies inside an
executable segment, compare the full pattern, and (if the SDK offers it) accept a resolver result
only when it equals the recorded address. Nothing else.

## Runtime discipline

- Check **every** entry before installing the first hook. All-or-nothing: on any mismatch log one
  line naming it, install nothing, return failure. A partially installed hook set is worse than
  none.
- One narrow coexistence exception is allowed for a long pinned confirmation pattern on an exact
  build: if every mismatching instruction lies inside the first few entry instructions, classify
  it as another component's entry hook, log that it was already hooked, and tolerate it. Any
  mismatch later in the body fails the whole install. The window must be long enough that the
  entry-only mismatch cannot hide a changed function, and the exception never turns the pattern
  into a locator.
- Identify every engine object by its vtable address point before reading a field or calling a
  slot; identify every function pointer by the executable-range test.
- Fail open per feature: a missing entry disables its feature, not the process.
- Wrap lifecycle callbacks and detour bodies so no exception crosses into the loader or the game;
  keep one deduplicated error line per failure so logs stay readable.

## Adding a second build

- One table per build id, selected by an exact match. No "closest build" fallback, no merged
  table.
- Add the new table beside the old one; leave the old branch untouched. Re-run the generator and
  the independent verifier on the new image.
- Diff the two tables: entries that changed shape (not just address) need their **callers** read
  again, because the ABI may have moved too.
- Prove the new build with a holdout: an image not listed in the profile must be refused by the
  exact build-id gate regardless of incidental pattern matches. A newly generated profile is
  verified on its own image, and the legacy profiles are replayed to show they stayed untouched.

## Checklist

1. Build id captured from the mapped image (not from the file on disk).
2. Every entry has evidence (caller/slot/argument setup), a window, and a confirmed match at the
   recorded address; uniqueness is required only when it also locates an unknown image.
3. Independent verifier passes; identity is proven by relocation, stored table address, decoded
   call edge, and/or typeinfo as applicable.
4. All entries checked before the first hook; failure installs nothing and logs the name. Any
   tolerated entry-only overwrite is explicit in the log and confined to the prologue of a long
   pinned pattern.
5. Every object read is vtable-checked; every call target is exec-range-checked.
6. Exceptions never cross a lifecycle or detour boundary.
7. A second build gets its own table, generated and verified independently.
8. Release notes name the exact build id the profile was proven on.

## Pitfalls

- A pattern that matches but points a few instructions inside the function (house-style anchors):
  hook the real entry, not the pattern hit.
- Offsets and slots drift independently of function addresses; a green signature table does not
  mean the object layout is unchanged.
- A gate that never passes looks exactly like a broken mod: log the expected and actual build id.
- Docs and headers drift; the binary and the verifier are the truth.
- A table copied into a source file by hand will diverge on the next build; always regenerate.