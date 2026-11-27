# JOURNAL — ULTIMATE.md

Append-only. Why the mandate reads as it does; entries are never rewritten.

## 2026-11-19 — MCP failures split into three distinct root causes

- Owner reported all OpenCode MCPs broken. `opencode mcp list` showed five
  failures, but they were not one bug: two dead local servers, two stale remote
  connections, one missing OAuth login.
- `sequential-thinking`/`grill-me` died with pnpm exit 127. PATH's `node` is a
  pnpm shim whose managed binary was gone; prepending `/opt/homebrew/bin` made
  both servers start. Repaired with `pnpm env use --global 26.13.1`; `node
  --version` now prints v26.13.1.
- `context7`/`turso` showed `ECONNREFUSED`/`ENOTFOUND` in the log, but system
  node `fetch` returned 200/401 and `curl` reached both. The errors were also
  hitting the Modal provider — a network-down window cached in the long-lived
  `opencode serve --service`. `opencode reload` reconnected all three without
  restarting the shared service (other sessions stayed up).
- `turso`/`supabase` then resolved to `needs authentication`; no credentials in
  `auth.json`. Non-interactive `opencode mcp auth` opens a browser but fails
  `OAuth attempt not found` — owner-only, left for the owner to complete.
- Added §16 rows `mcp-node`, `mcp-stale`, `mcp-auth` so the next session executes
  this triage instead of re-deriving it. Undo: revert this commit.

## 2026-11-15 — Failure index seeded from the earworm device build

- Added §16 as a four-column triage index (`domain | signature | cause | fix`)
  instead of prose, so a known failure is executed from a row rather than
  re-derived.
- Seeded from a session that lost hours to: an active Mullvad VPN killing the
  CoreDevice USB tunnel, a cached wildcard provisioning profile that held none
  of the keychain certificates, an unset `CODE_SIGN_STYLE` silently blocking
  automatic provisioning, and a certificate id (`Q7M42X7722`) misread as the
  team id.
- Undo: revert commit `a6111f0`.

## 2026-11-15 — The learning loop added (§17)

- §16 became a general index (Domain column; the earworm rows are the seed) and
  §17 defines the loop: lookup before diagnosis, record in the same session as
  the fix, delete superseded rows, cap at ~40 rows and graduate overflow into
  repo runbooks.
- Owner grant recorded: agents append index rows on their own authority; every
  other edit still follows §12's propose → exact diff → yes protocol. §11's
  append-only rule now carves out the index only; git history remains its log.
- Reason: this file is loaded by Claude Code, Gemini CLI and OpenCode on every
  session (three symlinks re-verified against §0), so an in-file index is the
  only memory guaranteed to be in context before the first command.
- Undo: revert this commit.

## 2026-11-15 — Spotify row corrected: Premium, not allowlist

- The seeded spotify row guessed the Development Mode allowlist. The real
  message is `Active premium subscription required for the owner of the app`:
  since late 2025 the account that created the Developer Dashboard app needs an
  active Premium subscription, or every Web API call 403s before auth and
  scopes are even considered.
- Split into two signature-first rows (premium vs "user is not registered") so
  the index distinguishes them without guessing — the exact failure mode the
  index exists to prevent.
- Undo: revert this commit.

## 2026-11-15 — New row: power-only USB link

- The "no trust prompt" row assumed a VPN. A second, distinct signature now
  exists: the phone **charges** (power pins fine) while `ioreg -p IOUSB` lists no
  iPhone at all, so `devicectl` says `unavailable` and no prompt can ever fire.
  Cause is a power-only link: charge-only cable, dock/display port, or macOS
  accessory permission.
- Rule recorded with it: charging proves nothing about data; the `ioreg` node is
  the first evidence gate, before `devicectl`, before trust, before any JS.
- Undo: revert this commit.

## 2026-11-15 — Row: No script URL / black app

- Recorded the Expo dev-build failure where a reachable-packager probe fails:
  `No script URL provided … unsanitizedScriptURLString = (null)`. Cause is
  network identity (different Wi-Fi/subnet) or Local Network permission, which
  cannot even be requested without `NSLocalNetworkUsageDescription`.
- Undo: revert this commit.

## 2026-11-16 — Audio rows: silent switch, load dead-lock, swap races

- Added four `audio` rows to §16 from the earworm sound-fix session that were
  never recorded: the ring/silent switch muting `expo-audio` without
  `playsInSilentMode: true`, `playSource` gating on the `isLoaded` flag it
  sets itself (a dead-lock), a latched `started` flag leaving the demo tone
  over the resolved preview, and a `useAudioPlayer` recreation that inherited
  `started` so the arriving source never played.
