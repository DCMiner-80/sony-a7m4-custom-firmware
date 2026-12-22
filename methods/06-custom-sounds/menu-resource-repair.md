# Missing or misnamed sound menu labels after merging

[Method overview](README.md) · [English method](README.en.md) · [Implementation](IMPLEMENTATION.md)

## Cause and repair scope

The sound menu AP, sound library and language resources must be integrated together. The AP produces private text IDs, and the filesystem needs the matching **68 horizontal/vertical UXC resources**; omitting these records leaves titles or subitems blank or misnamed.

The full sound recipe and the standalone resource recipe use the same target text, including "Custom Shutter Sound" and the audio-import confirmation. The standalone resource recipe is suitable for repairing a listed layout with missing resources without overwriting existing LUT or other program patches.

`repair-resources` reads only the 68 text resources, checks all input/output hashes and text records first, and only then creates a new directory. Each item accepts only the listed missing-resource baseline or the already-repaired target; unknown content is rejected and inputs are never overwritten. The output contains no AP, CP, `libmpr.so`, settings, user audio or version fields. It does not generate an installable DAT and does not connect to a device.

## Usage

First extract the filesystem from your own final build, keeping its original relative paths:

```text
local/merged-fs/share/app/string_english_horizontal.uxc
local/merged-fs/share/app/string_english_vertical.uxc
local/merged-fs/share/app/...  # remaining languages, 68 files in total
```

```powershell
python -m a7m4.custom_sound repair-resources --fs-root local/merged-fs --output output/sound-menu-repair
python -m a7m4.custom_sound verify-resources --fs-root output/sound-menu-repair/fs
```

The output is `output/sound-menu-repair/fs/share/app/*.uxc` plus `manifest.json`. Add **all 68 items** to your complete filesystem build according to the manifest, leaving other files and settings unchanged; recalculate full-package checksums and sign. Then extract the filesystem again from the **final install package** and run:

```powershell
python -m a7m4.custom_sound verify-resources --fs-root local/final-package-fs
```

This command is read-only, requires all 68 target file hashes to match exactly, and checks the title, switch, import prompt, volume and 10%–100% records. `0200AB60` is the retired duration description and is expected to be empty; the other 19 private text items must exist. The Simplified Chinese title should be "自定义快门声" and "自定义对焦声音". Do not delete the stock "Silent Mode Settings" item to hide a misnamed entry.

The full reference `apply` validates the same resource contract; omitting one orientation's text file or an AP/CP/MPR component from the recipe is rejected. Other address layouts/text banks need a separate port and must not be made compatible by turning off hash checks.

## Verification scope

The public tools check the complete UXC hash, index and text; native `libObj` lookup can check how records are interpreted, but glyph rendering still needs on-camera inspection. Verify display, sound and restart after installation separately. Full SD builds and model compatibility follow the main project requirements; this method does not automatically integrate into the official baseline's `build-fl23`.

## English

The sound AP, library and all 68 horizontal/vertical UXC banks must be integrated together. Missing private text records can leave working sound code with blank or incorrect labels. The full recipe and resource-only recipe share the current shutter title and audio-import confirmation targets.

Use the commands above on an extracted filesystem. `repair-resources` accepts only the pinned missing-label inputs or the already-correct targets, validates every bank before creating output, and emits only 68 resources plus a manifest. It never replaces AP, CP, MPR, settings, sounds or version metadata. Integrate the complete output into your own package, recalculate checksums/signatures, extract that **final package**, and run `verify-resources` against it. No installer or hardware operation is provided by these commands.

Verification covers exact output hashes and 20 private text records per bank, including the intentionally empty retired caption `0200AB60`. Native `libObj` lookup can check record interpretation; neither check renders camera glyphs. Unknown baselines require a separate port and review.
