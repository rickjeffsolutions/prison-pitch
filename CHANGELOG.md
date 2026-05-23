# Changelog

All notable changes to PrisonPitch are documented here.
Format loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

<!-- semver is approximate, don't @ me — Rashid keeps bumping minor for what are clearly patches -->

---

## [2.7.1] - 2026-05-23

### Fixed
- Intake form validation was silently swallowing errors on the facility_code field when the code contained a hyphen — nobody caught this for like 6 weeks, great job everyone (#1847)
- PDF export was generating blank pages between sections on Windows (why only Windows, WHY) — switched jsPDF config, seems stable now. need more testing on IE edge cases (JIRA-3302)
- Fixed race condition in session sync where two counselors opening the same applicant profile at the same time would corrupt the last_reviewed timestamp. Workaround was to just refresh but Tanveer complained enough that I finally fixed it
- `calculateRecidivismScore()` was returning NaN for applicants with zero prior offenses instead of 0. classic off-by-one adjacent issue. fixed the null coalesce — CR-119
- Corrected broken redirect after password reset on mobile Safari. I have no idea why Safari is like this. ningún sentido.

### Changed
- Bumped DocuSign integration from v3.1 to v3.4 — they deprecated the old consent endpoints, had to rewrite the signature flow. tested with staging creds, staging is not prod but whatever
- Facility roster sync now runs every 15 min instead of 30 — compliance team (hi Gwendolyn) says the 30 min window was too long for DOC audit requirements per memo from March 4th
- Updated ADA checklist language on the application portal to match revised 2026 federal guidelines — copy came from legal, not touching the wording
- `pitch_review_queue` table now soft-deletes instead of hard-deletes. this is because of #1791 where Marcos accidentally deleted 40 pending reviews and we had no recovery path. not ideal but here we are

### Added
- Added basic rate limiting on the public /apply endpoint — was getting hammered by some bot, probably nothing malicious but still, 429 is better than a pile of garbage submissions
- New admin flag `require_facility_confirmation` — when set, applicants must have an active facility code verified before their pitch is routed for review. optional for now, will probably make it mandatory in 2.8 or 2.9
- Exportable audit trail per applicant (CSV + JSON). Legal asked for this in January, sorry it took this long

### Security
- Rotated internal webhook secret (see .env.example — old one was accidentally in git history, don't ask, it's been revoked) <!-- this happened March 14, ticket SEC-88 -->
- Dependency updates: axios 1.6.x → 1.7.4, lodash patch, jsonwebtoken bump for CVE-2025-something I don't remember the number

### Known Issues / Notes
- The new signature flow with DocuSign v3.4 has a weird delay (~3-4s) on first load. not a bug per se, just slow. looking into preloading the iframe — blocked on DocuSign's sandbox being down half the time
- `facility_search` still case-sensitive on the admin side. was going to fix this in 2.7.0 and punted. it's on the list, I promise (#1802)
- Report generation times out for facilities with >500 applicants. добавлю пагинацию в следующей версии (or Dmitri will if he stops ignoring my PRs)

---

## [2.7.0] - 2026-04-11

### Added
- Multi-facility applicant support — one person can now submit pitches to multiple facilities under a single account
- Counselor assignment workflow (assign, reassign, unassign) with email notification hooks
- Bulk status update from admin panel — finally

### Fixed
- Date parsing bug on Safari (AGAIN, always safari) for scheduled review dates
- Fixed a memory leak in the websocket handler, was slow-killing the node process over ~48 hours uptime

### Changed
- Migrated auth from custom JWT to Clerk. big lift, Yuki did most of the heavy work here, credit where it's due
- Application status states renamed for clarity: `pending_doc` → `awaiting_documentation`, `in_rev` → `under_review` etc.

---

## [2.6.3] - 2026-03-01

### Fixed
- Hotfix: dashboard completely broken for users with no assigned facilities — null check missing, caused a white screen crash for new counselor accounts (#1766)
- Translation keys missing for es-MX locale on the status page

---

## [2.6.2] - 2026-02-18

### Fixed
- Email notifications were going to spam because we forgot to add DKIM records — worked with ops on this, should be resolved. watch bounce rates
- Fixed broken pagination on the applicant list when filtering by status + facility at the same time
- `pitch_score` field was being rounded to int in the DB but displayed as float in UI — inconsistency fixed, DB now stores 2 decimal places (migration: `0041_pitch_score_precision.sql`)

---

## [2.6.1] - 2026-02-02

### Changed
- Dependency audit + minor bumps
- README updates for new local dev setup (Docker compose v2 syntax)

### Fixed
- Login redirect loop when session expired mid-form — now correctly sends to /login with `?next=` param

---

## [2.6.0] - 2026-01-14

### Added
- Initial release of the pitch video upload feature — applicants can attach a 90-second video statement
- Video transcription (beta) via third-party API, accuracy is... okay
- Facility admin portal separate from super-admin — scoped permissions, finally

### Notes
<!-- honestly v2.6.0 should have been v3.0 but the client freaked out when I suggested it so here we are -->
- Requires Node 20+, dropped support for Node 18 in this release
- DB migration `0035_video_uploads.sql` must run before deploying — do NOT skip this

---

## [2.5.x and earlier]

Legacy. Pre-video, pre-multi-facility, pre-Clerk. If you're running anything below 2.6 please update, there are security issues we can't backport.

---

*maintainer: @selene-dev | questions → #prison-pitch-dev on slack | emergency: call Rashid, not me*