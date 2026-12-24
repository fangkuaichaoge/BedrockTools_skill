# Building and Deploying a Mod .so

Generic, machine-agnostic instructions. Replace `<NDK>`, `<cmake>`, `<ninja>`,
`<mod-dir>` with the actual paths on your machine.

## 1. Required toolchain

- Android NDK (r28/r29 work; r28c is what BedrockTools documents)
- CMake >= 3.22 with Ninja (or xmake for the BedrockTools-style build)
- Python 3 (for packaging scripts)
- The preloader SDK source (`preloader-android`) available locally or fetched
  by the build (BedrockTools pulls it as an xmake package; the CMake template
  below uses a vendored copy)

Typical environment variables:

```bash
export ANDROID_NDK_HOME=/path/to/android-ndk-r29
export ANDROID_SDK_ROOT=/path/to/android-sdk
```

## 2. Minimal project layout

```
<mod-dir>/
├── CMakeLists.txt
├── manifest.json
├── vendor/preloader-android/        # copy of the preloader SDK
└── src/main.cpp
```

### CMakeLists.txt (pattern used by LeviLauncher mods; same shape as the
BedrockTools ecosystem)

```cmake
cmake_minimum_required(VERSION 3.22)
project(MyMod LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O2 -fvisibility=hidden -ffunction-sections -fdata-sections -w")
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -Wl,--gc-sections,--strip-all -s")

set(VENDOR_DIR "${CMAKE_CURRENT_SOURCE_DIR}/vendor")
add_subdirectory(${VENDOR_DIR}/preloader-android)

add_library(MyMod SHARED src/main.cpp)
target_link_libraries(MyMod PRIVATE preloader log)
target_include_directories(MyMod PRIVATE ${VENDOR_DIR}/preloader-android/src)
```

### manifest.json (the preloader validates this; a missing/invalid file means
the mod is silently not loaded)

```json
{
  "type": "preload-native",
  "name": "MyMod",
  "author": "you",
  "version": "1.0.0",
  "entry": "libMyMod.so"
}
```

## 3. Configure and build

```bash
cmake -S . -B build -G Ninja \
  "-DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake" \
  "-DCMAKE_MAKE_PROGRAM=$(which ninja)" \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build -j 8
```

Output: `build/libMyMod.so` (arm64-v8a).

PowerShell equivalent:

```powershell
& $cmake -S . -B build -G Ninja `
  "-DCMAKE_TOOLCHAIN_FILE=$ndk\build\cmake\android.toolchain.cmake" `
  "-DCMAKE_MAKE_PROGRAM=$ninja" `
  -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DCMAKE_BUILD_TYPE=Release
