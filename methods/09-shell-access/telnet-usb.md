# Telnet and USB shell by restoring ULOGIO

[Overview](README.md) · [Component identity](reference-layout.json) · [Verification limits](validation.md)

Normal boot uses the p7 root filesystem and mounts p15 at `/usr`. This method modifies only p15's `/lib/libosal_ulogio.so` and `/lib/libsencore.so`, which appear at runtime as `/usr/lib/...`. The PTY child process runs the existing `/bin/ash --login` in p7.

## Dynamic loading and initialization entry

The addresses below correspond to the stock 6.02 ULOGIO library bound by the component identity file. After processing relocations, the dynamic loader invokes the initialization entry through the ELF constructor array.

| Item | Stock 6.02 value |
|---|---|
| `DT_INIT_ARRAY` | `0x18d18` |
| `DT_INIT_ARRAYSZ` | `0x10`, two 8-byte entries |
| Second constructor entry | VA `0x18d20`, file offset `0x8d20` |
| Corresponding `.rela.dyn` entry | `r_offset=0x18d20`, `R_AARCH64_ABS64=257`, `r_addend=0` |
| Relocation target | Stock dynsym #112, `__ulogio_so_init @ 0x3238` |

The original value of the second constructor entry in the file is 0; loading fills the address via the symbol relocation. Checking the entry requires resolving the relocation's symbol index. After rebuilding dynsym, this entry must still resolve to `__ulogio_so_init`, using the rebuilt actual index.

`__ulogio_so_init` spans `0x3238..0x3368`. It obtains configuration through an OSAL synchronous message, then creates a worker thread with entry `0x362c`. The thread body calls `ulogio_telnetd_init @ 0x50b4` through PLT `0x3060` at `0x38dc`, and enters the main loop at `0x36b0` via PLT `0x2bd0`.

```text
Dynamic loader → relocated function pointer in .init_array
  → __ulogio_so_init @ 0x3238
  → OSAL config message, worker thread @ 0x362c
  → 0x38dc calls ulogio_telnetd_init @ 0x50b4
  → ported listener initialization
```

When rebuilding the ELF, check `DT_INIT_ARRAY/DT_INIT_ARRAYSZ`, `.rela.dyn`, dynsym and symbol versions together. The order of the original `.rela.plt` covers only PLT-call-related checks; the `.rela.dyn` used by the constructor also needs synchronization. Actual execution also depends on successful library loading, a successful OSAL configuration message and successful thread creation.

## Restore terminal creation code

The 1.05 p15 ULOGIO library contains network listener, PTY and ash creation; the 6.02 version of the library removed these creation paths but keeps some `telnetd` names. Whole-library rollback would lose 6.02's PROX configuration/dispatch, so use bounded function porting.

Extract the following half-open ranges from the 1.05 donor, with addresses as ELF VAs:

```text
0x4448..0x4490    0x4490..0x44cc    0x44cc..0x4884
0x496c..0x49e0    0x4ad4..0x4bbc    0x4bbc..0x4e9c
0x5afc..0x5da8
```

These seven ranges total 2852 bytes and require relocating direct branches, ADRP/ADD, GOT/global references and PLT calls. Preserve the existing 6.02 code, 80 public exports, data addresses and PROX paths; place ported functions in a new RX section and enter them through a jump from the original entry. New libc dependencies use separate GOT slots and AArch64 stubs, with a new import binding libc's `GLIBC_2.17` version entry.

The verified implementation uses the following address mapping, preserving relative spacing between donor ranges.

```text
clone_base = 0x1a000
mapped(donor_va) = clone_base + donor_va - 0x4000
new ulogio_telnetd_init entry = mapped(0x5afc) = 0x1bafc
6.02 original entry 0x50b4 changed to b 0x1bafc
```

The original entry only needs to hold the jump instruction. The donor init's 684 bytes go in the new section, and the original function's `st_size=0x1c8` is preserved. When using another new section base or layout, recompute branches, references and entry mapping for that layout, and check load-segment ranges and permissions.

### Force listener creation on

This method changes two instructions in the ported init that read the enable parameter to `mov w0, #1`; the little-endian machine code is `20 00 80 52` for both.

| 1.05 donor VA | VA under the mapping above | Original instruction | After change |
|---|---|---|---|
| `0x5b48` | `0x1bb48` | `ldr w0, [x21, #0x18]` | `mov w0, #1` |
| `0x5b6c` | `0x1bb6c` | `ldr w0, [x21, #0x18]` | `mov w0, #1` |

The first controls whether `socket` is called; the second reads the same enable parameter when `socket` returns a negative value. The stock thread reads configuration `cfg+0x30` at `0x38d0` and puts it into init parameter `+0x18`. The changes make both reads always yield 1, so listener creation is independent of the TELN configuration value. The verified method is implemented through modifications to both p15 libraries; usage requires neither setting TELN in `/etc/ulogio.bin` nor sending `ulogio telnet up`.

### Connect to network and USB lifecycle

