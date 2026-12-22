# JPEG EXIF dimensions sync

A JPEG-encoded main image may already be cropped or resized, but the EXIF writer still reads the width and height of the original frame. This component fixes the JPEG-specific write path in **libmpr with custom sound extensions**, so A002/A003 follow the current main image size.

## Implementation

The stock JPEG object's header vfunc `0x2732F0` reads `ExifSrcArea+5C/+60`. A 448-byte front function reads the current main image SOF0, with a range no larger than `min(length, 0x800)`, and accepts only complete 8-bit/3-component frame headers. When width or height differs, it copies the `0xBC` source record into the stock-allocated `object+13C0` private area, rewrites the two fields, and redirects only this JPEG's `add_if`. The shared source and RAW are not written; invalid input or already matching dimensions leave the object unchanged. Registers, NZCV and the original function's stack behavior are preserved.

The sound-enabled valid ELF program header is at **0x370000**; the stock 0x40 table offset cannot be reused. The patch extends the original RX to `0x2EA010`, using the verified zero-filled area, and preserves sound CommonStop, the extra RX/RW, relocations, file length and the independent RAW entry.

## Usage

[Exact input/output and source identity](layout.json), [component tool](../../a7m4/jpeg_exif_dimensions.py). The input `libmpr` and Windows x86_64 Zig 0.14.1 are both checked by SHA-256; arbitrary similar versions are not accepted.

```powershell
python -m pip install -e ".[firmware,test]"
python -m a7m4.jpeg_exif_dimensions --input local/libmpr.sound.so --zig path/to/zig.exe --output local/libmpr.exif.so
python -m pytest -q tests/test_jpeg_exif_dimensions.py tests/test_feature_integration.py
```

Run from the source checkout and keep the adjacent `native/`. The output directory must exist and the file must not yet exist; the tool refuses to overwrite and refuses Python `-O`. It only generates components and does not package, sign or access the device. Full integration still requires filesystem and partition verification; a `.so` cannot be given directly to the SD updater.

## Validation scope

[Component check summary](validation.json): 148 dual-base native JPEG replays covering the actual encoded main-image header, L/M/S, original ratios, failure inputs, ABI and RAW dispatch isolation; plus 7 new MPR sound-lifecycle replays. The portable tool rebuilds from exact inputs and produces the same component hashes.

Native tests use libc / allocator / OS / AV models; XML covers only the stock allocation-failure branch and does not replace the full RAW writer, on-camera scheduling or physical sound acceptance. This component only handles JPEG EXIF A002/A003; the internal SIDB database and HEIF are outside the change scope. Newly taken photos must be checked; existing photos do not change automatically.

Specific firmware versions, package identities, and per-round capture and operation acceptance remain in the research repository. The public directory keeps reproducible implementations, applicable input hashes and component validation limits.
