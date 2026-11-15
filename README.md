# ULTIMATE.md

The merged, distilled house mandate — one file built from every instruction
lineage in the house, carrying deterministic provenance. Claude Code, Gemini
and OpenCode can all load the same words; project `AGENTS.md`/`CLAUDE.md`
files outrank it.

## Roles

- `ULTIMATE.md` — the mandate that loads when a harness is wired to it.
- `CHANGELOG.md` — what changed, what was merged, what was excluded and why.
- `archive/` — dated full snapshots of pre-merge roots or device forks
  (`ULTIMATE.<device>-<date>[.<slug>].md`).

## Lineage & archive policy

- **Keep every copy.** Nothing is deleted; the sources live byte-identical in
  their own repos (`AGENTS.md` repo @ 871dbb5 · `GEMINI.md` repo @ a3bd625 ·
  `opencode-setup` @ 0b9ad30 · `CLAUDE.md` repo @ e082d53, plus the two
  archived local files in its `archive/`). This repo is a pure merge.
- **The root file is the frontier.** Frontiers move forward; `archive/` never
  does.
- **Provenance is deterministic.** Every borrowed section is tagged
  `←`/`↔` on its heading line, with a legend near the top of the file.
  Audit: `grep -E '^## .* [←↔] ' ULTIMATE.md`.
- **Merges are owner-gated and snapshot-first.** Propose → quote diff →
  yes → snapshot pre-merge root into `archive/` in the same change.
- **Harness deltas are minimal and tagged.** One shared mandate; only
  `## 13` varies by tool.

## Wiring (nothing loads this file yet)

Not loaded by any harness on seniks-MacBook-Air. To opt in per project, put a
project `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` with a one-line pointer in the
project root. To opt in globally on a device, owner-gated: repoint
`~/.gemini/GEMINI.md`, `~/.config/opencode/AGENTS.md` or `~/.claude/CLAUDE.md`
at this clone (each is a one-file change; the others keep their repos).

## Change protocol

Owner-controlled. Propose → quote the exact diff → yes → edit → commit. An
uncommitted change is stale. Every edit re-verifies the source tags (§12): a
section whose source moved is re-tagged, never hand-patched.

## Status

Seeded 2026-11-15 (v1.0.0) from six sources; see CHANGELOG for merge
decisions and exclusions. Unwired by design until the owner says otherwise.
