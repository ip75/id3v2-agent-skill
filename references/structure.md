# Tag and frame structure

Derived from `specs/id3v2.4.0-structure.txt`, `specs/id3v2.3.0.txt`, and `specs/id3v2.4.0-changes.txt`. Open the cited section when a byte matters.

## Byte and bit order

- Bit order is most significant bit first (MSB). Multibyte numbers are big-endian: `$12345678` is encoded `$12 34 56 78`. — ID3v2.4.0 Main Structure §3; ID3v2.3.0 intro.
- Terminology: a *tag* is header + optional extended header + frames + optional padding + optional footer; a *frame* is a 10-byte header plus fields; a *numeric string* contains only `0123456789`. — ID3v2.4.0 Main Structure §2, §3.

## Tag header

| Field | ID3v2.3.0 | ID3v2.4.0 |
|---|---|---|
| Identifier | `"ID3"` | `"ID3"` |
| Version | `$03 00` | `$04 00` |
| Flags | `%abc00000` | `%abcd0000` |
| Size | 4 synchsafe bytes (`4 * %0xxxxxxx`) | 4 synchsafe bytes (`4 * %0xxxxxxx`) |

- `a` = unsynchronisation, `b` = extended header, `c` = experimental indicator. All other bits must be cleared. — ID3v2.4.0 Main Structure §3.1; ID3v2.3.0 §ID3v2 header.
- v2.4 adds `d` = footer present (bit 4). — ID3v2.4.0 Main Structure §3.1.
- Detection pattern: `$49 44 33 yy yy xx zz zz zz zz`, where `yy < $FF` and `zz < $80`; version and revision are never `$FF`. — ID3v2.4.0 Main Structure §3.1; ID3v2.3.0 §ID3v2 header.
- An implementation should ignore a tag whose major version is newer than it supports instead of parsing it with older rules. — ID3v2.4.0 Main Structure §3.1; ID3v2.3.0 §ID3v2 header.

### Tag size

- Synchsafe 32-bit integer: 28 usable bits, maximum 256 MB. — ID3v2.4.0 Main Structure §3.1, §6.2; ID3v2.3.0 §ID3v2 header.
- v2.3: size of complete tag **after unsynchronisation**, including padding and extended header, excluding the 10-byte header (`total - 10`). A 257-byte tag is `$00 00 02 01`. — ID3v2.3.0 §ID3v2 header.
- v2.4: sum of extended header + padding + frames **after unsynchronisation**; excludes header and footer (`total - 20` with footer, otherwise `total - 10`). — ID3v2.4.0 Main Structure §3.1.
- Synchsafe example: 255 (`%11111111`) becomes 383 (`%00000001 01111111`) as a 16-bit synchsafe integer. — ID3v2.4.0 Main Structure §6.2.

## Extended header

### v2.3

```
Extended header size   $xx xx xx xx   ; normal integer, currently 6 or 10, excludes itself
Extended Flags         $xx xx         ; %x0000000 00000000
Size of padding        $xx xx xx xx
[Total frame CRC       $xx xx xx xx]  ; only when flag x is set
```

- CRC is calculated before unsynchronisation on frames only. — ID3v2.3.0 §ID3v2 extended header.
- The extended header is subject to unsynchronisation. — ID3v2.3.0 §ID3v2 extended header.

### v2.4

```
Extended header size  4 * %0xxxxxxx   ; synchsafe, whole extended header, min 6 bytes
Number of flag bytes  $01
Extended Flags        %0bcd0000
```

- `b` = tag is an update (no data); `c` = CRC-32 present (5-byte synchsafe value); `d` = tag restrictions (`%ppqrrstt`, 1 byte). — ID3v2.4.0 Main Structure §3.2.
- Each set flag has a length byte (`$00`–`$7f`) followed by its data; data appears in flag order. Unknown flags must be unset and their data removed when the tag is modified. — ID3v2.4.0 Main Structure §3.2.
- CRC covers data between header and footer, excluding the extended header but including padding. — ID3v2.4.0 Main Structure §3.2.
- Restrictions limit tag size, text encodings, string length, image encoding, and image size; they describe how the tag was restricted, not how it is decoded. — ID3v2.4.0 Main Structure §3.2.

## Padding and footer

- Padding bytes are `$00` and occur only after the final frame. Its purpose is to allow later edits without rewriting the file. — ID3v2.4.0 Main Structure §3.3; ID3v2.3.0 intro.
- v2.4 forbids padding between frames, between header and frames, and whenever a footer is present. — ID3v2.4.0 Main Structure §3.3.
- v2.4 footer is a header copy with identifier `"3DI"`; it is required for a tag appended after the audio. The tag size does not include the footer. — ID3v2.4.0 Main Structure §3.4.
- Padding and footer are mutually exclusive in v2.4. — ID3v2.4.0 Main Structure §3, §3.3.

## Frame container

Every frame has a 10-byte header:

```
Frame ID  4 bytes
Size      4 bytes
Flags     2 bytes
```

- Frame IDs use only `A-Z` and `0-9`. IDs beginning with `X`, `Y`, or `Z` are experimental. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.
- A tag must contain at least one frame; a frame must be at least 1 byte excluding its header. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.
- No fixed frame order is required, though significant frames are commonly placed first. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.
- If a frame is longer than its definition allows, the extra fields indicate later additions; the tag revision byte reflects this. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.

