# Effect of custom LUTs on other methods

[Method entry](README.md) · [Locations and component identities](reference-layout.json)

For the current composition, apply the [title glyph fix](../../native/menu-ui-fixes/TITLE-ICONS.md) and [runtime code cleanup](RUNTIME-CLEANUP.md) after the base component chains on this page. The CP cleanup input includes AWB and the camera-written RAW FL2/FL3 alternatives. The `components` section of `reference-layout.json` preserves the base recipe identities, and `runtime_cleanup` lists the final cleaned AP/CP.

For the current composition, apply the title glyph update and runtime cleanup after the base component chains below. CP cleanup follows AWB and the camera-written RAW FL2/FL3 alternatives. The reference preserves base recipe identities in `components` and records the final AP/CP identities in `runtime_cleanup`.

This check uses the actual current AP/CP files, the exact layouts of the public methods and the original call relationships. The conclusion is that **composition rules and documentation must be updated together**; existing standalone methods keep their exact-input restrictions, and old-address recipes must not be used on the new layout by widening hash allowlists.

| Method | Impact and handling |
| --- | --- |
| Custom public key, reported version | The LUT method does not modify updater public keys, signature verification functions or `updater/dat4`; the final package still goes through the original packaging/signing flow. Checksums and signatures must be recomputed after component changes. |
| FL2/FL3 | Shares the CP color consumer, Gamma and grid. Custom generations act only on private markers; ordinary looks use the stock/existing ported path, and disabling/restoration must be preserved. An old whole CP must not overwrite the new LUT CP. |
| Third-party battery | Existing battery patch sites were checked one by one and the patch bytes are preserved; charging, temperature and authentication source rules are unchanged. |
| Lens AF | **The helper function moved to `0xBA5718`**; the old standalone recipe's `0xBA4E00` belongs to the LUT resident area in the combined layout. The five call sites remain `0x3B3CB4/3B3006/3B321E/990ADC/990BAC`, and all call the relocated function; the 34-byte function matches the published original recipe. The old standalone recipe applies only to its original input hash and must not be replayed on the current CP. No measured AF speed conclusion was added. |
| Custom sounds | AP shares the registration chain, GUI lifecycle, storage model and language resources; CP shares boot/message dispatch space. The sound owner, queue, actual message lengths and `libmpr.so` extensions must be preserved; checking only that "the menu displays" is not sufficient. The gallery-magnification read compatibility layer takes the JPEG EXIF fix output as input and preserves the original sound implementation. |
| Custom aspect ratios | The CP freeze and copy entry points must preserve both the ratio and the LUT. The LUT wrappers at `0xA049B0` and `0xA03142` first preserve the original ratio adaptation target, then bind the LUT value and reference; do not enter the old wrapper dispatched by return address with the wrong LR. AP aspect RX/RW and CP aspect code/resident gates stay byte-for-byte unchanged; BOOT/READY and call entries are managed by the composition chain. |
| JPEG EXIF and AVCAM | libmpr appends JPEG playback layout compatibility to the sound/EXIF output; the av-cam.bin crop output keeps its published identity. |

## Shared space

AP aspect RX `0x09010000` and RW `0x09020000` are separate from LUT control RX `0x09000000` and background RX `0x09030000`. Program headers, relative relocations and registration entries must still be composed as complete objects; separate addresses do not mean whole files may be overwritten.

AP's [LUT compilation cache](../../native/persistent-cache/README.md) uses `0x9048000..0x9048DDF`; its base recipe extends the background RX LOAD to `0x18DDF` bytes and adds no BSS. This cache integration layer keeps the fixed exports; the current composition then applies the sound lifecycle layer, which restores the sound conversion call to the original WAV converter. LUT compilation caching remains active. Apply `a7m4.persistent_cache` according to the component chain; the base sound AP must not overwrite its output. It is separate from CP LUT bank eviction; the current AP/CP sound lifecycle output identities are listed separately by the component chain.

CP aspect's original RX is `0x11B000..0x11B67C`, the appended task-copy helper is `0x11B700..0x11B754`, BSS is at `0x11D000`, and the independent READY is `0x1565F0C`. The LUT grid/lifecycle RX uses `0x11C000..0x11D000`; do not continue to treat the entire reserved area of the old linker script as the current aspect code length. LUT's READY, Gamma table and sound state each have separate regions; see the location manifest for details.

