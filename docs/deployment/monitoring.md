# Monitoring

Monitor WitFoo Analytics using built-in Prometheus metrics and optional Grafana integration.

## Prometheus Metrics

Metrics are available at `/api/v1/metrics` (requires `metrics:read` permission).

### Container Metrics

Prefix: `witfoo_container_*`

| Metric | Type | Description |
| --- | --- | --- |
| `cpu_percent` | Gauge | Container CPU usage percentage |
| `memory_bytes` | Gauge | Container memory usage |
| `memory_percent` | Gauge | Container memory percentage |
| `network_rx_bytes` | Counter | Network bytes received |
| `network_tx_bytes` | Counter | Network bytes transmitted |

### WFA Metrics

Prefix: `witfoo_wfa_*`

WFA metrics track appliance-level statistics distinct from container metrics.

### Incident Engine Metrics

The incident engine serves Prometheus metrics at `/metrics` on its own port (8082). The reverse proxy does not forward them: `GET /incident-engine/metrics` answers `404`. On Docker Compose, scrape port 8082 of `INTERNAL_LISTEN_IP`. On a WFA appliance that port is not published on the host, so the metrics are not reachable from outside the appliance. The `/metrics` endpoint on port 8082 has no authentication, so limit who can reach that port.

The incident engine keeps a record in memory of the artifacts it has recently completed, so it can skip a copy of an artifact it has already handled. Three metrics, with no labels, show how that record is working:

| Metric | Type | Description |
| --- | --- | --- |
| `incident_engine_artifact_eval_duplicates_skipped_total` | Counter | Artifacts the record remembered as complete, acknowledged and skipped without a database read |
| `incident_engine_artifact_eval_unvouched_total` | Counter | Artifacts the record could not vouch for, for example after a start of the incident engine. Of these, only an artifact that matches a rule reads its leads from the database, once. The counter rises after every start for about 10 minutes of stream time; a steady rise after that means the record is too small for the rate of artifacts |
| `incident_engine_artifact_eval_ring_covered_seconds` | Gauge | How much stream time the record covers. By default, until it covers 10 minutes, a copy of an artifact that matches a rule costs one extra database read |

## Grafana Integration

### Remote Write

Enable Prometheus remote write to Grafana Cloud:

```bash
GRAFANA_REMOTE_WRITE_URL=https://prometheus-us-central1.grafana.net/api/prom/push
GRAFANA_INSTANCE_ID=123456
GRAFANA_API_KEY=your-api-key
```

### Dashboard

A pre-built Grafana dashboard JSON is available for import. It includes:

- Container CPU/memory panels with threshold coloring
- Network I/O rate graphs
- Service health status indicators
- Alert history timeline
