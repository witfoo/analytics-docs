# Health

Real-time monitoring of your WitFoo Analytics deployment.

## Components

### [Containers](containers.md)

Real-time and historical metrics for all Docker containers. Auto-refreshes every 15 seconds.

### [Alerts](alerts.md)

Alert rules for container metrics. In 1.2.1 they can be created and saved, but they are not evaluated and send no notifications. For health notifications that are sent, use [notification rules](../../admin-guide/settings/notifications.md) for disk capacity, license and artifact-loss events.

## Dashboard Overview

- **Service status cards** — Clickable tiles showing container state with CPU/memory gauges
- **KPI tiles** — Total containers, healthy count, average CPU/memory
- **Historical charts** — Time-series resource usage (limited to 100 data points)

## Container States

| State | Color |
| --- | --- |
| **Running** | Green |
| **Unhealthy** | Yellow |
| **Stopped** | Red |
| **Restarting** | Orange |

## Artifact Loss

When the graph processor falls behind and the artifact stream discards artifacts it had not yet stored, the appliance reports an artifact loss. Lost artifacts are not recovered.

- **Page-top banner.** A banner at the top of every page reads "Artifacts may have been lost", with when the loss was last seen and two readings: the artifacts deleted before delivery at the last reading, and the estimate since the graph processor started. The readings can overlap, so do not add them. When the loss state cannot be read, the banner says so and points to System Health.
- **Who sees it.** Only users of the appliance's own organization whose role has `health:read`. Tenant users on a multi-tenant appliance and roles without health access do not see it. The [system status API](../../api/endpoints/health-dashboard.md#get-v1systemstatus) carries the same reading under the same rule.
- **Health page.** When the graph processor reports itself unhealthy, the Health page shows "Graph Processor Unhealthy: Artifacts May Be Lost" with what to check.
- **The DEGRADED message.** The graph processor's own DEGRADED health message labels the same two readings "gap now" and "estimated since first reading", and says not to add them, because they can count the same artifacts.

Notification rules can also select the artifact-loss events, so you can be told by email, Slack or webhook.

## Virus Scanning and Attachments

While a node has a virus scanner, attachments are scanned before they can be downloaded:

| Attachment state | Meaning |
| --- | --- |
| **Clean** | A scan found the file clean, and it can be downloaded. |
| **Waiting for a virus scan** | The file is held until it is scanned. Files stored while scanning was off or not answering are rescanned automatically in the background. |
| **Quarantined: a virus was found** | A scan found the file infected. It can never be downloaded. |
| **Not scanned (scanning disabled)** | The node has no virus scanner, or scanning is turned off. The file can be downloaded, and is marked as not scanned. |

- An upload the virus scanner cannot take is refused, with a message saying why.
- Uploads over 4 MiB from the analytics UI are accepted, subject to the scan.
- While scanning is off, chat attachments uploaded meanwhile can be downloaded, and images among them are previewed. They are labelled "Not scanned (scanning disabled)".
- Downloads of certification evidence from the Certify pages are not affected.

When a node has no virus scanner, or scanning is turned off, the Health page shows the warning "Attachment Virus Scanning Is Off" with the reason.

!!! warning "Known limitations"
    - **Virus scanner outages.** If the virus scanner stops and the incident engine restarts while it is stopped, the node can be treated as having no virus scanner. Attachments, including ones waiting for a scan, are then served marked "not scanned" until the scanner is back. The Health page warns while scanning is off. Keep the virus scanner running.
    - **An interrupted upload.** If the connection drops at the moment an upload is being completed, the upload can stay unfinished for up to 24 hours. Upload the file again.
    - **Air-gapped appliances.** The virus scanner image is not mirrored through WitFoo's registry. On an appliance in offline mode, load it with `sudo wfa images --load` from `/witfoo/images/<role>-images.tar` (see [Updating an air-gapped appliance](../../deployment/update-rollback.md#air-gapped-appliances)). The scanner downloads its virus signatures itself, and offline mode does not stop that.

## Auto-Refresh

Updates every 15 seconds via silent background requests.

## Permissions

| Action | Required Permission |
| --- | --- |
| View health data | `health:read` |
| Manage alert configurations | `health:manage` |
| View metrics | `metrics:read` |
