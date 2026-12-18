# Zendesk Learning Track

This directory documents the guided Zendesk learning and practical support-operations exercises.

## Curriculum progress

| Module | Topic | Learning / practical status |
|---|---|---|
| 2.1 | Explore the Agent Workspace | Completed |
| 2.2 | Create Your First Ticket | Completed; created a simulated ETH deposit ticket |
| 2.3 | Managing Zendesk Tickets | Completed; practical exercise and assessment 4/4 |
| 2.4 | Agent Assignment & Group Management | Completed; practical exercise and assessment 4/4 |
| 2.5 | Views and Ticket Queues | Completed; practical exercise and assessment 4/4 |
| 2.6 | Macros and Canned Responses | Module completed; assessment 4/4. Practical configuration limitations are documented accurately. |
| 2.7 | Triggers and Automations | Module completed; assessment 4/4. Trigger design completed as an exercise; it was not activated/deployed. |
| 2.8 | SLA Management | Completed; custom policy configured and successfully validated on a new test ticket |
| [2.9](module-2.9-reporting-analytics/README.md) | Reporting and Analytics | Completed; four practical reports created, run, saved and documented |
| [2.10](module-2.10-knowledge-management/README.md) | Help Center and Knowledge Base | Completed; lessons 2.10.1–2.10.7 and final consolidation assessment 4/4; public article, permissions, search and maintenance documented |
| [2.11](module-2.11-omnichannel-support/README.md) | Omnichannel Support and Agent Workspace | In progress; Messaging Web Widget configuration saved, post-save verification pending |
| 2.12 | Administration, QA and Final Assessment | Upcoming |

## Assessment record and evidence quality

The recorded 4/4 assessments are Modules 2.3–2.7. The retained detail differs by module:

- **2.3 and 2.4:** concept-level summaries recovered from prior assessment records; not verbatim questions or choices.
- **2.5:** topic coverage retained, but original question wording and answer choices are unavailable.
- **2.6 and 2.7:** scores retained; original questions, choices and answer-level feedback are unavailable.
- **2.8:** practical SLA policy application was validated; no assessment score is claimed.

This distinction is intentional. Missing quiz content is not recreated as if it were the original assessment.

## Module documentation

- [2.1 — Explore the Agent Workspace](module-2.1-agent-workspace/README.md)
- [2.2 — Create Your First Ticket](module-2.2-create-first-ticket/README.md)
- [2.3 — Managing Zendesk Tickets](module-2.3-ticket-management/README.md)
- [2.4 — Agent Assignment & Group Management](module-2.4-assignment-groups/README.md)
- [2.5 — Views and Ticket Queues](module-2.5-views-ticket-queues/README.md)
- [2.6 — Macros and Canned Responses](module-2.6-macros-canned-responses/README.md)
- [2.7 — Triggers and Automations](module-2.7-triggers-automations/README.md)
- [2.8 — SLA Management](module-2.8-sla-management/README.md)
- [2.9 — Reporting and Analytics](module-2.9-reporting-analytics/README.md)
- [2.10 — Help Center and Knowledge Management](module-2.10-knowledge-management/README.md)
- [2.11 — Omnichannel Support and Agent Workspace](module-2.11-omnichannel-support/README.md)

## Module 2.9 — Reporting and Analytics

Four practical reports were created, run and saved in Zendesk Explore using the Support: Tickets [default] dataset:

1. **Ticket Volume by Status – Last 30 Days**
   - Metric: Tickets — Count; Rows: Ticket status; Filter: Ticket created — Last 30 days.
   - Observed result: Open — 2; Pending — 2; total — 4.

2. **Ticket Volume by Date – Last 30 Days**
   - Metric: Tickets — Count; Trend by: Ticket created — Date; Filter: Ticket created — Last 30 days; Line chart.
   - Observed result: 2 tickets on 2026-12-06 and 2 on 2026-12-14.

3. **Tickets by Assignee – Last 30 Days**
   - Metric: Tickets — Count; Rows: Assignee name; Filter: Ticket created — Last 30 days.
   - Observed result: Sameeya Ranjan — 4 tickets.

4. **Tickets by Group – Last 30 Days**
   - Metric: Tickets — Count; Rows: Ticket group; Filter: Ticket created — Last 30 days.
   - Observed result: Support — 4 tickets.

The small trial dataset limits interpretation. These exercises demonstrate report construction and configuration, not production KPI performance. Full exercise details are in the [Module 2.9 README](module-2.9-reporting-analytics/README.md) and [practical findings](module-2.9-reporting-analytics/findings.md).

## Documentation standard

For each module, record the objective, concepts, configuration actually performed, validation method, observed result, limitations and follow-up work. Distinguish between a completed assessment, a partially completed practical, a designed workflow and a deployed configuration.
