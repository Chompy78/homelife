# 2026-11-13 — Giving parents the apps on iPhone

**Focus:** work out and confirm how to hand the parent-facing apps to an iPhone user.

## Timeline

- Checked app manifests: `parent-dashboard`, `reward-tracker` and `reading-tracker` are installable PWAs; `leaderboard` has no manifest (bookmark only).
- Drafted an install message for a parent: links under `https://chompy78.github.io/homelife/apps/<app>/`, the family's parent code, and the Safari > Share > Add to Home Screen steps.
- User tested the links on an iPhone and confirmed they work.
- Recorded the confirmed base URL and install steps in the README Deployment section.
- Looked up every family's `parent_code` in the production `families` table (read-only `select`) at the user's request and listed them in chat. Codes are deliberately not written into the repo or docs.
- Translated the install message, then just its four install steps, into French for a French-speaking parent.

## Files touched

- `README.md` (Deployment section)
- `docs/sessions/2026-11-13-iphone-parent-app-install.md`

## Related

- No DECISIONS.md or CHANGELOG.md entry: no code shipped and no design choice made.
