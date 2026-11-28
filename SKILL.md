---
name: id3v2
description: Use whenever the ID3v2 format itself matters in MP3 work — tag/frame headers, ID3v2.3 vs ID3v2.4, flags, synchsafe sizes, unsynchronisation, text encodings, frame value formats, uniqueness, APIC covers, localization, or edit/conversion validation. Use before judging whether a tag read or write is correct.
---

# ID3v2 format authority

The official ID3 documents are the only source of truth for format facts. This skill holds verbatim copies of those documents plus derived notes. The notes speed up work; the verbatim sections decide disputed points.

## Source order

Apply this order to every format question:

1. Open the verbatim spec for the **tag version in the file** from `references/specs/`. A v2.3 file is governed by the v2.3 standard; a v2.4 file by the v2.4 Main Structure and Native Frames documents.
2. Use `references/specs/id3v2.4.0-changes.txt` only for documented v2.3 ↔ v2.4 differences.
3. Use the CHAP/CTOC and ATXT addenda only for those frames; they are compatible with v2.3 and v2.4.
4. Use `references/authority.md` for canonical URLs, version status, and priority between documents.
5. Use the `id3mcp` skill for MCP tool invocation and file safety. It is not an authority on ID3 format semantics.
6. If the official documents are silent, say so explicitly and ask the owner. Do not fill the gap from GitHub code, forum posts, tagger behavior, or memory.

## Route by branch

- Need canonical URLs, document priority, or version status → read `references/authority.md`.
- Need headers, flags, sizes, footer, padding, unsynchronisation, tag location, or bit/byte order → read `references/structure.md`.
- Need T/W/COMM/USLT/APIC fields, encodings, value formats, languages, or uniqueness → read `references/frames.md`.
- Need to preserve frames while editing, convert v2.3 ↔ v2.4, or validate a planned write → read `references/conversion-and-editing.md`.
- Need the exact wording → open the relevant file in `references/specs/` and the section named in the note.

## Working rule

Read the cited spec section before making a format claim. Cite claims in the form `ID3v2.4.0 Native Frames §4.14 (APIC)` or `ID3v2.3.0 §4.2.1 (TCON)`. A derived note without a citation is a hint, not evidence.

## Completion criterion

Every format decision in the task has a version-appropriate spec citation, every undocumented behavior is explicitly marked as unsupported, and no v2.3 rule has been silently applied to a v2.4 file or vice versa.
