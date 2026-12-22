# Current recipe vs stock FX2: in-camera JPEG and Edit-processed colour difference report

Shooting test on 2026-10-18 · Two-recipe comparison added 2026-10-21 · Sony A7M4 · Fixed exposure, white balance and lens

**This report compares the current recipe with the stock FX2 scheme and presents FL, FL2 and FL3 in the same metrics and charts. Both FL groups have a mean colour difference of about 1.444; under this scene and illuminant, the current recipe's FL2 and FL3 in-camera JPEGs are closer to their respective Edit references.** The current recipe's FL2 still has local yellow/orange residuals, while FL3 is closer to the reference; neither is claimed to be identical. 

This report analyzes only the 16 JPGs (8 pairs) from this new fixed-condition batch and does not mix in the previously paused batch. **"Closer" means agreement between the in-camera JPEG and this Edit reference, not colour accuracy relative to the real scene, and not a general conclusion for all illuminants.** All in-camera images come from the ILCE-7M4; "stock FX2" is the parameter scheme name used as requested by the user.

## 1. FL / FL2 / FL3 core results

| Scheme | FL: intersection % ↑ | FL: mean colour ΔE00 ↓ | FL2: intersection % ↑ | FL2: mean colour ΔE00 ↓ | FL3: intersection % ↑ | FL3: mean colour ΔE00 ↓ |
| --- | --- | --- | --- | --- | --- | --- |
| Stock FX2 | 85.98 | 1.444 | 86.24 | 1.565 | 88.16 | 0.951 |
| Current recipe | 85.95 | 1.444 | 87.67 | 1.233 | 90.07 | 0.678 |

RGB histogram intersection is the equal-weight mean of the normalized 256-bin histogram intersections of R/G/B. Mean colour ΔE00 is the mean of the CIEDE2000 distances between the mean Lab of each patch's full-size JPEG pixels, averaged equally over the 24 patches. **Higher intersection and lower colour difference mean closer agreement with this Edit reference; intersection is not the ratio of identical pixels or a restoration-accuracy score.**

![Overview of current recipe vs stock FX2 metrics](assets/summary.png)

### Side-by-side comparison of local residuals for the three looks

| Look | Scheme | 24-patch mean colour ΔE00 ↓ | Three worst patches: number / ΔE00 |
| --- | --- | --- | --- |
| FL | Stock FX2 | 1.444 | 13 / 3.899; 8 / 3.521; 4 / 3.140 |
| FL | Current recipe | 1.444 | 13 / 3.933; 8 / 3.503; 4 / 3.213 |
| FL2 | Stock FX2 | 1.565 | 12 / 6.633; 16 / 5.736; 7 / 5.436 |
| FL2 | Current recipe | 1.233 | 12 / 5.016; 16 / 4.212; 7 / 4.097 |
| FL3 | Stock FX2 | 0.951 | 15 / 2.211; 13 / 1.473; 23 / 1.413 |
| FL3 | Current recipe | 0.678 | 15 / 1.454; 2 / 1.376; 9 / 1.343 |

![Side-by-side patch error comparison for FL, FL2 and FL3](assets/FL_FL2_FL3_patch_heatmaps.png)

The six panels show FL, FL2 and FL3 by row and stock FX2, current recipe by column; all use a 0–12 colour-difference scale. Each cell is the full-size JPEG patch mean colour ΔE00, numbered 1–24; row 4 is the grey scale. These are not errors against the colour-chart manufacturer's standard Lab.

- **FL**: both means are about 1.444, and the difference between group means is about 0.000466; the decimal places only illustrate closeness and do not mean the experiment has that precision. The common worst patches are 13, 8 and 4, with the worst at about 3.9; the mean alone does not show that the in-camera JPEG and the processed image are fully identical, nor does it rank the recipes.
- **FL2**: the current recipe mean is 1.233, still with residuals on yellow/orange patches 12, 16 and 7, worst about 5.016; stock FX2 mean is 1.565.
- **FL3**: the current recipe mean is 0.678 with a worst patch of 1.454, closer to this Edit reference than stock FX2; stock FX2 mean is 0.951.

