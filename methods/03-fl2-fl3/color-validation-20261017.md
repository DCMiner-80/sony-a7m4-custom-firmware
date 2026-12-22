# FL2 / FL3: Current Color Conclusions and Camera Comparison

2026-10-17. The **FL2/FL3 look data in the current implementation matches the stock FX2 donor**; after fixing each to its own A1 by default, the in-camera JPEG and Imaging Edge re-selected look are close in color in this test, and the main color cast of the old version is resolved. "Matches" here is limited to the verified look data and matrix selection target; it must not be rewritten as "the two JPEGs have no differences at all" or "equivalent to a physical FX2 in all scenes".

## Why it differed before

1. **The parameters used for comparison were not the same set.** The unlock script lets A7M4 RAW select FL2/FL3 in Imaging Edge while writing the FX2 A1 matrix for the alternate look. The camera itself interpolates B/A1/A2, and actual shots are often B or close to B. Re-selecting the look in software used A1, which caused a color cast; the donor table existing does not mean the same matrix was selected at runtime.
2. **The same phenomenon also exists in the original FL.** Stock, unlocked FL also changes color between "direct export" and "switch to ST then back to FL"; replacing only that RAW's main matrix with its own FL alternate matrix reproduces the main difference. A difference after re-selection alone does not prove the new look coefficients are wrong.
3. **Deployment must be closed-loop.** The SD update migrated settings and the active nfa6 could be inconsistent with BACKUP.BIN/BAK; flashing only nfa8 over USB also does not sync the independent NOR. Verify all four banks, three configuration copies, both CP locations and persistence after a normal boot.
4. **One RAW integer unit is a separate layer.** After fixing A1, FL2's internal 1614 can round-trip as 1615 in M4's WB fixed-point path, while FX2 has a direct write branch. The new candidate faithfully writes the original matrix at neutral, main RAW and calibrated-protection conditions without changing JPEG; bounded offline verification is not new-photo acceptance. This candidate is not merged into the public 6.02 recipe.

## Current modification method

`python -m a7m4.fl23 build` defaults to `--matrix-mode fixed-a1`. The four banks 22/23/24/25 correspond to FL2 photo, FL2 movie, FL3 photo and FL3 movie; each sets B/A1/A2 to that bank's original A1. CC1 differential encoding, Gamma, menu and metadata patches still follow the [main method](README.md); camera white balance and sensor calibration are preserved. `--matrix-mode dynamic` keeps only the original dynamic endpoints for research and is not used for the software color-matching conclusion here.

The SD package does not embed personal color/settings. After the SD update, repair nfa6, BACKUP.BIN and BACKUP.BAK using the latest local readback and recompute the BK4 checksum; check the six slot values and the eMMC and NOR CP, then reboot normally and read back. Do not overwrite the new version/user configuration with old whole partitions. This repository still accepts only the listed original 6.02 program hashes and does not treat customized programs as originals.

## RAW lossless write acceptance

After installing the fix and checking boot persistence, the new shots DSC02788_FL2.ARW and DSC02789_FL3.ARW both match the corresponding FX2 A1 exactly on **105/105 items** of the main matrix; FL2's 7800 bottom-right item is 1614. See [RAW acceptance evidence](../../docs/fl23-raw-lossless-validation-20261017.json). Read the main SR2 of the unlocked original RAW; do not substitute the alternate look matrix for the main shooting parameters. The patch binds only the exact source CP hashes listed in the document; see the [main method](README.md).

Below, two independent sample groups are distinguished as "after the RAW lossless-write fix" and "first A1 fix". The final firmware release version is determined by unified packaging; internal test numbers are not a public release number or compatibility basis.

## JPEG comparison after the RAW lossless-write fix

The user later supplied the corresponding Imaging Edge re-selected look exports for DSC02788_FL2 and DSC02789_FL3. Paired exposure/time/focal length match; the software is Edit 4.1.01.06121; the RAW image strips are completely identical before and after unlocking, and only the main SR2's 0x74C0 alternate directory pointer changed. All 105 main-matrix items of the original and processed RAW exactly match their own A1, and FL2's ninth item is 1614 in both.

**The colors are now close, but small differences remain; we cannot claim the JPEGs have zero color difference.**

| Item | FL2 | FL3 |
|---|---:|---:|
| Mean ΔE76 in smooth regions | 1.0007 | 0.9754 |
| Median ΔE76 | 0.8983 | 0.9053 |
| 95th-percentile ΔE76 | 2.1664 | 2.0107 |
| Mean absolute R/G/B difference (8-bit values) | 0.985/0.844/1.034 | 0.997/0.810/0.980 |
| R/G/B histogram overlap | 97.63/97.89/97.45% | 97.98/97.86/97.66% |

Left in-camera, right software; top FL2, bottom FL3. These are samples after the RAW lossless-write fix, distinct from the first A1-fix acceptance images below:

