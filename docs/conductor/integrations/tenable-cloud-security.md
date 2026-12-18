---
tags:
  - integration
  - vulnerability
---

# Tenable Cloud Security

Collects cloud posture findings (cloud security posture management, identity
and workload exposure) from Tenable Cloud Security, part of Tenable One Cloud
Exposure, with a service account secret.

| | |
|---|---|
| **Category** | Vulnerability Management |
| **Connector Name** | `signal-client.tenable-cloud-security` |
| **Auth Method** | Service account secret (bearer) |
| **Polling Interval** | 15 min; built in, not configurable |
| **Multi-Instance** | Yes (up to 5) |

!!! note "New in 1.2.2, not yet run against live data"
    This connector was built from the vendor's published API documentation and has not been run against a live tenant or appliance. Check the first cycle's artifacts before you depend on it.

## Prerequisites

- [ ] A Tenable Cloud Security (Tenable One Cloud Exposure) tenant and a
  service account with a secret
- [ ] Network: Conductor can reach `app.tenable.com` (Global) or
  `app.tenable.us` (US Gov Cloud) on port 443. These are the only hosts the
  connector calls

## Step 1: Create a Service Account

In Tenable Cloud Security (Tenable One Cloud Exposure), create a service account for WitFoo and copy its secret. Use the region your tenant is in: Global or US Gov Cloud.

## Step 2: Configure in Conductor

1. Open the **Conductor UI** at `https://<conductor-ip>/admin/settings/integrations`
2. From the **Add Integration** dropdown, select **Tenable Cloud Security**
3. Enter a unique name for this instance
4. Fill in the settings form:

    | Field | Value | Description |
    |-------|-------|-------------|
    | **Region** | Global (app.tenable.com) or US Gov Cloud (app.tenable.us) | Chosen from a list |
    | **Service Account Secret** | `<your-secret>` | The Cloud Exposure service account secret |

5. Toggle **Enabled** to on
6. Click **Save**

Make sure the **Tenable Cloud Security** parser (stream `tenable_cspm`) is
enabled on the **Processors** page, so that the findings become artifacts.

## Step 3: Validate Data Flow

After the first cycle, open **Signal Search** and search for the stream `tenable_cspm`. If nothing arrives, see Troubleshooting below. The first cycle reads every open finding, which is the current posture. Later cycles read the findings created since the previous cycle. Findings are posture, not detections, so they do not each create a work unit.

## What Is Collected

Each finding becomes one artifact on the `tenable_cspm` stream.

!!! warning "A restart reads every open finding again"
    The connector's position is kept in memory only. After a restart of the
    connector's service, and after you save its settings, the first cycle pulls
    every open finding again.

!!! note "A very large tenant takes several cycles"
    A tenant with more than 100,000 open findings is read in pages, and the
    read is meant to resume where the last cycle stopped, so the first full read
    takes several 15-minute cycles. After three failed cycles in a row the position is
    dropped and the read starts again.

## Troubleshooting

### Authentication Failed

Check that the region matches the tenant and that the secret is current.

### No Data Appearing

Confirm the integration shows **Enabled**, that the parser is enabled, and check `docker logs signal-client-svc --tail=100`.

### Fails Every 15 Minutes With a Query Error

Tenable rejected a field in the connector's query, and the connector has no narrower query to fall back to. Contact WitFoo support.

---

*See also: [Integration Catalog](index.md) ·
[Integration Management](../ui/integrations.md) ·
[Tenable](tenable.md) ·
[Signal Client](../signal-client.md)*
