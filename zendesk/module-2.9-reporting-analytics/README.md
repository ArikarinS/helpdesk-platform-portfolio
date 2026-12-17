# Module 2.9 — Reporting and Analytics

**Status:** Practical exercise set completed  
**Platform:** Zendesk Explore  
**Dataset used:** Support: Tickets [default]

## Practical exercise 1 — Ticket volume by status

### Objective
Build, run and save a basic report that counts tickets by current status over a defined creation-date window.

### Report configuration
| Setting | Configuration |
|---|---|
| Report title | Ticket Volume by Status – Last 30 Days |
| Dataset | Support: Tickets [default] |
| Metric | Tickets — Count |
| Rows | Ticket status |
| Filter | Ticket created — Last 30 days |
| Visualization | Table |

### Validation result
The report was run successfully and returned:

| Ticket status | Tickets |
|---|---:|
| Open | 2 |
| Pending | 2 |
| **Total** | **4** |

These are the values visible at the time of the exercise, not a permanent operational baseline.

### Completion evidence
- Report was renamed and saved in Zendesk Explore.
- Evidence screenshots are committed in this module's `screenshots/` directory:
  - [RA-01 — Report Builder Configuration](screenshots/RA-01_Report-Builder-Configuration.png)
  - [RA-02 — Ticket Volume Results](screenshots/RA-02_Ticket-Volume-Results.png)

## Practical exercise 2 — Ticket volume trend by date

### Objective
Visualise ticket creation volume over time using a date attribute and a line chart.

### Report configuration
| Setting | Configuration |
|---|---|
| Report title | Ticket Volume by Date – Last 30 Days |
| Dataset | Support: Tickets [default] |
| Metric | Tickets — Count |
| Trend by | Ticket created — Date |
| Filter | Ticket created — Last 30 days |
| Visualization | Line |

### Validation result
The report was run and saved successfully. The displayed result showed 2 tickets at each of the two dates visible in the chart: 2026-12-06 and 2026-12-14. The line was flat at 2 across the displayed interval.

This is a small trial-account dataset. It demonstrates how to configure a time-based trend; it does not establish a meaningful trend or performance conclusion.

## Practical exercise 3 — Tickets by assignee

### Objective
Count tickets by assigned agent and restrict the report to tickets created within the last 30 days.

### Report configuration
| Setting | Configuration |
|---|---|
| Report title | Tickets by Assignee – Last 30 Days |
| Dataset | Support: Tickets [default] |
| Metric | Tickets — Count |
| Rows | Assignee name |
| Filter | Ticket created — Last 30 days |
| Visualization | Table |

### Validation result
The report was run and saved successfully. The visible result showed **Sameeya Ranjan — 4 tickets**.

This is the current trial-account sample and should not be treated as a measure of individual productivity or a production KPI.

### Evidence
- [RA-05 — Tickets by Assignee Report Setup](screenshots/RA-05_Tickets-by-Assignee-Report-Setup.png)
- [RA-06 — Tickets by Assignee Results](screenshots/RA-06_Tickets-by-Assignee-Results.png)

## Practical exercise 4 — Ticket volume by group

### Objective
Count tickets by support group for the last 30 days.

### Report configuration
| Setting | Configuration |
|---|---|
| Report title | Tickets by Group – Last 30 Days |
| Dataset | Support: Tickets [default] |
| Metric | Tickets — Count |
| Rows | Ticket group |
| Filter | Ticket created — Last 30 days |
| Visualization | Table |

### Validation result
The report was run and saved successfully. The visible result showed **Support — 4 tickets**.

The screenshot supplied during the exercise confirmed the saved report title, metric, row attribute, date filter and result.

## Learning outcomes

- Select an appropriate metric to count tickets.
- Use ticket attributes to group results by status, date, assignee and group.
- Apply a creation-date filter to define a reporting window.
- Choose a table for categorical breakdowns and a line chart for time-based trends.
- Run, validate, rename and save reports in Zendesk Explore.
- Interpret small trial-account datasets cautiously.

## Accuracy and privacy

All counts are point-in-time observations from the training account. They are not production KPIs and should not be used to infer agent productivity or service quality. Review screenshots for customer or account data before making the repository public.

## Module status

The four practical exercises in this Module 2.9 sequence are complete. Any additional course assessment or lesson should be recorded separately if it appears in the user's curriculum.
