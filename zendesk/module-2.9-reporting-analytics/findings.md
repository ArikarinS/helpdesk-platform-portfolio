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
