## 2026-11-27 — portfolio README

- Rewrote `README.md` as a portfolio showcase; working run commands preserved from the prior file.
- Evidence: `grep -cE '^## .* [←↔] ' ULTIMATE.md` printed `14`; lineage and archive rules read from `ULTIMATE.md` and `CHANGELOG.md`.

## 2026-11-29 — irreversible-change gate

- Added §12 owner gate: announce exact path, size, and contents before any non-recoverable change, then wait for an explicit yes even when the instruction reads broad.
- Added §16 cache-cleanup row separating regenerable caches from tool environments and stale DB backups.
- Origin: owner instruction 2026-11-29 after a vague "remove caches and everything" request deleted 78G, including the 30G `opencode.db.bak-20260817` recovery point.

## 2026-11-29 — cache gate tightened

- Supersedes the bulk-cache exception in the earlier 2026-11-29 irreversible-change gate entry.
- §12 now requires path, size, contents, and an explicit yes for every deletion target, regenerable caches included; §16 cache-cleanup row updated to match.
- Owner approved the quoted diff and authorized push in the same turn.


## 2026-12-06 — socratic-tutor skill

- Installed Jane Street `socratic-tutor` globally: `~/.agents/skills/socratic-tutor/SKILL.md` and `~/.gemini/skills/socratic-tutor/SKILL.md` (source `github.com/janestreet/agent_skills@master`, 102 lines)
- Added `socratic-tutor` to §7 opt-in list in `ULTIMATE.md` (owner approved quoted diff in turn)

## 2026-12-06 — Reply label next step
- Replaced reply-shape "fork" label with "next step" in ULTIMATE.md (6 lines)
- Kept git/PR fork meanings unchanged
- Owner asked to apply and push to remote

## 2026-12-07 — evidence-first diagnosis

- Added §23 distilled from the Gemini 4 session on the breaking project: measure before steering, a gate that cannot fail is not a gate, cross-checks share no assumption, honest FAIL is progress, fixtures vs real data, unidentifiable geometry, dependency discipline, spec as trace, RED→GREEN skills, five-item scope.
- Owner asked for the update in turn ("update your ultimate.md"); appended only, no existing rule text changed.

## 2026-12-11 — Ctrl+C stops the server

- §22: the Ctrl+C rule is now automatic and global — every project's dev command stops its localhost server on Ctrl+C so none is left running; a project that leaves a listener behind is a defect fixed in that project, and older projects get the treatment as they are touched.
- Owner asked for the rule in turn ("make sure globally to set an automatic rule in ultimate.md that ctrl + c will also turn off the server localhost in all projects").
