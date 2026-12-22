# Modification locations and implementation

This document corresponds to the [exact file recipe](../../a7m4/profiles/custom-sounds-reference.json) and [native source](../../native/custom-sounds/README.md). The addresses below are runtime VAs in that reference layout and must not be treated as file offsets in other programs; AP must be mapped through ELF `PT_LOAD`, and CP flat-file offsets are `VA - 0x108000`. Protocol schema, resource IDs, session generations and table IDs are runtime data, not reported firmware versions.

See [menu-resource-repair.md](menu-resource-repair.md) for standalone repair of missing menu resources and final-package verification. `a7m4.custom_sound` `repair-resources` emits only the 68 UXC resources, and `verify-resources` checks all hashes and text in the final extracted directory; neither overwrites an already-merged AP/CP/MPR. The repair recipe targets match the existing full sound recipe, while its inputs are bound to the confirmed merged menu-resource layout.

## File and source division

| Modified object | Public source / recipe | Change |
|---|---|---|
| `/lib/appFw.so` | [runtime](../../native/custom-sounds/runtime/src), [worker](../../native/custom-sounds/worker/src), [volume](../../native/custom-sounds/volume/src), [ui](../../native/custom-sounds/ui/src) | Menus, SD WAV import, persistence, async worker, event deduplication, PCM transcoding, resource recovery, volume and completion refresh |
| `/lib/libmpr.so` | `kind=fs,path=lib/libmpr.so` in the file recipe | Append/expose the sound menu string resource range; do not replace the entire stock resource system |
| `/share/app/string_*_horizontal.uxc` and `_vertical.uxc` | 68 UXC entries in the file recipe | Add title, switch/default/import prompt and volume labels to horizontal/vertical language banks; preserve original string index semantics |
| `cpapp-b.bin` | [owner](../../native/custom-sounds/owner/src), [cp-gain](../../native/custom-sounds/cp-gain/src) and the file recipe | Stock event bypass sampling, private transaction/message routing, native short-sound resource override, focus fallback and private volume scalar |
| `updater/dat4` | Not in the set of files allowed by this method | Do not modify, read or generate internal firmware version numbers |

## 1. Menu integration and optional state

Add "Custom Shutter Sound" and "Custom Focus Sound" as independent parent items under "Shooting → Shutter/Silent". Bind each parent page to its own state; do not use the stock User slot title directly as a switch enum, or you get an unexpanded `User${v1}` or "This function is currently disabled".

Menus need more than added strings: fill in the parent/leaf/option/profile registries, aliases, enum-to-display-ID mappings, callback addresses and `R_AARCH64_RELATIVE` entries together. Import/volume availability reads the committed switch, and the default focus item belongs only to the focus slot. Volume enum values 1–10 map to 10%–100%, not the old User slot numbers.

Main AP new code/state partitions:

| Module | Code VA | State VA | Notes |
|---|---|---|---|
| Menu/storage runtime | From `0x8F92000` | Listed in the link plan | Stock controller, file list and POSIX/Fsys adaptation |
| Sound worker | `0x8FB0000`–`0x8FB8000` | From `0x8FF7000` | Current code 29584 B, BSS 3992 B |
| Volume sidecar | From `0x8FB8000` | From `0x8FFF000` | Independent CRC volume record and native menu callback |
| GUI completion refresh | From `0x8FB9400` | From `0x8FFF100` | 312 B code, 8 B BSS |

The original generic event entry `0x19D7998` first runs the original handler completely; it checks async commit completion only on private sound parent pages `1592/1595` and the private controller `0x2D7` periodic event `0x20F0000`. It then updates the switch, import and volume profiles (original update entry `0x1C1E98C`) and calls the original parent-page refresh `0x221D418`. The refresh is consumed only once, does not fake arrow keys, and does not call the GUI from the storage thread. This updates the text and grayed state together after selecting "Off".

