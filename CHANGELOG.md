# Changelog

All notable changes to PrisonPitch will be documented here.
Format loosely based on [Keep a Changelog](https://keepachangelog.com/).
versioning is semver, more or less. don't @ me.

---

## [2.7.4] - 2026-05-14

### Fixed
- inmate profile sync was silently swallowing errors on bulk import (> 500 records). nobody noticed for like 3 weeks. thx Renata for finally catching this in staging — see #GH-1183
- facility code validation regex was rejecting valid TX county codes. legacy bug, probably from when Marcus copy-pasted the FIPS table in 2024. fixed now, hopefully permanently
- dashboard PDF export would hang indefinitely if a hearing date was null. added null guard. embarrassingly simple fix
- parole eligibility calculator was off by exactly one day in leap year edge cases — CR-2291 — turns out we were using floor division where we needed ceil. Dmitri was right, I was wrong, he doesn't need to know

### Compliance Updates
- updated PREA reporting fields to match 2025-Q4 DOJ guidance (ticket #PP-809). the new `incident_classification_v3` schema is NOT backward compatible — migration included
- HIPAA audit log now captures user agent strings per amended policy from legal. voir le doc interne "privacy_memo_march26.pdf" si tu veux les détails
- added 7-year retention flag to medical intake records. this was supposed to be done in January. it's May. sorry

### Changed
- refactored `FacilityRosterController` — it was doing way too much, Camille kept complaining and she was right
- moved all legacy `/api/v1/transfer` endpoints to `/api/v2/`. the v1 routes still exist with a deprecation header. DO NOT remove them yet, Bexar County is still on the old integration (blocked since March 14, waiting on their IT dept)
- renamed `inmateID` → `respondentID` throughout the frontend per new DOJ terminology guidelines. most of it anyway. there's probably still 3 places I missed — grep for it
- bumped `pdfmake` to 0.2.18, `dayjs` to 1.11.13
- postgres connection pool min/max tuned: 5→10 min, 20→30 max. was getting timeouts under load on Tuesdays for some reason. still not sure why Tuesdays specifically. no te preocupes

### Internal / Infra
- split the monolithic `compliance.service.ts` into four smaller services. yes it was 2400 lines. yes I know
- added integration test coverage for parole board submission flow — was literally zero before, this is embarrassing. at 61% now, not great not terrible
- nightly DB vacuum job was misconfigured and had been running at 2pm instead of 2am since the server migration in Q1. fixed in cron. потом надо проверить остальные джобы тоже
- removed 14 unused environment variables from `.env.example`. they were from the Salesforce integration we abandoned in 2024

---

## [2.7.3] - 2026-04-02

### Fixed
- hotfix: search bar on facility list page was returning results from wrong tenant in multi-tenant deployments. critical, pushed same day. see incident report IR-0041
- fixed broken pagination on hearing calendar view (was always showing page 1 regardless of param)

### Changed
- upgraded node 20 → 22 LTS across all services. everything still works, surprisingly

---

## [2.7.2] - 2026-03-18

### Fixed
- XSS vector in attorney notes field — sanitization was being applied after render, not before. PP-771
- corrected timezone handling for facilities in Arizona (they don't observe DST, and yes this comes up constantly)

### Added
- bulk export to CSV for case managers, finally. only took 8 months since the initial request

---

## [2.7.1] - 2026-02-27

### Fixed
- regression from 2.7.0: classification score was always returning 4 regardless of input. this was in prod for 6 days. the tests caught it but the deploy pipeline was skipping integration tests. fixed the pipeline too
- minor: label typo "Arraingment" → "Arraignment" (PP-744, reported by three separate users, should've caught this sooner)

---

## [2.7.0] - 2026-02-10

### Added
- multi-facility support for county-level administrator accounts
- new compliance dashboard with real-time ADP (average daily population) metrics
- integration with StateLink v4 API for automated court date imports — replaces the CSV upload workflow that everyone hated
- `POST /api/v2/hearings/bulk` endpoint

### Changed
- completely rewrote the notification service. the old one was based on a cron job that polled every 60 seconds. new one is event-driven. should be faster, may have bugs, watch the logs
- `GET /api/v2/roster` now returns paginated results by default (breaking). page size default is 50

### Removed
- removed IE11 polyfills. if someone complains tell them to use a real browser. it's 2026

---

## [2.6.x] - 2025

> I stopped writing detailed changelog entries for a while in late 2025 because things were chaotic after the AWS migration. there are commits if you need to know what changed. sorry

---

## [2.5.0] - 2025-06-01

First public-ish release. deployed to 4 county facilities in pilot.
Lot of stuff worked. A lot didn't. We learned a lot.

---

<!-- TODO: backfill proper entries for 2.6.x series before we do the next external audit — Jira PPITCH-12 -->
<!-- note to self: the 2.7.3 hotfix date might be wrong, check with devops, I think it was actually Apr 3 -->