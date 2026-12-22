# Focus–shutter sound handoff

`handoff.c`, `handoff.S` and `handoff.ld` implement bidirectional preemption for the current LUT/aspect-ratio/sound combined CP: the most recent focus or shutter request takes priority, and the final segment ends naturally. The original Sysnd thread dispatches requests; native Stop, replies and resource retirement end current playback.

```powershell
python tools/build_sound_handoff.py --arm-gcc C:/tools/arm/bin/arm-none-eabi-gcc.exe --output output/sound-handoff
python -m a7m4.custom_sound_handoff --input local/integrated/cpapp-b.bin --output output/cpapp-b.handoff.bin
```

The compiler is ARM GNU GCC 16.1.0; see the [profile](../../../a7m4/profiles/custom-sound-handoff.json) for arguments, source digests, installed sections and CP input/output identities. The resident gate, wrappers and logic must be integrated together, BSS must be zeroed by the original BODY, and the new section's CRC must match the original page precheck. Different layouts cannot replay these fixed addresses directly.

The current combination continues with the [sound lifecycle layer](../lifecycle/README.md), integrating AP preparation and CP playback/reservation rules. This directory is the base handoff recipe before that layer.

The base sound module keeps its reference ABI; this directory builds as an independent linked module for the combined layout. See [modification method](../../../methods/06-custom-sounds/IMPLEMENTATION.md#8-focusshutter-bidirectional-preemption-and-continuous-shooting) for detailed entries, space ownership and handoff rules. These tools produce only local ELF or CP components; complete firmware still needs correct packaging, checksums and signing.

The latest focus or shutter trigger preempts either active sound through native Stop and retirement. APP admission, PIN admission and common begin retain their distinct dispatch paths. Pending requests carry values only, superseded requests receive native cancellation replies, and the original Sysnd scheduler starts the latest request after release. The final sound finishes naturally.

Use the commands above with ARM GNU GCC 16.1.0. The profile pins source bytes, allocated sections and complete CP identities for the integrated layout. The basic six-module sound recipe remains a separate ABI; do not substitute its CP or replay this module into an unknown layout. These commands produce components, not flashable firmware packages.
