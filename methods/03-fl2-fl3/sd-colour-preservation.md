# Fix for FL2/FL3 colour data loss after SD update / SD colour preservation

**Use an original Sony battery for SD updates and recovery updates, including with the battery patch installed.**

## Cause and handling

An SD update not only replaces AP/CP; it also processes the BK4 settings along the updater's configuration migration route. The 32 generic default templates in earlier packages did not include the FL2/FL3 colour fields. After migration, a camera with LOOK already enabled could have BACKUP.BIN/BAK missing the corresponding chroma, mapping and matrix data. Therefore, seeing FL2/FL3 in the menu does not prove that the three colour configurations were deployed correctly.

The public builder now fixes all 16 LS and 16 LS_GLEE templates (32 in total) in the exact official A7M4 6.02 plaintext baseline, updates the 32 CRC entries in `0111_backup_sum/backup.sum`, and then encrypts, signs and fully re-decodes along the original build chain. It reuses the research solution that already resolved the problem and does not automatically carry other research-branch features into the published package.

| Field | Handling | Preservation boundary |
|---|---|---|
| CC1 `0x02A40001 + 0x1236` | Four-byte mapping 22, 24, 23, 25 | Other mappings and existing looks unchanged |
| block13 `0x02A4000D + 0x1CC` | Same four-byte mapping | Same as above |
| CC1 banks 22–25, `0x1250 + bank*64` | 48 bytes each; FX2 absolute coefficients converted to B, A1−B, A2−B | Last 16 bytes of each bank preserved; M4 format flag must be 0 |
| block13 banks 22–25, `0x1E0 + bank*0x300` | By default, repeat each bank's own 192-byte A1 three times, B=A1=A2 | Last 192 bytes of each bank preserved |
| BK4 segment checksums, backup.sum | Recompute byte sum of affected segments and CRC32 of all 32 templates | File length, TAR layout, indices and attributes preserved |

Each template has exactly ten colour fields, 2504 bytes total; it does not write the six LOOK default slots, reset data or camera calibration, and does not embed personal nfa2/nfa6. The donor CC1/block13 must match the recipe's full SHA-256; only zero values, exact target values or known old dynamic/fixed matrices are accepted. Unknown non-zero fields, bad checksums, duplicate colour records, missing templates or bad CRCs are rejected immediately.

Code: [sd_templates.py](../../a7m4/sd_templates.py), [firmware.py](../../a7m4/firmware.py); regression tests: [test_sd_templates.py](../../tests/test_sd_templates.py). The independent full-package checker also verifies all 32 template CRCs: [verify_sd_package.py](../../tools/verify_sd_package.py).

## Build and install

Follow [the full Method 3 workflow](README.md) to obtain a local camera backup and a hash-matching FX2 donor, then build the components before building the SD package. The packaging command adds required `--fx2-cc1` and `--fx2-block13` options, with `--matrix-mode fixed-a1` as the default; it must match the component manifest mode. `dynamic` is an explicit research control only and is never selected automatically.

```powershell
# $ReleaseVersion is explicitly set to X.YY by the unified release flow
python -m a7m4.firmware build-fl23 --official local/M4-Ver.6.02.DAT --components output/fl23-components --fx2-cc1 local/fx2-color/cc1.bin --fx2-block13 local/fx2-color/block13.bin --public-key keys/published/A7M4_updater_public.pem --private-key keys/published/A7M4_updater_private.pem --version "$ReleaseVersion" --output output/fl23-sd
```

`verification.json` adds `sd_colour_templates`, listing the 32 source/target hashes and preservation boundaries. After updating, you should still read back the active colour area, BACKUP.BIN and BACKUP.BAK, verify the ten fields and six LOOK entries, and check that eMMC and physical NOR CP agree; a successful build is not equivalent to an actual write or NOR synchronization. For an existing abnormal state, generate a local repair from the latest local readback; do not flash someone else's whole settings area or directly overwrite an old snapshot.

## Evidence and scope of application

| Evidence | Finding | Verification scope / Path |
|---|---|---|
| [Public offline reproduction](../../docs/sd-colour-preservation-validation-20261018.json) | Field repairs of 32 real official templates match the verified research output byte for byte | Exact source/donor hashes → ten-field merge → template and CRC recheck; no new installable DAT was generated, no camera was operated |
| Summary of existing migration evidence in the same file | Research baseline UUD2 selects `-r`/mode5, existing LOOK preserved; BIN/BAK save model passes | Original migration/save functions, with modeled OS/VFS/lock boundaries; not full hardware emulation or all firmware paths |
| [Fixed-condition shooting report](../../docs/fl23-colour-comparison-20261018/README.md) | The updated current recipe produces the FL2/FL3 effects, with quantifiable residuals | Fixed-condition user samples after installation; does not replace new full-package on-camera acceptance of this public builder |

This scheme targets **colour preservation in already-enabled, supported migration paths**; it does not promise that FL2/FL3 are automatically enabled after a stock first install, factory reset or arbitrary UUD state. LOOK default slots are intentionally preserved; activation after first installation and factory reset, and other updater versions, still need separate verification per Method 3. The public source contains only the repair algorithm, tests and reports, not donor colour raw data or complete firmware.

## English

The SD updater migrates BK4 configuration as well as installing AP/CP. Earlier generic defaults omitted the new look colour fields, so an already-enabled camera could retain FL2/FL3 names while losing colour data in its saved configuration. The builder now patches all32 official LS/LS_GLEE templates with ten fields (2504 bytes each) and updates their CRC32 entries in `backup.sum` before the existing encryption/signing/full-decoding flow.

Each bank22–25 gets converted B/(A1−B)/(A2−B) chroma coefficients and its own A1 repeated across the three matrix endpoints. Only these fields and affected BK4 checksums change. LOOK defaults, reset data, attributes, remaining calibration, file sizes and TAR layout stay intact. No personal partitions are embedded. Exact donor hashes, known preimages and the complete32-template set are mandatory. Wrong inputs fail before package writes. The explicit matrix mode must match the component manifest.

This repairs colour preservation for already-enabled looks under the reviewed migration route. It does not promise activation after factory reset, every UUD state or compatibility with unreviewed firmware. Existing native migration/save evidence models OS boundaries and is not physical persistence proof. New publication tests do not constitute a new full-package camera acceptance. Read back all three colour copies, LOOK slots and physical NOR/eMMC CP after installation. Use the linked complete installation guide and an original Sony battery.
