# Sources and build materials

New original host maintenance code and changes made after this license change use [GNU GPLv3 (GPL-3.0-only)](../LICENSE); historical content remains under the [original MIT license](../LICENSE-MIT-LEGACY). The camera-side boot program, RP2040 bridge and their historical sources come from [DavidBuchanan314/ILCE-7M4-RE](https://github.com/DavidBuchanan314/ILCE-7M4-RE); see the source notes below for their license scope.

| Item | Corresponding material |
|---|---|
| Camera `fastboot.bin` | `source/payload/`, historical source commit `2328d18ce640e6c8cd9341efcf0043ce9042a135` under `payloads/fastboot`, including the Cetus subroutine; entry point `0xFE020000` |
| RP2040 UF2 | `source/uart_boot/`, preserving the Arduino-generated C++ and PIO headers used by that archived UF2 build; only build paths in file line markers were normalized |
| RP2040 build configuration | Arduino-Pico 6.3.0; `rp2040:rp2040:waveshare_rp2040_zero`; `-DOPEN_DRAIN -DUART_TX` |

The upstream [general license note](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/main/LICENSE) requires per-subdirectory distinctions; the [Fastboot subdirectory notice](https://github.com/DavidBuchanan314/ILCE-7M4-RE/blob/main/payloads/fastboot/LICENSE) mentions MIT conventions and reference material that may involve GPL-2.0, without giving one clear license. The historical RP2040 bridge directory has no separate LICENSE. This repository preserves the sources, original author comments and source materials without claiming the components received a unified MIT grant. Arduino-Pico, the Pico SDK and their libraries retain their respective licenses.

`assets/` stores the original runtime files without recompilation or modification. Source materials support traceability and rebuilding and do not promise byte-identical BIN/UF2 output in a different build environment.

## Rebuilding

Camera side: install AArch64 GNU GCC/Binutils and GNU make, then run `make` in `source/payload/`. Follow the toolchain variables in that directory's Makefile and the Cetus Makefile; the build does not connect to a camera.

RP2040: install Arduino CLI and Arduino-Pico 6.3.0. In a new `uart_boot` sketch, use the archived C++ content in this directory as the `.ino`, add `serialboot.pio.h`, and run:

```powershell
arduino-cli compile --fqbn rp2040:rp2040:waveshare_rp2040_zero --build-property "compiler.cpp.extra_flags=-DOPEN_DRAIN -DUART_TX" --build-path build uart_boot
```

The archived C++ already has Arduino function declarations; relative `#line` directives in the code are for compiler diagnostics only. GPIO28/29/27 are used for Multi TX/RX/RST respectively; hardware levels and wiring requirements still follow the wiring documentation.
