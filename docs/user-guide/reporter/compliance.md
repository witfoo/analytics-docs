# Compliance Readiness

The Compliance Readiness report shows your organization's compliance posture against enabled security frameworks using focus-based scoring.

## Framework Selection

Select a framework from the dropdown. The primary framework is selected by default.

## Compliance Score

The report opens with a row of headline figures:

| Figure | Description |
| --- | --- |
| **WitFoo Readiness** | The WitFoo Readiness Score (WRS), shown on a meter with bands at 50% and 80%. WRS = (% Disrupted + 2 × CSC Compliance % + % Closed) / 4. |
| **Selected framework** | The selected framework's automated compliance score against its 80% target |
| **WRS change** | The change in the WitFoo Readiness Score, in points, since the earliest measured snapshot in the date range |
| **Controls met** | Controls scoring above 75% coverage, against the framework's required control count |

Below them, **Compliance by control family** shows each control family by status band, and **Compliance trend by framework** shows each framework's score over the date range. The 1.2.1 redesign changes the layout only; the figures are calculated as before.

### Frameworks With Nothing to Measure

A framework none of whose controls can be scored automatically from your data shows **N/A**, not a failing 0%. **Selected framework** and **Controls met** then show a dash, with a note explaining why. A framework that is measured at 0% still shows 0%.

### Focus-Based Scoring

Each control has a **focus type** determining the compliance denominator:

| Focus | Denominator |
| --- | --- |
| **Computer** | Managed nodes |
| **User** | User nodes |
| **Infrastructure Device** | Infrastructure nodes |
| **Product** | Security products |

Score = (green + yellow nodes) / auto-detectable nodes * 100. Manual-only controls excluded.

## Per-Control Table

| Column | Description |
| --- | --- |
| **Control ID** | Framework control identifier |
| **Control Name** | Human-readable name |
| **Focus** | Type (Computer=blue, User=purple, Infra=magenta, Product=green) |
| **Compliance %** | Calculated percentage |
| **Detection** | Product + confidence (e.g., "Palo Alto (95%)") |
| **Status** | Compliant / Partial / Unmet / Manual / N/A. **N/A** means no node is in the control's scope. |

### Capability provider

A control that WitFoo Analytics performs for the whole estate lists WitFoo Analytics in the **Detection** column with the note **performs this control**, and no coverage percentage. Hover the note for the full explanation: the Coverage figure on that row counts hosts running a contributing third-party sensor and is not a measure of the platform's own reach. For System Component Inventory, the inventory is a rolling 7-day observation of what has been seen, not a configuration management database.

## Filtering

Two combinable filter dimensions: Compliance status and Focus type. An **N/A** status filter appears when at least one control is N/A.

When you change the date range while an earlier request is still loading, the table shows the answer for the range you selected last.

## Audit Findings

Control rows backed by [Auditor](../auditor/index.md) checks show an **Audit findings (N)** link in the actions column, where N is the number of failing audit checks for that control. The link opens the Auditor **Findings** tab pre-filtered to that framework and control, so you can see and remediate the exact failing checks. It appears only when there are failing findings, independent of whether a detection product is deployed for the control.

## Delta Indicator

Shows compliance score change across date range snapshots.

## CSV Export

Exports per-control table with current filters. An N/A control reads `N/A` in the CSV. Filename: `{framework}_Compliance_{date}.csv`, with spaces in the framework name replaced by `_`.

The columns are, in order: **Control ID**, **Family**, **Control Name**, **Focus**, **Detection**, **Status**, **Compliant Nodes** and **Total Nodes**.

!!! warning "Action required: Family column added in 1.2.1"
    From 1.2.1 the CSV has a **Family** column at position 2, so every later column moves one place to the right. Update any script that reads the CSV by column position.

## AI Analysis

**AI Analysis** summarizes the report with your configured AI provider. It describes the headline figure as the **WitFoo Readiness Score**, with its formula, and it is given each framework's score and control counts as the page shows them.

A summary generated before 1.2.1 keeps its earlier wording until you click **Refresh** on AI Analysis.

A report's AI Analysis summary is reused from the cache whatever your browser's time zone, so a browser whose date differs from UTC's no longer causes a new summary to be generated.
