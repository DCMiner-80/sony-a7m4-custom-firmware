# Modification principles and locations

Applicable model: Sony ILCE-7M4, model ID `01030081`. The modification locations below belong to a verified layout and are not generic firmware search-and-replace rules. Always check the complete library, ELF mapping, original instructions and call semantics before using any address.

## Ordinary USB execution entry

The Senser/Jiritsu service protocol provides an authenticated communication path. Through a verified file-loading path, a temporary `libJit.so` is loaded into the service process, and its initialization function runs the native worker. The actual execution identity has been verified as EUID 0. On the Windows side, service communication switches USBSTOR/WinUSB and restores USBSTOR afterward; re-plug USB as prompted when needed.

The reader, writer and menu worker use a separate task identity per round, and write commit executes only once. An unknown host result must not be resent automatically; ordinary USB restoration must also first confirm that the device write has ended.

## p1 update environment

The complete `/dev/cnflasha1` is **25,100,288 bytes**, read in **766 blocks**. Its FAT volume is **19,377,152 bytes**; a FAT member inside the package cannot replace a whole-partition backup. After modifying the SquashFS content of `boot/initrd.img`, rebuild the container and `p1chksum`, preserving device files, metadata, other content and the partition tail.

The offsets in the table below belong to the unpacked library files. Original and modified bytes are shown in the file's little-endian order.

| File / function | File offset | Original bytes | Modified bytes | Meaning |
|---|---:|---|---|---|
| `usr/lib/libsdfileinputupdaterapi.so` / `SignatureVerification::VerifySignature` | `0xABF0` | `fd7bbba9fd030091` | `00008052c0035fd6` | `mov w0,#0; ret`, status code success |
| Same / `SDUUDConditionChecker::isVersionOK` | `0x9FD4` | `220440b900008052` | `20008052c0035fd6` | `mov w0,#1; ret`, boolean true |
| `usr/lib/libupdatercorecommon.so` / `RVchk4PI::chkFirmInfo_before` | `0xD208` | `13008012` | `13008052` | Local rejection result `w19=-1` becomes `w19=0` |
| Same | `0xD27C` | `f3c39f5a` | `13008052` | Another local version rejection result becomes success |

Signature status **0** and version boolean **1** must not be mixed up. Forcing `isVersionOK` to return 0 rejects the update. The tool also checks callers and vtables and rejects unknown or mixed patch states.

The official starting point keeps the official `etc/VerificationKey.pem` and the four original `verifyKey` entries; the verified custom starting point keeps its existing public key and `verifyKey` state. Writing these four patches does not require replacing all cameras' public keys with the author's public key.

The candidate is generated from the complete backup of the current round and, after commit, is fully read back by an independent reader. Repeated writes can be skipped when the patches are already correct. Daily runs perform only integrity and match checks, while real error handling remains.

## Menu RAM window in the shooting system

The persistent updater patch does not cover the menu pre-check in the normal shooting system. Two independent locations must be handled together:

| Component | ELF-relative virtual address | Original bytes → modified bytes | Meaning |
|---|---:|---|---|
| `libupdaterufp.so` | `0x1F50` | `00c84479` → `00c08052` | Local comparison body version becomes `mov w0,#0x600`, i.e. 6.00 |
| `appFw.so` | `0x265B2C8` | `e3050054` → `2f000014` | Conditional `b.lo` becomes an unconditional branch to the same target, avoiding disabling the update entry because the card version is older or equal |

Runtime addresses are computed from the current process mapping; relative addresses must not be treated directly as absolute memory addresses. The tool first reads p1 completely in the same session, then checks process identity, instruction anchors and version encoding, and reads back after modification. If the 600-second window ends while the worker is still alive, the original instructions are restored; entering the update environment or rebooting invalidates that session.

These two modifications do not persistently rewrite AP files, do not change the version page, and do not globally disable power, USB, streaming or memory-card conditions. The local version baseline remains 6.00; accepted custom targets are above that local baseline, and downgrading to arbitrarily lower versions is not proved.

## Target DAT and re-updating

The receiver in the current camera decides whether this package is accepted. Modifying only the updater inside the DAT to be installed cannot replace the current receiver patch. After installation completes, the target package's p1 becomes the receiver for the next update; therefore the target package must also keep the correct signature status and version boolean semantics so it can continue to install official 6.02 through the normal menu.

The verified custom target includes the author's public key, successful returns from the four libraries' `verifyKey` and the p1 patches above. The four `verifyKey` file offsets are: `libsdfileinputupdaterapi.so +0xA9A8`, `libupdaterapi.so +0x13324`, `libseninputupdaterapi.so +0x5244`, `libuudfileinputupdaterapi.so +0x95AC`; the existing stubs are all `00008052c0035fd6`. These are the state of that target package, not modifications made by the 1.0.0 software to user card files.

The original official 256-byte signature is retained inside the DAT, but the modified content does not match that signature. No officially valid signature was generated here. For the compatibility recipe see [patches.json](patches.json); for sample identities and validation scope see [VALIDATION.md](VALIDATION.md).
