# Module 2.9 — Reporting and Analytics

**Status:** In progress  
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
- Both evidence screenshots are committed in this module's `screenshots/` directory:
  - [RA-01 — Report Builder Configuration](screenshots/RA-01_Report-Builder-Configuration.png)
  - [RA-02 — Ticket Volume Results](screenshots/RA-02_Ticket-Volume-Results.png)

### Learning notes
- A metric defines what is measured; a row attribute groups the result.
- A date filter limits the reporting population.
- The Support: Tickets dataset reports ticket-level information; it should not be confused with the Updates history dataset.
- A successful report run and save validates this exercise only. It does not mean Module 2.9 is complete.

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

### Learning notes
- A date attribute placed in the trend/time axis groups a metric over time.
- A line chart is useful for viewing changes across dates, but sparse data can produce a misleadingly simple line.
- The report's date filter controls the reporting window; the visible chart points reflect the records available in the dataset.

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

### Learning notes
- Assignee name is an attribute used to group ticket counts by agent.
- The metric remains Tickets — Count; the row attribute changes the breakdown.
- The creation-date filter keeps the report aligned to the stated 30-day reporting window.

## Remaining work
Continue with additional reporting exercises, including group performance and any further time or agent metrics available in the trial. Record only fields and reports that are actually accessible in this Zendesk account.

## Accuracy and privacy
This is a training environment. Counts are point-in-time observations. Review screenshots for customer or account data before making the repository public.
