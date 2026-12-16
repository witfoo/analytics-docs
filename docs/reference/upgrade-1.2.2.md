# Upgrading to 1.2.2

WitFoo Analytics 1.2.2 is a maintenance and security release; the previous release is 1.2.1. This page lists what to do before and after you upgrade, what changes without any action, how to roll back, and the known limitations of 1.2.2.

The full release notes are on GitHub: [WitFoo Analytics 1.2.2](https://github.com/witfoo/release-notes/blob/main/releases/1.2.2.md). A summary is in the [Changelog](changelog.md).

## Product versions

| Product | 1.2.1 | 1.2.2 |
| --- | --- | --- |
| Analytics | 1.2.1 | **1.2.2** |
| Conductor | 1.11.0 | **1.12.0** |
| Console | 1.10.1 | **1.11.0** |
| Intel | 1.0.3 | **1.0.4** |
| Licensing | 1.1.1 | **1.1.2** |
| MCP relay | 1.1.1 | **1.1.2** |
| Parsers | 1.2.2 | **1.2.4** |
| Reporter | 1.1.0 | **1.1.1** |
| WFA | 2.5.8 | 2.5.12 (released separately; 1.2.2 builds no WFA package) |

The MCP relay changed by rebuild only (the updated Go toolchain and libraries). Licensing 1.1.2 is a rebuild of the service plus a fix to the license edit form in its web interface: earlier versions showed the expiration date one day early for operators east of UTC, and saving a license moved its expiration by up to about a day each time, even when the date was not touched. The form now shows the correct local day and sends the expiration date only when you change it. If you edited licenses in 1.2.1 or earlier, check their expiration dates.

## Before you upgrade

### Take a snapshot

On a WFA appliance, take a snapshot of every disk the appliance uses before you upgrade. Restoring the snapshot is the way back: unless the appliance is in offline mode, a restore on its own does not keep the appliance on 1.2.1. See [Rollback to 1.2.1](#rollback-to-121) and [Updating and Rolling Back an Appliance](../deployment/update-rollback.md).

### Compliance scores

A product now earns credit for a control only for what its own events show, so some organizations score lower.

- **CIS Controls v8** (each control is 6.25 points). An organization whose evidence is syslog and Linux kernel logs falls from 6 controls to 1 (37.5% to 6.25%). One with the product named Splunk and syslog falls 12.5 points (with Splunk Search, Splunk Network Traffic or Splunk Modular Action and syslog it falls 6.25 points). The firewall products WitFoo measured, with syslog, fall 18.75 points. Linux kernel logs alone fall 6.25 points. CrowdStrike Falcon alone does not move.
- **Eight more frameworks** lose credits and gain none from the products already in Intel: CIS Controls v7, ASD Essential Eight, CMMC Level 3, NIST CSF, NIST 800-53, NIST 800-171, ISO 27001 and PCI DSS 4.0. Where your Intel data includes a CMMC Level 2 framework, it is scored from NIST 800-171 and moves with it. The most visible move is ASD Essential Eight control 6 (Patch Operating Systems), which 22 products no longer credit; WitFoo's own Precinct also loses the 18 credits it still carried. Three products that Intel adds in 1.2.2 (Darktrace, Windows DNS Server and Tenable Cloud Security) carry credits of their own once the later product data update for them (see [After you upgrade](#after-you-upgrade)) has reached the appliance, so collecting from one of them can then raise a score.
- **When it reaches you.** These changes reach an appliance only after Intel's product data is deployed to it (see [After you upgrade](#after-you-upgrade)).
- **HIPAA and MITRE ATT&CK.** On an appliance with managed nodes, HIPAA (no product maps it) and MITRE ATT&CK (mapped by WitFoo Streetsmart only) now read 0% with every control unmet when the organization's deployed products supply no evidence, where 1.2.1 read N/A; with no managed nodes they still read N/A. PCI DSS and NIST CSF are mapped by most products, so they keep reading as measured scores unless none of the deployed products carries the mapping.
- **The WitFoo Readiness Score (WRS).** When one of these frameworks is the one your WRS is based on, the WRS number is unchanged and the "not evaluated" note goes away.
- **The first cycle.** For up to one reporting cycle after the upgrade, the Compliance page may show N/A beside a list of control gaps for a framework; it corrects itself at the next compliance snapshot. A snapshot stored by 1.2.1 keeps the shape it was written in, and the page and AI Analysis read it as stored.
- **Dashboard widgets.** Widgets that sort by the figure they show put "not evaluated" entries last, and a widget whose sort field is the same field it counts, totals or averages now sorts by that figure instead of keeping its old order, so a top-N list can show different entries; no figure changes.

### Scripts and integrations

- **HIPAA and MITRE ATT&CK.** On an appliance with managed nodes these now read 0% with every control unmet, where 1.2.1 read N/A; with no managed nodes they still read N/A.
- **MCP `get_compliance_status`.** It returns `compliance_percent` as `null`, with `evaluated` set to `false`, for a framework that nothing could be measured for; a measured 0% stays 0. `get_compliance_status` and `get_executive_summary` also carry `wrs_evaluated`. A script that reads the value as a number must accept `null`.
- **The incident engine's metrics.** `GET /incident-engine/metrics` through the reverse proxy now answers 404. On Docker Compose, read them on the incident engine's own port. On a WFA appliance that port is not published on the host, so the metrics are not reachable from outside the appliance. Nothing in the product scrapes them through the proxy.
- **Stream names.** Entra user and device records move from the stream `microsoft_entra_id` to the new stream `microsoft_entra_inventory`; Entra ID Protection records move from `generic_log` to the new stream `microsoft_entra_id_protection`; Cloudflare account audit entries move to the new stream `cloudflare_audit`. The Cloudflare connector also renames its fields to Cloudflare's own Logpush names. A Signal Search filter or exporter predicate written against an old stream name stops matching new records; records already stored keep their old stream. Reporter also stops attributing the Microsoft Entra ID or Cloudflare product to the records that moved until WitFoo's later product data update (see [Intel's product data](#after-you-upgrade)).
- **Queued node pushes.** On upgrade, the Console expires every queued push that holds the fourteen fields the 1.2.1 form always sent, and every queued Operational Settings push, so a node that reconnects is not reset to the form's fixed values. A deliberate fourteen-field push that you made through the API is expired too: push it again. The expiry is in the audit log.
- **More than one incident engine.** Run one incident engine for each Data cluster; it serves every organization on that cluster. Its duplicate guard is now held in its own memory, so two engines would not see each other's artifacts.

## WFA appliances

Update the analytics images to **1.2.2**. 1.2.2 builds no WFA package; use **WFA 2.5.12**, the current WFA release. A push from the Console's node Settings tab reaches "Applied" only when the node's acknowledgement names WFA 2.5.9 or later (see [Console node settings](#console-node-settings)).

## After you upgrade

- **Intel's product data.** The lower product credits and the corrected label "Service Provider Management" arrive with Intel's product data. WitFoo updates its hosted Intel just before the release, and an appliance pulls the data at its next sync, so an appliance still on 1.2.1 can pick up the lower credits too, the next time its api service restarts. Reporter recognizes the products for Darktrace, Windows DNS Server, Tenable Cloud Security, Entra ID Protection, Entra inventory and Cloudflare audit logs only after a later WitFoo-side update of that product data. Until then the appliance shows no product and no frameworks for those sources, and no error. An organization whose only Microsoft Entra or Cloudflare feed is one of the moved streams (Entra users and devices, Cloudflare audit entries) can therefore see a lower compliance score than on 1.2.1 until that update; sign-in logs, Cloudflare firewall events and other events still tag their product. The "not evaluated" handling, the controls-met rule, the HIPAA and MITRE ATT&CK reading and the Microsoft 365 result apply on upgrade.
- **The first compliance cycle.** For up to one reporting cycle, a framework may show N/A beside a list of control gaps; it corrects itself at the next compliance snapshot (24 hours by default). A snapshot stored by 1.2.1 keeps the shape it was written in.
- **Observation 4 (Likely Misconfigured).** Which form of observation 4 an organization holds depends on how the organization was created. The default organization's seed holds the work unit form (`criteria_type` incident), which on an appliance installed before 1.2.2 carries an `and`. An organization created later, or one that never received that seed, holds the node form (`tags contains misconfigured`, no `and`). On the node form nothing needs changing. Where it is the work unit form, the built-in observation 4 ("Likely Misconfigured") keeps the "and" it was stored with, and any write that sends the whole observation (the MCP connector's `update_observation`, or a `POST` or `PUT` to `/api/v1/observations`) is refused until you remove that "and"; through the API the answer reads only "Observation validation failed". `GET` the observation and, only if it shows `criteria_type` incident with an "and", remove the "and" from `criteria` and `PUT` the `data` object of the answer back (a `PUT` replaces the observation: a field you leave out is reset, `enabled` to false and `suspicion_step` to 0 included). Do not set `criteria_type` to `node`, which would leave the observation enabled and matching no node. Enabling and disabling it with `PATCH /api/v1/observations/:id/enabled` or the toggle in the UI is not affected; the MCP `update_observation` is refused for any change to it, `enabled` included, until you pass `criteria` without the "and".
- **A pre-release Google SecOps exporter.** If you created the exporter on a pre-release build, its saved log type map is aligned with the current default list every time the exporter loads, until you save the form (see [Google SecOps exporter](#google-secops-exporter)).

## Changes that need no action

These change on upgrade without any action on your part:

| Change | Who is affected |
| --- | --- |
| Compliance scores on nine frameworks can fall, and a framework nothing was measured for reads "not evaluated" | everyone who reads compliance figures |
| "Controls met" counts only controls above 75% coverage | the Compliance page, the MCP connector and the dashboards |
| The Auditor's Microsoft 365 password-expiry check (CIS 1.3.1) flips its result at the next run | every tenant with the Microsoft 365 connector |
| The incident engine's duplicate guard starts empty after every restart | every appliance running the incident engine |
| Observation 13 stops matching every node, so new work units are no longer lowered in score by it | every appliance that uses observations |
| Dashboard widgets show "Not evaluated yet" for unmeasured data, and a widget that orders by the figure it shows now orders by it (22 seeded widgets, including Coverage by Framework and the seeded Malcolm dashboards) | everyone who uses these dashboards |
| The Graph pulls change cadence: risky users hourly, Entra users and devices daily; each Entra user record is larger | appliances with the Azure Security connector |
| The Cloudflare connector renames its fields to Cloudflare's Logpush names and moves audit entries to a new stream; the Darktrace connector forwards each model breach once | appliances that already run those connectors |
| Seven parsers keep the original log in the artifact's message, and two new VMware parsers do from the start | anyone who searches, matches or exports that text |
| The reverse proxy answers 404 for the incident engine's metrics | anything that scraped them through the proxy |

### Controls met and failing audit checks

A control counts as met only when its coverage is above 75% (a control at exactly 75.0% is Partial); the Compliance page, the MCP connector, the Top Control Gaps widget, AI Analysis and AI clients connected through MCP use the same rule. The readiness percentage does not change; the count of met controls can fall. A snapshot stored before the upgrade keeps its old count until the next snapshot is written. The Compliance page shows "Failing audit checks: N" beside each control; they are not part of the control's status or the framework score.

### The incident engine's duplicate guard

The incident engine no longer makes a database round trip with a distributed lock for every artifact. It remembers recently seen artifacts in memory for 10 minutes of the stream, and reads the database only when an artifact matches a rule. The table `processed_artifacts` is no longer used and is kept for now; its rows expire within six hours. For 10 minutes of the stream after the incident engine starts, an artifact that matches a rule takes one extra database read to check for a duplicate. Three metrics show how it is working: `incident_engine_artifact_eval_duplicates_skipped_total`, `incident_engine_artifact_eval_unvouched_total` and `incident_engine_artifact_eval_ring_covered_seconds`.

### Observation 13

Observation 13 ("No Data Transfer") matched every node because nothing records a node's byte count and an unrecorded count was read as 0. A condition on bytes transferred is now not met for a node with no byte data (a recorded 0 still matches), and the "and" conditions of a node observation are kept and evaluated. Observations 10 to 16 all test bytes transferred and match no node until something records a node's byte count. Work units already analyzed keep the old result of observation 13 and the suspicion scores it lowered; analyzing them again does not remove them, and nothing re-scores them on upgrade.

### Console node settings

Console 1.11.0 changes the Node Configuration form on a node's Settings tab: every field starts as "Keep current (not sent)"; only the fields you set are sent; Apply is disabled until you set one and opens a confirmation that lists exactly which keys and values will be sent, whether they go now or wait until the node connects, and that every change except Auto Update takes effect when the node's WFA service next starts. Reverse Proxy Protocol and Artifact Retention are removed from the form because no service on the node reads them. Two pushes queued for one node by the same operator are merged into one, the later value of a key winning. The Branch list offers stable, beta, staging, lab and main. When the Console image includes the branch warning, choosing lab or staging shows "Pre-release channel, for WitFoo support and testing only. Don't use it on a production node." beside the list (the Deployment Config wizard shows it too); stable, beta and main show nothing. A push needs the Console's Admin role. The Operational Settings tile is removed: no version of WFA applies operational settings, and the Console API answers a push to `/api/v1/nodes/:uuid/config/operational` with 400 `operational_settings_unsupported`.

A push in Recent Config Changes reads "Applied" only when the node's acknowledgement names WFA 2.5.9 or later (WFA 2.5.9 and later name their version in every acknowledgement; WFA 2.5.8 and earlier do not). "Saved on node; not configured on the host" shows when automatic updates could not be set up on the host, "Saved on node - takes effect after restart" shows for every other node.json field, and an Auto Update push to a node on WFA 2.5.8 or earlier reads "Saved on node; host result not reported by this agent version".

### Google SecOps exporter

The Conductor has a new exporter, "Google Security Operations (SecOps)", off until an administrator adds it. It imports artifacts directly into Google SecOps through the Chronicle API (`logs:import`). In raw mode (the default) it sends each source's original log line under the SecOps log type mapped from the artifact's stream, from WitFoo's default map of 141 streams that you can change line by line. The log types in the default map were checked against Google's page "Supported log types and default parsers" on 16 December 2026; a name in Google's list does not prove that Google's parser accepts every record shape WitFoo sends, and none has been checked against live data.

An exporter created on a pre-release build keeps its saved map, but 1.2.2 aligns it with the current default list in memory every time the exporter loads, and logs the information line "the saved SecOps log type map was aligned with the current default list" each time, until you save the form once (saving stores the aligned map): lines for `cloudflare_audit`, `microsoft_entra_inventory`, `darktrace`, `windows_dns` and `tenable_cspm` are appended (including to a map you trimmed to a few lines), and a line is changed only where it still holds the old default for its stream (`cloudflare=CLOUDFLARE` becomes `cloudflare=CLOUDFLARE_WAF`, so an administrator who deliberately chose `CLOUDFLARE` is moved until they change the line back in the form and save). An empty or comment-only map is left alone. A stream with no map line and no default log type is skipped, not held.

### New and changed sources

- **Darktrace.** A new parser reads Threat Visualizer model breaches and Cyber AI Analyst incidents (the incident leg is off until you tick **Collect Cyber AI Analyst incidents (aianalyst/incidentevents)**; that option dates from 1.2.1, so a connector that already has it ticked keeps collecting, and its incident records are now parsed). The pull connector forwards each model breach once, instead of re-sending the latest 100 every five minutes; after a restart of the connector's service it sends the latest 100 again.
- **Windows DNS Server.** A new parser reads the Microsoft-Windows-DNSServer Analytical and Audit events (NXLog JSON or XML) and the legacy DNS debug log.
- **Tenable.** The Tenable connector gains an option, "Collect vulnerability findings (vulns/export, hourly)", off by default. A new connector, Tenable Cloud Security, reads cloud-posture findings every 15 minutes and resumes across cycles on a very large tenant.
- **Cloudflare.** Field names follow Cloudflare's Logpush logs, and account audit entries go to the stream `cloudflare_audit`.
- **Microsoft Graph.** The Azure Security connector pulls risky users hourly and the Entra users and devices snapshots daily; the Entra users pull selects about 30 fields plus each user's manager and retries once with the earlier, narrower set if Graph answers HTTP 400.
- **Parsers 1.2.4.** Two new VMware parsers read the NSX ops agent (`nsxdavim`) and an ESXi DPU/SmartNIC utility library (`snutil_pylib`) on the existing VMware NSX Ops Agent and VMware ESXi streams. Seven parsers (Entra ID Protection, Entra Directory Audit, Defender Incident, Winlogbeat ECS, VMware addvob, VMware applmgmt and apt-daily) keep the original log in the message.

## Other upgrade effects

- **Records queued at the upgrade** keep the stream they were parsed under for a short time.
- **Dependencies.** Every Go service is built with Go 1.26.12, and the libraries behind HTTP handling and SAML sign-in are updated. The updated XML library caps nesting depth when it reads a document and escapes special characters more strictly when it writes one; a very deeply nested SAML document is refused. An MCP OAuth client whose identifier's host is an internationalized name with a label over 256 characters is now refused.
- **Air-gap and offline mode.** The air-gap guide lists what offline mode does not cover; the virus scanner image is not mirrored through WitFoo's registry: load it with `sudo wfa images --load` from `/witfoo/images/<role>-images.tar`.

## Rollback to 1.2.1

No rollback of 1.2.2 has been tested.

- **Console 1.11.0.** Its two start-up steps leave nothing to undo: queued pushes that were expired stay expired (a 1.2.1 Console does not deliver them either, so push again if you still need one), and the column added to the Console's queue of node pushes is left in place, which a 1.2.1 Console does not read. No data step is needed.
- **Incident engine.** There is no schema change. The table `processed_artifacts` is kept, so 1.2.1 uses it again as before; artifacts that 1.2.2 processed have no rows in it, so an artifact delivered again after a rollback can be processed once more.
- **Auditor.** After a rollback to 1.2.1, the next Auditor run judges the Microsoft 365 password-expiry check (CIS 1.3.1) by the 1.2.1 rule again.
- **Compliance snapshots.** A snapshot written by 1.2.2 carries two extra fields (`evaluated` on each framework and `wrs_evaluated`); 1.2.1 ignores fields it does not know and reads the snapshot as stored, so a framework that 1.2.2 called "not evaluated" reads as 0% again. There is no change to the snapshot table.

## Known limitations from 1.2.1 resolved in 1.2.2

- **Operational Settings on a node's Settings tab:** resolved by removal. The tile is gone, no WFA version applies operational settings, and the Console refuses a push.
- **Node Configuration on a node's Settings tab:** partly resolved. The form now sends only the fields you set, so editing `node.json` as root is no longer needed to change one setting. It still cannot show a node's current values, and apart from Auto Update a change takes effect when the node's WFA service next restarts.
- **A push recorded as applied although automatic updates could not be set up:** 1.2.1 labeled it "Applied, with a warning"; it now reads "Saved on node; not configured on the host".

## Known limitations new in 1.2.2

- **Late copies of an artifact after an incident engine restart.** After the incident engine restarts, or once its memory has had to drop an artifact, a copy of that artifact that arrives more than 10 minutes of stream time later, with no copy in between, can make the artifact's leads a second time (earlier releases guarded each artifact for six hours). If the stream consumer is recreated and replays the stream from the start (up to 24 hours), the guard covers 10 minutes of the replay. A rule that is disabled and later enabled again can make a second lead for an artifact it led on before. Artifacts with no time identifier were never deduplicated. The rate at which the graph processor stores artifacts was not re-measured on a customer-scale appliance, and ingest above 1,000 artifacts a second was not tested.
- **Compliance.** Failing audit checks are not part of a control's status, a framework's score or the WRS. The Compliance page does not yet say that a framework is unmapped, and MITRE ATT&CK shows no failing-check count. The Top Control Gaps widget's filter is ignored by the frameworks data source, so it lists every framework. CMMC Level 2's per-control audit counts are not shown. Some products still carry control credits that WitFoo has not reviewed. The new audit-check texts are in English in the Arabic, Japanese and Maori interfaces.
- **Console node settings.** The form cannot show a node's current values; apart from Auto Update, a change takes effect when the node's WFA service next restarts.
- **Observations.** Observations 10 to 16 match no node until something records a node's byte count.
- **Metrics through the reverse proxy.** 1.2.2 blocks the path at the reverse proxy and leaves the incident engine's own metrics port as it was.
- **One standard-library advisory is not cleared.** One advisory in Go's encoding/json has no fix on the Go 1.26 line yet, so image scanners can still report it.
- **Sources not run against a live system.** The Google SecOps exporter, and the Darktrace, Windows DNS, Tenable and Cloudflare changes, have not been run against live vendor or tenant data. Google SecOps has no default log type for Entra ID Protection records. A log type name your SecOps instance does not know is answered with 404 and the logs are held; once 2,048 are held, the whole export waits until the map is corrected.
- **Positions held in memory.** The Tenable vulnerability and Tenable Cloud Security positions, and Darktrace's last forwarded breach, are kept in memory only, so a restart of the connector's service, or a save of its settings, can send records again. Tenable Cloud Security's resume position is dropped after three failed cycles in a row, which repeats at most the pages already read.
- **Windows DNS parser.** The client and server roles of the DNS Analytical events (ids 256 to 278) come from the event names in Microsoft's documentation, not from a live capture, and the port in a packet event is read as the remote party's port. Raw Windows Event XML is recognized but carries no fields.
- **The Microsoft Graph cadences** mean a remediated risky user, or a changed Entra user or device, can appear late (up to an hour and up to a day).

## Known limitations carried from 1.2.1

These limitations of 1.2.1 are unchanged in 1.2.2. Where an entry says 1.2.1, it describes behavior that 1.2.2 shares.

### Work Definitions

- **Work Definitions shipped turned off.** Once an administrator has turned one of the eight on or off, later updates to it from WitFoo's detection content no longer reach that appliance.
- **Edits to the Work Definitions WitFoo ships, on a licensed appliance.** In a licensed appliance's primary organization, an edit to a Work Definition WitFoo ships, its on/off choice included, other than the eight that ship turned off, is replaced by WitFoo's detection content each time the api starts and fetches that content.
- **Custom Work Definitions numbered 20 to 24, on a licensed appliance.** In a licensed appliance's primary organization, a custom Work Definition created before 1.2.1 that holds number 20 to 24, and that no administrator has changed under 1.2.1, is replaced by the Work Definition WitFoo ships at that number, turned off, each time the api starts and fetches WitFoo's content.

### Conductor and Console

- **Syslog over TCP and TLS.** Messages sent in the moments before a syslog receiver restarts or crashes can be lost: syslog over TCP and TLS has no acknowledgement from the receiver. Octet-counted framing is recommended; with newline framing, an rsyslog receiver needs `supportOctetCountedFraming="off"` on its input.

### Signal Search and reports

- **Signal Search timeline on high-volume appliances.** On high-volume appliances the Signal Search timeline can show only part of a time window longer than about 8 hours, or none of it (WitFoo's test, on a busy appliance), because its scan stops at a 10-second budget; the results list is not affected.
- **Vulnerability report on very large organizations.** On an organization with a very large number of assets (about 134,000 in WitFoo's test), the Vulnerability report's lists of hosts and CVEs can fail to load: the request times out, because each page of either list reads every asset. If a read fails for another reason, a list can be incomplete without saying so. When a list times out, its table shows "No vulnerability data available" instead of an error, while the summary counts above it, taken from the newest stored report in the selected date range, still show. The date range does not apply to these tables, and reloading the page repeats the same read.

### Dashboards and Product Pricing

- **Dashboard widgets and Product Pricing on very large organizations.** On an organization with a very large number of assets, a dashboard widget that counts or groups nodes or edges, and the Product Pricing list under Settings > Business Metrics, can fail to load: the request stops after 15 seconds, because it reads all of the organization's nodes or edges. A widget that times out shows a Retry button; if it had not loaded before, it can also say "No data available" although the query did not finish. Product Pricing then shows "Failed to load product pricing." If part of the read fails for another reason, the Product Pricing list can be incomplete without saying so: a product in use can be missing, or marked Undetected. A widget that counts or groups more than 50,000 nodes or edges, and does finish, can show a count that is too low, without saying so. Changing a widget's time range or filters does not help, and 1.2.1 has no setting to avoid this.

### Notifications

- **Three incident events send nothing yet.** Nothing in 1.2.1 emits the "Incident Severity Changed", "Incident Assigned" and "Incident Note Added" events, so a notification rule whose only events are these sends nothing. The rule form does not offer them; rules that already carry them are kept and still accepted.
- **Notification rules that send nothing.** An enabled notification rule sends nothing when every channel it uses was deleted or disabled, or when its stored conditions cannot be read; a system-event rule sends only in the appliance's own organization.
- **Artifact-loss alerts and a restart of the incident engine.** The incident engine keeps its artifact-loss alert state in memory. If it restarts while a loss is still reported, the loss alert is sent again; a rule's cooldown delays the repeat but does not stop it. A restart also forgets a held loss alert, which is then not sent if the loss has ended by then. It forgets an all-clear not yet sent for an alerted loss: that all-clear is sent only if the loss is still reported as active after the restart. The 15-minute count for "Artifact Loss State Unknown" starts again at a restart, so one unknown period that spans a restart can send it twice.

### Attachments

- **An upload interrupted while it is being completed.** If the connection drops at the moment an upload is being completed, the upload can stay unfinished for up to 24 hours; upload the file again.
- **Virus scanner outages.** If the virus scanner stops and incident-engine restarts while it is stopped, the node can be treated as having no virus scanner: attachments, including ones waiting for a scan, are then served marked "not scanned" until the scanner is back. The Health page warns while scanning is off. Keep the virus scanner running.

### Ports and the edge

- **Connections refused behind Cloudflare or another proxy.** On an appliance managed by WFA, the web port of the Analytics interface accepts a limited number of connections at a time, depending on the node's memory, and closes connections beyond it at once. A CDN or proxy in front of the appliance that opens many connections can reach that limit; behind Cloudflare each refused connection shows as error 525, and in WitFoo's test about every second request failed. WFA 2.5.8 has no node.json setting to raise the limit (not re-checked for later WFA releases). The limit was the same in 1.2.0.

### AI Setup

- **AI Setup: adding an AI provider.** In the Add AI Provider form, after you change the Provider, the Model ID, Max Tokens and Temperature can show the defaults of the provider you had selected before, and Create saves the values shown. Check those three fields before you select Create. Editing a provider you already added is not affected.
