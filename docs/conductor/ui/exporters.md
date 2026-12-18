# Exporter Configuration

**URL:** `/admin/settings/artifact-exporters`

The Exporter Configuration page manages the destinations where processed artifacts are delivered. Multiple exporters can be active simultaneously, each with independent configuration.

## Export Destinations

| Exporter | What it does |
|----------|--------------|
| **WitFoo Analytics (HTTP)** | Sends artifacts over HTTP to the artifact receiver of a WitFoo Analytics appliance, each batch signed with an HMAC-SHA256 secret. On an all-in-one Conductor it is configured automatically |
| **Analytics Reporter (WebSocket)** | Sends artifacts to a WitFoo Analytics appliance over a secure WebSocket (TLS) connection |
| **Splunk** | Sends to a Splunk HTTP Event Collector (HEC) endpoint |
| **OpenSearch** | Sends to an OpenSearch endpoint |
| **Microsoft Sentinel** | Sends to a Microsoft Sentinel workspace through the Data Collector API |
| **CrowdStrike Falcon Next-Gen SIEM** | Sends to CrowdStrike Falcon Next-Gen SIEM through an HEC / HTTP Event Data Connector |
| **USM Anywhere** | Sends batched JSON by webhook to LevelBlue USM Anywhere |
| **S3 Object Storage** | Writes compressed NDJSON objects to S3-compatible object storage |
| **Azure Blob Storage** | Writes compressed NDJSON blobs to Azure Blob Storage |
| **Google Cloud Storage** | Writes compressed NDJSON objects to Google Cloud Storage |
| **Google Security Operations (SecOps)** | Imports artifacts directly into Google SecOps through the Chronicle API (`logs:import`), with no Bindplane, syslog relay or forwarder. See [Google SecOps (Chronicle)](../exporters/google-secops.md) |
| **SCP Transfer** | Writes files up to a size limit and transfers them over SSH |
| **Syslog (UDP, TCP, TLS)** | Sends to a syslog server over UDP, TCP or TLS (RFC 5425) |
| **Local Filesystem** | Writes files up to a size limit to another directory or mount on the same machine |

The [Integration Catalog](../../reference/integration-catalog.md) lists every exporter in this release.

!!! warning "Two ways to reach Analytics"
    **WitFoo Analytics (HTTP)** and **Analytics Reporter (WebSocket)** both deliver to a WitFoo Analytics appliance. Enable one or the other for an appliance: with both enabled, each artifact is delivered twice unless their filters or artifact sources differ. The page shows a warning when two enabled exporters deliver to the same host. It compares host names only, so two names for one machine are not caught.

## Features

### Enable/Disable Per Exporter

Each exporter has an independent toggle. Multiple exporters can be active simultaneously to send artifacts to multiple destinations. An exporter you remove stays removed.

### STIX Enrichment Toggle

A global toggle enables STIX threat intelligence enrichment for all exported artifacts. When enabled, the Artifact Filter's STIX enrichment stage adds threat indicator metadata before export.

### Filter Configuration

Predicate-based filter rules can be configured to control which artifacts reach each exporter. This allows different destinations to receive different subsets of the artifact stream.

### Multi-Line Fields

In a multi-line field of an exporter settings form, such as a pasted key or the SecOps log type map, Enter starts a new line. Enter in a single-line field saves the form.

### OCSF 1.8 Export

The **S3 Object Storage**, **Azure Blob Storage**, **Google Cloud Storage** and **OpenSearch** exporters have an **Export Format** field under **Export Encoding**:

| Export Format | Output |
|---------------|--------|
| **Artifact JSON (default)** | The native WitFoo artifact shape, unchanged |
| **OCSF 1.8** | Open Cybersecurity Schema Framework 1.8.0 class objects, for data lakes and SIEMs (for example AWS Security Lake, Tenzir and Splunk) |

The OCSF mapping is applied when the artifact is exported. It does not change the artifact in the pipeline. An artifact that cannot be mapped is still exported, as an OCSF Base Event carrying the raw data.