& $cmake --build build -j 8
```

## 4. Validate the artifact (required)

Check with any ELF tool (`readelf -h`, `file`, or a small Python script):

```python
import struct
data = open("build/libMyMod.so", "rb").read()
assert data[:4] == b"\x7fELF"
print("machine:", hex(struct.unpack_from("<H", data, 18)[0]))  # 0xb7 = AArch64
```

Also confirm the dynamic export table contains `PLGetModRegistration`
(`readelf --dyn-syms --wide build/libMyMod.so | grep PLGetModRegistration`).
The preloader finds the mod entry through `dlsym(handle, "PLGetModRegistration")`;
without it the mod does nothing.

## 5. xmake build (BedrockTools' official setup)

BedrockTools uses xmake; its `xmake.lua` pulls the `preloader` package and
runs `scripts/package_levipack.py` after build:

```bash
xmake f -y -p android -a arm64-v8a -m release --ndk=/path/to/android-ndk-r28c
xmake -y
```

Notes:
- `add_requires("preloader")` fetches preloader-android from GitHub; for
  offline builds, cache the package first.
- Release flags in BedrockTools' `xmake.lua`: `-fPIC -Oz -ffunction-sections
  -fdata-sections -flto -fno-rtti -fvisibility=hidden`, linker
  `-Wl,--gc-sections -Wl,--icf=all -Wl,--hash-style=gnu`.

## 5b. Link and export discipline for a shipped mod

Flags worth copying from a project that ships one `.so` against a closed binary:

- **Export only the host's lifecycle symbols.** A version script whose `global:` lists exactly
  the entries the host looks up, and `local: *;` for everything else, so the binary cannot leak
  symbols into the process.
- **Hide the rest at compile time**: `-fvisibility=hidden`, and `-fno-rtti` where nothing needs
  it. Exception support is a separate decision — a detour that throws aborts the process, so
  keep throwing and catching out of hook paths regardless.
- **`-Wl,--no-undefined`**: a missing dependency then fails the link instead of the device load.
- **16 KB page alignment** (`-Wl,-z,max-page-size=16384`) for current Android, plus
  `--build-id=sha1` so the artifact is identifiable in a crash report.
- **Strip release builds**, but keep the unstripped artifact for symbolication; a debug variant
  with symbols is what lets a device crash be attributed. Copy the built `.so` to a staging
  path first and run `llvm-strip --strip-all` on the copy, keeping the build tree's binary
  with symbols for symbolication and for emulator tests that look up internal functions.
- **Full hardening link flags**: add `-Wl,-z,relro,-z,now` (full RELRO + immediate binding),
  `-Wl,-z,max-page-size=16384`, `-Wl,--gc-sections`, `-Wl,--exclude-libs,ALL`, `-Wl,--build-id=sha1`,
  `-Wl,--version-script,<exports.map>` (with only the lifecycle symbol in `global:` and
  `local: *;`), and `-fvisibility=hidden -fvisibility-inlines-hidden` plus
  `-ffunction-sections -fdata-sections`. Path-prefix map flags (`-ffile-prefix-map=...=.`)
  strip build-machine source paths out of debug strings. Avoid `-w` on your own code — build
  with `-Wall -Wextra -Wshadow` and keep warnings clean.

### 5c. Linking against a loader stub without compiling or redistributing the SDK source

The full `add_subdirectory(vendor/preloader-android)` approach (§2) compiles the loader's
sources into your build, and some loader repositories have **no LICENSE file** — you may
compile against their headers, but you must not ship them inside a source archive.

A clean alternative for a mod that only calls a handful of loader functions (inline hook,
unhook, and two or three mod-menu registration/schema functions):

1. Fetch only the headers at an exact pinned commit via a shallow detached fetch (`git init`,
   `git remote add origin <url>`, `git fetch --depth 1 origin <commit>`, `git checkout --detach
   FETCH_HEAD`, verify `rev-parse HEAD == <commit>`), and record that commit in a small
   `deps.json` alongside a note stating whether redistribution is permitted.
2. Write one small C file (`preloader_link.c`) that defines empty no-op functions tagged with
   the exact mangled symbol names of the loader C++ functions your binary imports, using GCC
   symbol-alias assembly labels on the definitions so each function's external name equals
   the loader's mangled symbol. Build it as a shared library named after the loader library
   (`libpreloader.so`) with `-nostdlib` (no libc dependency inside the stub).
3. Link your mod against that stub `preloader` library with `-Wl,--no-undefined`. At link
   time `--no-undefined` is fully satisfied by the stub; on device the real preloader already
   loaded in the process supplies the same dynamic symbols. Because the stub contains no real
   code, it is never shipped — only your stripped `.so` is packaged.
4. To make sure a header drift did not introduce an import the device's real loader does not
   export, cross-check undefined symbols offline (§5d below).

**When you call many loader symbols (dozens of HUD/draw/menu functions)** the hand-written
mangled stub above becomes tedious to maintain. The scalable alternative is to compile the
loader's own CMake target to get its `libpreloader.so` link library, **while locking down all
of its transitive dependencies offline** so CMake's FetchContent cannot pull unpinned code
from the network during configure:

1. In one Python setup script run during build configuration, fetch each dependency archive
   (both your mod's libraries and every dependency the loader's CMake `FetchContent` block
   declares) from its release/commit tarball URL at a pinned tag/commit with a hardcoded
   expected SHA-256 digest. Download concurrently (a thread pool of ~4–5 workers speeds
   setup a lot), verify `sha256(archive_bytes).hexdigest() == expected` **before** unpacking,
   extract safely with `tarfile.open(...).extractall(staging, filter="data")` (Python 3.12+
   `filter="data"` rejects absolute paths, `..` traversal and escaping symlinks/hardlinks),
   and atomically `rename` the single extracted top-level directory into its final cache
   folder. Skip downloads already cached on disk.
2. Configure the loader's CMake project as a separate build directory with Ninja,
   `android.toolchain.cmake`, `arm64-v8a`, the target platform level and `c++_shared` STL,
   passing `-DFETCHCONTENT_SOURCE_DIR_<UPPER_NAME>=<your_local_extracted_dir>` for **every**
   FetchContent name the loader declares (list them explicitly from the loader's CMakeLists
   at your pinned commit — JSON, format library, reflection macros, SVG library etc.).
   FetchContent then treats those directories as pre-populated sources and makes zero
   network requests.
3. Build the loader's library target, pass `-L<that_build_dir>` to your mod's link step
   (`add_linkdirs` / `-L` + `-lpreloader`), and link with `c++_shared` (`set_runtimes("c++_shared")`
   and `-Wl,-z,noexecstack`, 16 KB page size). The produced loader `.so` is only for linking;
   it is never packaged into your `.levipack`.
4. If the loader's SDK repository carries **no LICENSE file**, remember §5c's rule: you may
   compile against it locally for your own use and link against it to resolve symbols, but
   **exclude its sources and headers from any source zip you publish** (publish only the
   `deps` fetch script with commit hashes + SHA-256 digests so builders reproduce locally).
5. For game-world packs or media archives your build embeds inside a `.mcaddon`/resource pack
   (`.zip` asset bundles or `.ogg` sound files that are already compressed), store them with
   `ZIP_STORED` rather than `ZIP_DEFLATED` in Python's `zipfile` so runtime random-access zip
   readers avoid decompressing nested zips twice and can read sound files quickly. Keep
   ordinary text `.json`/`.js` pack files `ZIP_DEFLATED` so download sizes stay small.

### 5d. Offline ELF audit of the shipped artifact

Inspect the **packaged `.so` bytes** (extracted from the `.levipack`, not trusted from the build
folder) with a small Python ELF parser over `PT_LOAD` program headers and `PT_DYNAMIC` (no
section headers required, because a stripped `.so` may have none you can rely on):

- **Header and segments**: 64-bit little-endian ELF, `ET_DYN` (3), machine `AARCH64` (183);
  every `PT_LOAD` segment has `p_align >= 0x4000` (16 KB pages); **no segment** is both
  writable and executable (`p_flags & PF_W` together with `PF_X` — a `p_flags & 3 == 3` check);
  `DT_SONAME` exists and equals `manifest.entry` byte for byte.
- **Exports**: dynamic symbol table contains **exactly one** global exported defined function
  symbol — the host's lifecycle entry symbol. Compute the symbol count without section
  headers: prefer `DT_HASH`'s `nchain` (the second `uint32` at `DT_HASH`); if only `DT_GNU_HASH`
  is present, read the four `uint32` header fields (`nbuckets`, `symoffset`, `bloom_size`,
  `bloom_shift`), then skip `bloom_size * 8` bytes of 64-bit bloom words to reach the
  `uint32` bucket array of length `nbuckets` (at byte offset `16 + bloom_size * 8`), find
  the maximum non-zero bucket `last`, and walk the `uint32` chain array starting at
  `(bucket + 4*nbuckets) + 4*(last - symoffset)` until a chain word with its low bit set
  (`& 1`) is reached; symbol count is `last + 1` (return `symoffset` when `last <
  symoffset`). Count exported entries with `st_shndx != 0`
  and bind/type in `{STB_GLOBAL, STB_WEAK}` (or global only per policy).
- **Dependencies and flags**: `DT_NEEDED` entries are a subset of an explicit whitelist (loader
  library, log library, `libdl.so`, `libc.so`, `libm.so`, `libc++_shared.so`); `BIND_NOW` is on
  (either `DT_FLAGS` `DF_BIND_NOW` bit `0x8` or `DT_FLAGS_1` `DF_1_NOW` bit `0x1`); scan raw
  bytes for build-machine path substrings (`/home/`, `/Users/`) and private-key markers
  (`BEGIN PRIVATE`).
- **Device ABI cross-check (with `--game-libs <dir containing real device libpreloader.so and libc++_shared.so>`)**:
  parse those real shared libraries' dynamic symbol tables using the same sectionless
  `DT_HASH`/`DT_GNU_HASH` counter, collect their defined exported symbol names, and verify that
  **every undefined import symbol** of your mod belonging to the C++/loader families
  (`_ZNSt`, `_ZSt`, `_ZNKSt`, `_ZTV`, `_ZTI`, `_ZTS`, `_ZTT`, `__cxa` (except atexit/finalize),
  `__gxx`, `_Zn`, `_Zd`, and the loader's mangled namespace prefix) is present in the union of
  those real exports. This catches "compiled against newer headers than the installed launcher"
  **before** the user gets a silent `dlopen` failure at startup.
- **Package and source archive hygiene**:
  - Check exactly the expected release files exist, the zip passes integrity check, one
    top-level layout convention is followed (root-level `manifest.json` and `.so` unless you
    have specifically verified your launcher version accepts a single wrapping folder), and
    `manifest.json` has only known keys, `type` correct, `entry` pointing to the single `.so`
    inside the package, and its bytes SHA-256-equal the standalone `.so` you ship alongside it.
  - Keep **reproducible packaging**: fixed `ZipInfo` timestamps (a fixed release date tuple),
    fixed Unix modes (`0o755` for the `.so` and scripts, `0o644` for text/manifest) encoded into
    `external_attr` with `create_system = 3`, fixed `compresslevel`, and sorted file lists —
    identical inputs then produce byte-identical zip files.
  - Build three deliverables from one manifest: `<Name>_<ver>.levipack` (manifest, `.so` with
    executable mode, `LICENSE`, `NOTICE` — include licence/credit notices for upstream
    references you ported ideas from), `lib<Name>_<ver>_arm64.so`, and `<Name>_<ver>_src.zip`.
  - Source archive must contain all build scripts, CMake file, manifest, README/changelog,
    licences, docs and sources, must exclude `.so`, `.o`, `.pyc`, `__pycache__`, `.apk`,
    `.dex`, keystores and private keys, and must have a `manifest.json` and `CMakeLists.txt`
    `VERSION` identical to the packaged manifest version.

## 6. Packaging

Two options:

**Folder layout (simplest):**

```
mods/
└── MyMod/
    ├── manifest.json
    └── libMyMod.so
