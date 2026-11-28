# Frame payloads and field rules

Derived from `specs/id3v2.4.0-frames.txt` and `specs/id3v2.3.0.txt`. Open the cited section before writing a frame payload.

## Encoding and termination

| Version | Byte | Encoding | Terminator |
|---|---|---|---|
| v2.3, v2.4 | `$00` | ISO-8859-1 | `$00` |
| v2.3 | `$01` | UCS-2 (16-bit Unicode 2.0) with BOM | `$00 00` |
| v2.4 | `$01` | UTF-16 with BOM; all strings in one frame share byte order | `$00 00` |
| v2.4 only | `$02` | UTF-16BE without BOM | `$00 00` |
| v2.4 only | `$03` | UTF-8 | `$00` |

— ID3v2.3.0 §ID3v2 frame overview; ID3v2.4.0 Main Structure §4; ID3v2.4.0 Changes §3.

- An empty `$01` string may be BOM + `$00 00`. — ID3v2.3.0 §ID3v2 frame overview; ID3v2.4.0 Main Structure §4.
- ISO-8859-1 strings use range `$20`–`$FF`; newline is allowed only where a frame says `<full text string>` and is `$0A`. Otherwise newline is forbidden. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.
- Numeric strings and URLs are ISO-8859-1. W-frames have no encoding byte; `WXXX` explicitly keeps its URL in ISO-8859-1. — ID3v2.4.0 Main Structure §4; ID3v2.4.0 Native Frames §4.3, §4.3.2; ID3v2.3.0 §ID3v2 frame overview, §4.3.2.
- Cyrillic, CJK, and other non-Latin text cannot be correctly written with `$00`. Use an allowed Unicode encoding for the tag version. — Derived from the encoding tables above.

## Text information frames (`T***`)

- There may be only one text information frame of each kind per tag. All text frame IDs begin with `T`; `TXXX` is the explicit exception to the single-frame rule. — ID3v2.4.0 Native Frames §4.2; ID3v2.3.0 §Text information frames.
- v2.4 text frames support multiple strings as a null-separated list, where null is the terminator for the chosen encoding. — ID3v2.4.0 Native Frames §4.2.
- v2.3 stores one string per text frame. Specific frames instruct `/` separators for multiple names: `TCOM`, `TEXT`, `TOLY`, `TOPE`, `TPE1`. — ID3v2.3.0 §4.2.1, §4.2.2.
- `TXXX`: description is a terminated string according to the encoding byte, followed by the value. Multiple `TXXX` allowed, but only one per description. — ID3v2.4.0 Native Frames §4.2.6; ID3v2.3.0 §4.2.2.

Common value formats:

| Frame | Rule | Citation |
|---|---|---|
| `TRCK` | Numeric string; may be `number/total`, e.g. `4/9` | ID3v2.4.0 Native Frames §4.2.1; ID3v2.3.0 §4.2.1 |
| `TPOS` | Numeric string; may be `part/total`, e.g. `1/2` | ID3v2.4.0 Native Frames §4.2.1; ID3v2.3.0 §4.2.1 |
| `TBPM` | Integer as numeric string | ID3v2.4.0 Native Frames §4.2.3; ID3v2.3.0 §4.2.1 |
| `TLEN`, `TDLY` | Milliseconds as numeric string | ID3v2.4.0 Native Frames §4.2.3; ID3v2.3.0 §4.2.1 |
| `TKEY` | Maximum 3 characters; keys such as `Dbm`, `o` | ID3v2.4.0 Native Frames §4.2.3 |
| `TSRC` | 12-character ISRC | ID3v2.4.0 Native Frames §4.2.1; ID3v2.3.0 §4.2.1 |
| `TCOP` | Must begin with a 4-digit year and a space | ID3v2.3.0 §4.2.1 |
| `TLAN` | ISO-639-2 three-letter codes; v2.4 uses the null-separated list | ID3v2.4.0 Native Frames §4.2.3; ID3v2.3.0 §4.2.1 |

### Dates

- v2.4 uses `TDRC`, `TDOR`, `TDEN`, `TDRL`, `TDTG`, etc. with UTC timestamps: `yyyy`, `yyyy-MM`, `yyyy-MM-dd`, `yyyy-MM-ddTHH`, `yyyy-MM-ddTHH:mm`, `yyyy-MM-ddTHH:mm:ss`. — ID3v2.4.0 Main Structure §4; ID3v2.4.0 Native Frames §4.2.5.
- v2.3 uses `TYER` (`YYYY`), `TDAT` (`DDMM`), `TIME` (`HHMM`), `TRDA` (free text complement), and `TORY` (same format as `TYER`). — ID3v2.3.0 §4.2.1.
- Do not invent a mapping between precise v2.4 timestamps and the coarser v2.3 fields; see `conversion-and-editing.md`.

### Genre (`TCON`)

- v2.3: numeric ID3v1 genre references in parentheses, optionally followed by refinement, e.g. `(21)`, `(4)Eurodisco`, `(51)(39)`. A refinement beginning with `(` is escaped as `((`. Keywords `RX` (remix) and `CR` (cover) use the same syntax. Genres `0`–`79` are defined in the spec appendix; `80`–`125` are marked there as Winamp extensions. — ID3v2.3.0 §4.2.1 (TCON), Appendix A.
- v2.4: a string; ID3v1 numeric strings and/or free text may be used, e.g. `"21" $00 "Eurodisco" $00`. Keywords are bare `RX` and `CR`. — ID3v2.4.0 Native Frames §4.2.3 (TCON).

