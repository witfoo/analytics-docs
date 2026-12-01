# Notifications

Configure notification channels and rules for automated alerting.

## Notification Channels

### Email (SMTP)

| Setting | Description |
| --- | --- |
| **SMTP Host** | Mail server hostname |
| **SMTP Port** | Mail server port (25, 465, 587) |
| **Username** | SMTP authentication username |
| **Password** | SMTP authentication password |
| **From Address** | Sender email address |
| **TLS Mode** | None, StartTLS, or TLS |

### Slack

| Setting | Description |
| --- | --- |
| **Webhook URL** | Slack incoming webhook URL |
| **Channel** | Default channel (optional) |

Slack shows work-unit and system-alert text exactly as written, and shortens text longer than Slack allows.

### Webhook

| Setting | Description |
| --- | --- |
| **URL** | HTTP endpoint |
| **Method** | POST, PUT, or PATCH |
| **Auth Type** | None, Bearer token, or Basic auth |
| **Headers** | Custom HTTP headers |

## Testing Channels

Click **Test** on any channel to send a test notification and verify connectivity.

## Notification Rules

Create rules that send a notification to one or more channels when an event occurs.

!!! warning "Review your rules right after upgrading to 1.2.1"
    Before 1.2.1 a stored rule was read back empty, so no rule-driven notification was sent and the rules list showed blank rows. From 1.2.1 the list shows each rule's name and state, and enabled rules are evaluated for the first time. Rules "deleted" before 1.2.1 were not deleted, and if enabled they can send after the upgrade. Review your rules right after upgrading, not before.

### Events

The rule form offers only the events that can trigger a rule:

| Event | Form label | Sent when |
| --- | --- | --- |
| `incident.created` | Incident Created | A work unit is created. |
| `incident.status_changed` | Incident Status Changed | A work unit's status changes, in the UI, through the MCP connector or by the AI. Setting a work unit to the status it already has sends nothing. |
| `system.capacity_warning` | Disk Capacity Warning | Disk capacity reaches the warning level, and again from time to time while it stays there. |
| `system.capacity_panic` | Disk Capacity Critical | Disk capacity reaches the critical level, and again from time to time while it stays there. |
| `system.capacity_resolved` | Disk Capacity Resolved | Disk capacity returns to normal from the warning or critical level. |
| `system.license_expiring` | License Expiring | The licence nears its expiry date. |
| `system.license_expired` | License Expired | The licence has expired. |
| `system.license_renewed` | License Renewed | An expired licence becomes active again. |
| `system.artifact_loss` | Artifacts Lost Before Storage | Artifacts were discarded before they were stored. Sent once when a loss begins. |
| `system.artifact_loss_resolved` | Artifact Loss Ended | The loss is reported as ended: no new loss in the last hour, or since the graph processor restarted. |
| `system.artifact_loss_unknown` | Artifact Loss State Unknown | The artifact-loss state could not be read for 15 minutes in a row. |

The disk capacity, licence and artifact-loss events are system events. They notify the appliance's own organization only: on a multi-tenant appliance, a rule for a system event saved in another organization is accepted but never sent. Create rules for system events in the appliance's own organization.

#### Artifact-loss events

Lost artifacts are not restored. Create the rules in advance: a loss alert that matched no enabled rule by the time the loss ended, or an unknown-state alert that matched none at the 15-minute mark, is never sent, even to a rule added later.

- **Artifacts Lost Before Storage.** If a matching rule cannot send it yet, for example because the rule is still in its cooldown, it is held and sent when the rule can, even if the loss has ended by then. Once one matching rule has sent it, a rule still in its cooldown does not receive it.
- **Artifact Loss Ended.** If the loss returns before the all-clear can be delivered, the new loss is alerted. If that alert is held too, the earlier all-clear is still sent once it can be.
- **Artifact Loss State Unknown.** Sent once when the incident engine cannot read the artifact-loss state from the graph processor, or the graph processor cannot read its own stream, for 15 minutes in a row. No event says when the state can be read again. While the state is unknown, the other two events are not sent, and a loss alerted before the unknown period is not alerted again after it.

