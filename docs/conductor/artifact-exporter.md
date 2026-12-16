# Artifact Exporter

The Artifact Exporter delivers finalized artifacts from the `artifacts.final` NATS stream to one or more external destinations. Each export destination runs as an independent connector with its own batching, retry, and formatting logic.

## Export Destinations

### WitFoo Analytics (Reporter)

Exports artifacts to WitFoo Analytics using HMAC-SHA256 authenticated HTTP POST requests. This is the primary export path for organizations using the full WitFoo platform.

| Setting | Description |
|---------|-------------|
| Analytics URL | WitFoo Analytics endpoint |
| Shared Secret | HMAC-SHA256 authentication key |

### Splunk HEC

Exports to Splunk via the HTTP Event Collector protocol.

| Setting | Description |
|---------|-------------|
| URL | Splunk HEC endpoint |
| Token | HEC authentication token |
| Index | Target Splunk index |
| Source Type | Splunk source type for events |

### OpenSearch

Exports to OpenSearch using the bulk indexing API.

| Setting | Description |
|---------|-------------|
| URL | OpenSearch cluster endpoint |
| Index | Target index name |
| Auth Mode | `basic` (username/password), `apikey`, or `none` |

### Microsoft Sentinel

Exports to Microsoft Sentinel via the Log Analytics Data Collector API.

| Setting | Description |
|---------|-------------|
| Workspace ID | Log Analytics workspace identifier |
| Shared Key | Primary or secondary workspace key |

### AlienVault

Exports to AlienVault USM/OSSIM.

| Setting | Description |
|---------|-------------|
| Server URL | AlienVault server endpoint |
| API Key | Authentication key |

### SCP Transfer

Exports artifacts as files transferred via SCP to a remote server.

| Setting | Description |
|---------|-------------|
| Host | Remote server hostname or IP |
| Path | Remote directory path |
| Credentials | SSH key or password authentication |
| Row Limits | Maximum rows per file |

### Syslog (UDP, TCP, TLS)

Exports artifacts as syslog messages over UDP, TCP or TLS (RFC 5425). Up to 1.2.0 this exporter was labelled **UDP Syslog** and sent over UDP only; an exporter saved before 1.2.1 keeps working unchanged over UDP.

| Setting | Description |
|---------|-------------|
| Protocol | UDP (default), TCP, or TLS (RFC 5425) |
| Server | Destination syslog server, by host name or IP address |
| Port | Server port (default 514; TLS receivers usually listen on 6514) |
| Export Type | Raw message or artifact JSON |
| Source Masquerading | UDP only: send with the original source address of the message |
| Framing | TCP and TLS only: octet counting (default, recommended) or newline |
| Queue Size | TCP and TLS only: messages held while the connection is down (default 1,000) |
| TLS settings | TLS only: CA certificate, server name, and an optional client certificate and key |

Over TCP and TLS the exporter reconnects when the connection drops and holds up to the queue size of messages until the receiver is back. TLS is always version 1.2 or later and always verifies the receiver's certificate. Syslog over TCP and TLS has no acknowledgement from the receiver, so messages sent in the moments before a receiver restarts or crashes can be lost. See [Exporter Configuration](ui/exporters.md#syslog-udp-tcp-tls) for every field, the receiver settings and a Google SecOps forwarding how-to.

### Google Security Operations (SecOps)

Imports artifacts directly into Google SecOps (formerly Chronicle) through the Chronicle API (`logs:import`), with no Bindplane agent, syslog relay or forwarder. In its default raw mode it sends each source's original log line under the SecOps log type mapped to the artifact's stream. Artifact mode sends the WitFoo Artifact JSON under one custom log type.

| Setting | Description |
|---------|-------------|
| Region | SecOps instance region, for example `us`, `eu` or `australia-southeast1` |
| Project ID | Google Cloud project linked to the SecOps instance |
| Instance ID | SecOps customer ID (a UUID) |
| Service Account JSON | A key whose account holds `chronicle.logs.import` |
| Mode | Raw (default) or artifact |
| Log Type Map | Raw mode: one `stream=LOG_TYPE` line per stream, seeded with WitFoo's default map |
| Default Log Type | Artifact mode: required. Raw mode: log type for unmapped streams, optional |
| Batch Size, Flush Interval | Most logs per request (default 500) and longest wait for a partial batch in seconds (default 10) |

See [Google SecOps (Chronicle)](exporters/google-secops.md) for the full form, the default log type map and how refusals are handled.

### Local FileSystem

Writes artifacts to files on the local filesystem.

| Setting | Description |
|---------|-------------|
| Output Directory | Path for output files |

## Configuration

All exporters are configured via the NATS KV `EXPORTERS` bucket and managed through the [Conductor UI Exporter Configuration page](ui/exporters.md).

Each exporter supports:

- **Enable/disable toggle** — Activate or deactivate individual exporters
- **Batch size** — Number of artifacts per batch (where applicable)
- **Retry settings** — Automatic retry with backoff on transient failures
- **STIX enrichment toggle** — Enable threat intelligence enrichment before export

## Metrics

Each exporter connector exposes pipeline metrics:

| Metric | Description |
|--------|-------------|
| `pipeline_messages_consumed_total` | Artifacts consumed from `artifacts.final` |
| `pipeline_messages_published_total` | Artifacts successfully exported |
| `pipeline_errors_total` | Export failures |