## URL frames (`W***`)

- There may be only one URL link frame of each kind per tag, except where the frame description says otherwise. — ID3v2.4.0 Native Frames §4.3; ID3v2.3.0 §4.3.
- `WCOM` and `WOAR` may occur multiple times, but not with identical content. — ID3v2.4.0 Native Frames §4.3.1; ID3v2.3.0 §4.3.1.
- `WXXX`: terminated description according to encoding byte, then URL always in ISO-8859-1. Multiple allowed, but only one per description. — ID3v2.4.0 Native Frames §4.3.2; ID3v2.3.0 §4.3.2.
- URLs may be relative. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.

## Localized text frames

`COMM`, `USLT`, `SYLT`, and `USER` contain a three-byte ISO-639-2 language field. Use lower case; unknown language is `"XXX"`. — ID3v2.4.0 Main Structure §4; ID3v2.4.0 Native Frames §4.8, §4.9, §4.10, §4.22.

| Frame | Layout | Uniqueness | Newlines |
|---|---|---|---|
| `USLT` | encoding, language, content descriptor, lyrics/text | one per `(language, content descriptor)` | allowed in text |
| `COMM` | encoding, language, short content descriptor, actual text | one per `(language, content descriptor)` | allowed in comment text |
| `SYLT` | encoding, language, timestamp format, content type, descriptor, timed syllables | one per `(language, content descriptor)` | allowed; mandatory after entries for content types `$03`–`$04` |
| `USER` | encoding, language, actual text | v2.4: one per language; v2.3: one per tag | allowed |

— ID3v2.4.0 Native Frames §4.8, §4.9, §4.10, §4.22; ID3v2.3.0 §4.9, §4.10, §4.11, §4.23.

- A missing descriptor is encoded as the terminator only (`$00` or `$00 00`). — ID3v2.4.0 Native Frames §4.8, §4.9; ID3v2.3.0 §4.9.
- T-frames do not have language variants in the standard. Multiple `TIT2` frames, for example, are not a localization mechanism: there may be only one text frame of each kind. — ID3v2.4.0 Native Frames §4.2; ID3v2.3.0 §Text information frames.

## Attached pictures (`APIC`)

```
Text encoding     $xx
MIME type         <ISO-8859-1 text string> $00
Picture type      $xx
Description       <text string according to encoding> $00 (00)
Picture data      <binary data>
```

— ID3v2.4.0 Native Frames §4.14; ID3v2.3.0 §4.15.

- `image/png` and `image/jpeg` are recommended for interoperability. If the `image/` prefix is omitted, it is implied. — ID3v2.4.0 Native Frames §4.14; ID3v2.3.0 §4.15.
- Multiple APIC frames are allowed, but only one per content descriptor. Only one picture may use picture type `$01`, and only one may use `$02`. — ID3v2.4.0 Native Frames §4.14; ID3v2.3.0 §4.15.
- A linked image uses MIME type `-->` and a complete URL instead of picture data; the spec says to use this sparingly because files can be separated. — ID3v2.4.0 Native Frames §4.14; ID3v2.3.0 §4.15.
- v2.3 limits the description to 64 characters; v2.4 text gives no explicit maximum. — ID3v2.3.0 §4.15; ID3v2.4.0 Native Frames §4.14.
- Picture types: `$00` other, `$01` 32×32 file icon (PNG only), `$02` other file icon, `$03` front cover, `$04` back cover, `$05` leaflet page, `$06` media/label, `$07` lead artist, `$08` artist, `$09` conductor, `$0A` orchestra, `$0B` composer, `$0C` lyricist, `$0D` recording location, `$0E` during recording, `$0F` during performance, `$10` video capture, `$11` bright coloured fish, `$12` illustration, `$13` artist logotype, `$14` publisher/studio logotype. — ID3v2.4.0 Native Frames §4.14; ID3v2.3.0 §4.15.

## Other uniqueness rules

| Frame | Constraint | Citation |
|---|---|---|
| `UFID` | Owner identifier must be non-empty; identifier up to 64 bytes; multiple allowed, one per owner identifier | ID3v2.4.0 Native Frames §4.1; ID3v2.3.0 §4.1 |
| `GEOB` | Multiple allowed, one per content descriptor; MIME type always ISO-8859-1 | ID3v2.4.0 Native Frames §4.15; ID3v2.3.0 §4.16 |
| `RVA2` | Multiple allowed, one per identification string | ID3v2.4.0 Native Frames §4.11 |
| `EQU2` | Multiple allowed, one per identification string | ID3v2.4.0 Native Frames §4.12 |
| `PRIV` | Multiple allowed, but only with different contents | ID3v2.4.0 Native Frames §4.27; ID3v2.3.0 §4.28 |
| `OWNE` | One per tag | ID3v2.4.0 Native Frames §4.23; ID3v2.3.0 §4.24 |

## Unsupported-by-default areas

The following are real spec/addendum features, but they are not covered by simple text/cover tooling. Read their exact sections before touching them: `SYLT`, `POPM`, `PCNT`, `UFID`, `PRIV`, `GEOB`, `CHAP`, `CTOC`, `ATXT`. CHAP/CTOC and ATXT come from official addenda, not from the main v2.3/v2.4 documents. — `specs/id3v2-chapters-1.0.txt`; `specs/id3v2-accessibility-1.0.txt`; ID3 Developer Information index.
