# Editing, preservation, and version conversion

Derived from `specs/id3v2.4.0-changes.txt`, `specs/id3v2.4.0-structure.txt`, `specs/id3v2.4.0-frames.txt`, and `specs/id3v2.3.0.txt`.

## First principle

The official changes document explicitly says it "does not claim to be complete nor correct" and outlines only the more important differences. Treat it as the authority for **documented** differences, not as a complete conversion algorithm. — ID3v2.4.0 Changes, Status of this document and Abstract.

The specs do not define "automatically upgrade this tag on write". Version choice is a product decision. When editing an existing tag, do not silently change its major version.

## Documented structure differences

- v2.4 improves tag location and merge rules; reverse search is improved by the footer; the footer flag does not change the size field. — ID3v2.4.0 Changes §3; ID3v2.4.0 Main Structure §3.1, §3.4, §5.
- The extended header was rewritten and cannot produce false synchronisations; restrictions can be signalled for thinner clients. — ID3v2.4.0 Changes §3; ID3v2.4.0 Main Structure §3.2.
- Unsynchronisation moved from tag level to frame level; the tag-header flag now means all frames are unsynchronised. Whole-tag resynchronisation based on that flag may corrupt the tag. — ID3v2.4.0 Changes §3; ID3v2.4.0 Main Structure §6.1.
- v2.4 adds UTF-16BE (`$02`) and UTF-8 (`$03`) as valid encodings. — ID3v2.4.0 Changes §3; ID3v2.4.0 Main Structure §4.

## Documented frame replacements

| v2.3 frame | v2.4 replacement | Citation |
|---|---|---|
| `EQUA` | `EQU2` | ID3v2.4.0 Changes §4 |
| `IPLS` | `TMCL` + `TIPL` | ID3v2.4.0 Changes §4 |
| `RVAD` | `RVA2` | ID3v2.4.0 Changes §4 |
| `TDAT` | `TDRC` | ID3v2.4.0 Changes §4 |
| `TIME` | `TDRC` | ID3v2.4.0 Changes §4 |
| `TORY` | `TDOR` | ID3v2.4.0 Changes §4 |
| `TRDA` | `TDRC` | ID3v2.4.0 Changes §4 |
| `TYER` | `TDRC` | ID3v2.4.0 Changes §4 |
| `TSIZ` | None — completely deprecated | ID3v2.4.0 Changes §4 |

New in v2.4, with no v2.3 equivalent listed: `ASPI`, `EQU2`, `RVA2`, `SEEK`, `SIGN`, `TDEN`, `TDOR`, `TDRC`, `TDRL`, `TDTG`, `TIPL`, `TMCL`, `TMOO`, `TPRO`, `TSOA`, `TSOP`, `TSOT`, `TSST`. — ID3v2.4.0 Changes §5.

Rules for conversion:

- A named replacement is not automatically a lossless byte mapping. `IPLS` → `TMCL` + `TIPL` and the v2.3 date fields → `TDRC` need explicit decisions when multiple source fields or free text are involved.
- `TSIZ` and all v2.4-only frames must be reported as losses when converting to v2.3. Do not silently drop them.
- Reverse conversions must use the same documented pairs only. Do not invent targets for frames absent from the changes document.
- Frame headers must be rebuilt for the target version: v2.3 uses normal 4-byte frame sizes and `%abc00000 %ijk00000`; v2.4 uses synchsafe frame sizes and `%0abc0000 %0h00kmnp`. Never copy flag bit positions between versions. — ID3v2.3.0 §ID3v2 frame overview, §Frame header flags; ID3v2.4.0 Main Structure §4, §4.1.

## Field-level changes that affect writes