### Frame size and flags

| Aspect | ID3v2.3.0 | ID3v2.4.0 |
|---|---|---|
| Size encoding | 4-byte normal big-endian integer | 4-byte synchsafe integer |
| Size meaning | Frame data length excluding 10-byte header | Final frame data length after encryption, compression, unsynchronisation; excludes 10-byte header |
| Flag bytes | `%abc00000 %ijk00000` | `%0abc0000 %0h00kmnp` |

— ID3v2.3.0 §ID3v2 frame overview, §Frame header flags; ID3v2.4.0 Main Structure §4, §4.1.

Status flags (first byte):

- `a` tag-alter preservation: `0` preserve unknown frame when tag changes, `1` discard it. Applies even to padding changes or frame reordering.
- `b` file-alter preservation: `0` preserve when non-tag file data changes, `1` discard.
- `c` read-only: changing content may break something; clear the bit only with proper compensation.
- An unknown status flag means the frame must not be changed without clearing that bit.

— ID3v2.4.0 Main Structure §4.1.1; ID3v2.3.0 §Frame header flags.

Format flags (second byte):

- v2.3: `i` compression, `j` encryption, `k` grouping identity. — ID3v2.3.0 §Frame header flags.
- v2.4: `h` grouping identity, `k` compression, `m` encryption, `n` unsynchronisation, `p` data length indicator. — ID3v2.4.0 Main Structure §4.1.2.
- Extra fields are inserted after the frame header and before frame data in flag order; compression requires a Data Length Indicator. The spec's example places the four-byte decompressed-size/DLI field before the encryption-method byte. Read §4.1 and §4.1.2 verbatim before implementing these combinations. — ID3v2.4.0 Main Structure §4.1, §4.1.2; ID3v2.3.0 §Frame header flags.
- An unknown format flag usually means the frame cannot be read. — ID3v2.4.0 Main Structure §4.1; ID3v2.3.0 §Frame header flags.

## Unsynchronisation

- Purpose: avoid false MPEG sync patterns in the tag. Pattern `%11111111 111xxxxx` becomes `%11111111 00000000 111xxxxx`; consequently every `$FF 00` becomes `$FF 00 00`. — ID3v2.4.0 Main Structure §6.1; ID3v2.3.0 §The unsynchronisation scheme.
- v2.3: applied at tag level; the tag-header flag indicates usage, and the tag size is measured after unsynchronisation. — ID3v2.3.0 §The unsynchronisation scheme, §ID3v2 header.
- v2.4: applied at frame level with flag `n`; the tag-header flag is set only if all frames were unsynchronised and must not be set if any frame is not. Whole-tag resynchronisation when the header flag is set may corrupt the tag. — ID3v2.4.0 Main Structure §6.1; ID3v2.4.0 Changes §3.
- When compression or encryption is used, unsynchronisation is applied afterwards; when decoding, reverse unsynchronisation first, then decrypt/decompress. — ID3v2.4.0 Main Structure §6.1; ID3v2.3.0 §The unsynchronisation scheme.
- If the last frame byte is `$FF` and there is no padding or footer, add padding, add a footer, or unsynchronise the frame and append `$00`. — ID3v2.4.0 Main Structure §6.1; ID3v2.3.0 §The unsynchronisation scheme.

## Tag location

- Default is a tag prepended to the audio. v2.4 also defines an appended tag or a prepend/append combination. — ID3v2.4.0 Main Structure §5.
- An appended v2.4 tag requires a footer and should come before tags from other tagging systems. — ID3v2.4.0 Main Structure §3.4, §5.
- Suggested search order: look for a prepended tag; use `SEEK` if found; scan from the back for a footer. — ID3v2.4.0 Main Structure §5.
- A newly found tag supersedes an older one unless the update flag is set in the extended header. — ID3v2.4.0 Main Structure §3.2, §5.

## General string rules in the container

- Unless a frame defines otherwise, strings, numeric strings, and URLs are ISO-8859-1 in range `$20`–`$FF`; newline is forbidden unless the field is a `<full text string>`, where ISO-8859-1 newline is `$0A`. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.
- Encoding byte values: v2.3 allows `$00` ISO-8859-1 and `$01` UCS-2 with BOM; v2.4 allows `$00`, `$01` UTF-16 with BOM, `$02` UTF-16BE without BOM, `$03` UTF-8. Terminators are `$00` for `$00`/`$03` and `$00 00` for `$01`/`$02`. All strings in one frame using `$01` share the same byte order. — ID3v2.3.0 §ID3v2 frame overview; ID3v2.4.0 Main Structure §4.
- v2.4 timestamps are a UTC subset of ISO 8601: `yyyy`, `yyyy-MM`, `yyyy-MM-dd`, `yyyy-MM-ddTHH`, `yyyy-MM-ddTHH:mm`, `yyyy-MM-ddTHH:mm:ss`. — ID3v2.4.0 Main Structure §4.
- The three-byte language field uses ISO-639-2, lower case; unknown language is `"XXX"`. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.
- URLs may be relative. — ID3v2.4.0 Main Structure §4; ID3v2.3.0 §ID3v2 frame overview.
