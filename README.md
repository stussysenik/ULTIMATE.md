# ULTIMATE.md

Six instruction lineages collapse into one provenance-tagged mandate.

**Reviewed 2026-11-27** · 2026-11-15 → 2026-11-15 · 2 commits

- **What it is** — A single Markdown rules file with a changelog and an archive of pre-merge roots.
- **Focus** — One harness-agnostic policy that Claude Code, Gemini and OpenCode can all load.
- **Learning outcome** — Audit any borrowed section back to its source with a one-line grep.
- **Innovation** — Every borrowed heading carries `←` or `↔` on the heading line itself, so provenance survives future merges mechanically.
- **Build** — one-day build, 2 commits

## Screenshots / evidence

```text
$ grep -cE '^## .* [←↔] ' ULTIMATE.md
14
```

## Run

```sh
grep -E '^## .* [←↔] ' ULTIMATE.md
```

## Details

- `archive/` holds dated snapshots; the root file is the only moving frontier.
- Merges are owner-gated: propose, quote the diff, wait for the yes, then snapshot first.
