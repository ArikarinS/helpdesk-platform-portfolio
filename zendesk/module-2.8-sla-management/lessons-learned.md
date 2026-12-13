# SLA Management — Lessons Learned

## Issue 1: Priority and Type were not visible on the ticket form
**Symptom:** The standard Priority and Type fields were active but did not appear in the ticket creation form.

**Investigation:** The Default Ticket Form was inspected.

**Resolution:** Priority and Type were added to the Default Ticket Form.

**Lesson:** A standard field can be active in the account but still need to be included on the ticket form used by agents.

## Issue 2: Built-in SLA policy appeared in ticket Events
**Symptom:** The original test ticket Events showed the built-in **Set first reply time** policy instead of the custom training policy.

**Investigation:** The SLA policy list was reviewed. The custom policy was below the built-in policy.

**Resolution:** The custom **Crypto Support - High Priority SLA** policy was moved to the top. A new matching test ticket was created.

**Validation:** The new ticket Events displayed **SLA Policy — Crypto Support - High Priority SLA**.

**Lesson:** Review policy ordering when multiple SLA policies can match. After changing policy order, use a fresh ticket to validate the new evaluation result.

## Issue 3: Locating SLA indicators
The ticket properties panel did not provide the expected visible SLA indicator during the exercise. The learner added **Next SLA Breach** as a column in a Zendesk View and used ticket Events as the evidence that the intended policy had been applied.

## Key takeaways
- Verify field availability on the actual ticket form, not only in field administration.
- Verify policy conditions against the ticket's saved values.
- Check SLA policy ordering where multiple policies can match.
- Use a newly created test ticket after policy-order changes.
- Use ticket Events to confirm the applied policy.
- Distinguish policy application from later fulfilment or breach of individual metrics.

## Follow-up validation
A future exercise can observe a ticket's metric state through first reply, periodic update and resolution events. This would provide additional evidence of metric fulfilment and breach behaviour.