# Health Dashboard

Container metrics and system health monitoring.

## Endpoints

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| GET | `/v1/health/containers` | `health:read` | List container metrics |
| GET | `/v1/health/containers/:name` | `health:read` | Container detail |
| GET | `/v1/health/containers/:name/history` | `health:read` | Historical metrics |
| GET | `/v1/health/alerts/config` | `health:read` | List alert configurations |
| POST | `/v1/health/alerts/config` | `health:manage` | Create alert configuration |
| GET | `/v1/health/alerts/config/:id` | `health:read` | Get an alert configuration |
| PUT | `/v1/health/alerts/config/:id` | `health:manage` | Update alert configuration (the alert type cannot be changed) |
| DELETE | `/v1/health/alerts/config/:id` | `health:manage` | Delete alert configuration |
| GET | `/v1/health/alerts` | `health:read` | List raised alerts, optionally filtered by `status`, `config_id` or `affected_service` |
| GET | `/v1/health/alerts/:id` | `health:read` | Get a raised alert |
| POST | `/v1/health/alerts/:id/acknowledge` | `health:manage` | Acknowledge a raised alert |
| POST | `/v1/health/alerts/:id/resolve` | `health:manage` | Resolve a raised alert |
| GET | `/v1/metrics` | `metrics:read` | Prometheus metrics |
| GET | `/v1/system/status` | Authenticated | System status, including `artifact_loss` (see below) |

In 1.2.1 alert configurations are saved but not evaluated, so no alerts are raised and the list of raised alerts is empty. See [Alerts](../../user-guide/health/alerts.md).

## GET /v1/system/status

Returns the appliance's system status in the `data` object of the response. This section describes only the `artifact_loss` object.

### `artifact_loss`

`artifact_loss` reports whether the graph processor has seen artifacts discarded before they were stored. The key is present only for a user of the appliance's own organization whose role has `health:read`. Tenant users on a multi-tenant appliance, roles without `health:read` and unauthenticated requests receive no `artifact_loss` key.

| Field | Type | Description |
| --- | --- | --- |
| `state` | string | `active` (a loss was last seen less than an hour ago), `inactive` (no loss within the hour) or `unknown` (the graph processor's reading could not be read) |
| `undelivered` | integer | The gap now: artifacts the stream deleted before the graph processor stored them, at its last reading |
| `discarded_total` | integer | The graph processor's estimate of artifacts discarded since its first reading |
| `last_at` | timestamp or null | When a loss was last seen; `null` when none was seen or the state is `unknown` |
| `checked_at` | timestamp | When the appliance last tried to read the graph processor |

`undelivered` and `discarded_total` are separate readings that can count the same artifacts, so do not add them. Lost artifacts are not recovered. When `state` is `unknown`, both counts are `0` and `last_at` is `null`.

```json
{
  "artifact_loss": {
    "state": "active",
    "undelivered": 65691,
    "discarded_total": 57,
    "last_at": "2026-11-13T01:29:30Z",
    "checked_at": "2026-11-13T01:30:00Z"
  }
}
```
