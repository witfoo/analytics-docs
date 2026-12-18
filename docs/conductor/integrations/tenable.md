---
tags:
  - integration
  - vulnerability
---

# Tenable

Collects asset data from Tenable.io (Tenable Vulnerability Management),
providing visibility into your asset inventory. By default the connector reads
the asset list only. It can also collect vulnerability findings: tick
**Collect vulnerability findings (vulns/export, hourly)**, which is off by
default (see [Vulnerability findings](#vulnerability-findings-optional)). For
cloud posture findings, see [Tenable Cloud Security](tenable-cloud-security.md).

| | |
|---|---|
| **Category** | Vulnerability Management |
| **Connector Name** | `signal-client.tenable` |
| **Auth Method** | Access Key + Secret Key |
| **Polling Interval** | 1 hr (assets, and vulnerability findings when the option is on); built in, not configurable |
| **Multi-Instance** | Yes |
| **Vendor Docs** | [Tenable.io API Documentation](https://developer.tenable.com/reference/navigate) |

!!! note "New in 1.2.2, not yet run against live data"
    The vulnerability findings option was built from the vendor's published API documentation and has not been run against a live tenant or appliance. Check the first cycle's artifacts before you depend on it.

## Prerequisites

!!! note "Vendor Requirements"
    Active Tenable.io (Tenable Vulnerability Management) subscription.
    Admin access required to generate API keys.

- [ ] Active Tenable.io subscription
- [ ] Admin or Standard user with API key generation permissions
- [ ] Network: Conductor can reach `cloud.tenable.com` on port 443

## Step 1: Create API Credentials

1. Log in to **Tenable.io** at `https://cloud.tenable.com/`
2. Click your account icon (top-right) → **My Account**
3. Navigate to the **API Keys** tab
4. Click **Generate**
5. Copy the **Access Key** and **Secret Key**

!!! warning "Store Credentials Securely"
    Tenable API keys grant access to your vulnerability data. Store them
    securely and do not share them in tickets or email. The secret key is
    only shown once.

## Step 2: Configure in Conductor

1. Open the **Conductor UI** at `https://<conductor-ip>/admin/settings/integrations`
2. From the **Add Integration** dropdown, select **Tenable**
3. Enter a unique name for this instance
4. Fill in the settings form:

    | Field | Value | Description |
    |-------|-------|-------------|
    | **FQDN** | `cloud.tenable.com` | Tenable.io API endpoint |
    | **Client ID** | `<your-access-key>` | Access key from step 1 |
    | **API Secret** | `<your-secret-key>` | Secret key from step 1 |
    | **Collect vulnerability findings (vulns/export, hourly)** | Unticked | Optional. Exports open, reopened and fixed findings every hour |

5. Toggle **Enabled** to on
6. Click **Save**

## Step 3: Validate Data Flow

After saving, verify the integration is working:

1. **Check connection status** — The integration tile should show a green
   status indicator within 1–2 polling cycles
2. **Check artifacts in Analytics** — Navigate to the WitFoo Analytics
   **Signals → Search** page and search for artifacts from this source

!!! tip "First Poll Timing"
    The connector polls on a built-in schedule that cannot be changed (see
    **Polling Interval** above). Expect the first data within one interval
    of saving.

## Vulnerability findings (optional)

With **Collect vulnerability findings (vulns/export, hourly)** ticked, the
connector asks Tenable for a vulnerability export every hour, together with the
asset poll. The first export after the connector starts looks back 30 days.
Later exports ask only for findings that changed since the previous export
began. Open, reopened and fixed findings are collected. A finding that has a CVE
and is not fixed adds that CVE to the asset's vulnerabilities, so it appears in
the Vulnerabilities report. An existing Tenable configuration is unchanged until
you tick the option.

!!! note "A heavy export on the Tenable side"
    A vulnerability export is a heavy job in Tenable. One export that is still
    running after 45 minutes is abandoned and asked for again from the same
    position. Chunks of that export that were already forwarded are sent
    again. An export that finishes with a failed chunk is not detected, so the
    findings in that chunk are missing until Tenable reports them as changed
    again.

!!! warning "A restart sends findings again"
    The export position is kept in memory only. After a restart of the
    connector's service, and after you save the connector's settings, the first
    export looks back 30 days again and findings are sent again.

## Troubleshooting

### Authentication Failed (401)

- Verify the **Access Key** and **Secret Key** are correct
- Ensure the API keys have not been regenerated (regenerating invalidates
  previous keys)

### Forbidden (403)

- The API keys may belong to a user without permission to read assets
- Ensure the user has at least Standard or Admin permissions

### Rate Limited (429)

- Tenable.io enforces a rate limit of 300-500 requests per minute
  (varies by subscription tier)
- The polling interval is built in and cannot be changed
- Conductor automatically implements exponential backoff on 429 responses

### No Data Appearing

- Confirm the integration shows **Enabled** in the Conductor UI
- Check Signal Client logs for errors: `docker logs signal-client-svc --tail=100`
- Verify network connectivity: `curl -I https://cloud.tenable.com`
- Confirm assets exist in Tenable.io. With **Collect vulnerability findings**
  unticked, the connector reads the asset list, not scan results

---

*See also: [Integration Catalog](index.md) ·
[Integration Management](../ui/integrations.md) ·
[Signal Client](../signal-client.md) ·
[Common Troubleshooting](common-troubleshooting.md)*