- Each row is signature-first with a one-line fix. The shared pattern: a latched
  flag outlives the thing it described — re-arm on identity change, not on
  mount.
- Undo: revert this commit.

## 2026-11-16 — §11/§14: LEARNING.md and DOCS.md protocols

- Owner asked for two new standing doc roles, usable in every repo: a
  `LEARNING.md` for durable owner knowledge and a `DOCS.md` as the developer's
  board, then "let's commit this to ULTIMATE.md".
- §11 now names six roles: README = what, DOCS = the developer's board,
  journal = why, the rules file = by what rules, LEARNING = the learning log.
  `LEARNING.md` is append-only; one dated line per learning; supersession by a
  new line, never an edit. It is knowledge, not decisions (§8), failure rows
  (§16) or agent-correction memory (`tasks/lessons.md`, §7).
- `DOCS.md` displaces the `progress` role: one file, `## Active` mutable
  (active issues, roadmap, in-flight progress) + `## Tasks` append-only,
  dated; a tick is a claim and a checked task is never edited out. Outside
  OpenSpec, §14's ledger is now `DOCS.md#Tasks` — `tasks/todo.md` retired.
- New hands-off rule (owner, same session): files the owner writes by hand —
  TODO.md, notes, drafts, any manual .md — are never edited, rewritten or
  migrated by the agent without asking first; a repo with such files names
  them in its rules file. This generalizes the TODO.md carve-out; it is the
  owner vetoing silent file ownership, and it applies house-wide.
- One consistency edit rode along: §11's "Views are mutable (README, progress)"
  now reads "(README, DOCS)" — naming `progress` there would contradict the
  displacement. Undo: revert this commit.

## 2026-11-16 — Row: device paired but iOS platform component missing

- The `Unable to find a destination matching …` signature recurred in earworm
  with Mullvad **off** and the device `available (paired)`, so the standing VPN
  row was the wrong turn. Discriminator: `xcrun devicectl list devices` says
  `available (paired)` and the error adds `iOS 26.5 is not installed` on the
  real device **and** the "Any iOS Device" placeholder.
- Evidence: `xcrun devicectl device info details` shows the phone on iOS 18.6.2;
  `xcodebuild -showsdks` has `iphoneos26.5`; `/Library/Developer/CoreDevice`
  holds only `CandidateDDIs/iOS` (no installed platform profile). Cause is a
  missing Xcode device-platform component, not the network route.
- Fix recorded: Xcode → Settings → Components → install that iOS version (or
  launch Xcode GUI once to finish first-run component install), quit/reopen,
  rebuild. Pending owner verification — a GUI action this agent cannot run.
- New row added to §16; existing VPN row left intact (it still holds when the
  device is `unavailable`). Undo: revert this commit.

## 2026-11-16 — Rows: simulator device cap, native-only auth testing

- Owner directive: always keep at most two simulator devices. Four orphaned
  sims had cost 8.7 GB in earworm; deleting them did not lower reported free
  space because the non-purgeable `com.apple.os.update-…` snapshot pins the
  blocks until an OS update/restart.
- Two rows added to §16: the simulator-bloat signature with the two-device cap,
  and an `auth-testing` row recording that web is demo-only because `earworm://`
  and `expo-secure-store` are native-only. The second row answers the owner's
  question — a release ships the native binary, so real users do sign in.
- Undo: revert this commit.

## 2026-11-16 — Rule: deliverables get their own lines

- Owner directive after a reply buried two runnable commands in prose: commands,
  exact text, and responses handed off each get their own line, with the working
  directory or target named and no inline narration between items. Scoped from
  commands to all owner-facing deliverables on the owner's follow-up.
- Added to §10. This fixes delivery, not content: the payload was right but hard
  to lift and run verbatim. The one-sentence framing ceiling still applies.
- Undo: revert this commit.

## 2026-11-16 — §10: all generated text is line-separated

- Owner tightened the rule: not just commands and exact text but every generated
  response gets several short lines — one statement or item per line, blank line
  between distinct items. Commands still carry their working directory in a code
  block.
- Supersedes the `deliverables get their own lines` entry above; the §10 bullet is
  replaced, not duplicated (one fact, one home). The five-sentence ceiling still
  counts sentences, not lines.
- Undo: revert this commit.

## 2026-11-16 — Rule: auto-compaction enforced on every model