The sound state intervals must also be preserved: owner is `0x1564840..0x15648FC`, driver/gain diagnostics extend to `0x1564A84`, and the focus/shutter handoff state continues to use `0x1564A84..0x1564F98`. The stock Gamma fallback table starts at `0x1565000`, and the 177-row dynamic Gamma table is in the LUT engine heap object; the extension table must not be placed back into sound RAM. Checking that sound code bytes are unchanged is not enough; the same CP RAM should chain boot, sound binding, LUT publish/disable and both sound playback paths, avoiding isolated empty fixtures that mask overlap.

The focus/shutter handoff is applied to the complete composed CP with the command `python -m a7m4.custom_sound_handoff`. Input/output identities and `CP_component_patches` are in the [component chain](reference-layout.json). Preserve the three resident gates at `0xBA55E0..0xBA5640`, the handoff logic at `0x11EA10`, the `0x11FB00` wrapper, the sound page CRC and the original BODY BSS clearing range. The AP/CP recipe of `a7m4.custom_sound_lifecycle` must also be applied now; the new reservation resident gate is `0xBA58C0`, the AP preparation modules are at `0x9049000` and `0x904A000`, the request-ID allocation module is at `0x904B000`, and LOAD extends within the existing reservation. They are separate from the `0xBA5718` lens AF helper, aspect ratios, LUT engine and Gamma fallback table; the base sound CP must not overwrite this composed output.

Text IDs `0x0200AB60..AB63` belong to the sound dialogs; aspect ratios use `0x0200AB4C..AB4F` in the combined layout. Modify only references belonging to the relevant feature; do not replace whole files. The 68 horizontal/vertical banks must enter the final filesystem as a complete resource set; records of other features must be preserved rather than copied back wholesale from old methods.

## How the original tools behave

`a7m4.feature_integration` remains the base composition recipe for its listed inputs and does not automatically upgrade to the SD JSON/16-slot implementation. `a7m4.custom_sound apply`, `repair-resources` and `verify-resources` likewise keep exact input/target contracts: different but valid new composed resources may fail the old target hash, and a refusal itself does not prove the sound feature is broken. New compositions must be checked separately against the current component/resource identities; do not disable checks or overwrite the new AP.

The target MPR of `a7m4.jpeg_exif_dimensions` is the exact input of the gallery read compatibility layer, and its sound/EXIF implementation is preserved; the final entire-library identity is listed by the appended playback component. The original standalone battery and AF methods can still run on their original exact inputs; after combination they must be relocated/relinked. "The original patch feature is preserved" must not be read as "the original whole-file recipe accepts new input".

English: the current integration preserves the aspect bodies, battery patch sites, relocated lens-AF helper and the published sound/EXIF MPR implementation and AVCAM identity. The aspect-playback component adds JPEG read-layout compatibility after the exact EXIF output; its final MPR identity is listed separately. Shared AP metadata, CP boot/capture/dispatch paths and language resources require composition. The AF helper now occupies `0xBA5718`, not the old standalone `0xBA4E00`. Existing patch tools remain pinned to their original inputs; do not extend their allowlists or replay old whole-file outputs over this layout. These structural checks do not establish physical AF speed or universal camera acceptance.

## Gallery magnification component

Apply [a7m4.aspect_playback](../../native/aspect-playback/README.md) after the existing AP sound lifecycle and MPR JPEG EXIF layer to generate AP and MPR components separately. AP uses the native size-recognition code at 0x904C000, with the existing RX reservation extending to 0x904C110; libmpr uses the read-layout code at 0x470400..0x4704B8. Natively recognized ratios, RAW classes, LUT caching and sound code are preserved. Current output identities are in the `components` and `aspect_playback` entries of reference-layout.json; the standalone recipes above keep their original input/output identities.

## Aspect ratio in capture task copies

Apply [a7m4.aspect_capture_clone](../../native/aspect-capture-clone/README.md) after the sound lifecycle CP to close the gap where the native copy constructor A03612 bypasses the initial latch. It inherits only the frozen ID of the source photo, without changing native LUT task parameters or reading the current menu; zero also overrides stale target state. BA5508 reuses the old freeze dispatch row that was superseded by the direct LUT call; the BA55E0 sound gate, BA5718 lens AF helper, original A049B0/A03142 wrappers and boot mapping are preserved. The current CP identity and this layer's separate input/output are in reference-layout.json.

Optional AWB runs after this layer; the listed AWB-first input also works and gives the same result. AP/MPR magnified playback components remain integrated in their own order.

English: apply the capture-copy aspect layer after the current sound lifecycle CP and before optional AWB. It inherits the source task's frozen ID, including zero, through the native copy constructor without altering LUT task fields or rereading the menu. Its resident dispatch row was superseded by the LUT freeze wrapper; existing sound and lens-AF gates remain intact. The listed AWB-first input converges to the same complete CP output. AP/MPR magnified playback remains a separate component chain.

