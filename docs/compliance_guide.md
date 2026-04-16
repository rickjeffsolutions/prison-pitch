# PrisonPitch Compliance Guide
### For Grant Committees, Auditors, and Program Administrators
**Last updated: 2026-03-31** (changelog says April but Renata hasn't merged the update yet — don't panic)
**Internal ref: CR-2291 / audit cycle Q1-Q2 2026**

---

## Overview

This document outlines compliance requirements for organizations deploying PrisonPitch inside correctional facilities or as part of reentry programs funded by federal, state, or private grant sources. If you're reading this at 11pm before a committee review, I'm sorry, I've been there.

See also: `docs/data_retention.md` (half-finished, don't share externally yet), `docs/partner_onboarding.md`

---

## 1. Applicable Regulations

PrisonPitch operates under the following regulatory frameworks. This list is *not exhaustive* — jurisdictional variance is enormous and we are still mapping state-by-state rules. TODO: finish the state matrix (blocked since Jan 14, ask Theo).

- **Second Chance Act (P.L. 110-199)** — governs federal grant eligibility for reentry programs
- **PREA** — technically applies only to physical facilities but some funders cross-reference it anyway
- **FERPA** — applies when participants are enrolled in accredited educational programs. Fun edge case: what if it's a GED program inside the facility? Still unclear. CR-2291 partially addresses this.
- **42 CFR Part 2** — applies if any substance use program data touches the platform. Fatima flagged this in March, still need legal sign-off.
- **State DOC data governance policies** — varies wildly. California alone has three conflicting frameworks. Bonne chance.

---

## 2. CR-2291 — Data Handling Amendment

CR-2291 was introduced after the Q3 2025 audit flagged ambiguity in how participant pitch recordings were classified. Short version: recordings are now treated as **personally identifiable program data**, not just media assets.

What this means operationally:

- All pitch video/audio files must be stored in the encrypted tier (see `infra/storage_config.yaml`, line ~84)
- Retention limit: **18 months post-program-exit**, then hard delete — no soft deletes, no archival copies in S3 Glacier unless explicitly authorized by the participant AND the facility administrator
- Access logs for pitch recordings must be written to the immutable audit trail (see Section 4)
- Exporting recordings requires dual-sign-off: one platform admin + one DOC-designated data officer

There was a whole debate about whether pitch *transcripts* fall under CR-2291 or not. Current answer: yes, they do. Don't let anyone tell you otherwise.

> **Note for grant committees:** If your funding agreement predates March 2026, you may be operating under the old classification. You need to migrate. It's not optional. Contact compliance@prisonpitch.io.

---

## 3. Audit Trail Requirements

Every action taken on participant data must be logged. Non-negotiable. We learned this the hard way in the DoJ review.

### 3.1 What Must Be Logged

| Event Type | Fields Required | Retention |
|---|---|---|
| Login / session start | user_id, facility_id, timestamp, IP | 7 years |
| Participant record access | accessor_id, participant_token, record_type, timestamp | 7 years |
| Pitch submission | participant_token, submission_id, reviewer_ids, timestamp | 7 years |
| Export / download | accessor_id, export_type, destination, timestamp, approver_id | 7 years |
| Record deletion | initiator_id, record_ref, deletion_reason_code, dual_auth_tokens | Permanent |

**Permanent** means permanent. Do not let the infra team add a TTL to the deletions table. This came up in JIRA-8827 and the answer was no.

### 3.2 Immutability

Audit logs must be written to an append-only store. We're currently using a PostgreSQL table with trigger-based write protection plus an async copy to the compliance S3 bucket (`pp-audit-prod-us-east-1`). Not perfect but survives most threat models.

// пока не трогай логику репликации — работает и ладно

If a grantor asks whether logs are truly immutable: they are tamper-evident, not cryptographically immutable. That's an honest answer. Don't oversell it. Marcus got us into trouble in the Denver pilot by promising a blockchain audit trail that does not exist and will not exist.

### 3.3 Log Format

Logs are emitted as JSON Lines. Example:

```
{"ts":"2026-02-14T03:17:44Z","event":"record_access","accessor":"usr_8821","facility":"fac_CO_003","participant_token":"pt_anon_4490f","record_type":"pitch_video","request_id":"req_f9a3c"}
```

Timestamps are always UTC. If someone sends you logs in local time, reject them.

---

## 4. Report Formats for Grant Committees

Depending on your funder, you'll need one of three report formats. We tried to standardize this but every committee has opinions.

### 4.1 Federal Grants (BJA / DOJ)

Use the **Standard Program Activity Report (SPAR)** format. Export from the admin dashboard under Reports → Federal Compliance → SPAR. Quarterly cadence. Due 30 days after quarter end.

Fields that funders always ask about and are always fine:
- Unique participants served (deduplicated by SSN-hash, NOT by name — do not send names)
- Program completion rate
- Pitch submission count
- Mentor engagement hours

Fields that will get you questions:
- "Technology platform costs" — just be honest, it's a SaaS fee
- "Data residency" — US-only, us-east-1 and us-west-2. Yes I know the backup briefly touched eu-west-1 in November. That was a mistake and it's documented in the incident report.

### 4.2 State Grants

No standardization. أتمنى لو كان هناك نموذج موحد، حياتنا كانت ستكون أسهل بكثير. Each state contract should have the report template attached as an exhibit. If it doesn't, ask your state program officer — don't improvise a format.

Known state-specific quirks:
- **Texas**: wants participant counts broken down by offense category. We do not collect offense category. Push back on this.
- **New York**: DOCCS wants a separate data processing agreement signed every fiscal year. It's in `legal/dpa_templates/ny_doccs_2026.docx` (password: ask Renata, she rotated it in February)
- **Colorado**: Fine, no weird requirements, 10/10

### 4.3 Private / Foundation Grants

Usually the most flexible but also the most likely to ask for qualitative narrative. Keep a bank of anonymized participant success stories — NOT real names, use the generated aliases the platform assigns. The system generates them deterministically from participant tokens so they're consistent across reports.

---

## 5. Participant Consent and Data Rights

Participants must provide informed consent before any data is collected. Consent must be:

1. Written (paper or electronic — electronic requires accessibility accommodation process per ADA)
2. In plain language — reading level max 6th grade. We have the consent form translated into Spanish and Haitian Creole. Mandarin is in progress. TODO: Vietnamese, there's a large population at several partner facilities.
3. Revocable at any time — revocation must trigger a data deletion workflow within 72 hours

Participants have the right to:
- Know what data is held about them
- Request deletion (subject to legal hold exceptions — see `docs/legal_hold_policy.md`)
- Receive a copy of their pitch submissions

We do NOT sell participant data. We do not share it with employers, background check companies, or law enforcement except under valid legal process. This is in the ToS and the BAA. If a funder asks you to share participant-level data with them, the answer is no and you should loop in legal.

---

## 6. Security Baseline

Grant committees increasingly ask for security attestations. Current status:

- **SOC 2 Type II**: in progress, target Q3 2026 (was supposed to be Q1, auditor scheduling was a nightmare)
- **Penetration test**: completed 2025-11-08, report available under NDA to qualified funders
- **Encryption**: AES-256 at rest, TLS 1.2+ in transit. TLS 1.0/1.1 disabled. Yes really.
- **MFA**: required for all admin accounts. Participant accounts use facility-managed authentication.
- **Vulnerability disclosure**: security@prisonpitch.io — we actually read this one

We do not currently have FedRAMP authorization. If a funder requires FedRAMP, that is a deal-killer for now. Put it in the pipeline for 2027 maybe.

---

## 7. Common Audit Findings and Responses

Things auditors always flag:

**Finding: "Logging gaps between 2025-08-03 and 2025-08-07"**
Response: Known issue, documented in incident report INC-2025-0031. We had a log pipeline failure during a migration. Reconstructed logs from application-layer backups where possible. Full explanation in the incident report, available on request.

**Finding: "Participant token not present in X% of early records"**
Response: Tokens were introduced in v0.4.2 (deployed 2024-09). Records before that date use legacy IDs. Mapping table exists in `db/migrations/0047_legacy_id_bridge.sql`. これは既知の問題です、心配しないで。

**Finding: "Third-party sub-processors not fully documented"**
Response: Current sub-processor list is at `docs/sub_processors.md`. It was out of date as of January, Renata updated it March 15. If you got a copy before March 15 ask for the new one.

---

## 8. Contact and Escalation

| Role | Contact | Notes |
|---|---|---|
| Compliance lead | fatima@prisonpitch.io | primary contact for all grant committee questions |
| Legal | legal@prisonpitch.io | DPA negotiations, legal hold requests |
| Security | security@prisonpitch.io | pen test reports, vuln disclosure |
| CTO (last resort) | marcus@prisonpitch.io | do not email Marcus directly about reporting deadlines, he will not respond in time |

For urgent audit requests (exam starting within 48 hours): call the compliance hotline. Number is in 1Password under "Compliance Hotline" — I'm not putting it in a public doc.

---

*This document is internal to PrisonPitch and its authorized grant partners. Do not distribute externally without review. If you found this on GitHub, hi, please email compliance@prisonpitch.io.*