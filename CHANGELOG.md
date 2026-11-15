# Changelog

## 2026-11-15 — v1.1.0 — frontier verified, wired globally

- **Frontier re-verified before editing.** All four rule files are byte-identical
  to their v1.0.0 merge state (`git diff 871dbb5..HEAD -- AGENTS.md`,
  `a3bd625..HEAD -- GEMINI.md`, `0b9ad30..HEAD -- AGENTS.md`,
  `e082d53..HEAD -- CLAUDE.md` all empty). Only README/CHANGELOG/archive moved.
  Provenance table now cites the current heads.
- **Wired, not archived.** `~/.gemini/GEMINI.md`,
  `~/.config/opencode/AGENTS.md` and `~/.claude/CLAUDE.md` repoint here; the
  three lineage repos keep their own copies and no longer fill a load path.
  Pre-edit root snapshotted as `archive/ULTIMATE.seniks-MacBook-Air-2026-11-15.v1.0.0.md`.
- **Added from the lineages (v1.0.0 dropped them):**
  - `## 2` Distillation as the second loss function (report the size; distil,
    don't compress; name the floor).
  - `## 5` Autonomous bug fixing (fix the loop, zero context switches).
  - `## 7` Canonical picks — duplicate skill names resolved against what is
    actually installed — and the curated-core loadout.
  - `## 13` Session modes (teacher / student) — a mode switch without saying
    so is the defect.
  - `## 14` The ledger (one per project; `tasks.md` when OpenSpec is in use,
    else `tasks/todo.md`; corrections → `tasks/lessons.md`).
- **`## 12` governance** gains the lineage & archive policy (keep every copy,
  root = frontier, archive never moves, merges are snapshot-first) and the
  rule that wiring is verified with `readlink -f` / `cmp -s`, never recalled.
- **`## 15` harness deltas renamed** from `## 13` and corrected against the
  machine: no MDN or Dart MCP exists here; `expo` remote needs login plus
  `opencode mcp auth expo`; `rea` and `sequential_thinking` time out and are
  unavailable; connected set is `fff`, `argent`, `context7`, `chrome-devtools`,
  `expo-local`, `maestro`.
- **Catalog completed to match the curated core:** installed
  `refactoring-ui` (wondelai/skills) and `web-quality-audit`
  (addyosmani/web-quality-skills). `matt-pocock-typescript` does not exist on
  this machine and was dropped from the loadout rather than named as a ghost.
- **Coverage audit closed one real gap:** GEMINI §6 Strict-TS pipeline
  (husky/eslint/prettier, never bypass the compiler) had zero presence in
  v1.0.0; now a bullet in `## 6`. Full concept audit run against all six
  sources (§15 lists the only remaining absences: the dual-log, the OpenSpec
  managed block, project-specific material).
- **Conflict noted, not silently resolved:** GEMINI §8 says validation is
  optional and failures must not halt progress; §6 binary truth wins — a red
  build is never hand-off. The April "fail closed" and August "recover first"
  lines stay merged as: recover and document, stop only when unrecoverable.

## 2026-11-15 — v1.0.0

- **Merged from six sources** (full table in README; all copies preserved in
  their repos): AGENTS.md (ancestor, 871dbb5) · GEMINI.md (a3bd625) ·
  opencode-setup Rules (0b9ad30) · CLAUDE.md repo (e082d53) · local
  `~/.claude/CLAUDE.md` (29,816 B, archived at 7e1ed4c) · local `~/CLAUDE.md`
  (10,595 B, archived at 7e1ed4c).
- **Excluded, with reasons:** GLM-5.1/Modal endpoint + `GLM_MODAL_KEY`
  details (project-specific, belongs in that repo's rules); Breakdex parity
  baseline and feature-specific material (project rules); tmux,
  autocompact, port/PID/PATH facts (device docs, opencode-setup `devices/`);
  `SESSION.md`/`SESSION.json` dual-log (dropped by the August lineage on
  purpose; recorded here for the record); plan-diagram M06 `%` skeleton typo
  corrected silently; global Google `DESIGN.md` content (kept as an external
  pointer, not inlined).
- **Conflict resolutions (deterministic):**
  - Token budget → **200k hard / ~150k soft** (CLAUDE consolidation wins;
    supersedes GEMINI's ~150–200k target and the 150–200k spread).
  - "Active execution" vs "ask and wait" → momentum default; pause only at
    one-way doors or owner veto; creative/visual outcomes always gate on
    owner review before hardening.
  - "Fail closed" (April) vs "Robust path recovery" (August) → recover and
    document first; stop and report only when unrecoverable.
  - Verification → cheap-first (tests/lint/typecheck, oxc default) with
    red/green repro; browser/E2E opt-in **except** for visual deliverables,
    where visual verification is required.
  - Five-sentence ceiling (CLAUDE.md) adopted as the house reply default;
    explicit user length directives persist.
- **Preserved deletions history**: nothing was deleted from any source; the
  sources are frozen in their repos and listed in README.
- **Not wired**: no harness loads this file. Merge provenance audit:
  `grep -E '^## .* [←↔] ' ULTIMATE.md` (14 sections + legend + Appendix A).