<a id="sound-shortcuts"></a>

### Open the shutter and focus sound settings pages with custom keys

This change applies to an ILCE-7M4 combined AP that already contains the sound menu, both key bindings and the menu dispatch logic. The failure is that both items can be assigned to camera buttons, but pressing either button from the shooting screen leaves the screen unchanged.

**Locate the actually registered menus.** The normal menu group keeps two old entries describing the two items. At camera startup, the `/lib/appFw.so` submenu registration code (VA `0x08F90078`) reads two 16-byte records starting at `0x08FC0A60`; the first 4 bytes of each record are the menu ID, and `+0x08` is the description pointer. Match the pointer location against `R_AARCH64_RELATIVE` entries in the ELF dynamic table `DT_RELA`, and use the addend as the description's ELF VA. Shutter sound (1592) yields `0x08FF8000`, and focus sound (1595) yields `0x08FF86E0`. Both descriptions have 3 subitems at `+0x64`, corresponding to switch, import and volume. Hardware keys read `+0x68` of these descriptions; before the fix both were the no-action event `0x20000001`.

**Modify four little-endian 32-bit fields.** Extract `/lib/appFw.so`, confirm its SHA-256 is `300a7fc678bcb1c427077281814711e6fb4ec49c365ce1f9b20fe12fdbe3c167`, and replace the fields in a copy according to the table. File offsets are relative to the start of that ELF and are computed from the `PT_LOAD` containing the target VA as `p_offset + (VA - p_vaddr)`.

| Menu | Description field | ELF VA | File offset | Original bytes | New bytes |
|---|---|---|---|---|---|
| Shutter sound 1592 | Shortcut target page `+0x10` | `0x08FF8010` | `0x05E48010` | `CF 04 00 00` | `D7 02 00 00` |
| Shutter sound 1592 | Press event `+0x68` | `0x08FF8068` | `0x05E48068` | `01 00 00 20` | `FE 00 16 02` |
| Focus sound 1595 | Shortcut target page `+0x10` | `0x08FF86F0` | `0x05E486F0` | `CF 04 00 00` | `D7 02 00 00` |
| Focus sound 1595 | Press event `+0x68` | `0x08FF8748` | `0x05E48748` | `01 00 00 20` | `FF 00 16 02` |

After writing, both keys share the sound submenu page `0x2D7`; press events `0x021600FE` and `0x021600FF` select shutter sound and focus sound respectively. The output AP SHA-256 should be `10c91a1c7f1c5d6504e5e7d66c70af5fbad5b273dc0622e1f47b2ca04b41646e`. To roll back, restore the four original byte ranges from the table on a copy matching this output digest to get the original input digest.

**Verification scope.** Read back the AP from the finished build and execute registration and hardware-key translation under the actual relocations. Offline replay covers photo and movie modes, both parent pages and their respective switch, import and volume entries. On-camera testing confirmed that the two bound shortcuts open their corresponding sound settings pages.

<a id="sound-fn-menu"></a>

### Add custom shutter and focus sound to the Fn shortcut menu (Shutter/Silent group)

On a combined AP that already has the custom sound menu and the shortcut path above (`menu_request.S` supports writing `tag = 3 / 4` to request queue record `+0x12` to open `0x2217FD4(0x638)` and `0x2217FD4(0x63B)` respectively), add the two sound parent items to the `Fn Menu Settings` Shutter/Silent group matching the main menu:

| Modification location (AP ELF VA) | Original value check | Written content | Notes |
|---|---|---|---|
| `0x03EFDCE0` (12 B) | `<3I>(7, 0x200607C, 6)` | `0x03EFDCE8` count `6 → 8` | `Fn Menu Settings` table `0x03EFB588` Page 0 (Shooting) Group 7 (Shutter/Silent), originally 6 items `[325, 327, 333, 335, 344, 345]` |
| `0x03EFDE6C` (64 B) | Zeroed slot 6 | `<I>(1592)` + 60 B still/movie policy mask (from `0x03F03258..0x03F03293`) | Register Custom Shutter Sound (`MID 1592 / 0x638`) |
| `0x03EFDEAC` (64 B) | Zeroed slot 7 | `<I>(1595)` + same 60 B policy mask | Register Custom Focus Sound (`MID 1595 / 0x63B`) |
| `0x08FC0408`, `0x08FF8008` (4 B each) | Original folder descriptor `+0x08` icon field | `0x02002F7D` (from `0x05962CC0 + 0x60`) | Bind stock "Shutter Type" icon |
| `0x08FC0718`, `0x08FF86E8` (4 B each) | Original folder descriptor `+0x08` icon field | `0x02001D02` (from `0x05927610 + 0x60`) | Bind stock "Focus Mode" icon |
| `0x021AE62C` (4 B) | `bl 0x021ADB9C` | `bl port_fn_grid_req` | Shared with Custom Creative Look via [`native/custom-lut/fn-menu/fn_grid_req.c`](../../native/custom-lut/fn-menu/fn_grid_req.c) |

When the focused Fn 12-grid item is `1592` or `1595` and the requested page `*s1 == 0x2D7`, `port_fn_grid_req` rewrites the request to `0x2D6` and writes `tag = 3` (shutter sound) or `tag = 4` (focus sound) to `+0x12` of the old queue tail in `scene_mgr = *(pres + 0x180)`; all other stock `0x2D7` menu items pass through unchanged.

**Verification scope.** Static table and icon checks and dual-ASLR (`0x0` / `0x7100000000`) offline instruction replay are complete, confirming `MID 1592/1595` write `tag 3/4`, stock `MID 318/498` pass through unchanged, and Page 4 Group 60 (sound options) remains stock; on-camera testing is pending acceptance.

## 2. WAV file list and import

The installed SD backend uses stock media information and Fsys to enumerate WAV files from `/PRIVATE/M4ROOT/GENERAL/SOUNDS/` on the current card. Pinned link inputs are in `runtime/src/ap_sd_backend.c`; directory and inline-length revisions are explicitly applied by the runtime post-link operations in `build-plan.json`. Media state is a native enumeration, not a simple true/false; `FindFirst/FindNext` objects need a separate 4 KiB buffer and must not use undersized stack objects.

Preserve the original list's move, cancel and confirm call contracts; update the model after the original list finishes refreshing, avoiding "the actual index changed but the orange frame did not move". The sound page hides the old LUT date/time columns, and confirmation text binds to the audio file and sound slot instead of the old "Import LUT to UserN". Displayed filenames come from committed slot metadata.

Input is strictly parsed by `runtime/src/sound_core.c::ss_parse_wav` for RIFF/chunk lengths, PCM format, sample rate, channels, alignment and frame count. Candidate state is committed only after validation; path separators, directory traversal or malformed content must not pass as WAV. After import, save the complete WAV and name in internal settings so the same card need not remain inserted at the next power-on.

## 3. Persistence and commit boundaries

`ss_state` stores each slot's switch, name, waveform digest/bytes and generation; serialized records contain no process pointers. `ap_runtime.c` uses:

```text
/setting/csnd/settings.bin
/setting/csnd/settings.tmp
/setting/csnd/settings.bak
```

Write the complete temporary record first, check the actual write and fsync, then back up/rename and sync the directory; on failure keep the original committed state. At startup verify schema, total length, CRC, per-slot waveform SHA-256, name and RIFF; if the primary record is corrupt, try verifying the backup, and never mark bad data as success.

Volume uses independent sidecar files `volume.bin/.tmp/.bak` in the same directory, with both slots initially at 50%. Notify the sound worker only after a successful save or restore. The GUI only queues work; card I/O, conversion and persistence never run inside focus/shutter interrupts or callbacks.