## Configuration Details

All configuration changes are saved to the NATS KV `EXPORTERS` bucket and propagate to the Artifact Exporter service within seconds. The USM Anywhere, Azure Blob Storage and Google Cloud Storage settings save numbers and switches in the form their exporters read.

### OpenSearch Auth Modes

| Mode | Fields Required |
|------|----------------|
| Basic | Username, password |
| API Key | API key value |
| None | No authentication |

### SCP Transfer

| Field | Description |
|-------|-------------|
| Host | Remote server hostname or IP |
| Path | Remote directory for file delivery |
| Credentials | SSH key or password |
| Row Limits | Maximum rows per exported file |

### Syslog (UDP, TCP, TLS)

The syslog exporter sends each artifact to a syslog receiver over UDP, TCP or TLS (RFC 5425). Up to 1.2.0 it was labelled **UDP Syslog** and sent over UDP only. Its internal name, `artifact-exporter.udp-syslog`, is unchanged.

| Field | Applies to | Default | Description |
|-------|------------|---------|-------------|
| **Protocol** | All | UDP | **UDP** sends one datagram per message. **TCP** and **TLS (RFC 5425)** keep a connection open, reconnect when it drops, and hold messages while it is down. TLS also encrypts the connection and verifies the server's certificate |
| **Server** | All | none | Host name or IP address of the syslog server |
| **Server Port** | All | 514 | Usually 514 for UDP and TCP, 6514 for TLS |
| **Export Type** | All | Artifact | **Raw Message** sends the original log line; **Artifact** sends the artifact as JSON |
| **Source Masquerading** | UDP | Off | Sends with the original source address and port of the syslog message |
| **Framing** | TCP, TLS | Octet counting | **Octet counting (RFC 5425)** prefixes each message with its length and is recommended. **Newline (non-transparent)** ends each message with a line feed; a line feed inside a message is sent as `#012` |
| **Queue Size** | TCP, TLS | 1,000 | Messages held while the connection is down (1 to 10,000). A message that finds the queue full is not acknowledged, so it is delivered again later |
| **CA Certificate (PEM)** | TLS | System CAs | The CA certificates that sign the server's certificate |
| **Server Name** | TLS | The **Server** value | The name the server's certificate must carry. Set it when you connect by IP address to a server whose certificate names a host |
| **Client Certificate (PEM, optional)** and **Client Key (PEM, optional)** | TLS | None | For a server that requires a client certificate. Give both or neither |

TLS is always version 1.2 or later and always verifies the server's certificate and name; there is no setting to skip the check. A field that does not apply to the chosen protocol is refused when you save.