## LUT touch and compact aspect-menu icons

The current complete AP order is: sound lifecycle → gallery magnification compatibility AP → [menu UI component](../../native/menu-ui-fixes/README.md) lut-touch → aspect-ap. Each layer's output connects to the exact input of the next; each old recipe keeps its own original identity. The current final AP and two image-bank identities are in the `menu_ui_fixes` entry of reference-layout.json.

The aspect-ratio icons require updating both the image-23 and image-32 resource banks; changing only AP fields would leave no matching images. Existing Fn resource valid bytes are unchanged. LUT touch reuses the original preview transaction and does not save on touch; the two UI layers do not modify CP, MPR, sound, AWB or capture cropping. The maintainer confirmed that both UI issues are fixed.

English: after sound lifecycle and the aspect-playback AP component, apply lut-touch and then aspect-ap. Apply both image-bank components with the aspect AP field update. The previous recipes retain their exact identities; the current AP and image-bank outputs are listed in menu_ui_fixes. Existing preview transactions, Fn payloads, CP/MPR, sound, AWB and capture geometry are preserved. The maintainer confirmed both reported UI issues are resolved.

## Six ratios and normal automatic review

[Method 7's new component](../../native/aspect-autoreview/README.md) follows the cleaned AP, the exact sound-recovery CP and the existing playback MPR, updating AP/CP/libmpr and 70 resources together. Original capture wrappers, task freeze and copy, RAW FL2/FL3, sound-recovery pages, AWB, LUT touch and title are preserved; AVCAM is unchanged. Token low 4 bits are the ID, bit 4 is completion and bits 5+ are the epoch; old consumers cannot be mixed. The `aspect_autoreview` entry of reference-layout.json records independent inputs/outputs, while the old `components` and `runtime_cleanup` keep their original identities.

The [six-ratio/normal-review layer](../../native/aspect-autoreview/README.en.md) follows the exact cleanup AP, sound-recovery CP and prior playback MPR. Update all components and 70 banks together. Existing capture wrappers, RAW alternatives, sounds, AWB and LUT UI are retained. The independent manifest records its own identities; older recipes stay frozen.

## LUT English resources and mainline shortcut/HEIF composition

The [language display layer](UI-LANGUAGES.md) must integrate AP together with all 34 common UXC banks. The cleaned AP uses 0x904D000..0x904FBF0; reserved space with the same name in the old touch recipe cannot be reused directly. The language layer's baseline and output digests, and the AP/MPR identities of the subsequent merged shortcut and HEIF components, are recorded separately in the manifest referenced by `ui_languages`; they do not replace the historical recipe identities above.

This composition corrects the key events of the sound menu's three items according to actual ELF relocations, preserving the volume entry; MPR only ports HEIF primary-image and auxiliary-preview recognition and does not copy an entire experimental movie library. The English display module and all resources are preserved; CP, updater and version metadata are unchanged. Native menu/language replay passed; the physical English layout still waits for camera confirmation.

English: integrate the localized AP and all 34 common UXC banks together. The pinned post-cleanup layout differs from earlier touch layouts. The linked language reference records both the language-only and combined shortcut/HEIF component identities. The combined sound menus retain their volume entries through the actual relocated registry; HEIF changes are ported into the existing reader. CP and updater are unchanged. Native menu/language replay passed; physical English layout remains unverified.

## LUT joystick and dial input

Apply the [input adapter](../../native/custom-lut/input-adapter/README.md) after the combined English-resource/shortcut/HEIF **combined AP** above: input `0cb44d4b…`, output `db820a26…`. The original GUI entry chains the 368-byte module at `0x904FC00`, extending the existing RX endpoint from `0x904FBF0` to `0x904FD70` without overwriting the language layer. CP, MPR, resources and other AP bytes are preserved; the complete input/output identities are recorded separately in the `input_adapter` entry of `reference-layout.json`. The maintainer confirmed that this input issue is fixed; this conclusion does not expand to specific acceptance of the English layout.

English: apply the [input adapter](INPUT.en.md) after the combined UI-language/shortcut/HEIF AP, not the language-only component. It appends 368 bytes at `0x904FC00`, chains the existing dispatcher and extends the RX segment to `0x904FD70`, preserving the language layer and other AP bytes. CP, MPR and resources remain unchanged. The separate input-adapter reference pins the complete identities and records acceptance of the reported input issue.
