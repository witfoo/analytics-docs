# Frameworks

Enable and configure compliance frameworks for the Compliance Readiness report.

## Available Frameworks

| Framework | Description |
| --- | --- |
| **CIS CSC v8** | Center for Internet Security Controls v8 |
| **NIST CSF** | NIST Cybersecurity Framework |
| **Custom** | Frameworks imported via Intel API |

## Enabling Frameworks

1. Navigate to **Admin** > **Settings** > **Frameworks**
2. Toggle frameworks on/off
3. Click **Save**

## Primary Framework

Set one framework as **Primary** for default selection in compliance views:

1. Click the **Primary** radio button next to the desired framework
2. The primary framework is auto-selected in Reporter compliance views

The WitFoo Readiness Score takes its compliance part from the primary framework.

## How a Framework Is Scored

A product earns credit for a control only for what its own events show, so scores can be lower than in earlier releases once WitFoo's product data reaches the appliance. A framework that nothing could be measured for shows **N/A** on the Compliance page, not a failing 0% (the Executive Summary, dashboard widgets, report PDFs, the MCP connector and AI Analysis call this state *not evaluated*). HIPAA, which no product maps, and MITRE ATT&CK, which only WitFoo Streetsmart maps, read a measured 0% with every control unmet on an appliance that has managed nodes; with no managed nodes they read N/A.

Where your Intel data includes a CMMC Level 2 framework, CMMC Level 2 is scored from NIST 800-171 and shows the same controls met and the same percentage as NIST 800-171.

If the primary framework was not evaluated, the WitFoo Readiness Score keeps its number and a note says that its compliance part counted as 0 because nothing was measured. See [Compliance](../../user-guide/reporter/compliance.md).

## Framework Sync

Frameworks sync from intel.witfoo.com when `WF_LICENSE` is configured. Without a license, frameworks use locally seeded data.

## Control Structure

Each framework contains controls with:

| Field | Description |
| --- | --- |
| **Control ID** | Unique identifier within the framework |
| **Name** | Human-readable control name |
| **Focus** | Type: computer, user, infrastructure device, or product |
| **Description** | What the control requires |
