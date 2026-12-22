# SD card JSON contract and conversion limits

[Usage](README.md) · [Implementation](IMPLEMENTATION.md)

Each look uses one UTF-8 JSON file placed directly in `PRIVATE/M4ROOT/GENERAL/LUT/`.

| Limited object | Limit / rule |
| --- | --- |
| Single JSON file | **131,072 bytes (128 KiB, inclusive)**, must not be empty; whitespace, provenance notes and other content also count toward file bytes |
| SD import directory | **256 directory entries**; non-JSON files and subdirectories also count; subdirectories are not scanned recursively, and a 257th entry fails the scan rather than truncating to the first 256 |
| In-camera user slots | **16 looks**, replaceable/deletable; "Off" exists separately, and the internal cache record count is not the user slot count |
| Filename | Including `.json`, at most **63 UTF-8 bytes**, must not start with a dot; extension matching is case-insensitive |
| JSON `name` | Separate limit of at most **63 UTF-8 bytes**; it is not the on-disk filename |

Name limits are counted in bytes; do not interpret 63 bytes as 63 Chinese characters. Archives must be extracted first; oversized or invalid JSON may fail the current scan/import. Prefer putting only the valid JSON files of the batch in the import directory and keeping other files outside it. File size, SD candidate count and in-camera saved count are three distinct limits.

Limit constants are in the public headers: [`P4_JSON_MAX_BYTES`](../../native/persistent-cache/include/p4_json.h) and [`P4L_CANDIDATES` / `P4L_SLOTS`](../../native/persistent-cache/include/p4_library.h).

Here `version: 2` is the **file format version** and `engine_abi: 131072` is the interface contract, not a firmware development version. Core fields are:

| Field | Content |
| --- | --- |
| `format` / `version` | `camera-look` / integer `2` |
| `model` / `engine_abi` / `mode` | `ILCE-7M4` / `131072` / `photo` |
| `id` / `revision` | Lowercase, hyphenated, non-zero UUID; positive integer revision |
| `draft` | Must be `false` for in-camera use, but changing the flag does not count as completing conversion verification |
| `name` / `author` / `description` | Name, author, description; name is at most 63 UTF-8 bytes |
| `parameters.photo` / `.live` | Separate native coefficients, matrices and Gamma parameters; do not copy the photo branch directly into the live-view branch; AP/CP with [variable Gamma endpoints](../../native/custom-lut/gamma-endpoints/README.md) enabled allow any non-zero endpoint in `1..262143` (the control word must match `0x220 == Y[128]`) |
| `parameters.grid` | `mode: disabled`, or `mode: custom` with `encoding: a7m4-grid405-native-s7-v1` and separate photo/live grids |
| `defaults` | Eight integer defaults: contrast, highlights, shadows, fade, saturation, sharpness, sharpness_range, clarity |
| `required_capabilities` | Native coefficient matrix, photo/live Gamma, whole-group generation; when a grid is enabled, additionally declare separate grid capability |
| `payload_sha256` | SHA-256 of the normalized runtime fields, not a simple hash of the entire JSON file |
| `provenance` | Optional provenance notes; they do not confer color accuracy or production qualification |

Custom grid photo/live values are each `[3][5][9][9]` integer arrays with values from −64 to 63. JSON values, structure, capability declarations, native semantics and content hashes must all pass together. The camera also keeps the full-file SHA-256 and re-reads and compares it on import confirmation, so changing only explanatory text is also detected as a file change.

`payload_sha256` uses the prefix bytes `CAMLOOK2\0` followed by the canonical runtime object. The participating fields, in order, are `defaults,draft,engine_abi,format,id,mode,model,name,parameters,required_capabilities,revision,version`; object keys are canonically sorted, and numbers and strings must follow the parser's normalization contract. Do not hash the indented original file directly for this field.

Generic `.cube` LUTs and DCP describe a different color mapping; they need fitting/conversion to this camera's native parameters, then separate validation of photo and live view. Passing the file format only means the file is readable and meets the numeric contract; it does not mean the colors exactly match the input preset. This method ships no commercial presets or manufacturer color tables, and does not publish the ongoing color calibration workflow as a completed generic converter.

English: this is a native camera-look JSON contract, not a renamed Cube/DCP file. Format/ABI revisions are independent of firmware labels. Conversion and measured color agreement must be evaluated separately; the camera validates structure, capabilities, native numeric constraints and runtime identity before import.

Import limits: each extracted native JSON must be nonempty and no larger than **131,072 bytes (128 KiB), inclusive**. The designated SD directory accepts at most **256 entries**, counting non-JSON files and subdirectories; it is not recursive, and a 257th entry fails the scan rather than truncating the list. The camera has **16 user look slots**, independently of internal cache records. Filenames, including `.json`, are limited to **63 UTF-8 bytes** and must not begin with a dot; extension matching is case-insensitive. The JSON `name` field has its own separate 63-byte limit. These are byte limits, not multibyte-character counts. See the [user-facing requirements](README.en.md#file-size-and-count-requirements).