- Encodings: converting v2.4 `$02`/`$03` text to v2.3 requires re-encoding into `$00` or `$01`; v2.3 has no UTF-8 or UTF-16BE encoding byte. — ID3v2.3.0 §ID3v2 frame overview; ID3v2.4.0 Main Structure §4.
- Multi-value text: v2.4 uses null-separated string lists; v2.3 uses `/` only in frames that explicitly instruct it: `TCOM`, `TEXT`, `TOLY`, `TOPE`, `TPE1`. — ID3v2.4.0 Native Frames §4.2; ID3v2.3.0 §4.2.1, §4.2.2.
- Genre: v2.3 `TCON` uses `(21)`, `(4)Eurodisco`, `((`, and `(RX)`/`(CR)`; v2.4 uses plain strings such as `"21" $00 "Eurodisco" $00` and bare `RX`/`CR`. — ID3v2.3.0 §4.2.1 (TCON); ID3v2.4.0 Native Frames §4.2.3 (TCON).
- `USER`: one per tag in v2.3; one per language in v2.4. — ID3v2.3.0 §4.23; ID3v2.4.0 Native Frames §4.22.
- `APIC` description: maximum 64 characters in v2.3; no explicit maximum in v2.4 text. — ID3v2.3.0 §4.15; ID3v2.4.0 Native Frames §4.14.
- Dates: v2.4 precise UTC timestamps cannot always be represented by v2.3 `TYER`/`TDAT`/`TIME`. Report precision loss instead of guessing.

## Preserving frames while editing

- Unknown frames with tag-alter preservation `0` should be preserved when the tag changes; with `1` they should be discarded. The rule applies even to padding changes and frame reordering. — ID3v2.4.0 Main Structure §4.1.1; ID3v2.3.0 §Frame header flags.
- Unknown status flags mean the frame must not be changed without clearing that bit. Read-only frames should not be changed without understanding why the bit is set and compensating. — ID3v2.4.0 Main Structure §4.1; §4.1.1.
- Unknown extended-header flags must be unset and their data removed when the tag is modified. — ID3v2.4.0 Main Structure §3.2.
- Compression requires a Data Length Indicator in v2.4; unsynchronisation is reversed before decryption/decompression. Do not guess extra-field layout. — ID3v2.4.0 Main Structure §4.1.2, §6.1.
- Write padding only after the final frame, using `$00`; v2.4 forbids padding with a footer. If the last frame byte is `$FF` with no padding/footer, add padding, add a footer, or unsynchronise the frame and append `$00`. — ID3v2.4.0 Main Structure §3.3, §6.1; ID3v2.3.0 intro, §The unsynchronisation scheme.
- A newly found tag supersedes an older one unless the update flag is set in the extended header. — ID3v2.4.0 Main Structure §3.2, §5.

## Pre-write validation checklist

Before writing, confirm each applicable item against the cited section:

1. Correct version-specific header, flags, and size encoding. — `structure.md` §Tag header, §Frame size and flags.
2. Frame IDs use `A-Z`/`0-9`; experimental IDs are preserved, not invented. — ID3v2.4.0 Main Structure §4.
3. Encoding byte is legal for the tag version and matches the payload terminators. — ID3v2.3.0 §ID3v2 frame overview; ID3v2.4.0 Main Structure §4.
4. Every uniqueness rule in `frames.md` holds, including `(language, descriptor)`, description, owner identifier, and APIC type `$01`/`$02` rules.
5. Numeric, URL, timestamp, genre, and language fields follow their exact frame definitions. — `frames.md`.
6. APIC MIME type, picture type, and descriptor are consistent; linked images use `-->` plus a complete URL. — ID3v2.4.0 Native Frames §4.14.
7. Unknown/read-only/encrypted frames are handled according to their flags or reported as unsupported. — ID3v2.4.0 Main Structure §4.1.
8. Any version conversion uses only documented replacements and produces an explicit loss report. — ID3v2.4.0 Changes §4, §5.

## Completion criterion

No undocumented frame, flag, encoding, or conversion rule has been invented; every dropped or transformed frame is named in a loss report; and the written structure matches the target version's own spec, not the other version's rules.