All three looks compare "how well each look's in-camera JPEG matches its corresponding Edit reference"; this cannot be interpreted as an aesthetic ranking of the three creative looks or a real colour-accuracy ranking. Each group and look has only one independent shot; FL means cannot be directly subtracted from FL2/FL3 errors.

The [FL / FL2 / FL3 combined summary data](data/appearance_comparison.json) covers the 8 pairs and 192 patches of both recipes; this update only changes the report scope and adds no new shots or re-rendering.

## 2. Specific recipe differences between FL2 / FL3

**The two recipes have the same photo chroma, Gamma and main RAW matrix write fix; the main static parameter difference is the three-illuminant matrix: stock FX2 keeps three endpoints B / A1 / A2, while the current recipe sets all three endpoints of each bank to that bank's own FX2 A1 data.**

Parameter verification comes from the verified plaintext and complete SHA-256 of two test delivery packages; all 32 regional BK4 templates in each package were checked; the photo data comes from this M4 test. "Stock FX2" means an M4 scheme using FX2 1.01 native parameters, with no change to the camera sensor or white-balance calibration.

### 2.1 Recipe composition of the two schemes

| Component | Stock FX2 | Current recipe |
| --- | --- | --- |
| Source | FX2 1.01 photo parameters | FX2 1.01 photo parameters, matrix fixed to A1 |
| Photo chroma | FX2 photo coefficients converted to M4 base/delta format | Identical |
| Three-illuminant matrix | Three distinct endpoints B / A1 / A2 | Each bank has B=A1=A2=its own FX2 A1 |
| Photo Gamma slots 0–5 | FX2 photo corresponding 128 points | Identical |
| Photo Gamma slot 6 | FX2 photo corresponding 128 points | Identical |
| Main RAW matrix write | Keeps this project's lossless write fix | Identical |
| Video and this analysis | A separate video bank exists; this test measures photos only | A separate video bank exists; this test measures photos only |

The three-illuminant names follow the firmware endpoints B/A1/A2 and are not unverifiedly labeled with specific Kelvin colour temperatures.

| Look | Comparison | Chroma int16 changes | Matrix int16 changes | Matrix byte changes | Gamma change points: slots 0–5 / slot 6 |
| --- | --- | --- | --- | --- | --- |
| FL2 | Stock FX2 ↔ current recipe | 0/24 | 189/288 | 271/576 | 0 / 0 |
| FL3 | Stock FX2 ↔ current recipe | 0/24 | 190/288 | 250/576 | 0 / 0 |

Matrix statistics cover the three 192 B endpoints of each look, 576 B / 288 int16 values in total; the number of changes is not a visual colour-difference percentage. Each Gamma curve counts 128 uint32 points; slots 0–5 share one record and cannot be counted as six independent curves.

### 2.2 Specific photo chroma values

Use the M4 B, A1−B, A2−B encoding for comparison. Each row is eight consecutive signed int16 positions; the last two rows are differences, not absolute A1/A2, and not in-camera menu values such as saturation sliders.

| Look | Scheme | Encoding | 8 coefficients (positions 1–8) |
| --- | --- | --- | --- |
| FL2 | Stock FX2 = current recipe | B | `-184, -263, -384, -269, 356, 260, 563, 253` |
| FL2 | Stock FX2 = current recipe | A1−B | `-492, 151, 305, 123, 98, -121, 0, -42` |
| FL2 | Stock FX2 = current recipe | A2−B | `-14, 118, 1, 0, 138, -76, 0, -45` |
| FL3 | Stock FX2 = current recipe | B | `-189, -51, -448, -269, 389, 283, 563, 285` |
| FL3 | Stock FX2 = current recipe | A1−B | `5, 0, 0, 0, 34, -4, 0, 5` |
| FL3 | Stock FX2 = current recipe | A2−B | `-207, 0, 8, 0, 98, 47, 0, -7` |


### 2.3 Specific examples of the three-illuminant matrix

