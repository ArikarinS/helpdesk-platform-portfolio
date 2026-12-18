# Module 2.11 — Omnichannel Support and Agent Workspace

**Status:** In progress — Messaging Web Widget configuration saved; post-save verification and evidence capture pending.  
**Platform:** Zendesk Admin Center — Messaging

## Objective

Configure the Messaging Web Widget as part of the Nexa Wallet support environment, including business hours, queue information, Help Center authentication and Help Center installation behaviour.

## Configuration recorded

The following settings were selected during the exercise and the user confirmed saving the configuration:

| Setting | Configured value |
|---|---|
| Business hours | 9:00 AM–6:00 PM IST |
| Working days | Monday–Friday |
| Weekends | Closed |
| Show estimated wait time | Enabled |
| Show queue position | Enabled |
| Help Center authentication | Enabled |
| Automatic Help Center embedding | Enabled |
| External website installation | Not configured / not required |

The channel was named **Crypto Wallet Support – Web Widget** and the Brand selection was **NA**.

## Rationale

- A weekday support schedule provides a defined availability window for the training environment.
- Estimated wait time and queue position provide customers with clearer expectations while waiting.
- Help Center authentication is retained for customers accessing the widget through the authenticated Help Center.
- Automatic Help Center embedding is appropriate for this exercise. A separate external website installation is not required.

## Validation still required

The user supplied a business-hours screenshot and a short screen recording. The screenshot shows the selected **Crypto Support – India** schedule, Monday–Friday 9 AM–6 PM, Saturday and Sunday closed, and timezone **Chennai**. The recording shows the green **Changes saved** notification after saving. This verifies that the business-hours configuration was saved. The user subsequently supplied three screenshots showing the expanded Wait time, Authentication and Installation sections. These confirm that **Show estimated wait time** and **Show queue position** are enabled; **Automatically embed Web Widget in your help center** and **Turn on help center authentication** are enabled; and the external domain allowlist restriction is disabled. The Authentication panel also shows **Remember history** selected for unauthenticated customers. Before marking the module complete:

1. Review the post-save Messaging settings screen.
2. Confirm that the selected settings persisted.
3. Capture and add the final evidence screenshots.

## Evidence plan

Recommended evidence set (reviewed from user uploads):

- `M211-01_Business-Hours.png` — weekday schedule showing 9:00 AM–6:00 PM IST, weekends closed, timezone Chennai.
- `M211-02_Wait-Time-Settings.png` — estimated wait time and queue position enabled.
- `M211-03_Authentication-Settings.png` — Remember history selected for unauthenticated customers; Help Center authentication is confirmed in the Installation screenshot.
- `M211-04_Installation-Settings.png` — automatic Help Center embedding and Help Center authentication enabled; domain allowlist restriction disabled.

The screenshots have been reviewed in this conversation, but their binary image files have not yet been committed to GitHub. Screenshots should exclude unnecessary account details and any customer or sensitive information. Do not claim that an external website installation was tested.

## Current outcome

The user has saved the configuration. Business hours, wait-time options, Help Center authentication and automatic Help Center embedding have now been visually verified from the supplied screenshots. The external domain allowlist restriction is off. The screenshot evidence has been reviewed but not yet uploaded as binary files to GitHub. No external website installation is part of this exercise.