## 4. Event integration and playback format

Mechanical, electronic front-curtain and electronic shutter exposure messages all generate shutter sound jobs and share the same sound slot, audio and volume. Mechanical mode is no longer blocked by `ss_plan`; do not treat a zero return from the shutter key, focus callback or notification function as an exposure message. `worker/src/event_runtime.c` checks length, type and fields on 28 B messages, then deduplicates by slot, photo sequence number, member and ordinal; the 32-entry queue and 64-entry dedup cache are bounded, and jobs from old revisions/generations are not played.

The focus channel keeps the native prompt flow: the stock focus sound resource ID is 17, and electronic short sounds use independent resource 4. When a photo focuses both, they must not share one slot. The stock path is not redundantly queued by the AP when it can play directly; a fallback path replaces it only after passing the corresponding policy/resource contract.

Never pass a WAV file header directly to Sysnd, and do not treat the movie/video playback PCM interface as the stock short-prompt interface. The final `worker/src/convert.c` mixes PCM to mono, resamples to 24 kHz with a Q24 FIR, then encodes format-0 f0 blocks: every 31 samples use a 1 B block exponent plus 31 B quantized samples, padded at the end with a 64 B guard. Input, scratch and descriptor buffers must not overlap; conversion allocates no active DMA resources and uses no floating point/SIMD.

### Conversion result cache

The combined AP's `convert_tick` calls the original `csnd_pcm_f0_volume` to prepare playback data from each slot's saved WAV and volume; it then publishes along the original PCM copy and AP/CP transaction.

The current combined AP keeps the original WAV conversion entry through the [sound lifecycle layer](../../native/custom-sounds/lifecycle/README.md). After obtaining PREPARED it runs conversion, then publishes along COPY/COMMIT; daily playback reuses already-prepared in-memory audio. The persistent F0 cache wrapper is not in the current sound call path; base LUT compilation caching remains active.

## 5. AP/CP resource transaction and reboot recovery

The owner module starting at `0xBA5C80` in the CP file handles only the private protocol; original reply consumption, queue returns and the resource registry keep the original call contracts. Its BSS starts at `0x1564840`. Related short-sound original entries include playback `0xA55998`, configuration `0xA55926`, stop `0xA55F80` and callback `0x5DEB18`; all trampolines must preserve the overwritten original instruction and ARM/Thumb state.

Each sound slot uses three contiguous 51200 B native DMM units, for six leases across both slots. The execution order is:

```text
Request and verify six new CLAIM ACKs
→ BIND (handle/range/capacity/adjacency/uniqueness)
→ PREPARE (wait for native playback retirement; do not overwrite active data)
→ COPY (segmented transfer with length/CRC accounting)
→ COMMIT (verify generation, length, CRC, guard and cache cleanup)
→ POLICY/native Start → original reply consumption and natural retirement
```

A normal OFF→ON does not necessarily clear the numeric handles saved by the AP, while the CP pool may have been rebuilt. The key failure is that "the old number still exists" does not mean "it still belongs to the sound feature". `worker/src/resource.c::reclaim_eligible` treats only inert/wrong-capacity results with complete owner=0/phase=0, no valid old lease and all probes present as negative evidence for abandoning old references, then requests six new leases.

In particular, when a number has been reused by another resource with a different capacity, do not release, read, write or borrow that old number. The new CLAIM ACK and subsequent BIND are the basis for new ownership. Failures, BUSY and timeouts follow a bounded state machine and never fake success by clearing shared counters or shortening waits, which would reintroduce never-ending card writes and OFF/ON failure.

## 6. Volume consistency and stock fallback

`convert.c::csnd_pcm_f0_volume` uses the same digital gain for both slots: `volume_step/5` times the current baseline; 50% corresponds to 1× and 100% to 2×, with whole-segment peak control. An increased value does not make arbitrary recordings subjectively equally loud.