Put **Artifact Loss State Unknown** on a rule of its own, because a rule's cooldown applies to all of its events. Artifact loss also shows in the banner at the top of every page, for users of the appliance's own organization whose role can view system health.

### Minimum Severity

**Minimum Severity** is Low, Medium, High or Critical, and starts at Low. It applies to incident events only.

### Cooldown

The **Cooldown (minutes)** field takes a whole number of minutes from 0 to 1440, and starts at 0 (no cooldown). Any other value, or an empty field, shows "Enter a whole number of minutes from 0 to 1440", and the rule cannot be created until it is corrected. The cooldown is saved with the rule.

The cooldown applies per rule, and per work unit for incident events. Once a rule has sent a notification, it sends no other for the same work unit (for a system-event rule, no other at all) until its cooldown has passed.

Rules added on 1.2.0 have no cooldown, whatever the form showed, and upgrading does not change them.

### Links in notifications

A notification links only to this appliance's analytics UI, at the address set as `mcp_oauth_ui_url` (`MCP_OAUTH_UI_URL`; see [App Sign-in (OAuth 2.1)](../../ai/mcp/oauth.md#operator-settings)): to the work unit, the health page, the report schedule page, or, for a channel test, the notification settings page.

A link appears only where that address is set, valid, and passed to the service that builds the notification. Otherwise the notification carries no link: no Slack link block, no "View ..." line or button in the email, and no `url` key in the webhook body. Before 1.2.1 the webhook body always had one, so a webhook consumer should not rely on it. There is no default host: `ANALYTICS_BASE_URL` and `PUBLIC_BASE_URL` are no longer read.

WFA 2.5.8 and earlier pass the address only to the api and the dispatcher, so on WFA appliances the channel test links, while rule, system-alert and report notifications carry no link yet. The Docker Compose bundle for installs without WFA passes it.

!!! warning "Known limitations"
    - **Three incident events send nothing yet.** Nothing in 1.2.1 emits the "Incident Severity Changed" (`incident.severity_changed`), "Incident Assigned" (`incident.assigned`) and "Incident Note Added" (`incident.note_added`) events, so a rule whose only events are these sends nothing. The rule form does not offer them; rules that already carry them are kept and still accepted.
    - **Rules that send nothing.** An enabled rule sends nothing when every channel it uses was deleted or disabled, or when its stored conditions cannot be read. A system-event rule sends only in the appliance's own organization.
    - **Artifact-loss alerts and a restart of the incident engine.** The incident engine keeps its artifact-loss alert state in memory. If it restarts while a loss is still reported, the loss alert is sent again; a rule's cooldown delays the repeat but does not stop it. A restart also forgets a held loss alert, which is then not sent if the loss has ended by then, and an all-clear not yet sent, which is then sent only if the loss is still reported as active after the restart. The 15-minute count for "Artifact Loss State Unknown" starts again at a restart, so one unknown period that spans a restart can send it twice.

## Configuration

Open **Settings** (the gear icon in the page header) > **General Settings** > **Notifications**. Rules are on the **Notification Rules** page, listed beside it. Requires the `settings:manage` permission.

!!! info "Encryption"
    Notification-channel configurations are encrypted at rest with XChaCha20-Poly1305, under a per-organization key derived from `AUTH_CONFIG_ENCRYPTION_KEY`. On a WFA-managed appliance WFA supplies the key. On Docker Compose or a standalone stack the key is required: see [Upgrading to 1.2.0](../../reference/upgrade-1.2.0.md).

!!! note "Rule-driven notifications"
    No rule-driven notification was sent before 1.2.1: a stored rule was read back empty. From 1.2.1 enabled rules are evaluated and send through their channels (see [Notification Rules](#notification-rules)). The `NOTIFICATION_ENCRYPTION_KEY` setting and its startup warning were removed in 1.2.0; channels use `AUTH_CONFIG_ENCRYPTION_KEY`.
