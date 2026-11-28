# id3v2-agent-skill

Agent skill for correct work with ID3v2 tags in MP3 files.

This is **not** a tagger library and contains no executable code. It gives an agent the official ID3 specifications, verbatim offline copies, and version-aware reference notes so that format decisions are based on the standard instead of memory, GitHub code, or another tagger's behavior.

Recommended GitHub repository name: **`id3v2-agent-skill`**.

## Why this exists

- Official `id3.org` documents are the only source of truth for ID3v2 format facts.
- v2.3 and v2.4 have different headers, flags, size encodings, encodings, and frame rules; the skill routes by tag version.
- Every derived note carries a spec citation, for example `ID3v2.4.0 Native Frames §4.14 (APIC)`.
- If the specs are silent, the agent is instructed to say so and ask the owner rather than inventing behavior.

## Install

Clone into your agent skills directory:

```bash
git clone https://github.com/<owner>/id3v2-agent-skill.git ~/.agents/skills/id3v2
```

On Windows PowerShell:

```powershell
git clone https://github.com/<owner>/id3v2-agent-skill.git "$HOME\.agents\skills\id3v2"
```

The directory name must remain `id3v2` because the skill frontmatter uses that name.

## Contents

- `SKILL.md` — model-invoked skill: source priority, branch routing, completion criterion.
- `references/authority.md` — canonical URLs, document priority, version status, related standards.
- `references/structure.md` — headers, flags, synchsafe integers, unsynchronisation, footer, padding, tag location.
- `references/frames.md` — text/URL frames, encodings, value formats, uniqueness, APIC, localization.
- `references/conversion-and-editing.md` — frame preservation, v2.3 ↔ v2.4 changes, loss reporting, pre-write validation.
- `references/specs/` — verbatim raw-text copies of the official ID3 documents.

## Source priority

1. Version-specific official spec for the file being read or written.
2. Official addenda, only for the frames they define.
3. `id3v2.4.0-changes`, only for documented v2.3 ↔ v2.4 differences.
4. Derived notes in this skill.
5. Everything else — never authoritative for format facts.

Canonical sources:

- https://id3.org/id3v2.3.0
- https://id3.org/id3v2.4.0-structure
- https://id3.org/id3v2.4.0-frames
- https://id3.org/id3v2.4.0-changes
- https://id3.org/Developer%20Information
- https://id3.org/id3v2-00

## Relationship to `id3mcp`

This repository covers the **format** only. Tool invocation and file safety for MP3 edits belong to the separate `id3mcp` skill: https://github.com/ip75/id3mcp. The `id3mcp` skill may load this one for format questions; GitHub code is never used as evidence for ID3 format rules.

## Spec copies

Files in `references/specs/` are unchanged raw texts fetched from the canonical `?action=raw` endpoints on 2026-11-28. Do not edit them. The canonical page URLs remain the citation targets; the local files are for offline reading and exact wording.

## License

Original material in this repository is licensed under **BSD-3-Clause**; see `LICENSE`.

The verbatim ID3 specification copies under `references/specs/` are excluded and remain under their original terms; see `NOTICE.md`.
