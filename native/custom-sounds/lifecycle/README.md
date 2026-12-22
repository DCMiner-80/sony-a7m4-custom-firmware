# Sound lifecycle

This layer handles boot resource preparation, native reservation cancellation, repeated-focus replay, bidirectional preemption, shared gain reads and reuse of completed request identifiers in the combined AP/CP. **Right after power-on, custom sounds may not yet be active; wait a few seconds.**

```powershell
python tools/build_sound_lifecycle.py --arm-gcc C:/tools/arm/bin/arm-none-eabi-gcc.exe --zig C:/tools/zig/zig.exe --output output/sound-lifecycle
python -m a7m4.custom_sound_lifecycle --component ap --input local/integrated/appFw.cached.so --output output/appFw.sound-lifecycle.so
python -m a7m4.custom_sound_lifecycle --component cp --input output/cpapp-b.handoff.bin --output output/cpapp-b.sound-lifecycle.bin
```

Uses ARM GNU GCC 16.1.0 and Zig 0.14.1; the builder checks each module's source identity, all allocated sections and unresolved symbols. The [component recipe](../../../a7m4/profiles/custom-sound-lifecycle.json) accepts only the listed complete file identities; it is applied after the [base handoff layer](../handoff/README.md) and the AP cache layer. CP with or without the optional white-balance modification has separate input/output identities. The output is a component; complete firmware still requires filesystem writeback, partition verification and signing.

| Module | Role |
|---|---|
| `handoff.c`, `reservation.c` | Latest-event priority, same-type focus replay, PIN reservation publication under the shared reader, and native cancellation |
| `sound_boot_busy.c`, `late_start.c` | Distinguish completed Stop from pending Start; let a natively accepted request complete its original callback |
| `gain_reader.c` | Gain-read shared resource lock, preserving nested readers |
| `busy_reply.c` | Preserve the state snapshot in BUSY replies; bit31 in the marker is not the original busy bit |
| `resource_policy.c`, `prepare_resource.c` | AP lease, preparation and original asynchronous stop barrier |
| `token_reuse.c` | Reuse request identifiers after completion is confirmed, permanently avoiding identifiers that may receive late replies |

Current sound preparation runs the original conversion from the saved WAV, and normal playback uses the prepared memory data. The persistent F0 wrapper does not take part in current sound reads or saves; the [LUT compilation cache](../../persistent-cache/README.md) is kept. The new layer adds no BSS and does not clear native busy or fake resource retirement. For complete entry points and shared space see the [implementation method](../../../methods/06-custom-sounds/IMPLEMENTATION.md#9-startup-resource-handoff-reservation-cancellation-and-shared-gain).

The layer composes AP resource preparation with CP reservation cancellation, repeated-focus DMA restart, shared gain reads and reuse of completed request identifiers. Custom sounds may take a few seconds to become active after power-on. Use the commands above with ARM GCC 16.1.0 and Zig 0.14.1. Source and allocated-section identities are pinned; the tool handles only the listed local component inputs and never accesses a camera. Native Stop, reservation cancellation, replies and resource lifetimes remain authoritative. Completed request identifiers can be reused after ACK consumption and queue draining. Tokens reserved for late query replies stay excluded, and pending or uncertain requests keep their identity. Saved WAV conversion stays active, persistent audio-result caching is bypassed, and LUT compilation caching remains enabled.
