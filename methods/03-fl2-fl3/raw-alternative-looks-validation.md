# RAW alternative-look validation

## Maintainer report

On 2026-11-11 the maintainer reported that Edit recognizes FL2 and FL3 after testing the delivered implementation. This record is associated with CP component `5ec4dee8e126ed54ff476b349e4d76318c98d3cc2f0ac9a5583ec98155b93fc4`. It confirms recognition of the camera-written alternatives. This feedback does not separately establish JPEG export, pixel-level colour agreement or every RAW-format/burst combination; no new original ARW was supplied for independent byte inspection in this confirmation.

## Native offline scope

Native replay covered construction, pointer linking, headers, common fields, gamma/backend/vtable, WB and SG export descriptors. The original ten groups of valid fields and the main SR2 stayed unchanged except for `74C0`; the twelve new groups each have 114 tags, with pointers and payloads within their respective strides and the gap before the next structure preserved. The original `A0FCA0` binding also verified the correspondence between the task+`20` processing view and the actual RAW root/child fields.

The added looks' 105 A1 matrix/coefficient values, three CC1 fields, 128 gamma points and C/D scale controls matched the corresponding reference values. The 104 common fields matched Standard under the supplied synthetic processing state. This runtime comparison is not complete lighting or rendering acceptance. The sole native-call substitute supplied the two-byte Backup value `3C0376=1C00`; colour, gamma, IFD and layout code executed as original instructions. The processing state is an explicit synthetic fixture. Full-package checks covered block checksums, partition CRCs, plaintext comparison and signing; complete binaries and private fixtures remain outside the publication.
