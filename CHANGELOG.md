# Changelog

All notable changes to PrisonPitch are documented here. I try to keep this up to date.

---

## [2.4.1] - 2026-03-28

- Fixed a bug where mentor pairings with inactive case managers were still showing as "active" in the dashboard — this was causing confusion for facility coordinators and showing up wrong in the grant committee exports (#1337)
- Compliance report generator now correctly handles facilities that switched case management systems mid-program-year; the join logic was just broken for that edge case
- Minor fixes

---

## [2.4.0] - 2026-02-09

- Added seed fund disbursement tracking with approval workflow — facilities can now log partial disbursements, attach conditions, and flag holds for review without everything falling into a notes field (#892)
- Reentry success metrics dashboard got a pretty significant overhaul; cohort filtering actually works now and you can break down outcomes by program track, which is what the grant committees kept asking for
- Integrated with the Apricot/Social Solutions API so facilities on that stack don't have to double-enter inmate program enrollment data anymore (#441)
- Performance improvements

---

## [2.3.2] - 2025-11-14

- Business plan submission workflow now supports multi-stage review with per-stage feedback — mentors were doing this in email anyway so I figured I should just build it in (#788)
- Fixed the PDF export for compliance reports; margins were getting clipped on the second page and a couple facilities reported the signature block was missing entirely, which is not great
- Minor fixes

---

## [2.2.0] - 2025-08-03

- First pass at the mentor pairing engine — matches participants to mentors based on business sector, facility location, and mentor availability windows; it's not perfect but it's way better than the spreadsheet most coordinators were using (#504)
- Added role-based access so facility staff, external mentors, and program directors all see the right slice of the platform without me having to hack permissions per account
- Rewrote the grant report templates from scratch based on feedback from three facilities who actually tried to submit them; apparently the old format didn't map to what OJJDP and BJA want to see at all