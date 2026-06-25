# PrisonPitch

[![Deploy Status](https://img.shields.io/badge/deploy-v2.7.1--stable-brightgreen)](https://deploy.prisonpitch.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Integrations](https://img.shields.io/badge/integrations-14-blue)](./docs/integrations.md)

> Connecting incarcerated entrepreneurs with mentors, investors, and resources to build real businesses before, during, and after release.

<!-- updated badge from v2.6.x → v2.7.1 per PP-338, also finally bumped integration count — was wrong for like 3 months -->

---

## What is PrisonPitch?

PrisonPitch is a platform for incarcerated founders to develop, pitch, and iterate on business ideas with real mentor feedback. We partner with correctional facilities, reentry programs, and volunteer mentor networks to close the gap between a great idea and a real company.

Think of it as a startup accelerator that doesn't care where you're sitting right now.

---

## Current Scale

- **4,300+ active mentors** across 38 states (was 2,100 last quarter — growth has been insane, honestly not prepared for it)
- **14 third-party integrations** (legal aid APIs, VINE, reentry case management, DOC scheduling, and more — see `/docs/integrations.md`)
- **12 partner facilities** with on-site tablet access
- **~900 active pitches** in review at any given time

---

## Features

### Core

- Structured pitch builder with guided prompts
- Async mentor review queue with audio/text feedback
- Peer cohort groups (facility-scoped)
- Document vault — business plans, LLC filings, market research
- Reentry timeline planner tied to release dates

### New in v2.7.x — Live Compliance Dashboard (WebSocket)

Finally shipped this. Took way longer than it should have — see the notes in `compliance/ws_handler.go` about the DOC API rate limits (pas drôle du tout, merci beaucoup Oklahoma).

The compliance dashboard now streams real-time status updates over WebSocket connections:

```
wss://api.prisonpitch.io/ws/compliance/:facilityId
```

Facilities and case managers can monitor:
- Active session counts per unit
- Mentor response SLA tracking (live)
- Flagged content review queue depth
- DOC integration heartbeat / sync status

The dashboard auto-reconnects on drop, handles partial facility outages gracefully, and buffers up to 90s of missed events on reconnect. Frontend is in `packages/dashboard/` — it's React but don't judge me, it was 2020 and we were moving fast.

> **Note:** Compliance WS is currently gated behind the `ENABLE_COMPLIANCE_WS=true` env flag. Will remove the gate in v2.8.0 once Oklahoma finishes their security review. (They've been "finishing" since March.)

---

## Integrations (14 total)

| # | Service | Purpose |
|---|---------|---------|
| 1 | VINE Network | Victim notification + inmate status |
| 2 | Case Commons | Reentry case management sync |
| 3 | Docusign | Remote document signing |
| 4 | Stripe (escrow mode) | Business funding disbursement |
| 5 | Twilio | SMS alerts for mentors + family |
| 6 | LexisNexis | Business entity verification |
| 7 | Salesforce Nonprofit | Partner org CRM |
| 8 | Google Workspace | Mentor onboarding docs |
| 9 | Zendesk | Support tickets |
| 10 | Plaid | Bank account linking (post-release) |
| 11 | Lob | Physical mail delivery to facilities without tablets |
| 12 | Calendly | Mentor scheduling |
| 13 | Segment | Analytics / funnel tracking |
| 14 | SendGrid | Transactional email |

<!-- integrations 12-14 were added in v2.6.3 but nobody updated this table until now. ugh -->

---

## Tech Stack

- **Backend:** Go 1.22, Postgres 15, Redis 7
- **Frontend:** React 18, Tailwind, Vite
- **Infra:** Fly.io (app), Supabase (auth + storage), Cloudflare (CDN/WAF)
- **WS layer:** gorilla/websocket with custom reconnect protocol — see `RFC_ws_compliance_v2.md` if you actually want to understand it

---

## Local Dev

```bash
cp .env.example .env
# fill in your keys — don't use prod keys locally, ask Renata for the dev Stripe account
docker compose up -d
go run ./cmd/server
```

Frontend:
```bash
cd packages/dashboard
npm install
npm run dev
```

WebSocket dev mode hits `ws://localhost:8080/ws/compliance/TEST_FACILITY` by default.

---

## Environment Variables

See `.env.example` for the full list. Critical ones:

```
DATABASE_URL=
REDIS_URL=
STRIPE_SECRET_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
SENDGRID_API_KEY=
VINE_API_KEY=
ENABLE_COMPLIANCE_WS=true
```

Don't commit your `.env`. I know, I know. (PP-201 was literally just that.)

---

## Deployment

We deploy via GitHub Actions on merge to `main`. Fly.io handles rollouts with 0-downtime deploys.

Current prod: **v2.7.1** — deployed 2026-06-24, all green.

Staging: auto-deploys from `develop` branch. Staging DB resets every Sunday at 3am UTC.

---

## Contributing

Open an issue or DM `@mwangi` on our internal Slack if you're not sure where to start. We have good first issues tagged — mostly frontend stuff, compliance dashboard needs some love on mobile breakpoints.

Code style: `gofmt` for Go, Prettier defaults for JS/TS. PR reviews usually within 48h, slower on weekends.

---

## License

MIT. Do whatever you want, just don't use it to build something that makes things harder for incarcerated people. That would be extremely uncool.