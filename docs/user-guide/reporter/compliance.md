# Compliance Readiness

The Compliance Readiness report shows your organization's compliance posture against enabled security frameworks using focus-based scoring.

## Framework Selection

Select a framework from the dropdown. The primary framework is selected by default.

## Compliance Score

The report opens with a row of headline figures:

| Figure | Description |
| --- | --- |
| **WitFoo Readiness** | The WitFoo Readiness Score (WRS), shown on a meter with bands at 50% and 80%, rounded to one decimal place (for example 38.1%). WRS = (% Disrupted + 2 × CSC Compliance % + % Closed) / 4. If the framework the WRS is based on was not evaluated, the number is unchanged and a note says that its compliance part counted as 0 because nothing was measured, not because the framework failed. |
| **Selected framework** | The selected framework's automated compliance score against its 80% target |
| **WRS change** | The change in the WitFoo Readiness Score, in points, since the earliest measured snapshot in the date range |
| **Controls met** | Controls scoring above 75% coverage, against the framework's required control count |

Below them, **Compliance by control family** shows each control family by status band, headed by the family with the most controls not met (Partial and Unmet), or by "Every scored control is met in every control family". **Compliance trend by framework** shows each framework's score over the date range and leaves out a framework that was not evaluated.

### Controls Met

A control counts as met only when its coverage is above 75%. A control at exactly 75.0% is **Partial**, and the unrounded coverage decides, so 75.04% shows as 75.0% and counts as met. Partial and Unmet controls are not met. Controls that need a human check (**Manual**) and **N/A** controls are left out of both the number met and the number required.

The Compliance page, the MCP connector, the Top Control Gaps dashboard widget, AI Analysis and AI clients connected through MCP use this one rule. The readiness percentage (the mean coverage of the scored controls) does not depend on it, so the count of controls met can be lower than it was before 1.2.2 while the percentage is the same. A snapshot stored before 1.2.2 keeps its old count until the next compliance snapshot is written (24 hours by default); until then the tile on this page and the MCP connector can disagree.

### Frameworks With Nothing to Measure

A framework none of whose controls can be scored automatically from your data shows **N/A**, not a failing 0%. **Selected framework** and **Controls met** then show a dash, with a note explaining why. A framework that is measured at 0% still shows 0%.

The Executive Summary, dashboard widgets, report PDFs, the MCP connector and AI Analysis call this state *not evaluated*. A framework that was not evaluated is left out of averages and trends and never takes a place in a top-N list from a framework that was measured.

On an appliance with managed nodes, a framework that no product supports is still measured. HIPAA, which no product maps, and MITRE ATT&CK, which only WitFoo Streetsmart maps, show **0%** with every control **Unmet** when the products you have deployed give no evidence for their controls. That 0% is a measurement, not a missing score. On an appliance with no managed nodes both show **N/A**.

!!! note "Just after upgrading to 1.2.2"
    For up to one reporting cycle after the upgrade, a framework can show **N/A** beside a list of control gaps. A compliance snapshot stored before the upgrade keeps the shape it was written in, and the page reads it as stored. It corrects itself when the next compliance snapshot is written (every 24 hours by default).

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

### How a product earns control credit

A product earns credit for a control only where its own events show that control being met. Log transports and generic collectors (syslog daemons, event-format wrappers, shippers, operating-system audit logs and SIEM forwarders) are not counted as vulnerability scanners, incident-response platforms or configuration tools.

This applies to CIS Controls v8, CIS Controls v7, ASD Essential Eight, CMMC Level 3, NIST CSF, NIST 800-53, NIST 800-171, ISO 27001 and PCI DSS 4.0. A score on any of them can fall. Three products that Intel adds in 1.2.2 (Darktrace, Windows DNS Server and Tenable Cloud Security) carry credits of their own once the later product data update for them (below) has reached the appliance, so an organization that collects from one of them can then score higher. On CIS Controls v8, where each control is worth 6.25 points, an organization whose only evidence is syslog and Linux kernel logs falls from 6 controls to 1 (37.5% to 6.25%), and one whose evidence is CrowdStrike Falcon alone does not move. The most visible change is ASD Essential Eight control 6 (Patch Operating Systems), which 22 products no longer credit.