Stock focus and independent electronic sounds also pass through different CP volume consumers. `cp-gain/src/gain_scalar.S` selects a consistent scalar near the original consumer at `0x1905E4` only for authenticated private descriptors/cookies; it must not globally raise stock prompts, movie or video sound. New sampling/scalar code starts at `0xBA5000`, BSS at `0x1564900` and ends at `0x1564A84`; update the corresponding mapping and cold-start zero-fill upper bound accordingly. Writing a BSS variable without checking the original zero-fill loop fails on the next boot.

Mute takes priority over both kinds of playback. Switching between mechanical/electronic shutter no longer persistently turns off the sound switch; a manual user turn-off remains effective. The stock focus prompt, custom focus switch and "Default" follow the original mute and AF mode rules. Default fallback does not depend on custom resources initializing successfully.

## 7. Concrete changes for mechanical shutter, current menu and directory

The current file recipe, native `installed.elf` and the table below use the same modifications. Fixed-VA source inputs keep the original layout; the post-link operations in `build-plan.json` apply policy and directory changes after validating the complete original compiled sections, avoiding address shifts for other callers caused by shorter functions. Equivalent C source for the current policy can be produced with `tools/prepare_current_sound_sources.py`; when porting to another layout, relink and check all callers.

| Original AP VA | Change | Effect |
|---|---|---|
| `0x8F990F4` | Jump to `0x8F99100` | Shutter sound can also be enabled in valid mechanical/front-curtain modes |
| `0x8F99430` | Jump to `0x8F99498` | `ss_native_shutter_changed` preserves the switch and persistence generation |
| `0x8F996DC` | `NOP` | Exposure playback policy accepts mechanical/front-curtain/electronic modes |
| `0x8F928F0` | Pending-disable flag write value changed to zero | Shutter type notification no longer queues an automatic sound disable |
| `0x8F98228` | `b.ne` changed to `b.hi` | Menu confirmation accepts native mechanical 0/electronic 1 and still rejects unknown values |
| `0x8F93378` / `0x8F936CC` | Prefix copy length 25 → 31 | Both scan and read copy the complete new directory |
| `0x8F9338C` / `0x8F936DC` | Filename start 27 → 33 | The wildcard and selected WAV follow the new directory |
| `0x8F9339C` / `0x8F936F8` | NUL terminator position shifted in sync | Keep the string fully terminated |
| `0x8F9A18F` | `/PRIVATE/M4ROOT/GENERAL/SOUNDS/` | Use the original zero-filled space after the shared constant; do not enlarge sections or buffers |

Native `0x60A` value 0 is mechanical shutter (including front-curtain selection), and 1 is electronic shutter. The original getter, enum checks, mute rules and layout of the two sound slots remain. Existing internal enum names such as `SS_ELECTRONIC` are preserved as ABI; their current meaning is the shared shutter sound slot.

The text resources use `0x0200AB5C` as the shutter sound menu title and `0x0200AB61` as the audio import confirmation. Simplified Chinese is "自定义快门声", Traditional Chinese is "自訂快門聲", and other language banks use "Custom Shutter Sound". Shorten the corresponding text and zero-fill it in the 68 UXC files, preserving indexes, other text and file size. The full recipe and standalone resource repair emit the same target text; `verify-resources` uses the new title convention.

For an exact AP that already has the full sound feature, use the standalone tool to apply this set of code/directory changes:

```powershell
python -m a7m4.custom_sound_policy --input local/appFw.so --output output/appFw.sound-policy.so
```

See the [policy recipe](../../a7m4/profiles/custom-sound-policy.json) for the supported complete input/output SHA-256 values. This command outputs only the AP; title updates still require synchronizing all 68 resources. `a7m4.custom_sound apply` already includes the AP/resource changes in this section. When combined with LUT, follow the [AP component modification chain](../08-custom-lut/reference-layout.json) and preserve removal of the Off-page diagnostics entry and other features.

