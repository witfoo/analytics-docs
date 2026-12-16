# Reporter

The Reporter module generates executive-level reports on your security operations posture. It combines data from incidents, compliance frameworks, security products, and business settings.

## Report Sections

### [Executive Summary](executive.md)

High-level KPIs including incident counts, true positive/false positive ratios, mean time to detect, and mean time to respond.

### [Compliance Readiness](compliance.md)

Framework-by-framework compliance scoring with per-control drill-down, focus-based filtering, and delta indicators.

### [Tool Effectiveness](tool-effectiveness.md)

Sankey flow diagrams showing artifact-to-incident pipelines, Venn diagrams of product coverage overlap, and per-product detection metrics.

### [Cost & Savings](cost-savings.md)

FTE analysis, profit & loss table, savings histograms, and security spend as a percentage of revenue.

### [Audit Report](audit-report.md)

Organization-wide configuration-audit snapshot: overall and per-framework compliance, findings by severity, per-connector results, top failing checks, and a 30-day trend. Connectors are configured in the [Auditor](../auditor/index.md) section.

## Date Range Selection

All reports are filtered by date range. Click the date tag in the report header to open the date range picker. Select from preset ranges (7 days, 30 days, 90 days, 1 year) or choose custom dates.

## CSV Export

Each report section supports CSV export. Click the **Download** button to export data. Filenames include report type and current date.

## Permissions

| Action | Required Permission |
| --- | --- |
| View reports | `reports:read` |
| Export reports | `reports:export` |
| Generate reports on demand | `reports:generate` |

## Menus and Scheduled Delivery

- The Reporter side menu shows only the reports your role can open. The **Auditor** item is shown only to users who can read the Auditor.
- After a restart, the first scheduled delivery carries the Audit and Threat Model reports along with the rest of its report set.
- Reports that name the detecting product count only the detections their work units name.

## Business Settings Dependency

Reporter calculations depend on settings in **Admin** > **Settings** > **Business Metrics**. See [Business Metrics](../../admin-guide/settings/business-metrics.md).