Where your Intel data includes a CMMC Level 2 framework, CMMC Level 2 is the 110 practices of NIST 800-171 and shows the same controls met and the same percentage as NIST 800-171 over the same evidence. It read 0 of 110 before 1.2.2. The Level 2 change does not touch CMMC Level 1 or Level 3 (Level 3 can still change through the credit change above).

The lower credits (and the corrected label **Service Provider Management** for CIS Controls v8 control 15) arrive with WitFoo's product data, which an appliance pulls from WitFoo's Intel service at its next sync. Until it has, the product credits are those of 1.2.1. Reporter recognizes the products for Darktrace, Windows DNS Server, Tenable Cloud Security, Entra ID Protection, Entra inventory and Cloudflare audit logs only after a later WitFoo-side update of that product data. Until then the appliance shows no product and no frameworks for those sources, and no error. An organization whose only Microsoft Entra or Cloudflare feed is one of the moved streams (Entra users and devices, Cloudflare audit entries) can therefore see a lower compliance score than on 1.2.1 until that update; sign-in logs, Cloudflare firewall events and other events still tag their product.

## Filtering

Two combinable filter dimensions: Compliance status and Focus type. An **N/A** status filter appears when at least one control is N/A.

When you change the date range while an earlier request is still loading, the table shows the answer for the range you selected last.

## Audit Findings

Control status shows detection coverage only. Failing audit checks are shown beside it and are not part of a control's status, a framework's score or the WitFoo Readiness Score; a notice above the controls table says so.

When your license includes the [Auditor](../auditor/index.md) and your role can read its findings, a control with failing checks shows a red **Failing audit checks: N** tag beside its status (Manual and N/A controls included) and an **Audit findings (N)** link in the actions column, where N is the number of failing audit checks for that control. The link opens the Auditor **Findings** tab pre-filtered to that framework and control and lists exactly those N checks, so you can see and remediate them. The tag and the link appear only when there are failing findings, independent of whether a detection product is deployed for the control.

Each check is matched to a control by that framework's own control ids. For CIS Controls, only checks labeled CSC8 or CIS-Controls are matched to a control; the CIS platform benchmark labels (for example CIS-M365 or CIS-AWS) number their sections differently and are not matched. Before 1.2.2 a check could be counted under an unrelated control. MITRE ATT&CK and CMMC Level 2 show no count.

## Delta Indicator

Shows compliance score change across date range snapshots.

## CSV Export

Exports per-control table with current filters. An N/A control reads `N/A` in the CSV. Filename: `{framework}_Compliance_{date}.csv`, with spaces in the framework name replaced by `_`.

The columns are, in order: **Control ID**, **Family**, **Control Name**, **Focus**, **Detection**, **Status**, **Compliant Nodes** and **Total Nodes**.

!!! warning "Action required: Family column added in 1.2.1"
    From 1.2.1 the CSV has a **Family** column at position 2, so every later column moves one place to the right. Update any script that reads the CSV by column position.

## AI Analysis

**AI Analysis** summarizes the report with your configured AI provider. It describes the headline figure as the **WitFoo Readiness Score**, with its formula, and it is given each framework's score and control counts as the page shows them. A framework that was not evaluated is described as *not evaluated*, not as 0%, and the summary says when the score's compliance part counted as 0 because nothing was measured. Report PDFs do the same.

A summary generated before 1.2.1 keeps its earlier wording until you click **Refresh** on AI Analysis.

A report's AI Analysis summary is reused from the cache whatever your browser's time zone, so a browser whose date differs from UTC's no longer causes a new summary to be generated.
