# Executive Summary

The Executive Summary provides high-level KPIs for security operations leadership.

## Key Metrics

| Metric | Description | Calculation |
| --- | --- | --- |
| **Total Incidents** | Incidents in the date range | Count of all incidents |
| **True Positives** | Confirmed security incidents | Status: Disrupted (5) or Resolved (3) |
| **False Positives** | Non-incidents | Status: Closed (4) |
| **TP/FP Ratio** | Classification accuracy | True positives / false positives |
| **MTTD** | Mean time to detect | Avg time from first artifact to incident creation |
| **MTTR** | Mean time to respond | Avg time from creation to resolution |

## Page Layout

The Executive Summary page leads with key figures and has no gauges.

1. **Key figures** — WitFoo Readiness, Return on Investment, FTE Headcount, FTE Ratio and Compliance, as large-format figures
2. **Attainment vs Target** — Key figures against their targets
3. **Executive Trends (Daily)** — Daily WitFoo Readiness, ROI and CSC compliance percentages across the selected window
4. **Investigation Snapshot** — MTTD/MTTR metrics, closure rates, and analyst workload
5. **Daily Incident Summary** — Incidents per day by status. Click a bar to drill into the underlying work units.
6. **Analyst Workload** — Per-analyst incident assignments and resolution metrics
7. **Vulnerability Summary** — Host vulnerability scan results from graph node analysis

A framework that was not evaluated (nothing in it could be measured from your data) is left out of the Compliance figure and trend, which show a dash and N/A instead of 0%. The WitFoo Readiness figure keeps its number. If the framework it is based on was not evaluated, a note on the page says that its compliance part counted as 0 because nothing was measured. That readiness figure is left out of the readiness trend, and the page shows no change against an earlier snapshot for it.

FTE Ratio is FTE Needed ÷ FTE Budgeted × 100. Lower is better: at or below 100% means budgeted staff can cover the workload.

Percentages are rounded as your browser formats numbers, so -15.45 shows as -15.5%.

## AI Analysis

**AI Analysis** summarizes the page with your configured AI provider. It names the headline readiness figure the **WitFoo Readiness Score**, the same name the Compliance Readiness report uses. The summary says when the readiness figure's compliance part counted as 0 because nothing was measured, and report PDFs do the same.

!!! note "Summaries from before 1.2.1"
    A summary generated before 1.2.1 keeps its earlier wording until you click **Refresh** on AI Analysis.

## True Positive Classification

TP/FP classification uses incident status IDs:

- **True Positive**: Status is `disrupted` (5) or `resolved` (3)
- **False Positive**: Status is `closed` (4)

## Trend Indicators

Each KPI shows a trend arrow comparing the current period to the previous period of equal length.