![FL2 and FL3 in-camera vs software re-selection after RAW lossless-write fix](images/raw-lossless/FL2_FL3_contact_sheet.jpg)

![RGB histograms after RAW lossless-write fix, orange in-camera, blue software](images/raw-lossless/RGB_histogram_comparison.png)

The method is unchanged: 1752×1168, ICC perceptual sRGB, SIFT/RANSAC registration, the same effective mask and camera-generated smooth regions, Lab D65 ΔE76. No color/white balance/exposure fitting was applied. On average the software images in this group lean slightly magenta/blue and are slightly darker; the remaining differences have not been isolated to a single step. The JPEG processing chain may involve decoding, DRO, brightness, detail and quantization; residuals alone cannot prove the ported coefficients are wrong. Equal 105-item matrices also do not mean all other metadata is identical.

The two sample groups are different shoots with different exposures, so the difference between the two rounds' numbers must not be attributed to the RAW serialization patch; that patch did not change the JPEG pipeline. See [JPEG evidence after the RAW lossless-write fix](../../docs/fl23-raw-lossless-jpeg-comparison-20261017.json) for full new-file digests/metrics; original photos are kept locally.

## JPEG comparison for the first A1 fix

These images come from the first A1-fix acceptance, **taken before the RAW lossless-write fix, and are not a comparison between two cameras**. The software image was exported by re-selecting the same look from the same unlocked RAW. Exposure, lens and image payload match; the current EXIF is Auto WB, so the earlier 4200K description no longer applies. New shot names/numbers are FL2/22 and FL3/23.

| Item | FL2 | FL3 |
|---|---:|---:|
| RAW main matrix matches A1 | 104/105; bottom-right 1615 vs 1614 | 105/105 |
| 96 coefficients in 780F | 96/96 | 96/96 |
| Mean ΔE76 in smooth regions | 1.0236 | 1.0041 |
| Median ΔE76 | 0.9205 | 0.9222 |
| R/G/B histogram overlap | 97.28/97.48/97.46% | 97.54/97.49/97.79% |

Left is in-camera JPEG, right is Imaging Edge re-selection; top FL2, bottom FL3:

![FL2 and FL3 in-camera vs software comparison for fixed A1](images/FL2_FL3_contact_sheet.jpg)

Orange line in-camera, blue line software; top FL2, bottom FL3, R/G/B in order:

![RGB histogram comparison](images/RGB_histogram_comparison.png)

Statistics use the same smooth-region mask and Lab D65 Euclidean ΔE76 on 1752×1168 registered images, without fitting exposure, white balance or color to bring results closer. Histogram overlap is the sum of per-bin minimums, **not the percentage of identical pixels or overall color accuracy**. The two images still differ slightly in brightness, color and detail; this round cannot attribute that uniquely to compression, sharpening, DRO or matrix rounding. Fixing one RAW integer unit also does not prove JPEG residuals disappear.

See [machine-readable evidence](../../docs/fl23-validation-results-20261017.json) for file digests, scope and metrics. Currently there is only one new shot per look; this does not cover all light sources/all adjustment values, video pixels, factory reset or a physical FX2 in the same scene. The builder reporting `fl23_color_matches_official=null` means "no overall equivalence judgment"; matrix mode and on-camera acceptance must be checked separately.

## English summary

The imported FL2/FL3 look data matches its stock FX2 donor. The current default fixes each of the four matrix banks to its own A1. The earlier mismatch mainly compared the camera's interpolated main matrix with an A1 alternate matrix injected by the RAW unlock script and selected by Imaging Edge. An unmodified stock FL control reproduced this distinction too. Configuration migration and independent CP NOR also require readback.

The first figure pair above is post-repair lossless RAW evidence: mean smooth-area DeltaE76 is 1.0007/0.9754, with small residual JPEG differences. All 105 main-matrix values match A1 in both original and unlocked RAW files; underlying RAW strips are unchanged. The later figure pair remains the first fixed-A1 acceptance set, before installation of the RAW serialization candidate. Each pair compares an in-camera JPEG against Imaging Edge re-selection from the corresponding RAW, not against a physical FX2. Mean smooth-area DeltaE76 is 1.0236/1.0041; neither pixel identity nor all-scene equivalence is established. FL3 matches all 105 main-matrix values; FL2 matches 104, with 1615 vs 1614 in 7800. Original-instruction replay traces that unit to WB fixed-point serialization. A guarded RAW-only candidate exists but is not included in this public 6.02 recipe and now has the separate post-repair fresh-RAW acceptance recorded above. The figures are published with source digests and without original RAW files.

Code checks: all 107 tests passed with no skips (including the check that explicitly specifies the release version during unified packaging); offline replay of the latest real local nfa2/nfa6 showed zero byte changes. See [code validation](../../docs/fl23-code-validation-20261017.json). The tests do not access the device and are not on-camera acceptance for a new DAT or new RAW.
