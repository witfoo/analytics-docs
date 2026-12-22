---
tags:
  - auditor
  - cloud
---

# Microsoft 365

Audits **Microsoft 365** configuration against CIS Benchmarks and maps findings to
your enabled compliance frameworks.

| | |
|---|---|
| **Category** | Cloud Platform |
| **Connector Type** | `microsoft_365` |
| **Auth Method** | Entra app registration (Graph application permissions) |
| **Audit interval** | Every 6 hours (one interval for all connectors) |
| **Vendor Docs** | [Microsoft Graph permissions](https://learn.microsoft.com/en-us/graph/permissions-reference) |

## Prerequisites

!!! note "Requirements"
    Read-only audit access to Microsoft 365 and an [`auditor:write`](../index.md#permissions)
    permission to add the connector in Analytics.

- [ ] Read-only audit credentials in Microsoft 365 (step 1)
- [ ] Network: Analytics can reach the Microsoft 365 API endpoint on port 443
- [ ] `auditor:write` to add the connector; `auditor:execute` to run it on demand

## Step 1: Create credentials in Microsoft 365

1. In the **Azure Portal**, open **Microsoft Entra ID → App registrations** and register an application for the tenant.
2. Add read-only **Microsoft Graph application permissions** and grant admin consent.
3. Create a **client secret**.
4. Record the **Tenant ID**, **Client ID**, and **Client Secret**.

## Step 2: Configure in Analytics

1. Open **Reporter → Auditor** and select the **Connectors** tab.
2. Click **Add Connector** and choose **Microsoft 365**.
3. Fill in the connector form:

    | Field | Required | Description |
    | --- | --- | --- |
    | **Tenant ID** | Yes | Entra tenant (directory) id |
    | **Client ID** | Yes | Application (client) id |
    | **Client Secret** | Yes | Client secret value from step 1 |

4. Leave the **Schedule** at its default (`0 */6 * * *`). Audits run every 6 hours for all
   connectors, whatever this field says.
5. Toggle **Enabled** on and click **Save**.

## Step 3: Validate

1. Click **Test Connection** on the connector row to confirm the credentials.
2. Click **Run Now** (requires `auditor:execute`) to trigger an immediate audit.
3. After the run completes, open the **Findings** tab — Microsoft 365 findings appear
   with severity, evidence, framework mappings, and remediation guidance.

## Conditional Access checks (1.2.1)

From 1.2.1, two checks judge Conditional Access by one rule.

**CIS-M365-1.1.1 — Security defaults or equivalent Conditional Access enforced.** The check passes when security defaults are on. With security defaults off, it passes when enforced Conditional Access policies (turned on, not report-only):

- apply to all users and all cloud apps, with no excluded apps and no conditions;
- require MFA; and
- block legacy authentication, both Exchange ActiveSync and other clients, in one policy or several.

A policy that offers another way through instead of MFA, such as a compliant device, does not count. Excluded users and groups, such as emergency-access accounts, are allowed and are named in the evidence. The evidence also names each policy that was not counted, with the reason.

If security defaults are off and the Conditional Access policies cannot be read, the check reports an error.

**CIS-M365-1.2.1 — Legacy authentication blocked.** The check uses the same legacy-authentication rule. A block that applies only to some users or apps, or only under a condition, does not count. The check fails if the counted blocks leave Exchange ActiveSync or other clients unblocked.

!!! note "After upgrading to 1.2.1"
    The results of these two checks can change at the first Auditor run after the upgrade. Findings stored before the upgrade are unchanged. After a rollback to 1.2.0, the next run judges both checks by the 1.2.0 rule again.

## Password expiration check (1.2.2)

**CIS-M365-1.3.1 — Password expiration policy set to never expire.** CIS asks for passwords that never expire, as NIST SP 800-63B advises against forced rotation when multi-factor authentication protects the account. From 1.2.2 the check passes only when every verified domain has no expiry (a period of 2147483647 days). It fails when any verified domain has a finite period, and the evidence lists each failing domain as `expiring_domains`, for example `b.example (60 days)`. Unverified domains are skipped and counted.

A result that cannot be judged is an error, never a pass: a verified domain that reports no period, a domain whose verification status is not reported, or a domain list longer than one page. The check reads the tenant's domains and needs the Graph permission `Domain.Read.All`. The evidence field `never_expire_domains` counts the domains that pass; before 1.2.2 it counted the failing ones.

!!! warning "After upgrading to 1.2.2"
    Before 1.2.2 this check was inverted: a tenant that followed the CIS recommendation failed and a tenant with a 90-day period passed. The result flips at the first Auditor run after the upgrade, and so does the score of each framework that maps the check: CIS Controls v8, NIST CSF, NIST 800-53, NIST 800-171, ISO 27001, HIPAA, SOC 2 and CMMC (PCI DSS does not). Findings stored before the upgrade are not changed; the next run supersedes them. After a rollback to 1.2.1, the next run judges the check by the 1.2.1 rule again.

## Troubleshooting

- **Authentication failed** — verify the client secret and tenant/client ids.
- **Insufficient privileges** — ensure read-only Graph application permissions are granted with admin consent.
- **CIS-M365-1.1.1 reports an error** — with security defaults off, the check must read the tenant's Conditional Access policies; ensure the granted Graph permissions allow it.
- **CIS-M365-1.3.1 reports an error** — a domain did not report a password period or its verification status, the domain list has more than one page, or the Graph permission `Domain.Read.All` is missing.
- **Secret expired** — rotate the Entra client secret and update the connector.

---

*See also: [Auditor](../index.md) · [Audit Report](../../reporter/audit-report.md)*
