# Dense chart and custom look targets

[Machine-readable manifest](charts/manifest.json) · [Training entry](README.md)

## Inputs are not interchangeable

This asset uses the synthetic 100 MP dense-chart carrier provided by Hearts-Ace's R5 research. It contains **99,372** color patches in a 364-column × 273-row layout, with 32 pixels per patch. It is a synthetic input, not 99,372 real photographs and not an independent scene validation.

| File | Purpose | SHA-256 |
|---|---|---|
| `SONY-v4.5-100MP-5300K.ARW` | The only RAW input that matches the M4 model | `45455a7c46d7aa2454e73a67c32b01a29a13739d203e54ed24592a451fd48bd6` |
| `GFX100SII-v4.5-100MP-5300K.RAF` | Used in Fuji RFCEX to export targets for the same style | `fd31efd39ed671e39891984ee0f9c56933599d52764a77138c905166cbb8dcda` |
| `SONY-v4.5-100MP-5300K.DNG` | Reference carrier; it cannot silently replace the ARW input | `0b9ea8efa0c67f7584409473d959da04716ae469441661955a8a30ab934026b1` |

The asset contains three original carriers, input arrays derived from the actual ARW, design/category labels and 12 Fuji target samples. ARW and RAF are not the same format and cannot be used by changing each other's extension. The source ARW's CFA, black level, WB gains, scaling, cropping and SSCS have been checked against the input mapping of this data; design RGB is used only for labels and the curve horizontal axis, and is not fed into the model as a substitute for RAW.

## File organization

```text
M4-training-assets/
  models/forward_model.json
  models/grid_response.pt
  models/bridge/
  charts/dataset.json
  charts/SONY-v4.5-100MP-5300K.ARW
  charts/GFX100SII-v4.5-100MP-5300K.RAF
  charts/SONY-v4.5-100MP-5300K.DNG
  charts/sony_input.npz
  charts/design_pairs.npz
  charts/fuji_targets.npz
  manifest.json
```

Targets take the encoded sRGB average of the 5 pixels at `y=16, x=14…18` inside each patch, preserving the original patch order, float64 values and original TIFF identity. There is no extra smoothing, white-point redefinition, or exposure or histogram matching. `fuji_targets.npz` is the lossless storage of these training samples; it cannot be used to claim that every pixel of the full TIFF has been evaluated. The complete 12 target TIFFs are not mixed into the source tree.

The Fuji targets come from **RAW FILE CONVERTER EX 3.0 powered by SILKYPIX**, including CC, Provia, Velvia, Astia, Reala Ace, Pro Neg.Hi/Std, Classic Neg., Nostalgic Neg., Eterna, Eterna Bleach Bypass and Acros. They are not replaced with Lightroom + DCP.

**White-balance record:** CC uses `as_shot.tif`, the shooting-time WB target later confirmed under controlled conditions. The other 11 keep their historical targets. Their metadata has been checked, but the WB settings were not independently verified for each look; the set must not be described as "all confirmed unified as-shot". The manifest keeps each look's identity and this status. Do not alter targets to manufacture a training improvement.

## Export your own look target

Open `SONY-v4.5-100MP-5300K.ARW` in color-grading software and apply the color LUT or global grading recipe you want to train. Fix the development configuration, white balance and exposure, and handle the input color space and curves according to the LUT's conventions. Finally convert to sRGB and export a 16-bit RGB TIFF with merged layers and an embedded sRGB ICC profile. Turn off automatic or local effects that change patch geometry or depend on scene content.

The target image must be **11648×8736**, in the original orientation, with 364 columns × 273 rows and 32 pixels per patch. Keep the order and position of all patches. The importer checks dimensions and orientation, but the geometric placement still needs checking; automatic cropping, rotation or lens-distortion correction can change the mapping. Scaling the dimensions back to the same values alone cannot restore an altered patch layout.

Use `--target-tiff` to read the target image directly and generate 99,372 target RGB sets with the established 5-pixel rule. Uncompressed, ZIP and LZW TIFF are supported; compressed decoding depends on `imagecodecs` in `requirements.txt`. The importer reads the already-encoded sRGB values. Other ICC spaces must first be converted in the editor. When the ICC profile is missing, `--assume-srgb` can record a confirmed export space. `--target-notes` can store the software, LUT and development recipe; `target.json` stores the original file hash and import information.

This workflow trains the complete effect of the selected development configuration plus LUT/global recipe. Model input always comes from the supplied Sony ARW. New targets are passed as independent files, while Fuji samples continue to be selected with `--film`. The starting JSON and camera parameters determine the fitting range that can be reached; output error reflects the actual degree of reproduction.

## Existing targets and validation photographs

The 12 existing targets can be reused directly without re-exporting or re-shooting. New Fuji styles can generate targets from the same RAF; for your own style, provide a target image made from the same ARW together with an explicit recipe. Prefer 16-bit sRGB exports, original size and orientation, exposure compensation 0 and the established WB. Kelvin readings from different software are not the same white point and must not be forced into alignment. The computer does not add lens correction.

The dense chart covers dense color space, the gray axis, shadows and hue changes with brightness. Real materials, skin-tone shadows and different exposures/WB still use the existing same-source real photographs as protection; new users without a chart can also provide ordinary photo pairs. They can be reused repeatedly for computer fitting without re-shooting for every candidate. If a data set is used for selection, register it as development/regression and keep unseen scenes separately for final validation.
