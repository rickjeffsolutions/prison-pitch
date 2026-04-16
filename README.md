# PrisonPitch
> Because entrepreneurship shouldn't stop at the gate.

PrisonPitch is a full-stack SaaS platform for correctional facilities to manage inmate entrepreneurship programs end-to-end. It handles everything from business plan intake to mentor matching, seed fund disbursements, and post-release success tracking — all in one place, with the compliance output that grant committees actually need. This software will do more for reentry outcomes than any policy memo ever written.

## Features
- Business plan submission portal with structured review queues and scoring rubrics
- Automated mentor pairing across a network of 400+ verified volunteer mentors, matched by industry and geography
- Seed fund disbursement tracking with full audit trails and configurable approval workflows
- Native integration with major case management systems so nothing lives in a spreadsheet ever again
- Reentry success dashboards — recidivism deltas, employment rates, revenue generated post-release. The numbers that matter.

## Supported Integrations
Tyler Technologies Supervision, Salesforce Nonprofit Cloud, Stripe Connect, DocuSign, NOTIS CMS, Apricot by Bonterra, ReentryNet, GrantVault, AWS GovCloud, Twilio, VeriCase API, FundBridge

## Architecture
PrisonPitch is built on a Node.js microservices backbone with a React frontend, deployed on AWS GovCloud to meet FedRAMP compliance requirements. Business-critical transactional data — disbursements, audit logs, fund allocations — lives in MongoDB, chosen for its horizontal scaling and schema flexibility across facility configurations. Redis handles long-term mentor relationship graphs and participant program history. Every service communicates over an internal gRPC mesh; nothing is exposed that doesn't need to be.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.