- Owner directive: enforce the auto-compaction rule for the Hy4 Flash Free model
  too. §2 carried the 200k/150k budget but never named the compaction window or
  any model, so the rule was only implied.
- Added to §2: auto-compaction is enforced at 180k (20k buffer before the hard
  ceiling) on every model, Hy4 Flash Free included; never disabled. The 180k
  window matches `lean4-cli/PLAN.md` §6, which records it as the shared mandate.
- §15 scoped "autocompact windows" to device-specific overrides so the universal
  policy has one home (§2) and per-device values stay in device docs.
- Undo: revert this commit.

## 2026-11-16 — Priority stack index in §10

- Owner asked for a stacked order of importance in every reply and for
  definitives with at most three countable options.
- Added a 7-item index under §10 before the first bullet: publishing gate,
  binary truth, smallest diff, evidence on disk, one fork, five sentences,
  definitives. It points at existing sections (§12, §6, §2/§4, §8, §10) plus
  the owner's 2026-11-16 option cap; no rule text was changed.
- Reply shape named: verdict line, numbered facts, one fork.
## 2026-11-18 — §6: PRs follow the target repo

- Owner directive: going forward, always use the target repo's PR template,
  feature branches, and similar conventions.
- Added to §6: fill the repo's own PR template, open from a feature/topic branch
  off its stated base, and match its title and label conventions. No
  house-format substitute. Also carries the owner's `open-source/REMEMBER.md`
  note: include before/after screenshots in PRs whenever possible.
- Recorded as an owner correction in `open-source/tasks/lessons.md`. Applies to
  future PRs; #59906 shipped before this rule.
## 2026-11-18 — Rule: visual proof ships with the PR

- Owner directive after opencode #63541: PRs must use the target repo's template
  and carry before/after screenshots when the change is visual. §1 already
  required visual verification; it did not require the proof to ship in the PR
  body or say where the captured assets live.
- Added to §1: before/after screenshots or a recording from the real surface,
  same view and interaction on both sides; a green DOM test is not proof of
  paint; capture assets on a separate fork branch so the PR diff stays the fix;
  screenshots go in the target repo's `Screenshots / recordings` section.
- Added §16 row `visual-compositor`: DOM assertions, `isVisible()` and CDP
  screenshots cannot see a compositor paint fault. Pointer-move A/B on the real
  screen, candidate CSS A/B, before/after shots, and one deterministic
  structural regression test. Evidence: `open-source/issues/opencode/opencode-63541.md`.
- Undo: revert this commit.

## 2026-11-18 — Rule: review feedback reshapes the proof, not the fix

- Owner asked to learn from the opencodejr review on #64650 and drive the PR home.
- Corrected §16 `visual-compositor`: candidate CSS must be A/B tested on the real
  base file, not injected after load (post-load injection did not reproduce),
  and no computed-CSS assertion may be added — it cannot fail on a paint bug.
- Added §16 `visual-review`: when a reviewer names the reporter's full scenario,
  re-run it with that surface open and say which other panels needed no change.
- Extended §1: re-run the reporter's full scenario and any reviewer-named case
  before shipping. Evidence: `open-source/issues/opencode/opencode-63541.md`.
- Undo: revert this commit.

## 2026-11-18 — Rule: verify a published body after editing it

- Owner asked whether the review round was clean. `gh pr edit` had failed with
  only a Projects classic GraphQL deprecation warning, leaving stale claims in
  the PR body; REST PATCH fixed it and the body was re-read.
- Added §16 `github-api` row: re-read `gh pr view --json body` after any edit,
  and use REST `gh api -X PATCH .../pulls/{n} -F body=@file`.
- Undo: revert this commit.

## 2026-11-18 — Rule: push finished work, then read it back

- Owner made it a standing rule: push finished work to `open-source:main` and
  this repo's `main` so no work is stranded across devices. Added to §8.
- A force push in a shared repo briefly displaced a concurrent commit; it was
  recovered and replayed before the final push. `git ls-remote` is the only
  accepted proof of the new tip.
- Undo: revert this commit.

## 2026-11-20 — Rule: target-first wireframing, interactive breakdown, light base

- Owner asked that every visual workflow choose web app or mobile app before
  wireframes, use interactive breakdowns, and work light-theme first.
- Added a §1 design-contract bullet: target decides breakpoints, controls and
  gestures; wireframes are clickable zones on the live surface that name role,
  contents and invariant; light is the base, dark a proved variant.
