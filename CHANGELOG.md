# CHANGELOG

All notable changes to PrisonPitch will be documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

<!-- versioning: semver-ish. don't ask about the 0.9.1 gap, it's a long story (see #441) -->

---

## [1.4.2] - 2026-04-18

### Fixed
- Mentor pairing algorithm was silently skipping participants with hyphenated last names — apparently split() on " " is not the same as split() on every kind of space. Rashida caught this, bless her. Fixes #839
- Compliance report PDF export was generating blank pages on page 3 whenever the facility name exceeded 38 characters. Nobody noticed for six weeks. Six. Weeks.
- Seed fund disbursement amounts were being rounded to nearest dollar instead of nearest cent, causing $0.01–$0.47 discrepancies per transaction. Small number, big problem when the auditors see it. CR-2291
- Date formatting in disbursement confirmation emails was outputting `NaN/NaN/NaN` in Firefox — classic, honestly

### Changed
- Mentor pairing now factors in timezone proximity (±2hrs) as a soft constraint. Kofi pushed for this since March, he was right
- Compliance report now includes facility region codes per the updated DOJ integration spec (2026 Q1 revision)
- Seed fund batch processor refactored to handle partial failures without rolling back the whole batch. was losing sleep over the atomicity thing — this is better now even if it's not perfect
<!-- TODO: ask Tomasz if we should be using idempotency keys on the Stripe side here, feels sketchy -->

### Added
- Mentor matching now surfaces a "compatibility confidence score" in the admin dashboard. UI is rough but functional
- New webhook endpoint `/api/v2/disbursement/notify` for facility coordinators. documented in the wiki (sort of)
- Export to CSV on the compliance report page, finally. only took 8 months and JIRA-8827

---

## [1.4.1] - 2026-03-02

### Fixed
- Login redirect loop when SSO token expired mid-session
- Facility admin couldn't delete draft cohorts if any participant had been soft-deleted (#801)

### Changed
- Upgraded node deps — mostly security patches, nothing exciting

---

## [1.4.0] - 2026-01-19

### Added
- Seed fund disbursement module (beta). real money, please test carefully
- Bulk mentor import via CSV (finally)
- Compliance reporting dashboard v1 — very rough but Priya said ship it

### Fixed
- Mobile layout was completely broken on the cohort selection screen, embarrassing
- Participant profile photos were being stored uncompressed. discovered this when S3 costs spiked in December. oops

---

## [1.3.x] - 2025

<!-- não vou documentar cada patch do 1.3, foi um período caótico -->
<!-- v1.3.0 through v1.3.8 — mentor matching MVP, facility onboarding flow, LOTS of bugfixes -->
<!-- see git log if you really need the history, it's all there -->

---

## [1.2.0] - 2025-06-04

### Added
- Initial mentor directory
- Application intake form (replaces the Google Form situation, RIP)
- Basic admin panel

---

## [1.0.0] - 2025-02-11

initial launch. it worked. barely.