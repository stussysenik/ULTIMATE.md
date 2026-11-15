# Archive

Dated full snapshots of pre-merge roots and device-specific forks.

Naming: `ULTIMATE.<device>-<date>[.<slug>].md` — `<date>` is the source
file's original mtime when known, else the snapshot date; `<slug>`
disambiguates same-device same-day sources.

A snapshot here is a whole file, never a delta. If a device's loaded copy
ever drifts from canonical, or a merge replaces the root, drop the old file
in this directory in the same change. Git history remains the canonical
line; these files preserve what actually loaded, byte-for-byte.
