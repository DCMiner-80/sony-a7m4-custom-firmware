# LUT runtime code cleanup

[Custom LUTs](README.md) · [Integration order](INTEGRATION.md) · [Source changes and link layout](../../native/custom-lut/runtime-cleanup/README.md)

This cleanup reduces the existing LUT control layer, backend and cache, shrinking the added code and static state. The functional contract continues to cover SD JSON import, 16 slots, eight adjustments, strength, touch preview, confirmation and cancellation, persistent caching and the AP/CP lifecycle. The maintainer tested the cleaned integrated firmware on the camera and reported normal operation with no observed problems.

## Component order

For AP, after the sound lifecycle, playback magnification compatibility, LUT touch and aspect-ratio menu icons, first apply the Picture Profile and LUT title glyph fixes, then relink the cleaned modules. For CP, after aspect capture-task copy, AWB and camera-written RAW FL2/FL3 alternative looks, remove the BUSY diagnostic wrapper. The title glyph update is also applied to all 68 language/orientation banks. [Title icon method](../../native/menu-ui-fixes/TITLE-ICONS.md)

| Object | Input SHA-256 | Output SHA-256 |
| --- | --- | --- |
| AP | `5f559e84f5e43be45116455b366faf97a9bb846e881db7bc924882f87857a1b1` | `b9e5a6b2a1b644ed9966d644dc1cbb4e110f45c743f37c04f84dceb69c169c71` |
| CP | `5ec4dee8e126ed54ff476b349e4d76318c98d3cc2f0ac9a5583ec98155b93fc4` | `5502802f647234e1323022fb7b412b6d4934028c0196aabf1f8f62b53aef8255` |

AP is 99,221,508 bytes long and CP is 16,236,816 bytes long. The complete input identities define the layout supported by this method. Each base recipe still runs against its own input, and the final identities are registered under `runtime_cleanup` in the component reference. [Component reference](reference-layout.json)

## Cleanup scope

| Area | Implementation |
| --- | --- |
| P2 engineering diagnostics | Remove sampling, process reads, diagnostic clocks, SD export and worker calls. Retain the native color execution bridge `p2_job_exec` |
| Event recording | Remove trace, power observer, entry snapshot and recording calls. Retain source qualification, owner handling and lifecycle dispatch |
| RAM statistics page | Remove the formatter, statistics history, GUI fields and handler branches left behind when the entry was disabled |
| Upload state | Reduce the 896-byte statistics structure to the 72-byte `upload_schedule_state`, keeping the timestamps, sequence and active flag needed for actual scheduling |
| Persistent cache | Link `lut_cache.c` and `memory.c`, removing the idle sound cache and its exports |
| LUT touch | Integrate the native row-selection message into `p4_gui_dispatch` and clear the 280-byte standalone adapter at `0x904D000` |
| CP sound reply | Clear the 168-byte diagnostic wrapper at `0x11FF00`, restore the reply branch at `0xBA5216` to `0x11F97C`, and update the module CRC at `0xBA51EC` |

The upload worker keeps the original 8 base WRITEs, at most 32 per round when conditions allow, and uses a 4 ms window to decide whether to keep sending. Healthy WRITEs use a 1 ms request sleep; other phases use 10 ms. ACK retransmission, epoch, cancellation and recovery decisions continue to use the functional state. Keep these dependencies when removing the old statistics structure.

The persistent cache continues to accept existing records; when a record is missing or fails validation, it follows the original compilation path and rebuilds the cache. Touch uses the absolute row number from `0x020F0001`, type 4, widget 9, scene D9; 0 selects Off and 1–16 select the look slots. Preview remains on the original transaction queue: OK saves, and MENU restores the selection made when the page was entered.

## Relinking and wiring

1. Apply the source differences to remove diagnostic calls and the ten listed compilation units. Build the control layer first, then write the new control-layer symbols into the backend linker script. Control-layer RX is at `0x9000000`, and state is at `0x8F73000`.
2. The backend retains its 33-entry fixed export table at `0x9031000`, 4 bytes per entry. When rebuilding the backend, preserve the AP program-header table in the first reserved page.
3. Rebind the 13 native B/BL entries to the new symbols. Update the 6 factory pointers and their corresponding `R_AARCH64_RELATIVE` addends at the same time. Every old address and target is listed in the layout manifest.
4. Rebuild the LUT cache and install it at `0x9048000`. Redirect two `readrecord` calls and one `verify_written_record` call to the new symbols, and clear the old module tail.
5. Remove the standalone touch adapter. Update the effective LOAD lengths; the backend LOAD extends to `0x904C110` to include the existing sound recovery, identifier reuse and playback helper modules.
6. Restore the CP sound reply within the three ranges above. The CRC covers `0x11E000..0x120000`, uses `zlib.crc32(bytes) ^ 0xFFFFFFFF`, and is written back as a little-endian u32 at `0xBA51EC`.
7. Write AP and CP back through the local assembly process, then recalculate the corresponding partition checksums and container signature. Use the source diff, module identities, complete write ranges and rebinding table to check the result.

Compute AP file offsets through `PT_LOAD`; CP file offsets equal VA minus `0x108000`. Native entries and factory addends must use the same link result. [Exact layout](../../native/custom-lut/runtime-cleanup/layout.json)

## Reduction

| Object | Original size | After cleanup |
| --- | ---: | ---: |
| Control-layer RX | 61,424 B | 42,228 B |
| Backend RX including ABI reserved page | 77,436 B | 75,732 B |
| Cache RX | 3,551 B | 1,694 B |
| Standalone touch adapter | 280 B | 0 B |
| CP BUSY wrapper | 168 B | 0 B |
| Control-layer static state | 53,128 B | 31,520 B |
| GUI context | 12,696 B | 12,320 B |

RX and constants together shrink by 23,205 bytes, and control-layer static state shrinks by 21,608 bytes. Fixed address reservations and 64 KiB alignment still consume space, and AP and container lengths are determined by the existing layout. The gain in available camera memory and execution speed still needs to be measured.

## Verification scope

Native entries, factory relocations, module relocations, final AP/CP identities and write ranges have been checked. Machine-code replay covers power dispatch at two load addresses, 16-slot selection, cancel restore, nine-control editing, old-cache migration, corrupt-cache fallback, complete AP/CP upload, abnormal clocks and recovery without a card. External filesystem, scheduling, clock and rendering services use models.

The maintainer's on-camera feedback is that overall operation is normal. The earlier intermittent shutdown black screen and MF magnification exit anomalies still lack reproducible steps and root-cause evidence; long-term stability still requires follow-up observation.
