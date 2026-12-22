# LUT training methods, models and dense RAW chart

[AI Agent execution guide](../docs/custom-lut-training/AGENT_TRAINING.md) · [M4 model](MODEL.md) · [Dense chart and target data](DATASETS.md)

Let an AI Agent use the frozen M4 computer model to read the same RAW and target colors, repeatedly search the native parameters supported by the camera, and finally generate JSON that can be imported into the custom LUT menu. Parameter iteration within the coverage of the existing model is done on the computer; there is no need to import each round into the camera and re-shoot.

Color LUTs and global grading recipes from different sources are supported. Apply the target effect to the supplied Sony dense chart and export a TIFF to use as a training target for a new look. The 12 Fuji targets in the asset can serve as ready-made examples.

This directory provides research code and command entry points so an Agent can read, combine and adapt them; there is no desktop training application. Model weights, the dense-chart RAW and target samples are supplied as separate asset attachments, not mixed into the source history. Sony software files must be obtained by the user.

## Prerequisites

| Item | How to obtain |
|---|---|
| This directory and third-party source | Clone this repository; keep the `third_party` licenses |
| Frozen model and dense-chart asset | The separate training-asset attachment in the project [Releases](https://github.com/Erlla/sony-a7m4-custom-firmware/releases); composition and identities are in [Model](MODEL.md) and [Data](DATASETS.md) |
| Sony Edit reference files | Obtain the matching macOS Edit universal binary and `srsettings0000.tbl` yourself; on Windows only constants are read, and the program is not run |
| Look starting point | An existing valid M4 JSON; finished look packages are still obtained separately from Releases |
| Your own target style | A same-source target TIFF, or an Agent-generated target from an explicit processing recipe; this asset also includes 12 existing Fuji target samples |

## Environment and entry points

Windows x64 and Python 3.12 are the environment used for this verification. Install `requirements.txt` and follow the official PyTorch instructions to select the CPU/CUDA build that matches the machine. Production CUDA RGB16 replay also needs NVRTC from the CUDA Toolkit; CPU can also be selected explicitly. No camera driver is installed and USB is not accessed.

```powershell
python -m pip install -r training/requirements.txt
```

Run from the repository root. The paths below are where the user's actual assets are located; they do not need to be copied into the source directory:

```powershell
$assets = 'D:\M4-training-assets'
$edit = 'D:\Sony-reference\Edit'
$sr = 'D:\Sony-reference\srsettings0000.tbl'

python training/run.py doctor --assets $assets --sony-edit $edit --srsettings $sr

# Same dense-chart RAW + starting JSON → compare with your own target TIFF
python training/run.py render-chart --assets $assets --sony-edit $edit --srsettings $sr `
  --native 'D:\looks\my-look.json' --target-tiff 'D:\targets\my-look.tif' --output 'D:\runs\baseline'

# Ordinary M4 RAW + JSON → predict in-camera processing; no lens correction added
python training/run.py render --assets $assets --sony-edit $edit --srsettings $sr `
  --raw 'D:\photos\scene.ARW' --native 'D:\looks\my-look.json' --output 'D:\runs\scene'
```

## Apply your own LUT and train

1. Open `charts/SONY-v4.5-100MP-5300K.ARW` from the asset in color-grading software that supports this synthetic RAW.
2. Fix the development configuration, as-shot white balance and exposure settings, and turn off automatic color adjustment, lens geometry correction and local effects. Set the input color space and curves as the LUT requires, then apply the LUT or your own global grading recipe. The software's basic development effect is also included in the target.
3. Convert to sRGB and export a merged **16-bit RGB TIFF, 11648×8736, original orientation and patch layout**, with an embedded sRGB ICC profile. Uncompressed, ZIP and LZW are supported. Keep the position of each 32×32 pixel patch; if the software's effective cropping differs, check the layout first. See [Target data](DATASETS.md) for detailed requirements.
4. Give the target TIFF and recipe to the Agent. First compare the starting point, then run the fitting command below.

`fit-chart` optimizes the grid with the frozen M4 model and formally recomputes the exported integer JSON. A custom TIFF path generates an independent look ID so it can coexist with the starting look.

```powershell
python training/run.py fit-chart --assets $assets --sony-edit $edit --srsettings $sr `
  --native 'D:\looks\my-look.json' --target-tiff 'D:\targets\my-look.tif' --name 'My look' `
  --target-notes 'Global LUT, matching input space, as-shot WB, exposure 0, sRGB export' `
  --qualification aggregate --steps 1800 --trust 16 --output 'D:\runs\my-look-proposal'
```

`--target-notes` records the actual software, LUT, input space, white balance and exposure recipe. When the TIFF lacks an ICC profile, add `--assume-srgb` after confirming the export really is sRGB; that confirmation is written to the record. Files with another ICC profile must be converted in the color-grading software before export.

| Output | Contents |
|---|---|
| `candidate.json` | Parseable, compilable look candidate |
| `target.json` | Target TIFF identity, color space, sampling rule and recipe notes |
| `fit.json` | Starting-point and candidate error, optimization record, chart decision and local-regression statistics |
| `paired_outputs.npz` | Target, starting-point, candidate colors and per-patch errors for the full chart |
| `receipt.json` | Record of this round's inputs, targets, model and results |

`--qualification aggregate` requires the mean ΔE00 to decrease and P95 not to exceed the starting point plus 1e-4, and also reports the number of regressed patches, the largest per-patch regression and the overall maximum error. It suits fitting new styles that allow trade-offs between colors. The default `per-colour` requires the mean error to decrease and every patch not to exceed its starting-point error plus 1e-4. After choosing a rule, keep this round's reference fixed.

`chart_candidate_qualified` indicates whether the selected chart rule passed. The Agent combines this with the real-photo and gradient checks in the [execution guide](../docs/custom-lut-training/AGENT_TRAINING.md) to decide final adoption; `candidate_accepted` stays `false`, and on-camera results are recorded separately.

Existing Fuji targets continue to use keys such as `--film CC`, mutually exclusive with `--target-tiff`. When both are omitted, CC is used. Custom TIFF training needs only the shared model, Sony input and your own target image.

Global hue, saturation, curves and color mapping fit this workflow. Grain, soft focus, local masks and effects that depend on subject recognition need image-space or scene information and are outside the expressive range of uniform-patch fitting. Reproduction accuracy depends on camera parameters, model coverage and target color gamut.

## Current method

1. Freeze the camera model, input, target and its white-balance/exposure settings, and measure the starting point.
2. Fit first on the `3×5×9×9` integer grid of 1215 terms in the range `−64..63`; keep the still-photo and preview branches consistent.
3. Select by ΔE00, P95/maximum tail error, neutral shadows, skin-tone shadows and continuity, with the RGB histogram as an auxiliary check.
4. For styles whose residual is hard to improve, measure the native Gamma/matrix/base-coefficient response and search jointly with signed integers. The code provides 116 selected native directions and a MILP proposal function.
5. Reload from the actually exported JSON, re-run the formal `129³` table and RGB16 kernel, and check all protected data before adoption.

`source/response_network.py` is the frozen camera grid response, not a network to be retrained for each look. `source/fit_grid.py` optimizes look parameters; `source/integer_search.py` only produces proposals and must be re-rendered for verification. When native parameters change, recompute the native front end; when only the grid changes, the same front end can be reused.

## Simulation scope

The native front end is based on the explicit Edit arithmetic of Sony Look Bridge, followed by the calibrated M4 bridge and grid response. Running it does not require opening Sony software or connecting a camera. The grid still contains empirical models calibrated from M4 real photographs; it is not a proven bit-exact reproduction of the full BIONZ hardware.

New styles usually reuse the existing RAW/target, dense chart and model for offline iteration. When changing camera model, or introducing ISO, white balance, menu fine-tuning or large native contexts not covered by the model, add coverage evidence; concentrated on-camera confirmation can stay as final validation and need not be inserted into every search round.

Thanks to the author of [Hearts-Ace/sony-a7r5-custom-firmware](https://github.com/Hearts-Ace/sony-a7r5-custom-firmware), **Hearts-Ace, for strong support of the training method**, and for research on native parameters, grid optimization and the synthetic dense chart. Thanks to [751K/sony-look-bridge](https://github.com/751K/sony-look-bridge) for research and an MIT implementation of native development operators. See the [third-party notices](../THIRD_PARTY_NOTICES.md) for attribution and scope.
