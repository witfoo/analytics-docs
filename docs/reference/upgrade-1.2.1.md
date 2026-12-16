# Upgrading to 1.2.1

WitFoo Analytics 1.2.1 is a patch release with security and maintenance changes; the previous release is 1.2.0. This page lists what to do before and after you upgrade, what changes without any action, how to roll back, and the known limitations of 1.2.1.

The full release notes are on GitHub: [WitFoo Analytics 1.2.1](https://github.com/witfoo/release-notes/blob/main/releases/1.2.1.md). A summary is in the [Changelog](changelog.md).

## Product versions

| Product | 1.2.0 | 1.2.1 |
| --- | --- | --- |
| Analytics | 1.2.0 | **1.2.1** |
| Conductor | 1.10.0 | **1.11.0** |
| Console | 1.10.0 | **1.10.1** |
| Intel | 1.0.2 | **1.0.3** |
| Licensing | 1.1.0 | **1.1.1** |
| MCP relay | 1.0.0 | **1.1.1** |
| Parsers | 1.1.0 | **1.2.2** |
| Reporter | 1.1.0 | 1.1.0 |
| WFA | 2.5.3 | **2.5.8** |

## Before you upgrade

### Take a snapshot

On a WFA appliance, take a snapshot of every disk the appliance uses before you upgrade. `wfa update rollback` does not restore earlier images in this release, so restoring the snapshot is the only way back, and unless the appliance is in offline mode, a restore on its own does not keep the appliance on 1.2.0: see [Rollback to 1.2.0](#rollback-to-120) and [Updating and Rolling Back an Appliance](../deployment/update-rollback.md).

### A Console behind a load balancer

Name the load balancer in the Console's `node.json` `trusted_proxies` **before** you upgrade to 1.2.1. A Console that follows a moving branch tag takes the new Console image automatically when it is published.

Until the load balancer is named, every node that registers through it shares one self-registration and deployment-configuration request budget, so nodes can be delayed registering.

### A Cassandra cluster run outside WFA

A Cassandra cluster run outside WFA needs one certificate authority. **Before** you upgrade, mount on every node a key and certificate signed by that authority, with the CA bundle, or the nodes cannot connect to each other. See [Cassandra TLS key](#cassandra-tls-key).

On a WFA appliance nothing changes: Cassandra keeps using the key and certificate WFA supplies.

### Scripts and integrations

- **MCP `manage_*` tools.** Anything that calls one of the eight `manage_*` tools must change to the replacements listed in [MCP connector tools](#mcp-connector-tools).
- **The Compliance CSV.** The export gains a Family column at position 2. Update scripts that read it by column position.
- **Google Cloud SCC.** The connector accepts only `https://<name>.googleapis.com` on port 443, and leaves the default when the field is empty. A saved host without `https://`, on another port, or outside `googleapis.com` stops the connector at setup with a message naming the problem. Private Service Connect endpoints (`*.p.googleapis.com`) and sovereign-cloud hosts are refused at setup: use the public endpoint. The appliance must resolve `*.googleapis.com` through its own DNS, even when it reaches Google through an HTTPS proxy, and the answer must be a public address. An appliance that can resolve public names only through its proxy, or whose DNS maps `googleapis.com` to an internal address, cannot fetch SCC findings in 1.2.1.
- **AWS GuardDuty and AWS Security Hub.** A `host` saved through either form is ignored: the standard regional address is used (`amazonaws.com.cn` for a China Region). A FIPS endpoint or a VPC endpoint named by its own address is no longer reachable through these two connectors.
- **Playbooks that rely on a same-status write.** Setting a work unit to the status it already has is now a no-op, so such a playbook stops firing. See [Changes that need no action](#changes-that-need-no-action).

## WFA appliances

Update the analytics images to **1.2.1** and install **WFA 2.5.8 or later**. WFA 2.5.8 is the WFA release that ships with 1.2.1.

## After you upgrade

- **Review your notification rules right away.** Enabled Analytics notification rules are evaluated for the first time in 1.2.1. Rules you "deleted" before 1.2.1 were not deleted and, if enabled, can send after the upgrade. Review them right after upgrading, not before. See [Admin Guide: Notifications](../admin-guide/settings/notifications.md).
- **System-event rules on a multi-tenant appliance.** Create rules for the disk capacity, licence and artifact-loss events in the appliance's own organization. A rule saved in another organization is accepted but never sent.
- **Responder jobs activated from templates.** Check that each is still Active with your settings. If an earlier restart had reverted one, activate it and re-apply your settings once.
- **Work Definitions.** Eight Work Definitions are turned off at the first 1.2.1 start (see [Eight Work Definitions are turned off](#eight-work-definitions-are-turned-off)). To keep one on, turn it on again under Work Definitions; it then stays on.
- **An appliance that ran a 1.2.1 pre-release.** If a custom Work Definition was turned off after a start of that pre-release, turn it back on in Work Definitions. It stays on.

## MCP connector tools

The eight `manage_*` tools are replaced by single-purpose tools:

| Old tool | Replacements |
| --- | --- |
| `manage_incident_notes` | `list_incident_notes`, `create_incident_note` |
| `manage_incident_assignments` | `list_incident_assignments`, `assign_incident`, `unassign_incident` |
| `manage_observations` | `create_observation`, `update_observation`, `delete_observation` |
| `manage_playbooks` | `list_playbooks`, `get_playbook`, `create_playbook`, `delete_playbook` |
| `manage_tasks` | `list_tasks`, `create_task`, `update_task_status` |
| `manage_work_collections` | `list_work_collections`, `get_work_collection_details`, `create_work_collection`, `delete_work_collection` |
| `manage_collection_members` | `get_work_collection_details`, `add_work_collection_members`, `remove_work_collection_members` |
| `manage_business_settings` | `get_business_settings`, `update_business_settings` |

- An AI assistant picks up the new names the next time it lists the tools: start a new conversation or reconnect. A script or automation that names an old tool must be updated.
- Until 1.3.0, a call to an old name does nothing and returns an error naming the new tools.
- MCP keys and app connections made on 1.2.0 keep working. An app connected with read-only access can now list notes, assignments, tasks, playbooks and work collections and read business settings, which needed write access before.
- The in-app AI chat is not affected.

See [MCP Tools](../ai/mcp/tools.md).

## Changes that need no action

These change on upgrade without any action on your part:

| Change | Who is affected |
| --- | --- |
| The eight MCP `manage_*` tools are replaced by single-purpose tools; until 1.3.0 an old name does nothing and returns an error naming the new tools | anything that calls an MCP `manage_*` tool |
| The graph processor caches its client, server and user node resolutions for 60 seconds, so a node's "last observed" time can be up to 60 seconds old, and after two nodes are merged a cached node can keep the merged-away id for up to one window. Switch it off with `GRAPH_NODE_TOUCH_SECONDS=0`, or on an appliance `node.json` `graph_node_touch_seconds: 0` | anyone reading a node's "last observed" time |
| Setting a work unit to the status it already has is a no-op, on the single-item route and in bulk: it still answers success, but writes no audit row, sends no event, runs no playbook and fires no notification rule | playbooks that relied on a same-status write |
| A STIX/TAXII setting saved earlier with an internal `server_url` (already refused at every poll) cannot be saved again until its address changes. A `host` key in a saved OCI, AWS or GCP flow-puller setting is ignored, and so is a `host` saved through the GuardDuty or Security Hub form. The AWS VPC flow puller accepts a China Region's `amazonaws.com.cn` queue URL and refuses a queue URL whose domain is not its Region's | users of those connectors |
| The graph processor keeps at most 64 service ports on an asset and trims longer lists once (see [At most 64 service ports on an asset](#at-most-64-service-ports-on-an-asset)) | assets with more than 64 stored service ports |
| Console configuration pushes left `sent` with no acknowledgement at the upgrade are marked `expired` and are not resent; on a node's settings page they show as "Not resent (sent before upgrade)" | Consoles with unacknowledged pushes at the upgrade |
| A custom role with `nodes:read` but not `reports:read` now also receives each product's framework-to-control map from the product catalog | custom roles |
| Enabled notification rules are evaluated for the first time, and rules "deleted" before 1.2.1 still exist and, if enabled, can send | anyone with notification rules |
| Work-unit status changes made through the MCP connector or by the AI send notifications through matching rules, as a change made in the UI does | anyone with notification rules on status changes |
| Notification links point at this appliance's UI or are left out, a webhook body can lack `url`, and `ANALYTICS_BASE_URL` and `PUBLIC_BASE_URL` are no longer read (see [Notification links](#notification-links)) | notification recipients, webhook consumers, anyone who set either variable |
| Eight Work Definitions are turned off at the first 1.2.1 start in every organization (see [Eight Work Definitions are turned off](#eight-work-definitions-are-turned-off)) | anyone who relies on those work units or on the built-in playbook for degraded service |
| The Microsoft 365 Auditor's CIS-M365-1.1.1 and CIS-M365-1.2.1 checks judge Conditional Access by a new rule, so their results can change at the next run. Findings stored before the upgrade are unchanged | anyone running the Microsoft 365 Auditor connector |
| The Console's node config status (`GET /api/v1/nodes/:uuid/config/status`) also returns the node's ten most recently settled pushes (applied, failed or not resent), not only pending and sent ones | anything that reads that endpoint |
| The message broker moves from NATS server 2.12.15 to 2.14.10. Stored messages and consumer positions are read in place, including a store from 1.1.x | every appliance |
| SAML sign-in to Analytics, Conductor and Console validates assertions more strictly. If SAML sign-in fails after the upgrade, check that your identity provider sends complete, standards-conformant assertions | anyone who signs in with SAML |

### Node resolution cache

The cache interval is a whole number of seconds from 0 to 3600; `0` turns the cache off, and a larger value is lowered to 3600. On Docker Compose and standalone stacks, set `GRAPH_NODE_TOUCH_SECONDS` on the graph processor; on a WFA appliance (WFA 2.5.6 or later), set `graph_node_touch_seconds` in `node.json`. See [Environment Variables](environment-variables.md#processing).

### At most 64 service ports on an asset

- On first start the graph processor trims every asset whose stored service-port list is longer than 64. From then on it applies the same rule whenever it resolves an existing asset and whenever it merges two assets.
- When a list is over 64, every port the port policy rejects (32768 and above) is removed, and the 64 lowest-numbered of the remaining ports are kept; a list made only of rejected ports is emptied. Assets with 64 or fewer service ports are not changed.
- A manual edit of an asset in the UI does not apply the rule. An edit saved while the one-time pass is running can, very rarely, restore a long list, which is trimmed again the next time the graph processor resolves that asset.
- The one-time pass runs in the background. To postpone it on a busy system, set `GRAPH_NODE_PORTS_TRIM=off` (the Docker Compose bundle's `.env`), or `"graph_node_ports_trim": false` in `node.json` on a WFA appliance (WFA 2.5.6 or later). Remove the setting later and the trim resumes where it stopped.

### Console configuration pushes at the upgrade

A one-time Console migration marks every push that is `sent` with no acknowledgement at the upgrade as `expired`; `pending`, `acked` and `failed` pushes are untouched. Pushes made before the upgrade are therefore not resent, as on 1.1.x and 1.2.0.

A push made from 1.2.1 on is resent until it is acknowledged: at most one unacknowledged push of a kind is resent at each reconnection, normally the newest. A resend can overwrite a change made on the appliance itself since that push (in `node.json`, or by `wfa configure`, which resets `branch` and `profile`).

### Notification links

A notification links only to this appliance's analytics UI, at the address set as `mcp_oauth_ui_url` (`MCP_OAUTH_UI_URL`): to the work unit, the health page, the report schedule page, or, for a channel test, the notification settings page. A link appears only where that address is set, valid, and passed to the service that builds the notification. Otherwise the notification carries no link: no Slack link block, no "View ..." line or button in the email, and no `url` key in the webhook body (before 1.2.1 the webhook always had one).

There is no default host any more: `ANALYTICS_BASE_URL` and `PUBLIC_BASE_URL` are no longer read. WFA 2.5.8 and earlier pass the address only to the api and the dispatcher, so on WFA appliances the channel test links, while rule, system-alert and report notifications carry no link yet. The Docker Compose bundle for installs without WFA passes it.

### Eight Work Definitions are turned off

- Degraded Service/Hardware and Web Reconnaissance, which were on by default in 1.2.0, are turned off in every organization, licensed or not, together with AI Agent Activity and the five ATT&CK chain Work Definitions.
- A Work Definition turned on with the switch under 1.2.0 is turned off too, because 1.2.0 did not record who turned it on.
- Their detections still raise alarms but create no work unit, and the built-in playbook that runs on a new Degraded Service/Hardware work unit no longer runs. The ATT&CK chain Work Definitions could not yet create work units, so for them nothing you see changes.
- To keep one on, turn it on again under Work Definitions after the upgrade; it then stays on.

## Other upgrade effects

### Cassandra TLS key

- **On a WFA appliance** nothing changes: Cassandra keeps using the key and certificate WFA supplies.
- **On an install without WFA**, Cassandra generates its own key and certificate when the new container first starts and keeps them across restarts; a recreated container generates a new pair. The WitFoo services and `cqlsh` need no change. A client of your own that trusted the certificate built into the 1.2.0 image must stop relying on it.
- **A Cassandra cluster run outside WFA** needs one certificate authority: before you upgrade, mount on every node a key and certificate signed by it, with the CA bundle, or the nodes cannot connect to each other.
- **A key or certificate that cannot be used.** If the key and certificate mounted for Cassandra cannot be used (one is missing, unreadable, empty or encrypted, or the key does not match the certificate), Cassandra does not start and logs one FATAL line naming the problem. Supply a matching key and certificate; on an install without WFA you can instead remove the mount so that Cassandra generates its own.

### The database commit log on Docker Compose installs

On a Docker Compose install without WFA, the Cassandra commit log used to be kept inside the container, so it was discarded whenever the container was recreated. From 1.2.1 it is kept in `commitlog` under the Cassandra data directory (`${WF_DATA_ROOT}/cassandra`), where it survives a recreate. It can use up to 8 GiB of that disk, or a quarter of it if the disk is smaller. The upgrade discards the 1.2.0 container's commit log, as any recreate on 1.2.0 did. WFA appliances already keep the commit log on its own disk, and nothing changes there.

### One unused text-search index is removed

At its first start, 1.2.1 drops one of the two text-search indexes on artifacts, which no search used, freeing about half the disk space the two took. Searches are unchanged. A rollback to 1.2.0 does not rebuild it.

## Rollback to 1.2.0

On a WFA appliance, restoring the snapshot you took before the upgrade returns the appliance's data, configuration and WFA package to the moment of the snapshot. Unless the appliance is in offline mode, it does not keep its earlier images: WFA pulls its release channel's newest images each time it starts, so if the channel serves 1.2.1, the restored appliance runs 1.2.1 again on the restored data. To roll back to 1.2.0 and stay there, contact WitFoo support before you restore. See [After a restore, the appliance takes the newest images again](../deployment/update-rollback.md#after-a-restore-the-appliance-takes-the-newest-images-again).

The points below describe 1.2.0 running again on data that 1.2.1 has used, for example on a Docker Compose install that returns to the 1.2.0 images:

- Notification rules stop sending again and the rules list shows blank rows, as before 1.2.1. A rule that uses any of the three artifact-loss events is kept and can be deleted; an API update that sends its list of events is refused, because 1.2.0 does not accept those events.
- A licensed appliance's primary organization again takes the on/off state of each Work Definition WitFoo ships from WitFoo's detection content at every restart, so a choice made in 1.2.1 for Degraded Service/Hardware, AI Agent Activity or Web Reconnaissance is not kept there. Other organizations, and unlicensed appliances, keep them as 1.2.1 left them.
- A restart of the database can again undo changes to the built-in playbooks and to the Incident Naming Dictionary, as before 1.2.1.
- No Cassandra TLS step is needed: the generated key is kept in the container, not with the data. On an install without WFA, rolling back restores 1.2.0's Cassandra TLS setup.
- The next Auditor run judges CIS-M365-1.1.1 and CIS-M365-1.2.1 by the 1.2.0 rule again.
- The message broker (NATS server 2.12.15) rebuilds each stream's saved state once at its first start and logs `Stream state magic and version mismatch` or `corrupt state file` for each stream. These messages are expected. In WitFoo's test, every message and consumer position was kept.
- **Docker Compose installs without WFA:** run `nodetool drain` in the database container before rolling back to 1.2.0. 1.2.0 keeps the commit log inside the container again and does not read the one 1.2.1 kept in the data directory. A rollback also brings back the component that could hang the database container at start.

## Known limitations from 1.2.0 resolved in 1.2.1

These [known limitations in 1.2.0](upgrade-1.2.0.md#known-limitations-in-120) are resolved:

- **NetFlow port in the Conductor compose files.** The Conductor Docker Compose files publish UDP 2055 on the signal server, so you no longer add it by hand. Whether the listener runs is still set in the Conductor UI.
- **Node Search.** The Compliance Frameworks section is shown again.
- **Syslog export.** Syslog export works over TCP and TLS as well as UDP.
- **Playbook steps.** Playbook steps are checked when you save; links between steps are not checked yet.
- **Auditor Overview totals.** With one framework selected, the Auditor's Overview totals count only that framework. With all frameworks shown, the totals still count every finding.
- **The demo-data container** stops cleanly.
- **The header** keeps the user menu on screen at desktop widths.
- **Container Status** shows unhealthy containers, on nodes whose WFA sends the container list.
- **Signal Details.** Escape closes Signal Details, also from its field search.
- **Scheduled delivery.** The first scheduled delivery after a restart carries the Audit and Threat Model reports.
- **Slow Signal Search.** A Signal Search slower than about 17 seconds is now delivered; the Signal Search page still stops waiting after 45 seconds.
- **Docker Compose `./wf up`** finishes, with a warning, when the graph processor reports artifact loss.
- **Playbooks and responders you may not read** show only the notice, with no form.
- **Artifact loss** shows in the page-top banner and, with WFA 2.5.7 or later, in WFA's cluster problem report.
- **The Auditor's Findings, Overview and Runs tabs** say when a read was refused or failed.

Two are reduced, not removed:

- **Text-search index space.** One unused text-search index on artifacts is removed (see [One unused text-search index is removed](#one-unused-text-search-index-is-removed)).
- **The Cassandra health check on a host short of CPU.** The database health check starts one Cassandra tool process instead of two, with a lighter start-up setting, so the database is less likely to be marked unhealthy while it is serving (WFA 2.5.7 or later and the Docker Compose bundle).

## Known limitations in 1.2.1

### Work Definitions

- **Work Definitions shipped turned off.** Once an administrator has turned one of the eight on or off, later updates to it from WitFoo's detection content no longer reach that appliance.
- **Edits to the Work Definitions WitFoo ships, on a licensed appliance.** In a licensed appliance's primary organization, an edit to a Work Definition WitFoo ships, its on/off choice included, other than the eight that ship turned off, is replaced by WitFoo's detection content each time the api starts and fetches that content.
- **Custom Work Definitions numbered 20 to 24, on a licensed appliance.** In a licensed appliance's primary organization, a custom Work Definition created before 1.2.1 that holds number 20 to 24, and that no administrator has changed under 1.2.1, is replaced by the Work Definition WitFoo ships at that number, turned off, each time the api starts and fetches WitFoo's content.

### Conductor and Console

- **Syslog over TCP and TLS.** Messages sent in the moments before a syslog receiver restarts or crashes can be lost: syslog over TCP and TLS has no acknowledgement from the receiver. Octet-counted framing is recommended; with newline framing, an rsyslog receiver needs `supportOctetCountedFraming="off"` on its input.
- **Node Configuration on a node's Settings tab.** The Node Configuration form does not load the node's current settings. Each time the Settings tab of a node's page is opened, its fields show the same fixed starting values, and Apply Node Config sends all fourteen of them, so applying a change to one field also writes every other field to the node with the value shown on the form. The Branch list offers only Stable and Beta, and the Profile list only Production and Development. A change applied from the form is written to the node's `/witfoo/configs/node.json`; apart from Auto Update, do not expect it to take effect before the node's WFA service restarts (`wfa restart`). To change one setting, edit it in `/witfoo/configs/node.json` on the node as root and run `wfa restart`, which stops and recreates every container on the node. If the edited file is not valid JSON, the WFA service does not start. Console 1.11.0 (1.2.2) changes this: the form sends only the fields you set, after a confirmation, and its Branch list offers `stable`, `beta`, `staging`, `lab` and `main`. It still cannot show the node's current values. See [Remote Node Lifecycle Management](../console/node-management.md#node-settings-and-recent-config-changes).
- **Operational Settings on a node's Settings tab.** Apply Operational Settings changes nothing on the node: the node acknowledges the push without applying it, so Recent Config Changes can show it as Applied. Console 1.11.0 (1.2.2) removes Operational Settings. See [Remote Node Lifecycle Management](../console/node-management.md#node-settings-and-recent-config-changes).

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

- **Connections refused behind Cloudflare or another proxy.** On an appliance managed by WFA, the web port of the Analytics interface accepts a limited number of connections at a time, depending on the node's memory, and closes connections beyond it at once. A CDN or proxy in front of the appliance that opens many connections can reach that limit; behind Cloudflare each refused connection shows as error 525, and in WitFoo's test about every second request failed. WFA 2.5.8 has no node.json setting to raise the limit. The limit was the same in 1.2.0.

### AI Setup

- **AI Setup: adding an AI provider.** In the Add AI Provider form, after you change the Provider, the Model ID, Max Tokens and Temperature can show the defaults of the provider you had selected before, and Create saves the values shown. Check those three fields before you select Create. Editing a provider you already added is not affected.
