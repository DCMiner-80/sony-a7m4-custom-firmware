# Custom aspect ratio in Capture task copies

This component completes aspect-ratio propagation when the native Capture task is copied, so that JPEG / RAW+JPEG outputs keep using the selected custom ratio when Face/Eye Priority AF is enabled. The maintainer confirmed the issue is fixed; RAW keeps its original dimensions.

[Crop method](../../methods/07-custom-aspect-ratios/IMPLEMENTATION.md#9-capture-task-copy-and-faceeye-priority-af) · [Exact component recipe](layout.json) · [Builder](../../a7m4/aspect_capture_clone.py)

## Modification contract

Native A03612 copies photo parameters but does not go through the initial-capture A03142 entry point. The external `task_ids` therefore do not inherit: a new slot can revert to native 3:2, and a reused slot can retain another photo's ratio. After A03650's native memcpy completes, this component takes the frozen ID from the source task and writes it to the target task's existing sidecar. When the source ID is 0, it also writes 0; it does not re-read the current menu.

The target's native ratio must be 2 (3:2 backing); pool pointers and capacity are still checked by the existing task accessor. All native task bytes, JPEG/HEIF encoding paths, RAW geometry, menus, previews, LUT and sound are preserved. Gallery magnification of capture output continues to be handled by the separate [read compatibility layer](../aspect-playback/README.md).

| VA | Handling |
|---|---|
| `0xA03650` | Original Capture parameter memcpy call redirected to the existing `0xBA54B0` resident gate |
| `0xBA5508` | Reuses the old freeze dispatch row already taken over by LUT; new LR=`0xA03655`, cold path still calls original ARM memcpy `0x585FB8` |
| `0x11B700` | 84-byte Thumb helper inside the mapped aspect RX reservation; 0 new BSS/heap |
| `0xBA5A10` | Updates the proto startup check's `0x118000..0x11E000` prefix CRC |

These addresses apply only to the complete component identities listed in the recipe. The old frozen call A049B0 already enters LUT's BA5F30 wrapper and then calls the aspect freeze function directly, so that old dispatch row can be reused. Do not apply the same addresses to an old standalone CP.

## Rebuild the component

Run from a source checkout with the adjacent `native/` kept. Use the full input and compiler SHA-256 values listed in layout.json; the compiler is arm-none-eabi-gcc, and a tool with the same name alone does not establish compatibility.

```powershell
python -m a7m4.aspect_capture_clone --input local/cpapp-b.sound-lifecycle.bin --compiler path/to/arm-none-eabi-gcc.exe --output output/cpapp-b.aspect-copy.bin
```

The output parent directory must already exist; the tool refuses to overwrite files, only generates a CP component, and does not access the camera or generate an update package. The normal order is sound lifecycle CP → this component → optional AWB configuration; the AWB-applied input listed in the recipe is also accepted, and both orders produce an identical complete output. Existing standalone recipes keep their own input restrictions.

## Verification boundary

The public source rebuild is byte-identical to the maintainer-accepted CP. Replay of the real native copy function, encoding requests and main/sub-format Notify preserves the source bytes and RAW dimensions; when the source photo's selection differs from the current menu, it still inherits the source selection. Startup/MMU and helper-corruption rejection paths are checked separately. Hardware eye detection and task scheduling are not simulated offline; the conclusion that the camera issue is fixed comes from maintainer confirmation and does not extend to acceptance of all capture modes and HEIF shots.

English: this component carries the source Capture task's frozen custom-ratio ID through the native copy constructor, including ID zero for an ordinary photo. It preserves native task bytes and RAW geometry, uses the existing optional-page readiness gate, and maintains the original memcpy fallback. The maintainer confirmed the face/eye-priority AF capture issue is resolved. Rebuild only from the exact CP/compiler identities in the recipe; apply after sound lifecycle and before optional AWB. No firmware, camera originals or device operations are included.