## 8. Focus/shutter bidirectional preemption and continuous shooting

The current combined layout uses the [handoff source](../../native/custom-sounds/handoff) and [exact CP recipe](../../a7m4/profiles/custom-sound-handoff.json). Both sounds use the same native channel; handoff must first stop the current playback and complete release before setting the next segment's resources and gain.

| CP entry/region | Role |
|---|---|
| `0x5DDC24` | PIN request entry; saves shutter requests before original arbitration |
| `0x5DEC74` | APP request entry; saves focus requests before the stock early-reject branch |
| `0x5DDD08` | Common begin entry; preserves the contract for other native callers |
| `0xBA55E0..0xBA5640` | Resident gate; enters new code only when the sound optional page is READY |
| `0x11EA10` / `0x11FB00` | Handoff logic and three entry wrappers, currently 1440 / 84 bytes |
| `0x1564A84..0x1564F98` | 1300-byte handoff state, zeroed using the original BODY; must not overwrite the Gamma fallback table starting at `0x1565000` |

A new Start for kind 4 or 17 cancels the earlier waiting request of either kind and settles it with the original E005 reply. If the current focus/shutter sound is still in Start, send a native Stop of the same type; if it has entered Stop, only wait for native actor, property callback and busy state release. The periodic callback on the original Sysnd thread then dispatches the latest request, keeping at most one pending playback request. With no new trigger, the final segment ends naturally; historical sounds are not replayed and no extra force-stop on key release is added.

APP, PIN and begin requests keep their respective entries. In particular, do not hook only the common begin: the original APP admission can return directly when another sound is active and never calls it. Deferred APP requests still call the original APP admission so the original method computes the mode and handles parameters. The low two bits of the object are used only to save the entry tag and are stripped before dispatch and cancellation.

`F57BAC` is the opcode: 1 is Start, 2 is Stop. The original consumption branch handles only 1; a Stop leftover after completion must not be treated as pending sound, or handoff would wait forever. Do not force handoff by clearing shared busy, overwriting active buffers or changing gain early.

```powershell
python tools/build_sound_handoff.py --arm-gcc C:/tools/arm/bin/arm-none-eabi-gcc.exe --output output/sound-handoff
python -m a7m4.custom_sound_handoff --input local/integrated/cpapp-b.bin --output output/cpapp-b.handoff.bin
```

The builder checks public source, section layout, compiled-section digests and unresolved symbols; the component tool checks the complete input, every original byte range, the output digest and the sound-page precheck CRC. This entry is only for the combined CP listed in the recipe; the base sound recipe and other layouts require separate porting and native lifecycle checks.

## 9. Startup resource handoff, reservation cancellation and shared gain

The current combination applies `a7m4.custom_sound_lifecycle` after the base handoff layer, modifying both AP and CP; see the [recipe](../../a7m4/profiles/custom-sound-lifecycle.json) for exact inputs and outputs. AP `resource_policy.c` retains existing resource leases when the temporary policy read fails, and cancels PREPARED content through the original OFF transaction; the policy gate for each actual playback continues to use the original call.

When PREPARE returns BUSY, AP `prepare_resource.c` sends the original async focus Stop even if that slot is still OFF; it retries only after the original pending count confirms completion. A native playback Stop is not the same as cancelling a PIN reservation. During resource preparation, CP cancels an idle kind-4 reservation (state 1, active 0, all four AudioIO actors 0) through the original cancel entry `0x5DF43E`, letting the original property and callback complete retirement.

The reservation entry `0x5DF3CE` is covered from check to publication by a shared reader; the PREPARE writer is mutually exclusive with it, preventing a second reservation publication after the check. The resident gate is at `0xBA58C0` and enters new logic only when the sound optional page is READY; when not READY it runs the stock function. An already-received Start keeps its resource lease during the original property callback so a later preparation action does not lose the completion path.

