# Shell / SSH: Network, USB and Multi UART

[Back to modification methods](../../README.md#2-modification-methods)

This project provides four root-terminal access methods for Sony ILCE-7M4 (A7 IV). The normal system uses the verified official **6.02** ELF layout as its baseline; the Telnet/USB creation code comes from official **1.05 p15**; UART uses the existing BusyBox ash in p1.

| Access method | Connection and authentication | Environment | Modification method |
|---|---|---|---|
| Telnet | IP network TCP 23; password-free, plaintext | Normal shooting system | [Restore the ULOGIO network and USB terminal](telnet-usb.md) |
| USB Shell | Sony service USB bulk; Senser service authentication | Normal shooting system | [The same ULOGIO modification](telnet-usb.md#enable-and-disable-the-usb-terminal) |
| SSH / SFTP | IP network TCP 22; public-key authentication, login name service, effective UID/GID 0 | Normal shooting system | [Reuse sshd, complete startup and accounts (including the 8-file RAM-bounded log upgrade)](ssh-sftp.md) |
| Multi UART | Multi cable, RP2040 and Cetus bridge; 115200 8N1 | p1 updater system | [Create an independent UART root shell](uart.md) |

SFTP is an SSH subsystem, and Wi-Fi is an IP network carrier; neither adds a separate shell method. The Sony USB bulk terminal does not depend on a USB network adapter; Multi UART goes through the CP serial interface on the camera side and is not a normal USB terminal.

These documents are **offline firmware integration methods**: they give modification locations, component identities, startup conditions, access protocols and rollback methods. Rebuild a candidate from your own partition backup first, then deploy it; the login commands apply to a camera that already contains the corresponding modifications. Component hashes and address types are collected in [reference-layout.json](reference-layout.json); see [validation.md](validation.md) for the validation boundaries.

## Choosing and combining

- **When you need a network or USB root terminal during normal shooting**: the ULOGIO method restores both the Telnet and USB entry points, and their coexistence has been verified.
- **When you need encrypted login, a PTY or file transfer**: the SSH method reuses the existing sshd and supports public-key authentication and SFTP.
- **When you need a maintenance terminal independent of the normal p15 system**: the Multi UART method runs in the updater environment and shooting is unavailable while it is enabled; removing the boot flags restores normal startup.

ULOGIO and SSH are two independent p15 modification schemes. Their combination has not been tested together on hardware; do not overwrite one full-partition image with the other and still assume both feature sets remain. The new UART code is in p1, and switching the boot mode also requires modifying p2 flags, so the whole operation cannot be called "p1-only write".

## Common integration procedure

1. Prepare the Multi boot bridge and Fastboot according to [wiring](../../docs/wiring.md) and [environment setup](../../docs/setup.md). Save your own complete backup through the [advanced maintenance entry](../../advanced/), and keep the original partitions from the same camera for rollback.
2. Extract the target files from the local backup. Verify the layout against the complete SHA-256 of the specific component, and modify the ELF and filesystem offline; applicability depends on the byte layout, not only on the version number shown by the camera.
3. Preserve non-target files, permissions, owners, links, filesystem counts and the physical partition tail. Query `partition-size:nflasha1` / `partition-size:nflasha15` to determine the actual length; a shorter image inside the package is not equal to the complete physical partition.
4. Write the corresponding candidate in Fastboot, complete an **independent full readback**, and then boot normally. If the write has already completed and the readback was interrupted, resume reading only; do not repeat the write because of a read failure.
5. Verify with command responses, actual UID/GID, exit and reconnection, and the corresponding transfer; in normal mode also confirm shooting, saving and playback. A boot marker, TCP handshake or `Terminal activated` alone does not count as terminal acceptance.

For example, writing a normal p15 candidate that has already passed offline validation:

```powershell
fastboot.exe getvar product
fastboot.exe getvar partition-size:nflasha15
fastboot.exe flash nflasha15 .\local\nflasha15.modified.img
# Compare the complete readback with the candidate, then reboot.
```

The readback protocol follows the paired Fastboot payload: the offset and length of `oem partition dump <name> <offset> <size>` are **hexadecimal counts of 512-byte sectors**, then use `get_staged` to retrieve that segment. Read in ranges no larger than 16 MiB, concatenate to the queried physical length, and then compare the whole-image SHA-256. Do not put a byte count directly into the sector parameters.

## References and attribution

[ILCE-7M4-RE](https://github.com/DavidBuchanan314/ILCE-7M4-RE) provides BootROM/Fastboot, RP2040 and Cetus/SPI references; [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) provides Sony service protocol references; platform references are in [Sony-ILCE-7M4-Linux](https://github.com/DavidBuchanan314/Sony-ILCE-7M4-Linux). This method does not distribute Sony firmware, camera images, personal keys or upstream binaries without a clear redistribution license. Resource sources continue to follow the repository's [third-party notices](../../THIRD_PARTY_NOTICES.md).