- Applied in `media-bias`: PARALLAX mock targets the web app, renders light by
  default, and exposes a seven-zone wireframe breakdown on `W`.
- Undo: revert this commit; the rule is one bullet in §1.

## 2026-11-23 — Sections 20–21: reasoning architecture and adaptive learning

- Owner asked to study DeepSeek-V4-Flash code quality and add a self-learning
  rule that adapts house rules to a repo's architecture and mannerism.
- Research ran against primary sources (HF model card, thinking-mode guide,
  arXiv 2606.19348); full note at
  `clean-writer/docs/research/2026-11-23-deepseek-v4-flash.md`. Headline: the
  phrase is informal, the artifact is real, and "thinking traces" has no
  official use — closest verified terms are `reasoning_content` / `<think>`.
- §20 encodes the transferable bar: high code quality ships as runnable code
  plus docs and named hazards; structure over size; reasoning as a preserved
  first-class trace; effort budgeted to stakes; specialize then consolidate;
  every number sourced (§17).
- §21 makes adaptation explicit: observe the repo, record deltas in its project
  rules file (§12), learn from merged PRs (§18), adapt the surface not the bar
  (§6), and name every exception.
- Provenance tags on both headings keep `grep -E '^## .* [←↔] '` resolving.
- Undo: revert this commit; the change is two sections plus this entry.

## 2026-11-24 — Section 22: surface commands

- Ask: make one-word run commands the house default across projects, and make
  Ctrl+C or terminal close release the port instead of leaving a listener behind.
- Did: added §22 with `dev` for all local surfaces, `dev:<surface>` for one,
  `device:release` for a local simulator/emulator Release build, SIGINT
  teardown of the whole process tree proved with `lsof -ti tcp:<port>`, and the
  run-table sync contract (§8, §11). Cloud build credit and device signing stay
  owner-gated (§12).
- Verify: §0 rewiring checked before edit — all three load paths are symlinks
  to this file and byte-identical; `grep -E '^## .* [←↔] ' ULTIMATE.md` resolves
  the new tag; smoke test in clean-writer `pnpm dev:web` returned `web_http=200`
  with Vite ready in 339 ms and `lsof -ti tcp:3002` empty after teardown.
- Verdict: §22 applied under explicit owner yes; provenance intact. Pushed to
  remote default branch after commit, with `git ls-remote` read-back.

## 2026-11-24 — structure startup gate

- Ask: make folder structure a startup consultation with the owner, then
  enforcement of the recorded agreement, in every repo.
- Did: replaced the `Respect the repo's folder structure` bullet at
  `ULTIMATE.md:464-467` with the approved `Structure gate at startup` rule —
  observe the tree, propose one ideal layout, wait for the yes, record it as a
  rules-file delta, then enforce only that record.
- Verify: `grep -E '^## .* [←↔] ' ULTIMATE.md` resolves 23 provenance tags;
  `readlink` plus `cmp -s` confirm all three load paths are symlinks to this
  file and byte-identical (`~/.gemini/GEMINI.md`, `~/.config/opencode/AGENTS.md`,
  `~/.claude/CLAUDE.md`).
- Verdict: exact quoted diff applied under explicit owner yes. No repo layout
  changed and no mass fan-out — each repo is consulted before its delta lands.

## 2026-11-24 — mcp startup wiring

- Ask: restore missing MCP servers and make first startup fill gaps
  automatically, with the canonical mandate as the sync source.
- Did: pinned `ast-grep-mcp@0.0.2` and `@upstash/context7-mcp@4.7.3` to `npx`
  in `~/.config/opencode/opencode.json`; both answer a JSON-RPC initialize and
  `opencode mcp list` reports both connected.
- Did: added the first-startup MCP rule to §15 of `ULTIMATE.md`, then repointed
  the three load-path symlinks back to this canonical file after `readlink`
  and `wc -c` showed they had drifted to a harness copy.
- Verify: `git ls-remote origin refs/heads/main` read back `7b66efe` after push;
  the mandate now loads from `/Users/s3nik/Desktop/ULTIMATE.md/ULTIMATE.md`.
- Verdict: `fff`, `ast_grep`, `context7`, `sequential_thinking`,
  `chrome-devtools` and `rea` are connected; `expo` needs owner auth and
  `argent` still points at a missing module.

## 2026-11-27 — portfolio README

- Rewrote `README.md` as a portfolio showcase; working run commands preserved from the prior file.
- Evidence: `readlink -f` printed the same path for all three harness config files; `git log --oneline -12` and the existing `JOURNAL.md` supplied the wiring record.