Repeated focus replay uses the original DMA Stop/Start to reset the first sample without re-setting the PCM and gain already in use. Gain reads reuse the same shared reader; an independent release decrements by one and preserves the outer reader; volume percentage is still applied by the original WAV converter. Native busy is never cleared, completion replies are never faked and active waveforms are never overwritten.

The AP extension uses `0x9049000` and `0x904A000`; the original `0x9030000` RX LOAD is extended within the existing reservation. CP handoff logic, the native received callback, busy check and shared reader use existing space in the sound optional page, with zero new BSS. `busy_reply.c` only attaches a status snapshot to PREPARE/BUSY replies without changing reply status; the marker covers bit 31, which must not be treated as an independent busy reason. Do not occupy the lens AF helper at `0xBA5718` or the Gamma table starting at `0x1565000`.

```powershell
python tools/build_sound_lifecycle.py --arm-gcc C:/tools/arm/bin/arm-none-eabi-gcc.exe --zig C:/tools/zig/zig.exe --output output/sound-lifecycle
python -m a7m4.custom_sound_lifecycle --component ap --input local/integrated/appFw.cached.so --output output/appFw.sound-lifecycle.so
python -m a7m4.custom_sound_lifecycle --component cp --input output/cpapp-b.handoff.bin --output output/cpapp-b.sound-lifecycle.bin
```

English: apply the AP/CP lifecycle layer after the base handoff. AP preparation retains existing leases through transient policy-read failures and waits for native Stop completion. An idle focus reservation is cancelled through the original PIN API, while a shared reader covers reservation admission through publication. Repeated focus restarts native DMA with the same immutable waveform and gain. Gain readers release their own share without clearing an outer reader. Saved WAV conversion remains active, persistent F0-result reuse is disabled, and base LUT caching is preserved. Custom sounds may take a few seconds to become active after power-on.

## 10. Safe reuse of request identifiers

`token_reuse.c` connects to the private request construction entry of the actual resource control. The original protocol has only one resource worker and sends each request once; the next request's READY state can be entered only after the original reply is consumed, message release completes and the dynamic queue drains.

The allocator reuses identifiers only in READY state with attempted equal to 0. Identifiers of timed-out but logically retired read-only QUERY requests stay permanently in the existing quarantine table, and later allocations always skip them; late replies continue to be recognized by the original consumption path and discarded. In-flight or uncertain transactions keep their identifiers and are never resent; the original queue, session, quarantine table and resource leases are not cleared.

This fixes the problem where after background requests reached the 16-bit identifier upper bound, the sound manager entered a global pause, both sound types failed together and switching back to AF could not recover. The normal MF playback policy remains: it suppresses focus prompts, and shutter sound continues to be controlled by exposure events.

| AP VA | Connection |
|---|---|
| `0x8FB5B84` | Private request construction entry jump |
| `0x904B000` | 212-byte identifier allocation and original-entry trampoline |
| `0x8FB5B88` | Runs the preserved original stack instruction and returns to the original function |

This layer uses the existing RX reservation, adds no BSS and does not modify the CP protocol. See the [component recipe](../../a7m4/profiles/custom-sound-lifecycle.json) and [combined layout](../08-custom-lut/reference-layout.json) for the complete AP output identity and LUT shared LOAD length. Build and apply with the Section 9 commands, generating components with the current public source and recipes together.

English: the allocator reuses identifiers only after the original ACK, free and queue-drain completion boundary. Timed-out read-only queries retain permanently excluded tokens, and late replies remain under the existing discard path. Pending and uncertain transactions retain their identity and are never resent. The AP-only change addresses both custom sounds entering a global pause when the private request counter reaches its boundary; it preserves the CP protocol and normal MF policy.

## 11. Hardware-safe async continuous-shooting shutter sound retrigger (mainline 6.03+)