Each 192 B endpoint contains 16 groups of six signed coefficients. Below, only the **first group of each endpoint** is expanded to 3×3 using the original 1024 fixed-point relationship to show the differences; integers are divided by 1024. This is not the whole endpoint, not a complete DNG ColorMatrix, and not necessarily the final runtime matrix under all conditions. The full-endpoint comparison is covered by the 288-item count and file hashes in the table above.

| Look | Scheme | Endpoint | First group 3×3 (integer values, scale 1/1024) |
| --- | --- | --- | --- |
| FL2 | Stock FX2 | B | `996  -113  141`<br>`68  1044  -88`<br>`-128  -103  1255` |
| FL2 | Stock FX2 | A1 | `960  17  47`<br>`46  1091  -113`<br>`-406  -184  1614` |
| FL2 | Stock FX2 | A2 | `1007  -225  242`<br>`80  1021  -77`<br>`-371  5  1390` |
| FL2 | Current recipe | B=A1=A2 | `960  17  47`<br>`46  1091  -113`<br>`-406  -184  1614` |
| FL3 | Stock FX2 | B | `850  -57  231`<br>`-81  850  255`<br>`-200  -214  1438` |
| FL3 | Stock FX2 | A1 | `941  -138  221`<br>`42  854  128`<br>`-253  17  1260` |
| FL3 | Stock FX2 | A2 | `984  -225  265`<br>`-104  890  238`<br>`-366  47  1343` |
| FL3 | Current recipe | B=A1=A2 | `941  -138  221`<br>`42  854  128`<br>`-253  17  1260` |

Fixing A1 only removes the difference among these three endpoints; it does not support claiming that the entire camera white balance, other calibration or processing chain are fixed.


### 2.4 Limits of Gamma and in-camera adjustments

The photo Gamma curves and records of both schemes are identical. Which internal slot is called during actual shooting, the eight look-adjustment values and the dynamic interpolation weights were not newly sampled at runtime or read back from the camera for this report; matching static recipes do not independently prove that all internal states during shooting were identical.

Parameter comparison and complete SHA evidence: [recipe_comparison.json](data/recipe_comparison.json). The two packages → 32 templates per package / static CP → unified encoding and endpoint/Gamma comparison form the parameter evidence chain; it supplements the real-shot data but does not replace reading back the actual loaded state.

## 3. Test conditions and pair verification

The user states that aperture, shutter, ISO, white balance and lens were fixed throughout. Independent checks of the standard EXIF of all 16 JPGs agree:

| Item | Check result |
|---|---|
| Camera | Sony ILCE-7M4 |
| Aperture / shutter / ISO | F6.3 / 1/160 s / ISO 800 |
| Lens / focal length | 20-200mm F3.5-6.3 DG Contemporary 025 / 96 mm |
| White balance | EXIF all manual white balance; fixed specific value per user test notes |
| Image size / encoding | 7008×4672, RGB, EXIF declares sRGB, no embedded ICC |
| Processing software | Edit 4.1.01.06121 |
| Pairing | Same group, same shot number, same look; shooting time and above parameters agree |
| Geometry check | All 8 pairs have zero-shift as best in a ±3-pixel edge-shift search on the 876×584 thumbnail |

The zero-shift check does not prove sub-pixel, distortion and all edge processing are completely identical. The analysis performed no exposure/white-balance compensation, histogram matching or geometric registration. The two groups were shot at different times; this test still has only one independent shot per group and look, without repeat-shot variance or confidence intervals.

Scheme names map to the test flow specified by the user; internal firmware numeric versions are kept only in machine provenance records. Public names are not equivalent to independently proving via EXIF versions that the in-camera parameters were loaded. This report compares the overall output of paired photos; static parameter differences do not alone prove the sole root cause of the JPEG colour difference.

### ST reference results

FL, FL2 and FL3 are compared in the same tables and figures in Section 1; ST is only an extra reference. The table below is the 24-patch mean colour ΔE00 average:

| Look | Stock FX2 | Current recipe |
| --- | --- | --- |
| ST | 0.711 | 0.702 |

