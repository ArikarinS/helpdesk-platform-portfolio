<div align="center">

# HELP DESK OPERATIONS LAB

**SUPPORT SYSTEMS PORTFOLIO**

[![Zendesk](https://img.shields.io/badge/Platform-Zendesk-17494D?style=flat-square)](https://www.zendesk.com/)
![Learning](https://img.shields.io/badge/Track-In%20Progress-2563EB?style=flat-square)
![Modules](https://img.shields.io/badge/Modules-10%2F12-0F766E?style=flat-square)
![Assessments](https://img.shields.io/badge/Assessments-5%20%7C%204%2F4-15803D?style=flat-square)

**From ticket handling to support operations.**

[Explore the website source](index.html) · [Browse Zendesk labs](zendesk/README.md) · [Assessment record](#assessment-record)

</div>

---

A practical learning portfolio documenting hands-on study of customer support and service-management platforms. It records configurations, workflow exercises, troubleshooting, assessments and lessons learned.

## Purpose
Demonstrate applied understanding of helpdesk operations and support-platform administration through documented practice, not course-completion claims alone.

## Platform learning tracks
| Platform | Status | Scope |
|---|---|---|
| Zendesk | In progress | Agent workspace, ticket operations, views, macros, triggers, automations, SLAs, reporting, Help Center, omnichannel and administration |
| Freshdesk | Planned | Ticket lifecycle, routing, automation, knowledge base and reporting |
| Intercom | Planned | Inbox, conversations, workflows, customer messaging and automation |
| Jira Service Management | Planned | Requests, incidents, queues, SLAs and engineering handoffs |

## Zendesk curriculum roadmap

Ten modules (2.1–2.10) are completed learning milestones, with practical completion varying by module. Module 2.8 has a completed configuration and successful policy-application test; Module 2.10 has a published knowledge-base article and a 4/4 consolidation assessment.

| Module | Topic | Status |
|---|---|---|
| [2.1](zendesk/module-2.1-agent-workspace/README.md) | Explore the Agent Workspace | Completed |
| [2.2](zendesk/module-2.2-create-first-ticket/README.md) | Create Your First Ticket | Completed; practical ticket created |
| [2.3](zendesk/module-2.3-ticket-management/README.md) | Managing Zendesk Tickets | Completed; practical exercise and assessment 4/4 |
| [2.4](zendesk/module-2.4-assignment-groups/README.md) | Agent Assignment & Group Management | Completed; practical exercise and assessment 4/4 |
| [2.5](zendesk/module-2.5-views-ticket-queues/README.md) | Views and Ticket Queues | Completed; practical exercise and assessment 4/4 |
| [2.6](zendesk/module-2.6-macros-canned-responses/README.md) | Macros and Canned Responses | Module completed; assessment 4/4; practical scope and limitations documented |
| [2.7](zendesk/module-2.7-triggers-automations/README.md) | Triggers and Automations | Module completed; assessment 4/4; trigger design documented as an exercise, not deployed |
| [2.8](zendesk/module-2.8-sla-management/README.md) | SLA Management | Completed; custom policy configured and validated on a new test ticket |
| [2.9](zendesk/module-2.9-reporting-analytics/README.md) | Reporting and Analytics | Completed; four practical reports created, run, saved and documented |
| [2.10](zendesk/module-2.10-knowledge-management/README.md) | Help Center and Knowledge Base | Completed; final consolidation assessment 4/4 |
| [2.11](zendesk/module-2.11-omnichannel-support/README.md) | Omnichannel Support and Agent Workspace | In progress; Messaging Web Widget configuration saved, post-save verification pending |
| 2.12 | Administration, QA and Final Assessment | Upcoming |

## Assessment record

Five completed knowledge checks are recorded for Modules 2.3–2.7, each with a score of **4/4**. The repository distinguishes retained assessment detail from reconstructed summaries:

| Module | Recorded result | Available question-level detail |
|---|---:|---|
| 2.3 — Ticket Management | 4/4 | Recovered concept summary; not verbatim wording |
| 2.4 — Assignment & Groups | 4/4 | Recovered concept summary; not verbatim wording |
| 2.5 — Views & Queues | 4/4 | Topic coverage only; original questions unavailable |
| 2.6 — Macros | 4/4 | Score recorded; original questions and answers unavailable |
| 2.7 — Triggers & Automations | 4/4 | Score recorded; exact questions and answers unavailable |
| 2.8 — SLA Management | No score claimed | Practical policy-application validation documented |

For Modules 2.3 and 2.4, the assessment notes are reconstructed from retained concept-level records and are explicitly not verbatim transcripts. For Modules 2.5–2.7, missing questions or answers have not been invented. See the [assessment record on the portfolio website](index.html#assessments) and individual module notes.

## Featured practical validation

**Custom SLA policy:** `Crypto Support - High Priority SLA`

A new matching test ticket was created with High priority and the Support group. The ticket Events confirmed that the custom policy was applied. This verifies policy application, not that all configured SLA targets were subsequently met or breached.

## Latest Module 2.9 reporting exercise

Created and saved a custom Zendesk Explore report, **Ticket Volume by Status – Last 30 Days**, using the Support: Tickets dataset, Tickets — Count metric, Ticket status rows and a Last 30 days ticket-created filter. The validation output showed 2 Open and 2 Pending tickets (4 total) at the time of the run. Configuration, results and learning notes are documented in the [Module 2.9 lab](zendesk/module-2.9-reporting-analytics/README.md); the module remains in progress.

## How practical work is documented
Each module records the objective, concepts, actual configuration, validation method, observed result, limitations and lessons learned. A designed workflow is not described as deployed unless it was actually configured and tested.

## Repository structure
```text
.
├── README.md
├── zendesk/
│   ├── README.md
│   ├── module-2.1-agent-workspace/
│   ├── module-2.2-create-first-ticket/
│   ├── module-2.3-ticket-management/
│   ├── module-2.4-assignment-groups/
│   ├── module-2.5-views-ticket-queues/
│   ├── module-2.6-macros-canned-responses/
│   ├── module-2.7-triggers-automations/
│   └── module-2.8-sla-management/
├── freshdesk/
├── intercom/
├── jira-service-management/
└── resources/
```

## Evidence and accuracy
- All customer, ticket and transaction details in labs are fictional training examples.
- Screenshots must be reviewed for personal information and sensitive data before publication.
- Training exercises do not imply production deployment, vendor certification or paid professional accreditation.

## Current milestone
**Latest completed learning milestone — Zendesk Module 2.10:** Built a public crypto-wallet knowledge base with article permissions, HTML-based expandable FAQs, search validation and a maintenance routine. Final consolidation assessment: **4/4**. Module 2.11 Messaging Web Widget configuration is underway.

## Next steps
Complete post-save verification and evidence capture for Module 2.11, then proceed to Module 2.12 — Administration, QA and Final Assessment.