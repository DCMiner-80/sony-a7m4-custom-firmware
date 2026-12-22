# Custom LUT Atomic Cache Core

[Full method](../../methods/08-custom-lut/README.md) · [Lifecycle wiring](../../methods/08-custom-lut/IMPLEMENTATION.md) · [Source identities](source-manifest.json)

For the trimmed differences in the control layer, backend and AP cache, see [runtime cleanup source](runtime-cleanup/README.md). The atomic reference core at the root of this directory remains the CP cache dependency.

[Gamma variable endpoints](gamma-endpoints/README.md) provides the matching source changes for AP import, CP publication and strength-derivation checks.

`cache_core.c/.h` is the original reference/reclamation core in the actual implementation and keeps its source bytes; `cache_thread_fixture.c` is a Windows host thread stress fixture and is not linked into firmware. They do not contain vendor color tables.

The core uses a single writer and one owner per lease: acquire the atomic reference first, then read the generation; published content holds an initial reference; overwrite is allowed only after the final user releases it. When all 63 banks are referenced it returns BUSY. An old ID cannot masquerade as new content after reuse. The resident count here is not the user-slot count and is not a cumulative edit limit.

Use a C11 compiler that supports GCC atomic builtins. Standalone host check (Windows, Zig or compatible Clang/GCC):

```powershell
python tools/test_custom_lut_cache.py --zig path/to/zig.exe
```

The script compiles a test DLL in the system temporary directory, runs all-occupied/release/stale-reference checks and concurrent read/write stress, and does not access the camera. Temporary build outputs are not added to Git. This core depends on correct native object handoff; see the method guide for full AP/CP wiring. Compiling only these files does not produce complete LUT firmware.