The two ST groups are about 0.70–0.71 and are at a similar level. The ST reference cannot be used as a fixed systematic error that can be directly subtracted, nor does it prove the sole root cause of differences in other looks.

## 4. All 8 pairs of measurement results

| Scheme | Look | Shot number | RGB histogram intersection % ↑ | RGB W1 ↓ | 24-patch mean colour ΔE00 mean ↓ | Worst patch ΔE00 ↓ | Thumbnail per-pixel ΔE00 mean ↓ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Stock FX2 | ST | DSC02838 | 87.44 | 1.246 | 0.711 | 1.526 | 1.555 |
| Stock FX2 | FL | DSC02839 | 85.98 | 1.833 | 1.444 | 3.899 | 2.172 |
| Stock FX2 | FL2 | DSC02840 | 86.24 | 2.425 | 1.565 | 6.633 | 2.112 |
| Stock FX2 | FL3 | DSC02841 | 88.16 | 1.476 | 0.951 | 2.211 | 1.711 |
| Current recipe | ST | DSC02835 | 87.78 | 1.226 | 0.702 | 1.527 | 1.552 |
| Current recipe | FL | DSC02836 | 85.95 | 1.860 | 1.444 | 3.933 | 2.222 |
| Current recipe | FL2 | DSC02837 | 87.67 | 2.076 | 1.233 | 5.016 | 1.871 |
| Current recipe | FL3 | DSC02838 | 90.07 | 1.132 | 0.678 | 1.454 | 1.576 |

"RGB W1" uses 8-bit code values as its unit and is the mean area of the cumulative histogram difference of R/G/B separately; it reflects how far the distributions must move. "Thumbnail per-pixel ΔE00" compares at the same positions on 1752×1168 using the same LANCZOS downscale, including colour, noise, sharpening and local geometric residuals. The main patch mean colour results use full-size pixels directly, without downscaling.

### Per-channel histograms and full-resolution pixel error

| Scheme | Look | R intersection % | G intersection % | B intersection % | Y′ intersection % | RGB MAE / code value | RGB PSNR / dB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Stock FX2 | ST | 90.65 | 85.30 | 86.36 | 86.95 | 4.229 | 31.462 |
| Stock FX2 | FL | 90.10 | 82.40 | 85.45 | 84.78 | 4.998 | 29.569 |
| Stock FX2 | FL2 | 89.49 | 85.47 | 83.74 | 85.69 | 5.453 | 28.115 |
| Stock FX2 | FL3 | 92.29 | 87.76 | 84.43 | 88.63 | 4.565 | 30.426 |
| Current recipe | ST | 90.82 | 86.39 | 86.13 | 88.12 | 4.261 | 31.399 |
| Current recipe | FL | 90.27 | 82.19 | 85.38 | 85.33 | 5.017 | 29.529 |
| Current recipe | FL2 | 92.28 | 85.92 | 84.82 | 87.65 | 5.169 | 28.843 |
| Current recipe | FL3 | 93.14 | 89.88 | 87.19 | 91.06 | 4.326 | 30.629 |

MAE and PSNR come from full-size per-position RGB differences and cannot alone be interpreted as colour-parameter error; JPEG compression, noise reduction, sharpening and sub-pixel processing also affect them. Y′ uses `round(0.2126R′+0.7152G′+0.0722B′)` and is an encoded-luma metric, not linear-light luminance or a camera exposure-meter reading.

## 5. Direction of patch shifts

| Scheme | Look | 18 colour patches mean colour ΔE00 | 6 grey-scale patches mean colour ΔE00 | Mean ΔL* | Mean Δa* | Mean Δb* |
| --- | --- | --- | --- | --- | --- | --- |
| Stock FX2 | FL | 1.455 | 1.413 | -0.143 | +0.805 | +0.328 |
| Stock FX2 | FL2 | 1.872 | 0.643 | +0.477 | +0.397 | -2.309 |
| Stock FX2 | FL3 | 0.982 | 0.857 | -0.151 | +0.508 | +0.454 |
| Current recipe | FL | 1.452 | 1.419 | -0.151 | +0.819 | +0.335 |
| Current recipe | FL2 | 1.464 | 0.540 | +0.545 | -0.341 | -1.582 |
| Current recipe | FL3 | 0.706 | 0.596 | +0.204 | +0.012 | +0.085 |