```

**`.levipack` zip** (what BedrockTools generates):

```
manifest.json
libMyMod.so
icon.png            (optional)
resources/...       (optional)
```

BedrockTools' `scripts/package_levipack.py` reads Name/Author/Description/
Version from `include/bedrocktools/Version.hpp`, builds the manifest, zips,
then re-reads the zip to verify entries, manifest content, and file sizes.

### Rules that keep a package honest

* **Stamp the version into the binary at build time**, and have the packager refuse to package
  when the binary does not contain the manifest version. One substring search catches the most
  common release mistake: the manifest moved on, the `.so` did not.
* **Write to a temporary archive, reopen and validate it, then replace the output.** A truncated
  zip is silently unusable, and a partially written file is worse than a failed build.
* **Set the overwrite flags deliberately.** Most hosts default to *not* replacing existing
  files; list only the entries that really must replace on upgrade. Leaving them empty means an
  update can silently keep old assets.

## 7. Deployment

Copy the mod folder (manifest + .so) into the launcher's `mods/` directory and
start the game through LeviLauncher.

## 8. Runtime verification (logcat)

```bash
adb logcat -s Preloader:* MyMod:* GlossHook:* -v time
```

Expected:

```
Preloader: loaded mod MyMod
Preloader: enable MyMod
MyMod:     VersionString resolved at 0x<...>
MyMod:     hook installed
```

Then confirm the in-game effect (e.g. the version string is rewritten, or the
patched behavior works).
