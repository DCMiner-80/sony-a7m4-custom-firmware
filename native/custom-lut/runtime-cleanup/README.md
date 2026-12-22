# LUT runtime source cleanup

[Chinese method](../../../methods/08-custom-lut/RUNTIME-CLEANUP.md) · [English method](../../../methods/08-custom-lut/RUNTIME-CLEANUP.en.md) · [Exact layout](layout.json)

This directory provides the unified diff for five locally owned source files, the control-layer and backend linker scripts, the module and binding manifest, and an independently buildable LUT cache recipe. Relinking the complete AP depends on the matching locally held LUT baseline sources, headers and color data.

`source-changes.patch` uses UTF-8 LF and preserves the baseline's relative include style. Pre- and post-patch digests for each file are in `source_patch` of `layout.json`; normalize line endings to LF before computing digests. Copy the five matching baseline source files into a separate working directory, apply the diff there, and append the original source file directories to the compiler include search paths. `modules.source_order` lists the link order, and `removed_translation_units` lists the removed diagnostic units. Link the control layer first, then bind its symbols in the backend.

```powershell
git apply --check path/to/source-changes.patch
git apply path/to/source-changes.patch
```

The LUT cache directly reuses the repository's `native/persistent-cache` sources. Run the following command from the repository root to build the exact 1,694-byte RX module as specified and output `cache.elf` and the verification receipt.

```powershell
python tools/build_persistent_cache.py --lut-only --zig path/to/zig.exe --output output/lut-runtime-cache
```

`cache-build.json` records the compiler, dependencies, original function addresses and machine-code digests. AP installation must use the rebinding table and complete component identities in this directory. `control.ld` and `backend.ld` preserve the fixed ABI and address boundaries; native global function calls also depend on the baseline's `p6_compile.h` and PIC implementation.

The patch contains authored source changes for five files. Normalize line endings to LF when checking its preimage and postimage hashes. Copy the matching baseline files into a separate directory, apply the patch there, and add their original source directories to the compiler include search paths. Full AP relinking requires the matching locally held LUT sources, headers and color data. The manifest lists source order, removed translation units, linked segment hashes, native branches, factory addends, cache calls and complete component identities.

The public cache command builds the exact LUT-only module using the existing cache sources. Its profile pins the compiler, dependencies, original function addresses and linked bytes. The control/backend scripts supply the fixed ABI and address layout for the matching full source integration.
