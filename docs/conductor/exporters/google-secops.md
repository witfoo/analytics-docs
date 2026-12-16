---
tags:
  - exporter
  - siem
---

# Google SecOps (Chronicle)

Sends WitFoo artifacts from Conductor to Google Security Operations (SecOps,
formerly Chronicle). There are two routes:

- **Direct import.** The **Google Security Operations (SecOps)** exporter
  imports artifacts into SecOps through the Chronicle API, with no Bindplane
  agent, syslog relay or forwarder. See
  [Direct export through the Chronicle API](#direct-export-through-the-chronicle-api).
- **Through Bindplane.** The **Splunk** or **Syslog** exporter sends the artifact
  JSON to a Bindplane agent, and a custom parser that WitFoo provides maps each
  artifact to Google's Unified Data Model (UDM). See
  [Export through Bindplane](#export-through-bindplane).

An artifact is the parsed and deduplicated record Conductor makes from a log
message.

!!! warning "The direct route has not been run against a live tenant"
    The direct export has been checked against sample data and tests, not against a live Google SecOps tenant, and Google's parsers may read only part of some record shapes. Check a first batch in SecOps before you depend on it.

!!! warning "The direct route has not been run against a live tenant"
    The direct export has been checked against sample data and tests, not against a live Google SecOps tenant, and Google's parsers may read only part of some record shapes. Check a first batch in SecOps before you depend on it.

| | |
|---|---|
| **Category** | SIEM |
| **Direction** | Export. Direct route: Conductor sends to SecOps. Bindplane route: Conductor sends to Bindplane, and Bindplane sends to SecOps |
| **Conductor exporter** | **Google Security Operations (SecOps)** (direct), or **Splunk** (HTTP Event Collector) or **Syslog (UDP, TCP, TLS)** with **Export Type** = **Artifact** (Bindplane route) |
| **SecOps log type** | Direct route: the log type mapped to each stream. Bindplane route: `WITFOO_ARTIFACT_CUSTOM`, a custom log type that you create |
| **Parser** | Direct route, raw mode: Google's own parsers. Bindplane route: [`witfoo_artifact.conf`](downloads/witfoo_artifact.conf){ download="witfoo_artifact.conf" } |
| **Vendor docs** | [Parser syntax reference](https://docs.cloud.google.com/chronicle/docs/reference/parser-syntax), [UDM usage guide](https://docs.cloud.google.com/chronicle/docs/unified-data-model/udm-usage) |

## Direct export through the Chronicle API

The **Google Security Operations (SecOps)** exporter imports artifacts into
SecOps through the Chronicle API (`logs:import`). It needs no Bindplane agent,
syslog relay or forwarder, and it opens no port. Conductor makes outbound HTTPS
calls only, to `<region>-chronicle.googleapis.com` and to Google's OAuth service
(`oauth2.googleapis.com`). It is off until you add it.

!!! warning "Check a small stream first"
    Check one small, mapped stream in your tenant before you rely on the
    exporter for everything.

### Modes

| Mode | What it sends | Parsing in SecOps |
|------|---------------|-------------------|
| **Raw original logs** (default, supported) | Each source's original log line, under the SecOps log type that matches the artifact's stream | Google's own parsers turn the line into UDM. No WitFoo parser is needed in SecOps |
| **WitFoo Artifact JSON** | The WitFoo Artifact JSON, under one custom log type (the **Default Log Type**) | SecOps parses it only with a custom parser for WitFoo Artifact JSON, which you must write or adapt. WitFoo does not ship a parser for this mode |

### What You Need

- The Google Cloud project linked to the SecOps instance, the instance
  **region**, and the **Customer ID** (SecOps > Settings > SIEM Settings >
  Profile).
- A service account key (JSON) whose account holds the `chronicle.logs.import`
  permission on the instance: a custom role with that one permission, or the
  broader Chronicle API Editor role. IAM changes take a few minutes to apply.
- Outbound HTTPS from Conductor to the two hosts above.

### Configure the Exporter

Open **Conductor Admin > Settings > Pipeline Settings > Artifact Exporters**,
choose **Google Security Operations (SecOps)**, click **Add**, fill in the form,
click **Save**, switch the toggle to **Enabled** and click **Sync Changes**. You
can add up to five.

| Field | Value |
|-------|-------|
| **Artifact Source** | Finalized Artifacts (default) or Discarded Duplicates |
| **Region** | The instance region as Google names it: `us`, `eu`, `europe`, or a regional name such as `australia-southeast1` or `europe-west2`. A region with no published Chronicle API endpoint is refused when you save |
| **Google Cloud Project ID** | The project linked to the SecOps instance |
| **Instance (Customer) ID** | The Customer ID (a UUID) |
| **Service Account JSON** | The whole key file, pasted unchanged |
| **Mode** | Raw original logs (default) or WitFoo Artifact JSON |
| **Stream to Log Type Map** | Raw mode: one `stream=LOG_TYPE` per line |
| **Default Log Type** | Artifact mode: required, the log type of every artifact. Raw mode: optional, the log type of streams not in the map. Leave blank to send only the mapped streams. It must exist in SecOps |
| **Forwarder ID** (optional) | The ID of a SecOps forwarder to attribute the logs to. Set it if SecOps refuses requests without one |
| **Namespace** (optional) | A SecOps asset namespace stamped on every log |
| **Batch Size** | Most logs per request, 1 to 1,000. Default 500 |
| **Flush Interval (seconds)** | Longest a partial batch waits before it is sent, 1 to 30. Default 10 |

The key is read when the exporter starts, not when you save it. A damaged key (a
lost line break, a truncated paste) saves, but the exporter does not start and
says the key is not a readable key.

### The Stream to Log Type Map

A new exporter starts with WitFoo's default map of 141 streams to SecOps log
types. For example, Entra users and devices (`microsoft_entra_inventory`) go to
`AZURE_AD_CONTEXT`, Cloudflare firewall events (`cloudflare`) to
`CLOUDFLARE_WAF`, and Cloudflare audit entries (`cloudflare_audit`) to
`CLOUDFLARE_AUDIT`. Change the map line by line. **Reset map to WitFoo
defaults** restores it. A map you saved, even an empty one, is yours and is
kept. A stream with no map line, when there is no default log type, is skipped:
it is acknowledged and counted as rejected. Google has no default log type for
Entra ID Protection records, so the default map has no line for
`microsoft_entra_id_protection`.

A name in the map is not proof that Google's parser accepts what Conductor
sends. The default log types were checked against Google's list of supported log
types and default parsers on 16 December 2026 (the page was dated 14 December). One log type takes one stream, so
Google's parser may read only part of a record shape.

### When SecOps Refuses or Is Unavailable

- **401 or 403 from Google:** the exporter stops, shows the reason on its status,
  and retries after 15 minutes or when you save again. Nothing is dropped
  meanwhile.
- **A log type your instance does not know** (Google answers 404): the logs of
  that log type are held and retried after a minute, and the exporter shows
  degraded with the log type named. Other log types keep being imported.
- **Once 2,048 logs are held,** the whole SecOps export waits until the cause
  (usually the map or the settings) is fixed.
- **Held logs are kept only while the message broker keeps them:** 24 hours, or
  its size limit.
- **A log that SecOps proves invalid on its own,** or that is too large (over
  2.5 MB), is counted as rejected and acknowledged.
- A `2xx` answer whose body is any JSON object, including an error body from a
  proxy, is treated as an import. A proxy between Conductor and Google must not
  answer a refusal that way.

To check what was imported, search SecOps for
`metadata.log_type = "<LOG_TYPE>"`. On the appliance,
`pipeline_messages_published_total{pipeline="export-pipeline-google-secops"}`
counts every log the exporter acknowledged, and
`pipeline_messages_receiver_rejected_total` counts those acknowledged as
rejected. A held log is in neither.

## Export through Bindplane

This route sends the artifact JSON through the **Splunk** or **Syslog** exporter
to a Bindplane agent. A custom parser that WitFoo provides maps each artifact to
UDM in SecOps.

!!! warning "Test the parser in your tenant before you send live data"
    This applies to the Bindplane route. The parser was checked against
    Google's parser syntax reference and the UDM usage guide, but it has not yet
    been run in a live SecOps tenant.
    Paste the sample artifacts into your tenant's parser preview and compare
    the output with [Expected results for the samples](#expected-results-for-the-samples)
    before you point live data at it. The items still to confirm are in the
    [Validation checklist](#validation-checklist).

!!! note "A custom log type"
    WitFoo is not a prebuilt SecOps log type. Each tenant creates the custom log
    type and adds this parser itself. A custom log type can be used about
    10 minutes after you create it.

### Downloads

| File | What it is |
|------|------------|
| [witfoo_artifact.conf](downloads/witfoo_artifact.conf){ download="witfoo_artifact.conf" } | The parser, in Google's parser language |
| [witfoo_artifact_samples.jsonl](downloads/witfoo_artifact_samples.jsonl){ download="witfoo_artifact_samples.jsonl" } | 13 synthetic sample artifacts, one per line, that cover every mapping path |

### How the data flows

```text
devices ──syslog / API──▶ Conductor (parse + deduplicate)
                            └─ Artifact Exporter: Splunk (HEC), or Syslog with Export Type = Artifact
                                   │  the Artifact JSON
                                   ▼
                           Bindplane agent (receiver ──▶ Google SecOps destination)
                                   │  log type WITFOO_ARTIFACT_CUSTOM
                                   ▼
                           Google SecOps ──▶ parser ──▶ UDM events
```

What Conductor sends:

- **Syslog exporter, Export Type = Artifact:** each message is one artifact's
  JSON and nothing else. Conductor adds no syslog header. Over UDP, each
  datagram holds one artifact. Over TCP and TLS, the **Framing** setting
  separates the artifacts.
- **Splunk exporter:** each artifact goes in an HTTP Event Collector event, and
  the artifact's JSON is the event's `event` value, as a string. Conductor sends
  the events in gzip-compressed batches.

The raw log that Bindplane sends to SecOps must be the artifact JSON. The parser
accepts text in front of the JSON object, such as a syslog header that a
collector adds. It does not accept the artifact wrapped inside another JSON
object, such as a whole HEC event.

### Prerequisites

!!! note "Vendor Requirements"
    A Google SecOps tenant, with rights to create custom log types and parsers,
    and a Bindplane agent that sends to that tenant.

- [ ] Conductor's parsers are on. Conductor exports only messages that a parser
      recognized. A message that no enabled parser recognizes never becomes an
      artifact, so no exporter sends it. Parsers are on by default: see
      **Conductor Admin > Settings > Pipeline Settings > Processors**, section
      **Log Parsers** ([Parser Configuration](../ui/parsers.md)).
- [ ] Network: Conductor can reach the Bindplane agent on the port you choose
- [ ] For the Splunk (HEC) exporter over HTTPS: the agent's certificate is
      issued by a publicly trusted certificate authority, and the agent does not
      ask for a client certificate (mutual TLS off). The Splunk exporter has no
      setting for a private CA or a client certificate.

### Step 1: Create the custom log type

Google's steps are in
[Request prebuilt and create custom log types](https://docs.cloud.google.com/chronicle/docs/event-processing/request-log-type).

1. In SecOps, go to **Settings > Data Management > Available Log Types**. On a
   SIEM-only tenant, go to **Settings > Available Log Types**.
2. Click **Create Custom Log Type** and set:
    - **Vendor/Product**: `WitFoo Conductor Artifact`
    - **Log Type**: `WITFOO_ARTIFACT`
3. Click **Create Log Type**. SecOps appends `_CUSTOM`, which gives
   `WITFOO_ARTIFACT_CUSTOM`.
4. Wait 10 minutes before you point a feed or collector at it.

### Step 2: Add the parser

Google's steps are in
[Configure custom parsers](https://docs.cloud.google.com/chronicle/docs/event-processing/configure-custom-parsers).

1. Go to **Settings > Data Management > Parsers**. On a SIEM-only tenant, go to
   **Settings > Parsers**.
2. Click **Create Parser**, pick `WITFOO_ARTIFACT_CUSTOM` as the log source,
   select **Start with Raw Logs Only**, and click **Create**.
3. Paste the contents of [witfoo_artifact.conf](downloads/witfoo_artifact.conf){ download="witfoo_artifact.conf" }
   as the parser code.
4. Paste a few lines from
   [witfoo_artifact_samples.jsonl](downloads/witfoo_artifact_samples.jsonl){ download="witfoo_artifact_samples.jsonl" }
   into the preview. Check the output against
   [Expected results for the samples](#expected-results-for-the-samples).
5. Submit the parser.

### Step 3: Configure Bindplane

1. Add a source that receives what the Conductor exporter sends:
    - for the **Splunk** exporter, a Splunk HTTP Event Collector (HEC)
      receiver. Over HTTPS, it needs a certificate from a publicly trusted
      CA, with mutual TLS off. Conductor checks that the receiver answers
      `/services/collector/health` with HTTP 200 before it sends anything;
    - for the **Syslog** exporter, a UDP or TCP receiver on the port you
      choose, with TLS if you use the TLS protocol.
2. Add a Google SecOps (Chronicle) destination with the log type
   `WITFOO_ARTIFACT_CUSTOM`.
3. Make sure the raw log that reaches SecOps is the artifact JSON. For HEC, that
   is the event's `event` value, not the whole event.

### Step 4: Configure Conductor

The exporters are on the Conductor UI page **Artifact Exporters**:
**Conductor Admin > Settings > Pipeline Settings > Artifact Exporters**. See
[Exporter Configuration](../ui/exporters.md) for every field.

1. Choose the exporter from the list, click **Add**, fill in the form as below,
   and click **Save**.
2. A new exporter is saved **Disabled**. Switch its toggle to **Enabled**.
3. Click **Sync Changes**. Until you do, nothing you saved, enabled or removed
   reaches the exporter.

#### Option A: Splunk (HEC)

| Field | Value |
|-------|-------|
| **Artifact Source** | Finalized Artifacts (default) |
| **Splunk Endpoint** | The receiver's base URL only: scheme, host and port, for example `https://bindplane.example.com:8088`. No path and no trailing slash. Conductor adds `/services/collector/event` to send events and `/services/collector/health` for its check |
| **Auth Token** | The token your HEC receiver accepts |
| **Index** | Required. Any value your receiver accepts, for example `main` |
| **Source Type** | Required. Any value your receiver accepts, for example `_json` |

!!! warning "Index and Source Type are required"
    The form marks **Index** and **Source Type** as optional, but the exporter
    does not start when either is empty. Fill in both.

When the health check does not answer HTTP 200, the exporter sends nothing in
that run and reports an error. The Splunk exporter has no **Export Type** or
OCSF setting: it always sends the artifact JSON.

#### Option B: Syslog (UDP, TCP, TLS)

| Field | Value |
|-------|-------|
| **Artifact Source** | Finalized Artifacts (default) |
| **Protocol** | **TCP** or **TLS (RFC 5425)** is recommended. With **UDP**, an artifact larger than one datagram can hold (about 64 KB) is dropped without an error |
| **Server** | The agent's IP address or host name |
| **Server Port** | The receiver's port |
| **Export Type** | **Artifact** |
| **Framing** (TCP, TLS) | **Newline (non-transparent)**, so that a receiver that splits on line endings sees one artifact per line |
| **CA Certificate (PEM)** (TLS) | The CA that signed the agent's certificate, unless it is a public CA |
| **Server Name** (TLS) | The name on the agent's certificate, when **Server** is an IP address |

Use **Artifact**, not **Raw Message**. **Raw Message** sends the original
vendor log lines, one source product mixed with another, and SecOps would then
need a separate log type for each source product. To send the original log lines,
use the direct exporter in raw mode, which keeps a log type for each stream.

!!! note "Conductor 1.2.0"
    In 1.2.0 the exporter is called **UDP Syslog** and sends over UDP only. Its
    **Server** must be an IP address: a host name was not resolved, and the
    datagrams went to the Conductor host itself. From 1.2.1 a host name works.
    The settings JSON for 1.2.0 is
    `{"server":"<bindplane-ip>","port":<port>,"export_type":"artifact"}`.

### How the mapping works

#### Entities

| WitFoo | UDM | Notes |
|--------|-----|-------|
| `clientIP` / `clientHostname` / `clientMAC` / `clientPort` | `principal.ip` / `.hostname` / `.mac` / `.port` | An invalid IP becomes a host name. A MAC address gets its colons back (Conductor stores `001122aabbcc`) |
| `serverIP` / `serverHostname` / `serverMAC` / `serverPort` | `target.ip` / `.hostname` / `.mac` / `.port` | `fqdn` fills `target.hostname` when there is no server host name, except on DNS events |
| `senderHost` (`ip:port`, `[v6]:port`, IP or host name) | `observer.ip` / `observer.hostname` | The device that sent the log to Conductor. The port is dropped |
| `program`, `pid` | `observer.application`, `observer.process.pid` | |
| `userName` | `target.user.userid` for `USER_LOGIN`, `USER_LOGOUT` and `USER_CHANGE_PERMISSIONS`; otherwise `principal.user.userid` | Also copied to `email_addresses` when it is a valid email address |
| `assetID` | `target.asset_id` (`WitFoo:<id>`) | |
| `uri`, `application` | `target.url`, `target.application` | |

When a login or permission event has no server, the observer becomes the
target. The sshd host, domain controller or VPN concentrator that logged the
attempt is the thing being logged into. When a status event has no client, the
observer becomes the principal, because the device is describing itself.

#### Network, email, file and vulnerability

| WitFoo | UDM |
|--------|-----|
| `protocol` (Conductor stores IANA numbers) | `network.ip_protocol`: 6 TCP, 17 UDP, 1 ICMP, 2 IGMP, 47 GRE, 50 ESP, 132 SCTP |
| `clientBytes` / `serverBytes` | `network.sent_bytes` / `network.received_bytes` |
| `clientPackets` / `serverPackets` | `network.sent_packets` / `network.received_packets` |
| `fqdn` on `dns_event` | `network.dns.questions[].name`, with `application_protocol` = DNS |
| `emailFrom`, `emailTo` (a list separated by `,` or `;`), `emailSubject` | `network.email.from`, `.to[]`, `.subject[]`. Invalid addresses are skipped |
| `filePath` or `fileName`, `fileHash` | `target.file.full_path`, `.names[]`. The hash goes to `.md5`, `.sha1` or `.sha256` by its length |
| `cve` (a comma-separated list), `cveDescription` | `extensions.vulns.vulnerabilities[].cve_id` / `.description` |

#### Detection context (`security_result`)

| WitFoo | UDM |
|--------|-----|
| `severityLabel`, else `severityCode` (0 to 7) | `severity`: CRITICAL, HIGH, ERROR, MEDIUM, LOW or INFORMATIONAL. The original label goes in `severity_details` |
| `action` (Conductor turns deny, drop, quarantine and similar into `block`) | `action`: BLOCK or ALLOW. `auth_failure`, `credential_probing`, `ban_action` and `ips_action` default to BLOCK, and successful logons to ALLOW. The original value goes in `action_details` |
| `messageType` | `summary`, and `category` for detection types (EXPLOIT, PHISHING, MAIL_SPAM, NETWORK_RECON, POLICY_VIOLATION, DATA_EXFILTRATION, SOFTWARE_SUSPICIOUS, NETWORK_MALICIOUS, NETWORK_SUSPICIOUS, AUTH_VIOLATION, ACL_VIOLATION) |
| `ruleName`, `ruleCategory` | `rule_name`, `category_details` |
| `attackTechniqueIds[]` | `attack_details.techniques[].id` |

#### Metadata and WitFoo context

- `metadata.vendor_name` = WitFoo and `metadata.product_name` = Conductor.
- `metadata.product_event_type` = `messageType`, and `metadata.product_log_id` = `id`.
- `metadata.description` = `streamName`, the source product as Conductor names
  it (for example `cisco_asa`).
- Event time (`@timestamp`, which SecOps copies to `metadata.event_timestamp`),
  in this order:
    1. `startTimeUTC`: epoch seconds, epoch milliseconds, or ISO 8601 / RFC 3339.
    2. An ISO 8601 timestamp in an RFC 5424 header of the original message.
    3. Otherwise the time SecOps received the log (`@createTimestamp`), which is
       a few seconds later, because Conductor streams in near real time. RFC 3164
       timestamps have no time zone and are usually the device's local time, so
       the parser ignores them.
- `additional.fields`: `witfoo_hash` (the deduplication key, for pivoting back to
  WitFoo Analytics), `witfoo_org_id`, `witfoo_appliance_id`,
  `witfoo_stream_name`, `vendor_code`, pipeline fields, syslog facility, geo
  region, `witfoo_tag`, `stix_indicator_id`, and `original_message` (the vendor
  log line the artifact was parsed from).

### Event type mapping

Each `messageType` belongs to exactly one group. A group assigns its event type
only when the fields that UDM requires for it are present. Otherwise the event
falls down the fallback ladder below, so SecOps never rejects it.

| Group | messageTypes | UDM event type | Requires |
|-------|--------------|----------------|----------|
| http | `http_access_log` `http_proxy_event` `http_server_event` `access_log` `waf_event` `content_filter` `phishing_click` `application_security_manager_event` | `NETWORK_HTTP` | target machine (principal optional) |
| dns | `dns_event` | `NETWORK_DNS` | principal machine and `fqdn` |
| flow | `network_flow_data` | `NETWORK_FLOW` | principal and target machines |
| connection | `firewall_action` `firewall_log` `ips_action` `ips_event` `ids_event` `suspicious_network` `malicious_session` `suspicious_session` `malicious_behavior` `anomalous_behavior` `exploit_attempt` `ban_action` `threat_intel` `siem_event` `policy_violation` `data_loss` `load_balancer_action` `load_balancer_event` `network_monitor_event` `ssl_event` `nfs_event` `dhcp_event` `snmp_event` `routing_info` `impact_severity` | `NETWORK_CONNECTION` | principal and target machines |
| vpn | `vpn_event` | `USER_LOGIN` (`auth.type` = VPN) when there is a user, else `NETWORK_CONNECTION` | a user, or both machines |
| login | `auth_success` `account_logon` `auth_failure` `credential_probing` `suspicious_auth` `mfa_event` | `USER_LOGIN` | a user and a machine (the observer stands in as target) |
| logout | `account_logoff` | `USER_LOGOUT` | a user and a machine |
| permissions | `privilege_escalation` `security_privilege_change` | `USER_CHANGE_PERMISSIONS` | a user and a machine |
| user_activity | `auth_event` `pam_event` `credential_access` `audit_log` `security_audit_event` `firewall_management` `management_message` | `USER_UNCATEGORIZED` | a user |
| email | `email_protection` `email_management` `spam_email` `spam_protection` `phishing_email` `microsoft_exchange_security_event` | `EMAIL_TRANSACTION` | principal machine (the sending host) and a valid from or to address |
| scan | `network_scan` `recon` `network_discovery_event` | `SCAN_NETWORK` | principal and target machines |
| file | `suspicious_file` `endpoint_protection_event` | `SCAN_FILE` | a file and a principal machine |
| status | `application_monitor_event` `asset_inventory` `certificate_event` `cellular_access_point_event` `configuration_error` `container_event` `degraded_service` `degraded_system` `diagnostic_event` `hardware_event` `interpreter_log` `java_error` `media_device_manager_event` `performance_management` `precinct_metrics` `software_update_event` `storage_array_event` `systemd_event` `task_status_event` `wireless_manager_event` `wireless_spectrum_event` `ack` `multipart_message` `needs_customer_engagement` `generic_event` `unknown` | `STATUS_UPDATE` (observer as principal), else `GENERIC_EVENT` | a machine |
| *(other types)* | any type not listed | fallback ladder | |

**Fallback ladder:** both machines give `NETWORK_CONNECTION`; else a user gives
`USER_UNCATEGORIZED`; else a principal machine gives `STATUS_UPDATE`; else an
observer gives `STATUS_UPDATE` with the observer as principal; else
`GENERIC_EVENT`.

### Expected results for the samples

| # | Sample | Expected event type | Key checks |
|---|--------|---------------------|------------|
| 1 | sshd `auth_failure` | `USER_LOGIN` | target.user.userid `root`; target.ip `172.18.0.1` (observer); principal.ip `10.0.15.1`; action BLOCK; auth.type AUTHTYPE_UNSPECIFIED; event time = SecOps receipt time (the message has only an RFC 3164 timestamp) |
| 2 | ASA `firewall_action` | `NETWORK_CONNECTION` | principal.mac `00:11:22:aa:bb:cc`; target.port 3389; TCP; BLOCK; MEDIUM; timestamp 2026-11-30T14:02:11Z |
| 3 | Squid `http_proxy_event` | `NETWORK_HTTP` | HTTPS; target.url set; sent/received bytes 1840/5242880; principal.user email; observer.hostname `proxy01.northwind.example`; epoch-seconds timestamp |
| 4 | BIND `dns_event` | `NETWORK_DNS` | dns.questions[0].name `c2.badcdn.example`; UDP; timestamp from the RFC 5424 header |
| 5 | Proofpoint `phishing_email` | `EMAIL_TRANSACTION` | email.to has 2 entries (input separated by `;`); category PHISHING; no security_result.action (see the note below); action_details `quarantine`; HIGH |
| 6 | Defender `suspicious_file` | `SCAN_FILE` | target.file.sha256; full_path; technique T1204.002; CRITICAL; SOFTWARE_SUSPICIOUS |
| 7 | NetApp `degraded_system` | `STATUS_UPDATE` | principal.hostname `san01` (from the observer); severity ERROR (code 3) |
| 8 | Suricata `exploit_attempt` | `NETWORK_CONNECTION` | CVE-2021-44228 in extensions.vulns; T1190; EXPLOIT; observer.ip `fd00::10`; epoch-milliseconds timestamp; witfoo_tag and stix_indicator_id |
| 9 | AnyConnect `vpn_event` | `USER_LOGIN` | auth.type VPN; target.ip `10.0.0.5` (observer); ALLOW |
| 10 | Darktrace `network_scan` with no target | `STATUS_UPDATE` (fallback) | principal.ip `10.20.9.99`; NETWORK_RECON |
| 11 | Windows `privilege_escalation` | `USER_CHANGE_PERMISSIONS` | target.user.userid `svc_backup`; principal.hostname `DC01`; target.ip `10.20.0.10`; ACL_VIOLATION |
| 12 | an unknown future type, no endpoints | `GENERIC_EVENT` | no errors |
| 13 | malformed `firewall_log` | `NETWORK_CONNECTION` | principal.hostname `not-an-ip.corp` (the invalid IP became a host name); no principal.mac (the invalid MAC is skipped); observer.hostname `fw02` |

Sample 5's `action` is `quarantine` in the JSON. A real artifact from Conductor
already says `block`, because Conductor turns quarantine into block, so the
parser gives an UNKNOWN action for this sample and BLOCK in production. The
sample is kept as it is to show that the parser does not guess.

### Validation checklist

The parser was checked against Google's
[parser syntax reference](https://docs.cloud.google.com/chronicle/docs/reference/parser-syntax)
and the required fields for each event type in the
[UDM usage guide](https://docs.cloud.google.com/chronicle/docs/unified-data-model/udm-usage).
That covers:

- tokens set before `json`;
- `on_error` reading false on success;
- the `split` form (source, separator, target);
- `in [...]` conditions;
- double-backslash grok escapes;
- `for` over a `split_columns` array.

Regular expressions in `=~ /.../` conditions deliberately use no backslashes
(`[0-9]`, `[.]`), because the reference does not document how they are escaped.

Confirm these items in your tenant's parser preview:

- [ ] All 13 samples parse with no errors and match the table above.
- [ ] `for ... in attackTechniqueIds` / `tags` / `stixIndicatorIds` does nothing
      when the array is absent (samples 1 to 5). If it fails instead, wrap each
      loop in a check that the array is present.
- [ ] `USER_LOGIN` with `extensions.auth.type` = `AUTHTYPE_UNSPECIFIED` passes UDM
      validation. Some tenants want `MACHINE` instead.
- [ ] Large artifacts, such as those with a long `message`, arrive whole. Over
      UDP an artifact must fit in one datagram (about 64 KB). Use TCP, TLS or
      the Splunk exporter for large artifacts.

### Troubleshooting

| Symptom | What to check |
|---------|---------------|
| Nothing arrives in Bindplane | The exporter is **Enabled** and you clicked **Sync Changes**. For the Splunk exporter, the **Splunk Endpoint** is a base URL with no path, and the receiver answers `/services/collector/health` with HTTP 200 |
| The Splunk exporter does not start | **Index** and **Source Type** are both filled in |
| Events arrive as `GENERIC_EVENT` with none of the artifact's fields | The raw log is not the artifact JSON. It is probably the artifact wrapped in another JSON object, such as a whole HEC event |
| Some events never arrive over UDP | Large artifacts do not fit in one datagram. Use TCP or TLS |
| No artifacts from one source | A parser recognizes that source's messages, and it is enabled on the **Processors** page, section **Log Parsers** |
