# Picture Profile and Custom LUT title icons

[Menu UI component](README.md) · [Exact components and language banks](title-icons.json) · [Subsequent runtime cleanup](../../methods/08-custom-lut/RUNTIME-CLEANUP.md)

The Picture Profile menu row and selector heading share an alternate caption. The stock `0x0200A48F` string contains the camera glyph `U+E662`. The existing combined AP points the alternate caption at plain text `0x0200A9B2`. Restoring the original string reference lets both titles use the same glyph.

| Item | Change |
| --- | --- |
| AP VA | `0x5914980` |
| AP file offset | `93342080`, converted through the original ELF `PT_LOAD` |
| Original little-endian u32 | `0x0200A9B2`, bytes `b2a90002` |
| New little-endian u32 | `0x0200A48F`, bytes `8fa40002` |
| AP input SHA-256 | `a09d023c1464b35e01bfbfc12b66d418731cf752e1c85b152496ba459203cd65` |
| AP output SHA-256 | `5f559e84f5e43be45116455b366faf97a9bb846e881db7bc924882f87857a1b1` |

The Custom LUT title is `0x0200AB75`. In the 68 language/orientation banks, add the same `U+E662` prefix to that record's existing text and use the stock glyph rendering.

## String container modification

1. Locate the start and end positions of the `0x0200AB75` string through the UXC index; record them as `start` and `end`, where `end` includes the trailing NUL.
2. Insert UTF-8 `EE 99 A2` at `start`, copy the original text and trailing NUL, then append one zero byte for 4-byte alignment. Each bank grows by four bytes.
3. In the existing u16 word-offset index, increment the word offset by one for valid records whose target position is greater than `start`. Keep `0xFFFF` empty entries, and the adjusted valid word offsets must be below `0xFFFF`.
4. Re-parse all records and verify the original ID set and every text. The title record should equal the glyph plus the original text. Verify the full SHA-256 of each bank against the manifest.
5. Write the AP and all language banks back to the corresponding filesystem together, recompute partition checksums and container signatures, and then continue component integration.

`title-icons.json` lists the 68 banks' file paths, lengths and before/after SHA-256 values. The total string increase is 272 bytes. The change reuses the existing glyph and title rendering logic.

Native menu/selector queries and all resource parsing were checked offline. The slim combined build inherits this fix, and the maintainer reported that the combined firmware runs normally.

## English

The Picture Profile menu row and selector heading share an alternate caption. Restore the four-byte AP reference at VA `0x5914980` from plain-text ID `0x0200A9B2` to the stock glyph-prefixed ID `0x0200A48F`.

For Custom LUTs, prefix title ID `0x0200AB75` with `U+E662` in all 68 language/orientation banks. Insert the three UTF-8 bytes `EE 99 A2` before the existing text and one padding byte after its NUL terminator. Each bank grows by four bytes. Increment valid word offsets for records located after the insertion by one, keeping each below `0xFFFF`. Reparse the resource and verify every record and full output identity.

The manifest lists the exact AP transition and all language-bank identities. Integrate these resources with the AP caption change before applying runtime cleanup. Native caption queries and resource parsing were checked offline, and the maintainer reported normal operation of the subsequent integrated firmware.