| 6.02 ULOGIO VA | Change |
|---|---|
| `0x50b4` | Init jumps to the ported implementation, creating a TCP 23 listener |
| `0x4dac`, `0x4db0`, `0x4db4` | Hand the accepted socket to the network PTY/ash helper |
| `0x48e8` | Create a USB PTY when input=2 or output bit 1; preserve registers and flags and replay the original LDR |
| `0x4100` | Release both rings before deleting a terminal node |
| `0x49b8` | USB disable sends kill only for a positive PID and handles an already-exited child status |
| `0x49d0` | Avoid closing the same USB slave fd twice |

At the end of initialization, recompute `select` `nfds` uniformly so the listener joins the event loop. The verified implementation jumps from mapped donor `0x5d64` to helper code, calls the mapped `0x4448` recompute function, replays the original `ldp x19, x20, [sp, #0x10]`, then jumps back to mapped `0x5d68`, where the original epilogue restores state and returns. With the base above, the connection point is `0x1bd64`.

Without this step, TCP may complete the handshake first, but the main loop never executes `accept`; the queue backs up and later connections may time out. After the network main loop accepts a connection, the `0x4dac/0x4db0/0x4db4` wiring in the table passes the socket to the PTY/ash helper, completing `/dev/ptmx`, `grantpt/unlockpt/ptsname` and ash creation. USB creation, terminal destruction and exit cleanup are handled by the remaining connection points.

The ported `vfork` failure and allocation failure enter cleanup paths; after the child shell exits, the terminal must be closable and creatable again. ELF rebuilding must preserve section permissions, original VAs and dynamic relocation alignment; seeing `/bin/ash` in disassembly alone does not prove completion.

## Allow normal-system TERM_MODE

Only for the **6.02 p15 libsencore** bound in JSON:

```text
file offset 0x26e13: 80 → 00
block 0x0601 / code 0x801f → code 0x001f
```

This is not p1's `0x2bc43`. Modifying only the same-named p1 library cannot restore normal p15 terminal creation. Put the new file into the local complete p15, rebuild the filesystem, and deploy and fully read back per the [common integration flow](README.md#common-integration-procedure).

## Locating a missing listener

First inspect dynamic tags, relocations and the symbol table of the actual flashed candidate library.

```sh
readelf -W -d libosal_ulogio.so
readelf -W -r libosal_ulogio.so
readelf -W --dyn-syms libosal_ulogio.so
readelf -W -x .init_array libosal_ulogio.so
```

Check in order: the constructor entry resolution, the `0x50b4` jump target, the two ported enable instructions, global/GOT/PLT references, and the nfds recomputation at the end of init. If a runtime observation path is available, also check the library's actual load path, OSAL configuration and thread creation, `socket/bind/listen` return values, the listener fd and `accept`.

Port timeouts can occur at listener initialization, the network path or a backlogged accept queue; use the evidence above to locate the stage. Filesystem checks and flash readback verify image structure and deployed content; check ELF relocations and the runtime call chain separately.

## Use the network terminal

After the camera and computer obtain mutually reachable IP addresses, connect with a Telnet client:

```text
<camera-IP>:23
```

This is a TCP 23 **passwordless, plaintext** terminal; it does not use SSH private keys. Wi-Fi can carry this IP connection, but having a Wi-Fi driver or a TCP listener does not mean the network is configured. After connecting, you can run:

```sh
echo NETWORK_SHELL_READY
grep -E '^(Uid|Gid):' /proc/self/status
```

All four UID/GID values should be 0. `exit` ends the session, and new connections can then be created.

## Enable and disable the USB terminal

USB uses Sony service mode, not a USB network adapter or serial device. Windows needs WinUSB for the corresponding normal/service identity; after restoring the normal mass-storage driver, the driver must be prepared again for the next use. First enumerate endpoints on the actual interface and complete the three-round Senser keyappend authentication.

Protocol order:

```text
ProductInfo TERM_CHANGE : (0, 0x00f1, 01)          success code 1
AdjustControl TERM_MODE : (0x0601, 0x001f, 02 02)  success code 0
Terminal read: 0x83 IN       Terminal write: 0x04 OUT
```

`02 02` specifies USB input and output respectively. A single byte `02` on this chain is padded to `02 00`, enabling input only and disabling output; it cannot be used to verify a bidirectional shell. The endpoints are the second item in the bulk list for each direction, not old `base+1` giving 82/03.

End sequence:

```text
TERM_MODE 00 00 → TERM_CHANGE 00 → StopSenser
```

After `exit`, disabling and re-enabling must still work. `ulogio telnet up/down` only changes filter fields and does not prove that listener or PTY creation was restored. Seeing `Terminal activated` alone does not mean bidirectional transfer works.

## Composition and rollback

This solution adds no SSH account, key or SFTP subroutine. When combined with the SSH solution, merge file-level changes in the same offline p15; do not overwrite whole partitions and verify again after combining.

To undo this solution, use the original local p15 backup for this camera, write it back completely, verify matching readback, then boot normally. Do not restore another camera's image. The current ash path can execute interactive commands, but reports no controlling tty, so job control is unavailable.
