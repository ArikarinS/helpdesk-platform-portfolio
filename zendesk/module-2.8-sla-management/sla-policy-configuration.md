# SLA Policy Configuration

## Policy details
| Setting | Configured value |
|---|---|
| Policy name | Crypto Support - High Priority SLA |
| Policy condition | Ticket Group is Support |
| Priority condition | Not used as a policy condition |
| Policy order | Moved above the built-in Set first reply time policy |

## Configured metric targets
All values below were entered during the training exercise.

| Metric | Urgent | High | Normal | Low |
|---|---:|---:|---:|---:|
| First reply time | 15 minutes | 1 hour | 4 hours | 8 hours |
| Total resolution time | 4 hours | 8 hours | 24 hours | 48 hours |
| Periodic update time | 1 hour | 2 hours | 4 hours | 8 hours |

## Configuration summary
1. Open Admin Center.
2. Navigate to **Objects and rules → Business rules → Service level agreements**.
3. Create the custom SLA policy.
4. Scope it to tickets where **Ticket → Group → Is → Support**.
5. Add First reply time and enter the four priority targets.
6. Add Total resolution time and enter the four priority targets.
7. Add Periodic update time and enter the four priority targets.
8. Save the policy.
9. Move **Crypto Support - High Priority SLA** above **Set first reply time**.

## Why Priority was not added as a policy condition
Priority-specific targets were configured inside each SLA metric. The policy was scoped to the Support group, while the selected target depends on the ticket's priority.

## Interpretation
These are the values entered in the training account, not universal SLA recommendations. Real service targets should reflect customer commitments, staffing, operating hours, ticket types and operational capacity.