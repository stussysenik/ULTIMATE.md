# Changelog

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
