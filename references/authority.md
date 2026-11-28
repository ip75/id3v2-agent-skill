# Authority and canonical sources

## Source of truth

Official ID3 documents at `id3.org` outrank every implementation, README, stack-overflow answer, or generated code. When sources conflict, use this order:

1. The version-specific spec for the tag being read or written.
2. An official addendum, but only for the frames it defines.
3. `id3v2.4.0-changes` for documented differences between v2.3 and v2.4.
4. Derived notes in this skill.
5. Everything else — never authoritative for format facts.

Do not describe a behavior as "the ID3 standard" unless it appears in a document below.

## Canonical ID3 documents

| Document | Canonical page | Raw copy in this skill | Scope |
|---|---|---|---|
| ID3v2.3.0 informal standard, 3 Feb 1999 | https://id3.org/id3v2.3.0 | `specs/id3v2.3.0.txt` | Headers, flags, all v2.3 frames |
| ID3v2.4.0 Main Structure, 1 Nov 2000 | https://id3.org/id3v2.4.0-structure | `specs/id3v2.4.0-structure.txt` | Tag layout, header, extended header, footer, frames container, unsynchronisation |
| ID3v2.4.0 Native Frames, 1 Nov 2000 | https://id3.org/id3v2.4.0-frames | `specs/id3v2.4.0-frames.txt` | v2.4 frame payloads and semantics |
| ID3v2.4.0 Changes, 21 Dec 2000 | https://id3.org/id3v2.4.0-changes | `specs/id3v2.4.0-changes.txt` | Important v2.3 → v2.4 differences only |
| Developer Information index | https://id3.org/Developer%20Information | `specs/developer-information.txt` | Document index, addenda list, related standards |
| ID3v2 Chapter Frame Addendum 1.0, 2 Dec 2005 | https://id3.org/Developer%20Information | `specs/id3v2-chapters-1.0.txt` | CHAP, CTOC; compatible with v2.3 and v2.4 |
| ID3v2 Accessibility Addendum 1.0, 20 Nov 2006 | https://id3.org/Developer%20Information | `specs/id3v2-accessibility-1.0.txt` | ATXT; compatible with v2.3 and v2.4 |
| ID3v2.2.0 informal standard — obsolete | https://id3.org/id3v2-00 | `specs/id3v2-00.txt` | Historical only; replaced by v2.3.0 |

The `specs/*.txt` files are verbatim raw wiki texts fetched from the canonical `?action=raw` endpoints on 2026-11-28. If the normal HTML page returns a server error, the raw endpoint is the authoritative fallback; citations still use the canonical page URL.

## Version status

As of 2026-11-28, the ID3 Developer Information index lists ID3v2.4.0 as the newest main version. Later documents on that index are addenda, not new main versions. Check the index again before claiming that a newer main version exists.

## Related standards referenced by the specs

Use these for facts about the external standards themselves; ID3 only references them.

- ISO 639-2 language codes: https://www.loc.gov/standards/iso639-2/ — official agency site.
- UTF-16: https://www.rfc-editor.org/rfc/rfc2781
- UTF-8: https://www.rfc-editor.org/rfc/rfc3629
- MIME types: https://www.rfc-editor.org/rfc/rfc2045
- zlib format: https://www.rfc-editor.org/rfc/rfc1950
- Unicode: https://www.unicode.org/

## Citation form

Use the document short name plus section, for example:

- `ID3v2.4.0 Main Structure §3.1 (ID3v2 header)`
- `ID3v2.4.0 Native Frames §4.14 (APIC)`
- `ID3v2.3.0 §4.15 (Attached picture)`
- `ID3v2.4.0 Changes §4 (Deprecated ID3v2 frames)`

Never cite a GitHub repository as evidence for a format rule. A repository may be evidence for tool behavior only.
