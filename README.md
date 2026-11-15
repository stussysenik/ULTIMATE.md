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
  their own repos (`AGENTS.md` repo @ 3b2e6bc · `GEMINI.md` repo @ 8c53bfa ·
  `opencode-setup` @ 4b8624f · `CLAUDE.md` repo @ 7e1ed4c, plus the two
  archived local files in its `archive/`). This repo is a pure merge.
- **The root file is the frontier.** Frontiers move forward; `archive/` never
  does.
- **Provenance is deterministic.** Every borrowed section is tagged
  `←`/`↔` on its heading line, with a legend near the top of the file.
  Audit: `grep -E '^## .* [←↔] ' ULTIMATE.md`.
- **Merges are owner-gated and snapshot-first.** Propose → quote diff →
  yes → snapshot pre-merge root into `archive/` in the same change.
- **Harness deltas are minimal and tagged.** One shared mandate; only
  `## 15` varies by tool.

## Wiring (live)

All three global load paths resolve here on seniks-MacBook-Air since
2026-11-15:

```bash
~/.gemini/GEMINI.md          -> ~/Desktop/ULTIMATE.md/ULTIMATE.md
~/.config/opencode/AGENTS.md -> ~/Desktop/ULTIMATE.md/ULTIMATE.md
~/.claude/CLAUDE.md          -> ~/Desktop/ULTIMATE.md/ULTIMATE.md
```

Install on another device (owner-gated, one file per harness):

```bash
gh repo clone stussysenik/ULTIMATE.md ~/Desktop/ULTIMATE.md
ln -sfn ~/Desktop/ULTIMATE.md/ULTIMATE.md ~/.gemini/GEMINI.md
ln -sfn ~/Desktop/ULTIMATE.md/ULTIMATE.md ~/.config/opencode/AGENTS.md
ln -sfn ~/Desktop/ULTIMATE.md/ULTIMATE.md ~/.claude/CLAUDE.md
readlink -f ~/.gemini/GEMINI.md ~/.config/opencode/AGENTS.md ~/.claude/CLAUDE.md
```

Verify, don't assume (§0): `readlink -f` names one file three times and
`cmp -s` against this clone exits 0. Lineage repos keep their own copies and
no longer fill a load path. Project `AGENTS.md`/`CLAUDE.md` files stay in the
project root and carry deltas only.

## Change protocol

Owner-controlled. Propose → quote the exact diff → yes → edit → commit. An
uncommitted change is stale. Every edit re-verifies the source tags (§12): a
section whose source moved is re-tagged, never hand-patched.

## Status

v1.1.0 (2026-11-15): six-source merge, frontier re-verified, wired as the
global load path for all three harnesses. See CHANGELOG for merge decisions,
additions and exclusions.
