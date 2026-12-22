# Validation limits and integration notes

[Overview](README.md)

The conclusions below come from existing on-camera validation on one ILCE-7M4 with bound binary layouts; organizing the public documentation did not operate the camera again.

| Method | Validated | Not covered |
|---|---|---|
| ULOGIO network terminal | TCP23 command round trip, UID/GID 0, reconnect after exit, normal shooting/saving/playback | Stock 1.05 default open state, arbitrary network configuration and other camera bodies |
| ULOGIO USB terminal | Bidirectional bulk after authentication, root commands, disable/re-enable after ash exit, coexistence with Telnet | Arbitrary USB driver environments, full job control |
| SSH/SFTP | Public-key authentication, root commands, PTY, file upload/download and deletion, Windows native SSH, normal shooting | Combined acceptance with the ULOGIO scheme |
| p1/Cetus UART | Binary bidirectional transfer, buffer wraparound, root commands, new shell after exit, returning to normal-mode shooting | Long-duration heavy load, real SD update execution in the marker-free branch, other camera bodies |

The ULOGIO creation path for network and USB, the SSH service and the UART bridge are different implementations. A passed gate, symbol names, component presence, an offline model or filesystem enumeration cannot serve as proof of a real connection.

## Filesystem and accounts

- In the p15 image, `/lib`, `/bin` and `/ssh` become `/usr/lib`, `/usr/bin` and `/usr/ssh` respectively in the normal system.
- The p15 filesystem length differs from the physical partition length; preserve the full tail. Record padding, bitmaps and counts for new ext directories must be correct; a lenient parser listing files does not prove that the kernel can read the directory.
- NSS reads the comma format; construction by name and by UID must agree. Changing only PermitRootLogin or one shell string in the configuration is not enough to achieve login.
- `/tmp`, `/etc` and `/var` all belong to persistent p10; an old marker is not proof of this boot. To avoid exhausting persistent p10 (`ENOSPC`), the recommended approach is the [8-file RAM-bounded log upgrade](ssh-sftp.md#8-file-ram-bounded-log-upgrade-avoid-tmp-enospc) (`/tmp_wbshd/ssh/` two segments of 128 KiB each; offline ext2 synthesis readback and script rotation tests are complete, on-camera long-duration rotation awaits post-deployment acceptance).

## Terminals and hardware

- USB TERM_MODE uses a two-byte input/output payload; do not pick the wrong bulk interface using the old endpoint formula.
- After Telnet creates its listener it must be included in select nfds; a TCP handshake alone cannot prove that the accept and PTY loop work.
- CP UART0 and AP ttyAMA0 are not the same physical path; RP2040 Output disable is also not automatically open-drain UART.
- The p1 update environment does not run the normal shooting system; closing the client or exiting does not remove the p2 boot markers by itself.

For component sources see [reference-layout.json](reference-layout.json). It lists manufacturer component and interface layout identities, not personal partition backups or the current camera state.