The sign convention is **Edit processing − in-camera JPEG**: ΔL*>0 means the processed image is brighter; Δa*>0 means redder and <0 greener; Δb*>0 means yellower and <0 bluer. The table is a directional summary of the mean colours of each measured region; positive and negative values may mostly cancel, so it cannot replace per-patch ΔE00. The 18 colour patches and 6 grey-scale patches are averaged with equal weight separately.

![Lab shift direction of the 5 patches with the largest difference for FL, FL2 and FL3: 3×2 comparison](assets/FL_FL2_FL3_signed_Lab.png)

The six panels show FL, FL2 and FL3 by row and stock FX2, current recipe by column. Each panel selects the 5 patches with the largest mean colour ΔE00 for that photo pair, ordered from largest error to smallest. The three horizontal bars for each patch are the Edit processing − in-camera JPEG ΔL*, Δa*, Δb* values on a common −25 to +25 axis, preserving per-patch brightness and colour-cast direction.

## 6. Measurement method and review

1. **Fixed inputs**: record SHA-256 and size for the original JPG, original ARW and processed ARW; only the 16 JPGs are used to compute histograms and pixel differences, and inputs are checked unchanged before and after analysis. No original photo was rewritten or re-rendered; this publication includes only report-derived images and uploads no original photos.
2. **Full-size histograms**: each image uses all 32,741,376 pixels to compute 256-bin counts and normalized probabilities for R/G/B and Y′. Intersection `Σmin(p,q)`, total variation `0.5Σ|p−q|`; W1 is the absolute area of the discrete CDF difference. BC, JS and 16-bin coarse results are also saved; no single metric replaces all judgments.
3. **Fixed patch measurement regions**: before viewing numeric differences, a common 6×4 grid was chosen from the in-camera image; each cell samples the central 30% of width and 30% of height, avoiding borders and obvious edges. Both schemes and each paired processed image share the same rule; regions were not selected by error size. For the main result, full-size sRGB pixels are converted to Lab D65, mean Lab is computed per patch, ΔE00 is computed between the two mean colours, and the 24 patches are then weighted equally. The colour chart is not treated as a calibrated accuracy standard.
4. **Colour-difference algorithm validation**: CIEDE2000 uses kL=kC=kH=1; it passes [Sharma, Wu and Dalal's published 34 reference pairs](https://hajim.rochester.edu/ece/sites/gsharma/ciede2000/), with maximum absolute error **0.00004950**. There are also identity, symmetry, sRGB red/mid-grey and histogram endpoint tests.
5. **Different-implementation review**: Pillow native histogram and ImageChops difference images were used to recompute RGB counts for the 16 images and MAE/PSNR for the 8 pairs separately, matching the main NumPy block implementation. This is another computational implementation of the same task, not a claim of independent human review.
6. **Scaling and measurement-region sensitivity**: the main patch results use the original images. The maximum difference in 24-patch mean colour difference between original and 1752×1168 thumbnail is **0.002232**. Below, the central region is changed to 20%/30%/40% for supplementary checks; these sensitivity values are computed on the same thumbnail grid, and the FL2/FL3 order does not change.

| Scheme | Look | 20% central region | 30% central region | 40% central region |
| --- | --- | --- | --- | --- |
| Stock FX2 | FL2 | 1.560 | 1.566 | 1.566 |
| Stock FX2 | FL3 | 0.953 | 0.949 | 0.950 |
| Current recipe | FL2 | 1.236 | 1.233 | 1.230 |
| Current recipe | FL3 | 0.678 | 0.679 | 0.676 |

The 24 patches belong to one shoot, not 24 independent firmware experiments; measurement-region sensitivity is also not physical repeat-shot reproducibility. The current results provide no general cross-illuminant ranking, statistical significance or real colour-accuracy judgment.

## 7. Conclusions and further use

- **FL: both groups have a 24-patch mean colour difference of about 1.444, with prominent common deviations on patches 13/8/4; do not rank them, and do not use their mean as a fixed subtractable error.**
- With the goal of **matching this Edit reference**, this batch prefers the **current recipe** for both FL2 and FL3, whose errors are lower than stock FX2. This judgment is supported by histogram intersection, W1 and full-size patch mean colour difference together.
- The current recipe's **FL3 is already close to the reference**; **FL2 yellow/orange patches still need separate attention**. Next steps can focus on patches 7, 12 and 16 to locate the difference; do not declare all colours identical based on the mean alone.
- The static recipe comparison shows the main parameter difference between the two schemes is the three-illuminant matrix, but the existing single shoot cannot independently prove the causal contribution of each rendering stage. Further localization should keep other conditions fixed and change only one variable.
- To generalize to other illuminants, repeat the same paired test under different colour temperatures/spectra and take repeat shots; this report does not trigger new camera operations or firmware changes.

## 8. Samples and evidence index

| Scheme | Look | In-camera file | Processed file | Shooting time |
| --- | --- | --- | --- | --- |
| Stock FX2 | ST | DSC02838_ST.JPG | DSC02838_ST_后期.JPG | 20:29:09 |
| Stock FX2 | FL | DSC02839_FL.JPG | DSC02839_FL_后期.JPG | 20:29:12 |
| Stock FX2 | FL2 | DSC02840_FL2.JPG | DSC02840_FL2_后期.JPG | 20:29:18 |
| Stock FX2 | FL3 | DSC02841_FL3.JPG | DSC02841_FL3_后期.JPG | 20:29:20 |
| Current recipe | ST | DSC02835_ST.JPG | DSC02835_ST_后期.JPG | 20:15:47 |
| Current recipe | FL | DSC02836_FL.JPG | DSC02836_FL_后期.JPG | 20:15:52 |
| Current recipe | FL2 | DSC02837_FL2.JPG | DSC02837_FL2_后期.JPG | 20:15:55 |
| Current recipe | FL3 | DSC02838_FL3.JPG | DSC02838_FL3_后期.JPG | 20:15:59 |

The same DSC number may appear in different schemes or looks; all calculations locate files by "scheme + look + number + file hash" and do not mis-pair by number across folders.

| Evidence | File | Verification scope |
|---|---|---|
| E-001 | [Source file identity manifest](data/source_manifest.json) | In-scheme relative filename/size/SHA-256; original photos stay local |
| E-002 | [Shooting condition check](data/capture_validation.json), [full metadata](data/metadata.json) | EXIF consistency; public exports remove the internal firmware software version field |
| E-003 | [Original measurements](data/metrics.json) | Per-pair full-size histograms, pixel differences and supplementary thumbnail measurements |
| E-004 | [Independent implementation and region sensitivity](data/independent_review.json) | Pillow RGB histogram/ImageChops, plus 20%/30%/40% regions |
| E-005 | [Full-size patch mean colour](data/native_patch_review.json) | Main patch data and per-patch direction, without downscaling |

E-001/E-002 fix the inputs; E-003/E-004/E-005 support the comparison of how closely the two schemes' outputs agree in this batch; fixed conditions, pairing → whole-image and patch computation → independent review → limited-scope conclusion form the complete evidence chain. [Publication scope and review method](METHODS.md) explains that this round had no camera I/O and does not revive conclusions from the previously paused batch.

[Metrics CSV](指标汇总.csv) · [Per-patch CSV](逐色块数据.csv). Numbers are computed from unrounded machine data; the table shows display rounding only.

## 9. Per-pair photos, histograms and regions of interest

Each group below can be expanded. Histograms use a common axis scale for the same channel; heatmaps are supplementary only, come from same-position ΔE00 on 1752×1168, use a display scale of 0–10 and clamp values above 10 to the upper limit. They do not replace the full-size patch mean colour table.

<details markdown="1" data-group="fx2">
<summary>Stock FX2 · ST · DSC02838 ｜RGB intersection 87.44% ｜24-patch mean colour ΔE00 0.711</summary>

![Stock FX2 ST in-camera JPEG and Edit](assets/fx2_ST_pair.jpg)

![Stock FX2 ST full-resolution histogram](assets/fx2_ST_hist.png)

![Stock FX2 ST fixed patch central regions](assets/fx2_ST_ROI.jpg)

</details>

<details markdown="1" data-group="fx2">
<summary>Stock FX2 · FL · DSC02839 ｜RGB intersection 85.98% ｜24-patch mean colour ΔE00 1.444</summary>

![Stock FX2 FL in-camera JPEG and Edit](assets/fx2_FL_pair.jpg)

![Stock FX2 FL full-resolution histogram](assets/fx2_FL_hist.png)

![Stock FX2 FL fixed patch central regions](assets/fx2_FL_ROI.jpg)

</details>

<details markdown="1" data-group="fx2">
<summary>Stock FX2 · FL2 · DSC02840 ｜RGB intersection 86.24% ｜24-patch mean colour ΔE00 1.565</summary>

![Stock FX2 FL2 in-camera JPEG and Edit](assets/fx2_FL2_pair.jpg)

![Stock FX2 FL2 full-resolution histogram](assets/fx2_FL2_hist.png)

![Stock FX2 FL2 fixed patch central regions](assets/fx2_FL2_ROI.jpg)

![Stock FX2 FL2 per-pixel colour difference](assets/fx2_FL2_pixel_heat.png)

</details>

<details markdown="1" data-group="fx2">
<summary>Stock FX2 · FL3 · DSC02841 ｜RGB intersection 88.16% ｜24-patch mean colour ΔE00 0.951</summary>

![Stock FX2 FL3 in-camera JPEG and Edit](assets/fx2_FL3_pair.jpg)

![Stock FX2 FL3 full-resolution histogram](assets/fx2_FL3_hist.png)

![Stock FX2 FL3 fixed patch central regions](assets/fx2_FL3_ROI.jpg)

![Stock FX2 FL3 per-pixel colour difference](assets/fx2_FL3_pixel_heat.png)

</details>

<details markdown="1" data-group="current">
<summary>Current recipe · ST · DSC02835 ｜RGB intersection 87.78% ｜24-patch mean colour ΔE00 0.702</summary>

![Current recipe ST in-camera JPEG and Edit](assets/current_ST_pair.jpg)

![Current recipe ST full-resolution histogram](assets/current_ST_hist.png)

![Current recipe ST fixed patch central regions](assets/current_ST_ROI.jpg)

</details>

<details markdown="1" data-group="current">
<summary>Current recipe · FL · DSC02836 ｜RGB intersection 85.95% ｜24-patch mean colour ΔE00 1.444</summary>

![Current recipe FL in-camera JPEG and Edit](assets/current_FL_pair.jpg)

![Current recipe FL full-resolution histogram](assets/current_FL_hist.png)

![Current recipe FL fixed patch central regions](assets/current_FL_ROI.jpg)

</details>

<details markdown="1" data-group="current">
<summary>Current recipe · FL2 · DSC02837 ｜RGB intersection 87.67% ｜24-patch mean colour ΔE00 1.233</summary>

![Current recipe FL2 in-camera JPEG and Edit](assets/current_FL2_pair.jpg)

![Current recipe FL2 full-resolution histogram](assets/current_FL2_hist.png)

![Current recipe FL2 fixed patch central regions](assets/current_FL2_ROI.jpg)

![Current recipe FL2 per-pixel colour difference](assets/current_FL2_pixel_heat.png)

</details>

<details markdown="1" data-group="current">
<summary>Current recipe · FL3 · DSC02838 ｜RGB intersection 90.07% ｜24-patch mean colour ΔE00 0.678</summary>

![Current recipe FL3 in-camera JPEG and Edit](assets/current_FL3_pair.jpg)

![Current recipe FL3 full-resolution histogram](assets/current_FL3_hist.png)

![Current recipe FL3 fixed patch central regions](assets/current_FL3_ROI.jpg)

![Current recipe FL3 per-pixel colour difference](assets/current_FL3_pixel_heat.png)

</details>