The old synchronous continuous-shooting retrigger called `dma_stop(0)` (`0xa56c57`) and `dma_start(0)` (`0xa55d73 -> 0xa56bb2`) back to back in `restart_same_clip()`. While the hardware executes the `0xbf` stop command, it sets `0xf48a1c34` (command busy) and keeps `0xf48a1c1c` (running), causing the immediately following `0xa56bb2` to return error `2` (`0xa55d73` returns `0x1003`). It is forced to fall back through `retire_pair()` to native Stop and property teardown (about 110–150 ms of silence), swallowing about half of electronic/mechanical continuous shutter sounds.

The new implementation uses a two-phase async in-lease retrigger and extends the AP silence tail (source in [native/custom-sounds/burst/async/](../../native/custom-sounds/burst/async/README.md)):

| Side | Address / range | Role |
|---|---|---|
| CP | `0x00A55A48` | Native audio poll jump `b.w audio_poll_gate` (original instruction `00f000b8`) |
| CP | `0x00BA52E8..0x00BA5300` | 24 B resident gate `.pollgate` (checks `0x1565f08 == 1`; on `bad_sound` falls back directly to `0x00A55A4C`) |
| CP | `0x01045B00..0x01046000` | `.shutter_ext` (`sound_audio_poll_hook` / `begin_in_lease_rewind` / `issue_dma_start_in_lease` / `sound_handoff_tick`, at the tail of the CP extended boot mapping page, isolated from `cp_ext .text 0x010457A0..0x01045B00`) |
| CP | `0x0011EA10..0x0011F000` / `0x00BA51EC` | Sound-page core handoff code and recomputed sound-page CRC (`~crc32(0x11e000..0x120000)`) |
| CP | `0x01564A84..0x01564FA8` | 16 B async replay state appended to the existing sound BSS tail (`RW_IDLE/RW_STOPPING/RW_DEFERRED/RW_POST_START`) |
| AP | `0x09048E00..0x09049000` | `pad_shutter` (called from `0x08FB31F4`, ASLR-safe): zero-pads shutter sounds in slot 0 of `<= 310` blocks (about 400 ms) to `349` blocks (`11168 B` / `450.79 ms @ 24 kHz`); passes slot 1 focus sounds through |

English: replaces synchronous `dma_stop(0) + dma_start(0)` with an async poll-driven in-lease DMA rewind hooked at `0x00A55A48 -> audio_poll_gate (0x00BA52E8) -> sound_audio_poll_hook (0x01045B00)` while preserving the `0x01565F08 == 1` `bad_sound` CRC gate (`0x00BA51EC`), plus extends AP `pad_shutter` (`0x09048E00`) to `450.79 ms` (`11168 B`) for shutter clips up to ~400 ms. Verified in hardware-busy Unicorn emulation and confirmed on an ILCE-7M4 camera.

## Recipe review method and verification limits

`a7m4/custom_sound.py` first computes the full SHA-256 of each input, rebuilds COPY/ADD operations, and verifies the complete output SHA-256. The new output directory is created only after all file prechecks pass. `tools/build_custom_sound_native.py` builds six ELFs from public source, checking defined symbols, each allocated section's address/length and source compilation digests; after applying the listed post-link micro-patches it verifies the final installed-section digests.

The few post-link differences between runtime and the CP owner are listed separately under `post_link_ops` in `build-plan.json`; do not ignore them by substituting earlier C source for the current installed sections. The full image recipe also includes menu metadata, relocation tables, native message trampolines and language banks; it is not a simple concatenation of six ELFs.

Evidence → conclusion → usage path: the public source manifest/module verification and 71 complete file digests prove this recipe reproduces the sound implementation in the listed reference layout; C/Python tests prove the covered parsing, policy, persistence rejection and output protection behavior; on-camera listening/reboot feedback belongs to existing single-device testing. A new address layout or recomposition with other patches still requires fresh AP/CP original-instruction verification, full-package checks and hardware acceptance.
