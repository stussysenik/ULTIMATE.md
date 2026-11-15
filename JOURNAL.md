# JOURNAL — ULTIMATE.md

Append-only. Why the mandate reads as it does; entries are never rewritten.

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
