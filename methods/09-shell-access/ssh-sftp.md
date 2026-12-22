# Reuse the Existing sshd to Enable Root SSH and SFTP

[Overview](README.md) · [Component identities](reference-layout.json) · [Validation limits](validation.md)

The normal 6.02 system already includes `/usr/sbin/sshd`. This method adds boot startup, the NSS account, a separate configuration and the SFTP subsystem in p15, without porting the whole 1.05 ULOGIO library.

## File layout

| Path in the p15 image | Runtime path | Treatment |
|---|---|---|
| `/bin/bootin.elf` | `/usr/bin/bootin.elf` | Add a startup hook, keep the original main flow |
| `/lib/libnss_ssh.so.2` | `/usr/lib/libnss_ssh.so.2` | Build a unified root account that works by name and by UID |
| `/ssh/sshd_config` | `/usr/ssh/sshd_config` | Separate service configuration, 0644 |
| `/ssh/ssh_host_ecdsa_key` | `/usr/ssh/ssh_host_ecdsa_key` | User-generated camera host private key, 0600 |
| `/ssh/authorized_keys` | `/usr/ssh/authorized_keys` | Client public keys allowed to log in, 0600 |
| `/ssh/ssh_name_password` | `/usr/ssh/ssh_name_password` | `service,x` plus a newline, 0644 |
| `/ssh/sftp-server` | `/usr/ssh/sftp-server` | AArch64 program matching the target ABI, 0755 |

The `/ssh` directory is owned by root with mode 0755. The client private key stays on the computer; the camera host private key and the client public key allowed to log in serve different purposes, and the user generates both. The `x` in the account file is not a usable login password.

## bootin startup hook

For the original `bootin.elf` pinned in JSON, the main entry VA `0x4017e0` is changed to jump to `0x404340` (file offset `0x4340`), the RX LOAD coverage starting at file offset 0 is extended to `0x4d58`, and the total file length stays 23960 bytes.

The hook saves arguments, registers and stack, double-forks, and the child process runs:

```sh
export LD_LIBRARY_PATH=/usr/lib:/lib
/usr/sbin/sshd -f /usr/ssh/sshd_config -E /tmp/sshd.log
```

The parent replays the overwritten prologue `stp x29,x30,[sp,#-0x40]!` and returns to `main+4` to continue the original boot. When using your own diagnostic string, recompute ADR, argv and cave usage; do not keep old pointers or overwrite other file data.

Here `/tmp`, `/etc` and `/var` all belong to persistent p10; logs and markers may survive across boots. Verify with a new connection and a new command; do not claim boot success from an old marker.

## NSS account edits

Use the following file offsets only for `libnss_ssh.so.2` whose input SHA-256 is `21c29cad2acc9af2183f81512a2ebdbc729bbf643fc41fd0cd28635944f051e4`; for this file the corresponding VAs equal the file offsets.

| Offset | AArch64 u32 written | Purpose |
|---|---|---|
| `0x11b8`, `0x11cc`, `0x1348` | `0x52800000` | Return 0 for UID/GID |
| `0x1264` | `0x7100001f` | Choose 0 for the by-UID query |
| `0x11fc`, `0x1384` | `0xd28000a1` | home length bound 5 |
| `0x122c`, `0x13b4` | `0xd28000e1` | shell length bound 7 |

Clear each full string slot before writing the new NUL-terminated value:

| File offset | Slot length | New value |
|---|---|---|
| `0x1428` | 8 bytes | `/root` |
| `0x1438` | 11 bytes | `/bin/sh` |
| `0x1445` | 35 bytes | `/usr/ssh/ssh_name_password` |

Both the by-name and by-UID queries must produce `service / UID0 / GID0 / /root / /bin/sh`. The module reads the comma format `service,x`, not a `/etc/passwd` colon line. At runtime `/etc/nsswitch.conf` also needs `passwd: files ssh`; matching 6.02 configurations already have this entry.

## Configuration and keys

The configuration uses the following verified set of settings:

```text
Port 22
HostKey /usr/ssh/ssh_host_ecdsa_key
PubkeyAuthentication yes
AuthorizedKeysFile /usr/ssh/authorized_keys
PasswordAuthentication no
AllowUsers service
PermitRootLogin yes
UsePAM no
MaxSessions 10
PermitTTY yes
StrictModes no
Subsystem sftp /usr/ssh/sftp-server
```

This is the server configuration for this method. Whether a Windows client accepts the private key also depends on local file ACLs; server-side `StrictModes` does not fix `UNPROTECTED PRIVATE KEY FILE`. The client private key should be accessible only to your own Windows account.

