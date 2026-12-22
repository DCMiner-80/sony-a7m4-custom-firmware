# Fast SD-Card Scan for Custom LUTs

The import list first enumerates JSON candidates by file name. After you select and confirm one, the camera re-reads that file, checks the 128 KiB limit and parses the JSON. Invalid or oversized files can appear in the list and fail when you confirm the import.

The fast scan replaces per-file parsing with filename registration and zeroes the scan record's metadata. The confirmation path keeps the actual read and parse and removes the earlier comparison against the scan record's size and metadata. The three rewrite sites are in `patches/fast_scan.json` and `patches/import_relax.json`.

The SD import list uses left/right keys to change pages and up/down keys to select a file on the current page. Each batch reads 16 candidates, the import directory holds at most 256 entries, and the camera has 16 custom slots. The import directory is `PRIVATE/M4ROOT/GENERAL/LUT/`.
