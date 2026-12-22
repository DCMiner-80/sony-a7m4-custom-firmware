# Publication scope, measurement rules and review

This report compares the same A7M4's in-camera JPEG and the corresponding Imaging Edge Edit processed JPEG under two schemes: the current recipe and the stock FX2 parameters. FL, FL2 and FL3 appear in the same tables and figures, with ST as an extra reference. Stock FX2 is the name of the ported-parameter scheme; all photos were taken with the A7M4.

The public report keeps the original measured values for both schemes, 31 derived figures, 8 pairs of metrics CSV, the 192-patch CSV, and the evidence JSON with local absolute paths and internal firmware software versions removed. The patch heatmaps and the worst-5-patch Lab plots use 3 rows (appearances) × 2 columns (recipes). Original JPG/ARW files, firmware, camera calibration and device interfaces are not included in this publication. The sizes and SHA-256 hashes of the original inputs are kept in [data/source_manifest.json](data/source_manifest.json). Derived images are browsing views and cannot be used as full-size inputs for remeasurement.

## Calculation order

Whole-image metrics use full-size 7008×4672 pixels, with 256-bin counts for R/G/B and encoded Y′. RGB intersection is the equal-weight mean of the normalized histogram intersections of the three channels, and W1 is the area of the absolute CDF difference. They do not represent a per-pixel match ratio or physical color accuracy.

The patch grid uses 480×320 as reference, with corners in order: top-left (26,18), top-right (466,18), bottom-right (463,284), bottom-left (32,284). Bilinear quadrilateral interpolation divides it into 6 columns × 4 rows, and each cell samples only the central 30% of its width and 30% of its height; Pillow polygon rasterization generates the per-patch masks. All photos share the same rule. Full-size pixels are first converted from sRGB to Lab D65, mean Lab is computed per patch, then the CIEDE2000 between the two mean colors is calculated, and finally the 24 patches are averaged with equal weight. There is no exposure, white-balance, histogram matching or geometric registration. The 20%/30%/40% region sensitivity check is supplementary only.

## Reproducing the public data

```powershell
python -m pip install numpy==2.3.5
python docs/fl23-colour-comparison-20261018/recheck_results.py
```

The command recomputes the 8 pairs of intersection, W1 and all 192 patch ΔE00 values from the published 256-bin counts and full-size per-patch mean Lab, and checks both CSV files. This step does not need the original photos, but it is not the same as re-decoding the original photos. The original calculation was also cross-checked with Pillow histogram/ImageChops for RGB counts and MAE/PSNR; CIEDE2000 was checked against [Sharma, Wu and Dalal's 34 published reference pairs](https://hajim.rochester.edu/ece/sites/gsharma/ciede2000/), with a maximum absolute error of 0.00004950. The reference data is not copied in this publication.

## Browsing and limits of the conclusions

Read the [full report](README.md) directly on GitHub. After downloading the whole repository locally, open [report.html](report.html) to filter schemes, expand paired images or print; keep the adjacent assets and data directories. The public HTML uses relative images; its measurements match the local single-file report.

Each group and appearance has only one independent shoot under one lighting condition; the 24 patches are not 24 independent firmware experiments. No statistical significance or cross-illuminant general ranking is provided. Edit is a user-supplied reference rendering, not a real-scene color standard. Agreement of the ST/FL control groups alone cannot prove a single error source. The full original images stay local; the public data supports summary reproduction but is not enough for a third party to redo the entire pixel-processing chain.
