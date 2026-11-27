# ULTIMATE.md

Three global load paths resolve to this one file on seniks-MacBook-Air.

**Reviewed 2026-11-27** · 2026-11-15 → 2026-11-25 · 51 commits

- **What it is** — The living house mandate, symlinked from each harness's config path.
- **Focus** — Keep one shared rulebook while harness deltas stay minimal and tagged.
- **Learning outcome** — Verify wiring with `readlink -f` and `cmp -s` instead of trusting memory.
- **Innovation** — Failure signatures are indexed in the same file that every session loads, so a recorded bug is executed rather than re-derived.
- **Build** — 10-day build, 51 commits

## Screenshots / evidence

```text
$ readlink -f ~/.gemini/GEMINI.md ~/.config/opencode/AGENTS.md ~/.claude/CLAUDE.md
/Users/s3nik/Desktop/ULTIMATE.md/ULTIMATE.md
/Users/s3nik/Desktop/ULTIMATE.md/ULTIMATE.md
/Users/s3nik/Desktop/ULTIMATE.md/ULTIMATE.md
```

## Run

```sh
gh repo clone stussysenik/ULTIMATE.md ~/Desktop/ULTIMATE.md
ln -sfn ~/Desktop/ULTIMATE.md/ULTIMATE.md ~/.gemini/GEMINI.md
ln -sfn ~/Desktop/ULTIMATE.md/ULTIMATE.md ~/.config/opencode/AGENTS.md
ln -sfn ~/Desktop/ULTIMATE.md/ULTIMATE.md ~/.claude/CLAUDE.md
readlink -f ~/.gemini/GEMINI.md ~/.config/opencode/AGENTS.md ~/.claude/CLAUDE.md
```

## Details

- `JOURNAL.md` records wiring repairs, MCP decisions and index additions.
- `grep -E '^## .* [←↔] ' ULTIMATE.md` audits provenance tags.
