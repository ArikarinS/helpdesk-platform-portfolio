# Zendesk Module 2.8 — SLA Management

**Status:** Completed practical configuration and validation  
**Platform:** Zendesk Support  
**Exercise data:** Fictional training ticket and customer scenario

## Objective
Create a custom SLA policy for tickets assigned to the Support group, then verify that the policy is applied to a newly created matching ticket.

## What was learned
- SLA policies define measurable service targets.
- Reply, update and resolution metrics measure different parts of the support lifecycle.
- Policy conditions determine which tickets are eligible.
- Priority-specific targets are configured within SLA metrics in this exercise.
- SLA policy ordering matters when more than one policy can match.
- Ticket Events can verify which SLA policy was applied.
- A new ticket is a cleaner validation case after policy order changes because an existing ticket may retain earlier event history.

## Case-study files
- [SLA policy configuration](sla-policy-configuration.md)
- [Test case and validation](sla-test-case.md)
- [Lessons learned and troubleshooting](lessons-learned.md)

## Outcome
A custom policy named **Crypto Support - High Priority SLA** was saved and moved above the built-in **Set first reply time** policy. A newly created test ticket matched the policy conditions, and its Events showed:

> SLA Policy — Crypto Support - High Priority SLA

This confirms that the custom policy was applied to the test ticket.

## Scope and limitations
This was a guided training exercise in a Zendesk account. The scenario used fictional ticket content. The documented targets are training values, not recommended universal targets or contractual commitments. This case study does not claim a production rollout or formal Zendesk certification.

## Screenshot evidence
Screenshots are stored in [screenshots/](screenshots/):

| File | Evidence |
|---|---|
| [SLA-01_Policy-List.png](screenshots/SLA-01_Policy-List.png) | Saved custom policy appears in the SLA policy list. |
| [SLA-02_Policy-Conditions.png](screenshots/SLA-02_Policy-Conditions.png) | Policy condition: Ticket Group is Support. |
| [SLA-03_First-Reply-and-Update-Targets.png](screenshots/SLA-03_First-Reply-and-Update-Targets.png) | First-reply and periodic-update targets by priority. |
| [SLA-04_Total-Resolution-Targets.png](screenshots/SLA-04_Total-Resolution-Targets.png) | Total-resolution targets by priority. |
| [SLA-05_SLA-Timer-High-Priority-Ticket.png](screenshots/SLA-05_SLA-Timer-High-Priority-Ticket.png) | SLA timer state on the high-priority test ticket. |
| [SLA-06_Normal-Priority-Ticket-View.png](screenshots/SLA-06_Normal-Priority-Ticket-View.png) | Ticket appears as Normal in the view, with a green SLA indicator. |
| [SLA-07_High-Priority-Ticket-View.png](screenshots/SLA-07_High-Priority-Ticket-View.png) | After changing priority to High and submitting, the view shows High and the SLA indicator is red. |

