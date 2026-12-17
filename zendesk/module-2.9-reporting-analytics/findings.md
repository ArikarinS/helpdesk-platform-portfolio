# Module 2.9 — Practical Findings

## Exercise 1: Ticket Volume by Status

**Report:** Ticket Volume by Status – Last 30 Days  
**Dataset:** Support: Tickets [default]

### Configuration
- Metric: Tickets — Count
- Rows: Ticket status
- Filter: Ticket created — Last 30 days
- Display: Table

### Observed output
- Open: 2
- Pending: 2
- Total: 4

### Validation
The report was executed, displayed the expected status breakdown, renamed and saved in Zendesk Explore.

### Evidence files — uploaded to GitHub
- [Report Builder Configuration](screenshots/RA-01_Report-Builder-Configuration.png)
- [Ticket Volume Results](screenshots/RA-02_Ticket-Volume-Results.png)

### Interpretation and limitations
The output is a point-in-time sample from the trial account. It demonstrates basic metric, attribute and filter configuration. It should not be presented as a production support KPI or as evidence of long-term service performance.

## Exercise 2: Ticket Volume by Date

**Report:** Ticket Volume by Date – Last 30 Days  
**Dataset:** Support: Tickets [default]

### Configuration
- Metric: Tickets — Count
- Trend by: Ticket created — Date
- Filter: Ticket created — Last 30 days
- Visualization: Line

### Observed output
The saved report displayed 2 tickets on 2026-12-06 and 2 tickets on 2026-12-14, producing a flat line at 2 across the displayed dates.

### Validation
The line chart was run and saved in Zendesk Explore.

### Interpretation and limitations
The trial dataset contains very few visible records. This exercise validates date-based trend configuration, not a statistically useful trend or operational KPI.

## Exercise 3: Tickets by Assignee

**Report:** Tickets by Assignee – Last 30 Days  
**Dataset:** Support: Tickets [default]

### Configuration
- Metric: Tickets — Count
- Rows: Assignee name
- Filter: Ticket created — Last 30 days
- Visualization: Table

### Observed output
- Sameeya Ranjan: 4 tickets

### Validation
The report was renamed, run with the last-30-days creation-date filter, and saved in Zendesk Explore.

### Interpretation and limitations
This is a point-in-time result from the trial account. It demonstrates grouping ticket volume by assignee; it is not a measure of agent productivity, quality, or comparative performance.
