# Persistent LUT compilation cache

The current cleaned layout uses the 1,694-byte LUT-only build; see [runtime cleanup sources](../custom-lut/runtime-cleanup/README.md) for the method and commands. The recipe below rebuilds the original shared-cache stage.

The cleaned layout uses the 1,694-byte LUT-only build described in the [runtime cleanup sources](../custom-lut/runtime-cleanup/README.md). The recipe below rebuilds the original shared-cache stage.

This module persists compiled base LUT results. The eight adjustments and strength remain independently stored and applied normally; missing or invalid caches are rebuilt by the original compilation path. Original JSON and settings are preserved.

## Components and build

This is the AP cache integration layer in the combined layout and works separately from the [CP LUT reference cache](../custom-lut/README.md). The [exact recipe](../../a7m4/profiles/persistent-cache.json) preserves the fixed link layout and base input/output identities; the current composition must then apply the [sound lifecycle layer](../custom-sounds/lifecycle/README.md), which restores the sound conversion call to the original WAV converter. Current sounds do not read or save persistent F0 results.

Using external Zig 0.14.1, run from the repository root:

```powershell
python tools/build_persistent_cache.py --zig C:/tools/zig/zig.exe --output output/persistent-cache
python -m a7m4.persistent_cache --input local/integrated/appFw.so --output output/appFw.cached.so
python -m a7m4.custom_sound_lifecycle --component ap --input output/appFw.cached.so --output output/appFw.sound-lifecycle.so
```

The builder verifies the source, dependency headers and compiled-section digests. The cache module keeps the 3,551 bytes at `0x9048000..0x9048DDF` and the fixed exports, and adds no BSS. Filesystem writeback, partition verification and signing follow the original assembly flow. These tools output AP components and are not directly installable.

## LUT cache contract

Compiled base results are stored in `/setting/clut/looks/C00.BIN`–`C63.BIN`, bound to internal content records, the compilation ABI and CRC. The numbering follows internal record reuse and does not represent the number of the 16 user slots. The compiled result is saved after the original write and readback of the import complete; an old record is built on first read and can then be read at boot. Adjustments and strength do not require recompiling the base content.

The AP compilation cache does not replace CP content transfer, resource preparation or parameter application. The fixed module still contains `sound_cache.c` and its exports to preserve the original compiled layout; in the current complete component chain, that F0 wrapper is not called by sound. Original WAV files, volume and sound settings continue to be managed by the sound module.

## English

This AP module persists compiled base LUTs. The eight adjustments and strength remain independent. Original JSON and settings remain authoritative; missing or invalid caches use the original compiler.

The fixed cache recipe preserves its linked module and exports. Apply the current AP sound lifecycle layer after it, as shown above. That layer restores the original WAV conversion call; persistent F0 audio-result reuse is not active in the current composition. The retained `sound_cache.c` export keeps the module layout reproducible. Base LUT cache files follow internal content records, independently of the 16 user slots. Caching does not replace CP transfer, resource preparation or parameter application.