The SFTP subsystem must match the actual exports of the normal system loader/libc. The AArch64 input used needs `reallocarray@GLIBC_2.26`; normal p7 satisfies it, while the p1 updated libc does not. Do not copy the normal p15 sshd/SFTP into p1 and assume it runs.

## Build, deploy and log in

Merge the file-level changes above into the local complete p15, keeping other files and metadata. If you need to create an ext2 directory, the `.` record length must be padded to 12 bytes, `..` starts at offset 12, and the bitmap, free count, directory count and link count must be updated together. Handle filesystem size and physical partition length separately. Write and fully read back per the [shared procedure](README.md#common-integration-procedure), then boot normally.

When the changes are deployed, the network works and the client public key is already in `authorized_keys`:

```powershell
ssh -i .\local\camera_client_key service@<camera-IP>
sftp -i .\local\camera_client_key service@<camera-IP>
```

Replace `<camera-IP>` in the commands with the actual address; `camera_client_key` is your own client private key, not the camera host private key. After entering the shell:

```sh
grep -E '^(Uid|Gid):' /proc/self/status
```

All four UID/GID values are 0. A slim environment may lack `id`, `whoami` or `readlink` in PATH; do not judge root failure from a missing command. Exit SSH with `exit` and SFTP with `bye`.

To roll back, use the local p15 before modification; when combining with the ULOGIO method, merge at file level and validate separately; do not overwrite the whole partition and assume both features are present.

## 8-File RAM-Bounded Log Upgrade (avoid `/tmp` ENOSPC)

On the ILCE-7M4, `/tmp`, `/etc` and `/var` share the persistent **12 MiB FAT12 p10 partition**. In the basic 7-file scheme above, if detailed `sshd` logs keep appending to `/tmp/sshd.log` (or `/tmp/sshd5.log`) with `LogLevel VERBOSE`, repeated boots may exhaust all free clusters on p10 (`ENOSPC`), affecting system and diagnostic log writes on the same volume.

To fix this, the SSH component can be upgraded from 7 files to the **8-file RAM-bounded log scheme** (public script at [`native/shell-access/ssh_log_service.sh`](../../native/shell-access/ssh_log_service.sh)):

| Item | Basic 7-file scheme | 8-file RAM-bounded log upgrade |
|---|---|---|
| New 8th file | None | `/ssh/ssh_log_service.sh` in p15 (runtime `/usr/ssh/ssh_log_service.sh`, mode `0755`) |
| `bootin.elf` boot command | Start `/usr/sbin/sshd -f /usr/ssh/sshd_config -E /tmp/sshd.log` in the background directly | Call `/bin/busybox sh /usr/ssh/ssh_log_service.sh` instead (replace the original command string with equal-length `\0` padding) |
| `sshd_config` log level | `LogLevel VERBOSE` (if enabled) | Change to `LogLevel INFO` |
| Log location and limit | Persistent p10 `/tmp/sshd.log` (no limit) | In-memory tmpfs `/tmp_wbshd/ssh/`, keeping two segments `sshd5.log` and `sshd5.previous.log`, each limited to **128 KiB (131,072 bytes)** |

### How it works and collection notes

1. `ssh_log_service.sh` polls `/proc/self/mountinfo` in a separate background subshell, and after confirming `/tmp_wbshd` is mounted as `tmpfs` starts `/usr/sbin/sshd -D -e -f /usr/ssh/sshd_config 2>&1 | ssh_log_stream`. It does not block camera boot and **never falls back to persistent `/tmp`**.
2. When a single line exceeds the limit the writer truncates it with a placeholder, and on storage errors it keeps draining the pipe to avoid blocking `sshd`; above 128 KiB it rotates to `sshd5.previous.log`. RAM logs do not survive power loss, so retrieve them over SSH/SFTP promptly while the camera is on.
3. **BusyBox `stat`-less collection compatibility**: the on-camera BusyBox environment does not provide the `stat` command. For fixed-length read-only collection over SSH, a remote script can use `ls -lnL` with a fixed file descriptor to read the byte count, then `dd` to read the snapshot, avoiding read failures caused by depending on `stat`.
4. Port (22), account (`service`, UID/GID 0), ECDSA public-key authentication and the SFTP subsystem are the same as in the 7-file scheme.

### Validation scope

The 8-file p15 composition, independent full ext2 readback, BusyBox pipe rotation and per-segment 128 KiB limit, and host collection without `stat` passed offline tests and local checks; long-running log rotation on a real camera after installing the new p15 must be verified separately after deployment.