**Raw Message** sends the artifact's message. For Microsoft Entra ID Protection, Microsoft Entra Directory Audit, Microsoft Defender Incident, Winlogbeat ECS, VMware addvob, VMware applmgmt, apt-daily and the two VMware parsers for ESXi snutil and NSX davim, the message is the log as received, so **Raw Message** sends the original text. Artifacts parsed before 1.2.2 are not rewritten. See [The artifact's message](../signal-parser.md#the-artifacts-message).

!!! info "Upgrading from 1.2.0"
    - An existing UDP syslog exporter keeps working unchanged: a setting saved before 1.2.1 has no protocol and is read as UDP.
    - A UDP syslog exporter whose **Server** is a host name now sends to the address that name resolves to. Before 1.2.1 a host name was not resolved: the datagrams went to the Conductor host itself, or, with **Source Masquerading** on, every message failed. An exporter set up with an IP address is not affected.

!!! warning "Syslog over TCP and TLS has no receiver acknowledgement"
    Messages sent in the moments before a syslog receiver restarts or crashes can be lost: syslog over TCP and TLS gives the sender no acknowledgement that the receiver read a message. Octet-counted framing is recommended. With **Newline** framing, an rsyslog receiver needs `supportOctetCountedFraming="off"` on its input, for example `input(type="imtcp" port="514" supportOctetCountedFraming="off")`. Otherwise rsyslog reads a message that begins with a digit as a length, and that message and the ones after it are stored corrupted or not at all.

#### Forwarding to Google Security Operations (SecOps)

The simplest way to send to Google SecOps is the **Google Security Operations (SecOps)** exporter, which imports artifacts through the Chronicle API with no forwarder: see the [Google SecOps (Chronicle)](../exporters/google-secops.md) guide. The steps below are for a site that prefers to send syslog through a forwarder (the SecOps forwarder, or Bindplane) that you run in your network.

To map the artifacts to UDM, add WitFoo's custom parser in SecOps: see the [Google SecOps (Chronicle)](../exporters/google-secops.md) guide, which also covers sending through the **Splunk** exporter.

1. On the forwarder, add a syslog collector that listens on TCP with TLS: set its TCP address and port, its server certificate and key, and, if you set a minimum TLS version, `TLSv1_2` or `TLSv1_3`. Do not give a TLS collector a UDP address. Choose the collector's log type to match the **Export Type** you will send.
2. Note the CA that signed the forwarder's certificate, and the name or IP address the certificate carries.
3. In the Conductor UI, add **Syslog (UDP, TCP, TLS)** and set:
    - **Protocol**: TLS (RFC 5425)
    - **Server** and **Server Port**: the forwarder's address and the collector's port
    - **Framing**: Newline. If an rsyslog relay with default settings sits between Conductor and the forwarder, use **Octet counting** toward it, or set `supportOctetCountedFraming="off"` on its input
    - **CA Certificate (PEM)**: the CA from step 2, unless it is a public CA
    - **Server Name**: the name on the forwarder's certificate, when you connect by IP address
    - **Export Type**: **Raw Message** to forward the original log lines, **Artifact** to forward WitFoo's normalized JSON
4. Save. The connector shows **Success** once messages flow. If it shows **Warning**, read the message: `certificate signed by unknown authority` means the CA certificate is missing or wrong, a message saying the certificate is valid for another name means **Server Name** does not match, and a TLS alert such as `tls: certificate required` usually means the forwarder requires a client certificate.

## Connector Health and Retries

The retry rules apply to the exporters and to the pull connectors of the Signal Client.

- **Transient failures are retried quickly.** A connector whose run ends for a transient reason (the destination is down or busy, an HTTP 408, 429 or 5xx, a failed connection) is re-attempted after 5, 10, 20, 40, then 60 seconds. The ladder starts again after a run of 5 minutes.
- **Permanent failures wait 15 minutes.** A failure that waiting cannot fix (a credential, a setting or an endpoint) is retried after 15 minutes.
- **The status says the real wait,** for example `re-attempting in ~40s`. "Verify credentials/permissions" appears only for a failure that waiting cannot fix.
- **A busy receiver is waited for.** When the Analytics receiver answers the two WitFoo Analytics exporters busy (503, 429 or another 5xx), the exporter waits, honouring `Retry-After` up to 30 seconds, and does not count it as a connector failure.
- **Refused batches are split.** When the Analytics receiver refuses a batch from one of the two WitFoo Analytics exporters for what it holds (400, 413 or 422), the exporter divides the batch until it finds the artifact the receiver refuses. Three refused flushes in a row stop the instance with `the receiver refuses every artifact it is sent`; nothing is discarded.

### The `decode_error` Health Code

A connector that cannot decode what it was given reports the health code `decode_error`. It is a transient code: the connector keeps retrying. The Conductor UI explains it as follows:

> The provider answered successfully but WitFoo could not decode the response — a WitFoo bug or a provider format change, NOT a credential or permission problem. No operator action: the connector keeps retrying. Report it if it persists across an upgrade.

The connector's own message is shown in the detail. A connector whose saved settings cannot be decoded (for example the SCP Transfer, Local Filesystem, Reporter or Abnormal Security settings) also reports `decode_error`, although no provider was contacted and the settings are not retried: read the connector's own message, which names the settings, and correct them.
