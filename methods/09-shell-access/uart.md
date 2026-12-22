# Multi UART root shell via p1 and Cetus

[Overview](README.md) · [Wiring](../../docs/wiring.md) · [Validation limits](validation.md)

This terminal runs in the **p1 update environment** and does not depend on ULOGIO or sshd in the normal-system p15. The access chain is:

```text
PC client ↔ RP2040 PIO ↔ Multi / Cetus UART0
           ↔ CP RAM program ↔ AP SPI0 ↔ p1 static bridge ↔ PTY ↔ BusyBox ash
```

The camera-side serial port is **115200, 8N1**. The AP `ttyAMA0,460800n8` in the kernel parameters is a different interface; changing only the console parameter cannot replace this method. Shooting is not possible while it is enabled; remove the boot marker to return to the normal system.

## Scope of changes

| Object | Implementation |
|---|---|
| p1 `/sbin/init` | After loading the original modules, checks `/setting/updater/cpuart`; if present, mounts devpts and execs the bridge program, otherwise continues the original updater script |
| p1 `/usr/bin/cp_uart_bridge.elf` | Static AArch64 Linux program that releases the SPI0 controller, maps MMIO, loads the CP program and starts ash with forkpty |
| CP RAM | Loaded at `0xfe020000`; 4096-byte RX ring, raw TX and SPI status interface, RAM-loaded only |
| RP2040 | PIO pulls low/releases in open-drain mode, preserving the original BootROM/Fastboot handshake and shared commands |
| p2 `/updater/` | Empty `mode` and `mode1` select the production update environment; empty `cpuart` selects the bridge branch |

CP NOR, WBI and p15 do not need to be written for this method. The new code is in p1, and boot selection also writes p2, so this cannot be described as "writes only p1".

## Hardware and RP2040 transmit

Use the Multi boot cable, an RP2040-Zero, a camera USB data cable and a suitable 1.8 V level interface; see the [repository notes](../../docs/wiring.md) for generic wiring. Bridge receive/transmit and reset must each be wired correctly.

The GPIO `OD` in the original RP2040 reference implementation means **Output disable** and cannot be used directly as open-drain UART transmit. Use PIO to keep the output value always 0 and switch only the direction to pull low or release. The UART control path must use this PIO transmit implementation, not the still-disabled ordinary UART TX.

The PC COM port carries the RP2040 packet protocol; you cannot just open it with ordinary serial software and expect Linux text. The client must handle partial packets, process ACKs by deadline, and provide UART byte send/receive commands. Ctrl+C from the bridge client is passed to the shell; closing the PC connection does not mean the camera has returned to normal mode.

## AP and CP programs

Base this on the Fastboot/Cetus/SPI reference implementation in [ILCE-7M4-RE](https://github.com/DavidBuchanan314/ILCE-7M4-RE); obtain the corresponding sources and toolchain yourself.

- On the AP side, map SPI0, GPIO1 and SCU with `/dev/mem`, unbind `ssp-pl022` from SPI0, reset Cetus into SPI ROM monitor and load the CP RAM program.
- On the CP side, poll UART RX continuously in the SPI wait loop, store data in a 4096-byte ring, and do not insert log characters into raw TX. SPI status returns buffer and error counts, and timeouts must accommodate Linux scheduling.
- The Linux bridge runs as PID1 managing a PTY child process that executes the original `/bin/ash --login`. When `waitpid` sees the shell end, first drain remaining PTY output, then close and create a new shell.
- AP/CP communication is framed by actual byte length; check all binary 0–255 values, ring wraparound and overflow recovery. Do not rely only on printable text to infer that transparent transfer works.

The reference build environment is **Zig 0.13.0**. The CP uses `aarch64-freestanding-none` with static linking and LTO, auto-vectorization and SIMD disabled; the Linux program uses a static `aarch64-linux-musl` build. CP options include:

```text
-O2 -fno-lto -mgeneral-regs-only -fno-vectorize -fno-slp-vectorize
-mstrict-align -ffreestanding -fno-builtin -fno-stack-protector
-fno-pic -ffunction-sections -fdata-sections -nostdlib -static
```

Adding only `noinline` to a function does not guarantee bare-metal ABI or instruction-set constraints; inspect the generated instructions. The RP2040 reference build uses Arduino-Pico 6.3.0 and the Waveshare RP2040-Zero board; PIO assembly uses the SDK's pioasm. Obtain the toolchain and upstream payload yourself; do not mix binaries from unknown sources.

## Building and installing p1

1. Save a full local physical p1 backup and the p2 backup from that time. A shorter updater member inside a package cannot replace a full-partition Fastboot readback.
2. Extract `/boot/initrd.img` from the p1 FAT and modify SquashFS while preserving metadata: add only the conditional init branch and the static bridge program; keep the original libraries, kernel, kemco, permissions and links.
3. Rebuild the initrd and update the FAT file length, all FAT copies and p1chksum. When new clusters are needed, use real free clusters and preserve other files and the physical tail; do not reuse someone else's cluster numbers.
4. Check the candidate for structure and unintended content, then write p1 and fully read it back per the [common workflow](README.md#common-integration-procedure).
5. Install the matching RP2040 PIO implementation. The CP subroutine is loaded into RAM by the Linux bridge when entering this environment; CP NOR is not flashed.

## Enable, use and disable

**Enable**: re-read the current p2, add empty `mode`, `mode1` and `cpuart` under `/updater`, changing only these three markers; write, verify the readback, then restart. The p1 init execs the bridge program only when it sees cpuart. The client connects through the RP2040 to the 115200 channel to enter root ash.

```sh
cp_tag=ROOT
echo CP_${cp_tag}_READY
cat /proc/self/status
uname -a
cat /proc/mounts
```

Use the unique marker produced by variable expansion to distinguish command replies from input echo; p1 may not have printf, so use the existing echo. All four UID/GID fields should be 0; this environment uses the update kernel 4.9.186-scel and BusyBox 1.26.2, and the mount table must not depend on normal p15.

**Disable and restore shooting**: close the PC terminal, enter Fastboot, re-read the current p2, remove only these three mode markers and preserve the other current files; write, verify the readback, then restart normally. Do not use a long-saved old p2 full partition as a daily mode switch.

`exit` ends only the current ash; the PID1 bridge program creates a new ash again and does not remove the boot markers. Disconnecting the PC side likewise does not automatically leave the update environment.

## Rollback and integration boundaries

Daily exit changes only the current p2 markers. To undo the bridge feature, separately restore the local full pre-modification p1 and read it back. Without cpuart the original update code branch is preserved, but this bridge candidate has not been verified through a real SD firmware installation. Long-duration heavy load, other camera bodies and other binary layouts are not covered by the existing on-camera conclusions.
