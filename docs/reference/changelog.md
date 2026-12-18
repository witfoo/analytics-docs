# Changelog

Version history for WitFoo products.

## v1.2.2 (2026-12-18)

Maintenance and security release that follows 1.2.1. Compliance scores can change (a product earns control credit only for what its own events show), "controls met" now means one thing everywhere, the incident engine no longer makes a database round trip with a distributed lock for every artifact, and the Conductor gains a Google Security Operations (SecOps) exporter and sources for Darktrace, Windows DNS, Tenable and Cloudflare audit logs. Read **Action required** below before you upgrade. Upgrade from 1.2.1; ships with **Conductor 1.12.0** and **Console 1.11.0**, with Intel 1.0.4, Licensing 1.1.2, MCP relay 1.1.2, Parsers 1.2.4 and Reporter 1.1.1; WFA 2.5.12 is released separately and 1.2.2 builds no WFA package. The steps, the changes that need no action, rollback and the known limitations are in [Upgrading to 1.2.2](upgrade-1.2.2.md). [Full release notes.](https://github.com/witfoo/release-notes/blob/main/releases/1.2.2.md)

### Action required

- **Compliance scores** — scores on CIS Controls v8, CIS Controls v7, ASD Essential Eight, CMMC Level 3, NIST CSF, NIST 800-53, NIST 800-171, ISO 27001 and PCI DSS 4.0 can fall once Intel's product data is deployed to the appliance; three products Intel adds in 1.2.2 (Darktrace, Windows DNS Server and Tenable Cloud Security) carry credits of their own once WitFoo's follow-up product data update has reached the appliance, and can then raise a score. See [Compliance scores](upgrade-1.2.2.md#compliance-scores) before you report a score. HIPAA and MITRE ATT&CK read 0% with every control unmet on an appliance with managed nodes, where 1.2.1 read N/A.
- **MCP `get_compliance_status`** — `compliance_percent` is `null`, with `evaluated` set to `false`, for a framework that nothing could be measured for. A script that reads the value as a number must accept `null`.
- **The incident engine's metrics** — `GET /incident-engine/metrics` through the reverse proxy now answers 404. On Docker Compose, read them on the incident engine's own port; on a WFA appliance that port is not published on the host.
- **Stream names** — Entra user and device records move to `microsoft_entra_inventory`, Entra ID Protection records to `microsoft_entra_id_protection` and Cloudflare audit entries to `cloudflare_audit`. A filter or exporter predicate on an old stream name stops matching new records. Reporter recognizes products for these new streams only after a later WitFoo-side update of its product data, so a source whose only records moved can show a lower compliance score until then.
- **Queued node pushes** — the Console expires every queued push that holds the fourteen fields the 1.2.1 form always sent. Push again if you still need one.
- **One incident engine** for each Data cluster, serving every organization on it.

### Reports

- **Compliance scoring** — a product earns control credit only for what its own events show, so scores on nine frameworks can fall. A framework nothing could be measured for reads "not evaluated" instead of a failing 0%; the WitFoo Readiness Score keeps its number and says so.
- **Controls met** — a control counts as met only when its coverage is above 75%, on the Compliance page, in the MCP connector, in Top Control Gaps, in AI Analysis and for AI clients connected through MCP.
- **Failing audit checks** — the Compliance page shows "Failing audit checks: N" beside each control, and `GET /v1/audit/findings/summary` returns `by_control`. They are not part of a control's status or the framework score.
- **CMMC Level 2** reads the same controls met as NIST 800-171, where your Intel data includes a CMMC Level 2 framework.
- **Auditor** — the Microsoft 365 password-expiry check (CIS 1.3.1) is no longer inverted: it passes only when every verified domain has passwords that never expire.
- **Dashboard widgets** show "Not evaluated yet" for unmeasured data, and a widget that orders by the figure it shows now orders by it.
- **Compliance page** — the readiness figure is rounded to one decimal place, control 15 reads "Service Provider Management" and the control-family chart has a clear name.

### Graph processor and incident engine

- **No database round trip for every artifact** — the incident engine remembers recently seen artifacts in memory (10 minutes of the stream) and reads the database only when an artifact matches a rule. See [The incident engine's duplicate guard](upgrade-1.2.2.md#the-incident-engines-duplicate-guard) and the known limitations.
- **Observation 13 ("No Data Transfer")** no longer matches every node, and the "and" in a node observation's criteria is kept and evaluated.

### Conductor and Console

- **Console 1.11.0: Node Configuration** sends only the fields you set, after a confirmation; the Operational Settings tile is removed; Recent Config Changes says what a push did; the Branch list offers stable, beta, staging, lab and main, with a warning for lab and staging when the Console image includes it. See [Console node settings](upgrade-1.2.2.md#console-node-settings).
- **Google Security Operations (SecOps) exporter** — a new Conductor exporter that imports artifacts directly into Google SecOps. Off until you add it. See [Google SecOps exporter](upgrade-1.2.2.md#google-secops-exporter).
- **New and changed sources** — Darktrace (new parser; each model breach forwarded once), Windows DNS Server (new parser), Tenable (opt-in vulnerability findings; new Tenable Cloud Security connector) and Cloudflare (Logpush field names, audit entries in `cloudflare_audit`). Reporter recognizes products for these sources only after a later WitFoo-side update of its product data.
- **Microsoft Graph** — risky users are pulled hourly instead of every poll, and Entra users and devices daily instead of hourly; the users pull selects more attributes.
- **Parsers 1.2.4** — two new VMware parsers (NSX ops agent and an ESXi DPU/SmartNIC utility library), and seven parsers keep the original log in the artifact's message.

### Ports and the edge

- **The reverse proxy does not serve the incident engine's metrics** — `GET /incident-engine/metrics` answers 404.

### Security

- **Go 1.26.12** — every Go service is built with it, clearing five published standard-library advisories.
- **SAML sign-in libraries updated** — the XML and signature libraries behind SAML sign-in are updated; the XML library now caps nesting depth on read and escapes more strictly on write; a very deeply nested SAML document is refused.

### Dependencies

- **Go 1.26.12** and the updated `golang.org/x` libraries.
- **DOMPurify 3.5.1** in the Analytics web interface.

### Documentation

- **Air-gap and offline mode** — a new page, [Air-Gap and Offline Mode](../deployment/air-gap.md), lists what offline mode does not cover.
- **Corrections** — the Console configuration generator page names its cipher (AES-GCM under the Console's session encryption key), and the MCP tools guide says what `execute_playbook`, `execute_responder_job` and `update_incident_status` do.

### Upgrade Notes

- **Read the upgrade guide first** — the steps before you upgrade, the changes that need no action, rollback to 1.2.1 and the known limitations are in [Upgrading to 1.2.2](upgrade-1.2.2.md).

## v1.2.1 (2026-11-30)

Patch release that follows 1.2.0, with security and maintenance changes. While a node has a virus scanner, an attachment can be downloaded only after a scan finds it clean; Analytics notification rules now send notifications; the MCP connector's eight `manage_*` tools are replaced by single-purpose tools; and the Conductor syslog exporter sends over TCP and TLS as well as UDP. Read **Action required** below before you upgrade. Upgrade from 1.2.0; ships alongside **WFA 2.5.8**, **Conductor 1.11.0** and **Console 1.10.1**, with Intel 1.0.3, Licensing 1.1.1, MCP relay 1.1.1 and Parsers 1.2.2. The steps, the changes that need no action, rollback and the known limitations are in [Upgrading to 1.2.1](upgrade-1.2.1.md). [Full release notes.](https://github.com/witfoo/release-notes/blob/main/releases/1.2.1.md)

Video overview: <https://vimeo.com/1251417927/4d1d8d22c6> (about 4 minutes; presented by an AI-generated likeness of Charles Herring, with his consent).

### Action required

- **Console behind a load balancer** — name the load balancer in `node.json` `trusted_proxies` **before** you upgrade. Until it is named, every node that registers through the load balancer shares one request budget, so nodes can be delayed registering
- **Cassandra cluster run outside WFA** — **before** you upgrade, mount on every node a key and certificate signed by one certificate authority, with that CA bundle, or the nodes cannot connect to each other
- **MCP `manage_*` tools** — the eight `manage_*` tools are replaced by single-purpose tools. Change every script or automation that names an old tool; an AI assistant picks up the new names the next time it lists the tools. Until 1.3.0 a call to an old name does nothing and returns an error naming its replacements
- **Compliance CSV** — the export gains a Family column at position 2. Update scripts that read it by column position
- **Responder jobs activated from templates** — after the upgrade, check that each is still Active with your settings. If an earlier restart had reverted one, activate it and re-apply your settings once
- **Work Definitions turned off** — Degraded Service/Hardware, Web Reconnaissance, AI Agent Activity and the five ATT&CK chain Work Definitions are turned off in every organization at the first 1.2.1 start. Turn on again the ones you use; the choice now persists
- **Notification rules** — review your rules right after upgrading, not before. Rules "deleted" before 1.2.1 were not deleted and, if enabled, can send after the upgrade
- **System-event rules** — on a multi-tenant appliance, create rules for the disk capacity, licence and artifact-loss events in the appliance's own organization. A rule saved in another organization is accepted but never sent
- **Same-status writes** — setting a work unit to the status it already has is now a no-op: no audit row, no event and no playbook run. A playbook that relied on it stops firing
- **Google Cloud SCC, AWS GuardDuty and AWS Security Hub** — the SCC connector accepts only `https://<name>.googleapis.com` on port 443 (an empty field keeps the default) and refuses Private Service Connect and sovereign-cloud hosts at setup; the appliance must resolve `*.googleapis.com` through its own DNS to a public address. A `host` saved through the GuardDuty or Security Hub form is ignored, so a FIPS endpoint or a VPC endpoint named by its own address is no longer reachable through those connectors

### MCP connector

- **Single-purpose tools** — the eight `manage_*` tools are split into tools that each do one thing. An app connected with read-only access can now list notes, assignments, tasks, playbooks and work collections and read business settings. MCP keys and app connections made on 1.2.0 keep working, and the in-app AI chat is not affected
- **503 when a credential cannot be checked** — when the appliance cannot check an MCP credential in time, the client gets `503` with `Retry-After` instead of `401`, so it keeps a valid key and retries
- **Remediation guidance for seeded audit checks** — an AI assistant now gets guidance from the check's newest finding instead of "check not found"
- **MCP relay 1.1.1** — deployed to WitFoo's hosted relay after this release. From then on, the relay itself no longer answers a request with a `502` or `504`; it answers with another status and an `X-Relay-Error` header that names the cause. A relayed request that fails in flight then answers `500`: it may already have run, so do not resend it automatically
- **Appliances reconnect to the MCP relay faster** — on the appliance, shipped with 1.2.1: when the relay's edge cuts a working relay connection, the appliance reconnects within a second instead of after 5 to 30 seconds. A connection that drops soon after it came up is still retried after a delay. See [AI-Connector Relay](../ai/mcp/relay.md#reconnecting)

### Users and sessions

- **Signing in just after a password change** — signing in within a second of changing your password, or of ending your sessions, now waits a moment and signs you in
- **Access Not Permitted** — a page you cannot open now takes you to the Access Not Permitted page, not the home page. That page links to the pages you can open, shows its text in your language and no longer offers a Request Access email
- **Tenant administration** — a platform administrator can open it whatever their roles; an organization administrator who is not a platform administrator is refused
- **Reporter menus** — show only the reports you can open

### Signal Search

- **The query and page are kept in the address bar** — a reload opens the same query and page over the time range your browser stored
- **What re-runs a search** — paging, Refresh, Retry and the alarms-only toggle re-run the search you ran, not text typed and not submitted
- **Unknown severity bucket** — artifacts with no severity are counted, and clicking the bucket no longer fails
- **Facet totals** — no longer count an artifact twice when the message broker delivered it twice
- **ATT&CK tactic matches are context** — a signal whose only lead-rule matches are the ATT&CK tactic rules (100 to 113) is no longer counted as an alarm. Signals stored before the upgrade keep their stored flag

### Reports

- **Tool Effectiveness and Compliance Readiness redesigned** — visual only, apart from the Compliance CSV's new Family column
- **WitFoo Readiness Score** — AI Analysis on the Compliance report names the headline figure the WitFoo Readiness Score, with its formula, and the Executive report's AI Analysis uses the same name. A summary generated before the upgrade keeps its old wording until you click Refresh
- **Frameworks with nothing to measure read N/A** — not a failing 0%. A measured 0% still shows 0%
- **AI Analysis summaries are reused whatever your time zone** — a browser whose date differs from UTC's no longer causes a new, chargeable summary
- **Scheduled delivery after a restart** — the first delivery carries the Audit and Threat Model reports
- **Node Search** — the Compliance Frameworks section, missing since 1.1.0, is back
- **Microsoft 365 Auditor** — CIS-M365-1.1.1 now credits enforced Conditional Access that requires MFA and blocks legacy authentication for all users and apps when security defaults are off; CIS-M365-1.2.1 uses the same, stricter legacy-authentication rule. Both results can change at the first run after the upgrade

### Conductor and Console

- **Syslog export over TCP and TLS** (Conductor 1.11.0) — the syslog exporter sends over TCP and TLS (RFC 5425) as well as UDP. Its label changes from **UDP Syslog** to **Syslog (UDP, TCP, TLS)**; existing UDP connectors keep working
- **UDP syslog to a host name** — a UDP syslog exporter whose server is a host name now sends to that host
- **Slack notifications as plain text** (Conductor 1.11.0) — agent alerts and the Slack channel test; text longer than Slack allows is shortened
- **Recent Config Changes lists settled pushes** (Console 1.10.1) — shows whether each node acknowledged its recent pushes: Applied; Applied, with a warning; Failed; or Not resent (sent before upgrade)
- **Node settings after a helper restart** — a change pushed while the appliance's configuration helper was restarting is delivered when it reconnects
- **Container Status** — shows "Running (unhealthy)" on nodes whose WFA sends the container list
- **NetFlow and IPFIX in the Conductor compose files** — UDP 2055 is published on the signal server; the listener is still turned on in the Conductor UI
- **Interrupted database upgrades** — a Conductor or Console upgrade step that fails is retried at the next start instead of being recorded as done
- **Vrax import cards** — say whether a credential is saved, and when

### Ports and the edge

- **Visitor addresses behind Cloudflare** (off by default, not supported for production use in 1.2.1) — behind Cloudflare and a declared load balancer, the reverse proxy can key requests on the visitor's address. See `WF_TRUSTED_CDN` in [Environment Variables](environment-variables.md#edge-proxies-and-origins)

### Notifications

- **Notification rules send notifications** — before 1.2.1 a stored rule was read back empty, so no rule-driven notification was sent and the rules list showed blank rows. Enabled rules are now evaluated, and the list shows each rule's name and state
- **Artifact-loss events** — rules can select "Artifacts Lost Before Storage", "Artifact Loss Ended" and "Artifact Loss State Unknown". Artifact loss also shows in the page-top banner and the system status API for users of the appliance's own organization who can view system health
- **The rule form** — offers only events that can trigger a rule, saves the cooldown you enter (0 to 1440 minutes, starting at 0), and offers Minimum Severity as Low to Critical
- **Status changes made through MCP or by the AI** — send notifications through matching rules, as a change made in the UI does
- **Notification links** — point only at this appliance's analytics UI, at the address set as `mcp_oauth_ui_url` (`MCP_OAUTH_UI_URL`), or are left out. `ANALYTICS_BASE_URL` and `PUBLIC_BASE_URL` are no longer read

### Work units

- **Select several work units at once** — change their status, assign them to an analyst or the AI agent, or add them to a collection. Each is checked as if changed by hand, and any that fail are listed and left selected
- **AI assignment keeps a finished work unit's status** — assigning a Resolved or Closed work unit to the AI agent no longer reopens it
- **The Assign to AI dialog** — says which tasks the AI completes and which it leaves Blocked. A task whose AI analysis comes back empty is left Blocked with the note "AI returned no analysis"
- **Your Work Definitions are kept** — a Work Definition an administrator creates or edits is recorded as theirs, and an on/off choice persists across restarts
- **A status you set is kept** — a work unit moved out of Disrupted is no longer set back by the next disruption check on a block it had already acted on
- **Severity on the work unit page** — now shows the work unit's severity correctly; before, Medium and High work units read Low, and Critical ones read Medium
- **Notes name their author**, and the replay and the work-units list say when they cannot show everything
- **User and file nodes are found again** on later sightings, so their lead rules accumulate
- **Artifact storage on busy appliances** — the graph processor keeps at most 64 service ports on an asset and trims longer lists once, at first start
- **Incident naming words** — adding a word no longer overwrites another, and a list you empty stays empty

### Attachments and virus scanning

- **Downloads only after a clean scan** — while a node has a virus scanner, an attachment can be downloaded only after a scan finds it clean. A file waiting for a scan shows "Waiting for a virus scan", and a file found infected is quarantined. Downloads of certification evidence from the Certify pages are unchanged
- **Files stored without a scan are rescanned** automatically in the background, and an upload the scan cannot take is refused with a message saying why
- **Uploads over 4 MiB** from the analytics UI now succeed
- **A node with no virus scanner** — serves attachments marked "not scanned", and the Health page warns

### Responder and playbooks

- **Changes to built-in content survive restarts** — edits to the nine built-in playbooks, the built-in responder job templates and the built-in dashboards survive a restart, a reboot or an upgrade, and a deleted one stays deleted. One deleted before the upgrade is created once more at the first 1.2.1 start; delete it again and it stays deleted
- **Playbook saves are validated** — an invalid playbook is refused with the step named, and the API answers `400` with the rule instead of `500`
- **Playbooks with repeated or missing step IDs** open in the editor and the Response panel
- **The responder editor** follows Back, Forward and Save, and Activate and Disable work on a responder opened from a link

### UI

- **Pages that fit a phone** — Work Units, Node Search, Signal Search, the Compliance and Vulnerability reports, dashboards and a work unit's page fit a 390 px screen
- **Accessibility and contrast** — help-tip buttons have an accessible name, and data-table links meet 4.5:1 contrast
- **Severity colours** — Signal Search severity badges take the app's severity colours
- **Languages** — more of the UI follows your language, including the Response tab's task panel and the Assign to AI dialog
- **Branding is checked more strictly** — an SVG logo, saved font family or custom CSS that no longer passes must be uploaded or corrected again
- **The header keeps the user menu on screen** at desktop widths, and a custom logo is capped at 100 px wide
- **Slow dashboard and report reads answer `504` instead of `502`** — when the incident engine does not answer a dashboard widget, a stored-report read or a Vulnerability report list in time, the response is now `504` "incident-engine did not answer in time" instead of `502` "Failed to reach incident-engine"; a widget offers Retry, as in 1.2.0

### Also fixed

- **The database container could hang at start** — on a host where the Cassandra container hung at start with one CPU core busy, the database never started and the services that need it did not come up. The container no longer uses the component that hung

### Security

- **Attachment access control and attachment scanning hardened**
- **Request handling in the Analytics web interface hardened**
- **SAML sign-in checks assertions more strictly** in Analytics, Conductor and Console. If SAML sign-in fails after the upgrade, check that your identity provider sends complete, standards-conformant assertions
- **No built-in TLS key in the Cassandra image** — Cassandra uses the key and certificate mounted for it, or generates its own
- **Vulnerability-scanned publishes** — every 1.2.1 image publish is gated by a vulnerability scan of its third-party Go code

### Dependencies

- **NATS server 2.14.10** (from 2.12.15) — stored messages are read in place at the first start. On a disk error the broker now stops that stream and reports itself unhealthy, and after an unclean shutdown a consumer whose saved position does not match its stream is reset to match
- **Go 1.26.11**, clearing known standard-library advisories
- **SvelteKit 2.70.4** in the Analytics, Console and Conductor UIs
- **DOMPurify 3.4.17** for every copy these UIs load
- **Go libraries** — echo, `golang.org/x/net`, `x/crypto`, `x/text` and their companions are updated

### Upgrade Notes

- **Read the upgrade guide first** — the steps before you upgrade, what to install on WFA appliances, the changes that need no action, rollback to 1.2.0 and the known limitations are in [Upgrading to 1.2.1](upgrade-1.2.1.md)

## v1.2.0 (2026-11-08)

Minor release that completes the **MCP connector** and the controls around it. AI clients such as Claude Desktop, Cursor and Claude Code connect with a personal key each user creates, or by signing in through the appliance's own OAuth 2.1 authorization server; every connection acts as a real user with that user's permissions. Also new: an optional **AI-connector relay**, **user disable and enable** with session controls, tighter published ports, Signal Search filters that apply to the whole time range, a **Vrax** threat-intelligence import, and seven new Conductor pull connectors with a NetFlow and IPFIX collector. **Action required** before upgrading a Docker Compose stack: set `AUTH_CONFIG_ENCRYPTION_KEY`. Upgrade from 1.1.5; ships alongside **WFA 2.5.3**, **Conductor 1.10.0** and **Console 1.10.0** (Conductor nodes run the 1.2.0 images). [Full release notes.](https://github.com/witfoo/release-notes/blob/main/releases/1.2.0.md)

### MCP connector

- **Personal MCP keys** — each user who holds the new **Connect MCP** (`mcp:connect`) permission creates keys under **Profile → Security → MCP connections**. Keys last 1–365 days (default 90), can be rotated and revoked, and a user holds at most 5 active keys. A connected client reaches only the tools its user's permissions allow
- **App sign-in with OAuth 2.1** — apps sign in through the appliance's own authorization server, with a consent page, read access by default and write as a separate option. Users see and revoke their apps under **Profile → Security → Connected apps**; administrators register clients and set the policy for other apps
- **Off by default** — the organization's mode under **AI Setup → MCP Authentication** and the appliance's HTTP transport (`mcp_http_enabled`) are both closed until you open them
- **Licensed** — MCP is included with Analytics Pro, Analytics Max and Reporter Pro
- **Exposure listener** — an optional listener on port 8444 serves `/mcp`, the sign-in discovery documents and `/oauth/token` and nothing else, for marketplace clients
- **44 tools** — each marked read-only (28) or state-changing (16), with its title in both places a client reads it. Seven tools that always failed are removed. ChatGPT can now connect; verified against a test rig, not yet against a live 1.2.0 appliance
- **Org-wide keys retired** — `wfmcp_` keys no longer authenticate; administrators can list them and revoke them all at once

### AI-connector relay

- **Reach the appliance without an inbound port** — an optional relay gives an AI marketplace or MCP client an address that reaches the appliance's MCP endpoint through WitFoo. Off by default for every organization and appliance; an operator turns it on with `wfa mcp-relay enable` (WFA 2.5.1 or later), reads the notice, types ENABLE and runs `wfa restart`
- **Status on AI Setup** — a read-only relay card shows the address and state while the relay is enabled; `wfa mcp-relay status`, `ack` and `off` manage it on the appliance

### Users and sessions

- **Disable and enable** — in User Management, Delete is now Disable, and a disabled user can be enabled again. There is no permanent delete. An administrator cannot disable their own account
- **Sessions end when they should** — disabling a user, suspending or deleting a tenant, or resetting a password ends the user's sessions within seconds and open live connections within a minute
- **Everyone signs in again once** — upgrading changes the session key
- **Plain account addresses** — an address typed for an account must be one plain address

### Roles

- **In-app assistant permissions** — Read AI (`ai:read`) and Write AI (`ai:write`) gate the AI assistant; every built-in role has both, and existing custom roles receive both once at upgrade
- **Dashboards write permission** — creating, updating, deleting and cloning dashboards need `dashboards:write`; each dashboard widget is also checked against its own data
- **Stricter checks** — the setup wizard's AI, DNS, frameworks and CyberGrid steps, classification rules, enrichment settings, compliance frameworks and the CyberGrid API now check permissions
- **Admin-only user and role pages** — User Management and Role Management open only for the Administrator permission

### Signal Search

- **Filters apply to the whole time range** — contains, not-equal, numeric comparisons, Client IP and Server IP (IPv4 or IPv6), Location and free-word filters narrow the result list, timeline and facet counts across the range, not only the newest events
- **Says when it read part of the range** — a warning above the results, a line under the timeline and a plus sign on facet counts; API callers get `meta.scan`
- **Clear refusals** — a filter the search cannot apply is refused with "The search was not accepted as typed"
- **Timeline grouping by IP** groups by the real addresses, and clicking anywhere in a row opens it

### Work Units

- **Triage summary** — the detail page opens on a summary header with the response actions in a bar visible on every tab
- **Replay** — a full-screen view rebuilds a work unit in the order it was observed
- **Growing relationship graph** — **Show 5 more** adds relationships on request, up to 200 nodes
- **Redesigned edge and signal windows**, and the Work Units page fills its node data columns and applies the filters you set

### Vrax

- **Vrax threat-intelligence import** — connect a Vrax login on **Signals, Node Enrichment**; the appliance pulls the reports Vrax holds for its industry and region on a schedule and shows the ones that mention a node in its detail window. Nothing from your data is sent to Vrax

### Conductor

- **Seven new pull connectors** — Cloudflare, VPC flow logs from AWS, Azure, GCP and OCI, SNMP (v2c and v3) and an HTTP poll
- **NetFlow and IPFIX collector** — NetFlow v5, v7 and v9 and IPFIX on UDP 2055 and HTTP 8008, off until enabled under **Log Servers**
- **OCSF 1.8.0** encoding in the artifact exporter
- **Faster connector retries** — a transient failure is retried after 5, 10, 20, 40, then 60 seconds instead of 15 minutes

### Receiver capacity

- **Body profiles** — a default and a small profile, chosen from the container's memory budget or `WF_INGEST_PROFILE`
- **Connection limits** — per-listener caps and a per-source share, set with `WF_CONN_MAX`, `WF_CONN_MAX_TLS`, `WF_CONN_MAX_PER_SOURCE` and `WF_CONN_TRUSTED`
- **Message limit** — the largest artifact is 9.5 MiB; batches over 1,000 artifacts are refused

### Security

- **Required encryption key** — Docker Compose stacks must set `AUTH_CONFIG_ENCRYPTION_KEY`; the old shipped default is refused
- **Tighter edge and ports** — internal services publish on `INTERNAL_LISTEN_IP`, a TLS edge trusts no forwarder unless `WF_TRUSTED_PROXIES` names it, and the reverse proxy no longer serves `/ingestion/`
- **Platform administrators and SSO** — an organization's SAML or LDAP no longer signs in platform administrators unless the operator names that organization
- **Session keys** — Conductor UI and Console UI refuse a `SECRET_KEY` that shipped with an earlier release or an example file
- **Signed images** — keyless signatures you can check with `cosign verify`

### Upgrade Notes

- **Read the upgrade guide first** — the order for WFA appliances (images to 1.2.0, then WFA 2.5.3, then `wfa restart`), the encryption-key steps for Docker Compose, single sign-on changes, custom-role changes and the known limitations are in [Upgrading to 1.2.0](upgrade-1.2.0.md)

## v1.1.5 (2026-09-19)

Maintenance release for the 1.1.x line. Most of it closes defects where the product reported something other than what it was doing. [Full release notes.](https://github.com/witfoo/release-notes/blob/main/releases/1.1.5.md)

### AI assistant

- **OpenAI and Google Gemini now work** — both providers had been placeholders that answered every question with fixed text. They are fully implemented, including tool use. If you used either before 1.1.5, re-review work units the AI agent auto-resolved, and expect real provider charges
- **Tools on a local model** — with Ollama, the assistant now runs the full loop of question, data lookup and answer on the appliance
- **Safer auto-resolve** — a work unit auto-resolves only on an AI analysis that is verifiably complete
- **Manage AI required** — AI provider configuration endpoints now require the Manage AI permission

### MCP

- **Streamable HTTP transport** — Claude Desktop, Cursor and Claude Code can connect over the transport they speak natively. Off by default

### Also fixed

- **Search returned fewer results than it found** for sparse filters
- **Arista Wi-Fi events** were discarded; **LimaCharlie** authentication failures were silent; a **Zscaler** connector queried an endpoint that no longer exists
- **Deduplication memory** grew without bound on long-running appliances

## v1.1.4 (2026-09-17)

Maintenance release on the 1.1.x line with customer-visible fixes. [Full release notes.](https://github.com/witfoo/release-notes/blob/main/releases/1.1.4.md)

## v1.1.2 (2026-08-13)

Maintenance release focused on **event-time search correctness** and a broad data-onboarding expansion. Drop-in upgrade from any 1.1.x; no configuration or schema changes. [Full release notes.](https://github.com/witfoo/release-notes/blob/main/releases/1.1.2.md)

### Search timing

- **Artifacts are searched by event time** — when a parser reads the event's own timestamp, timelines, windows and drill-downs use it, so telemetry arriving minutes or hours late (relayed Zeek/Corelight sensors, store-and-forward syslog, pull connectors) lands in the window where an analyst will look. Timestamps are sanity-bounded (≤30 days late, ≤1 hour skew); out-of-bounds values and pre-1.1.2 records fall back to arrival time
- **Fixed: timeline showed records but filters returned no rows** for lagging sources (observed live on a relayed Corelight feed ~3.5h behind)
- **"Filter for" pivots use exact matching**, mirroring the facet panel and running faster server-side

### Data onboarding

- **Zeek / Corelight full extraction** — ISO 8601 timestamps (Corelight default) previously fell to a generic classification with no client/server addresses; all timestamp forms now handled, log types routed by `_path`, Corelight extensions (L2 addresses, VLAN, app tags, shunt counters) captured
- **Cisco Secure Network Analytics (Stealthwatch) 7.x** CEF alarms fully parsed as security signal; legacy format unchanged
- **Palo Alto PAN-OS SYSTEM logs** (device telemetry, URL-database updates and other operational subtypes) recognized on current PAN-OS releases
- **Microsoft Graph**: alerts from all Defender workloads (was Office 365 only) + Secure Score posture snapshots
- **VMware**: vCenter SSO auth failures (expired/locked accounts), NSX-T DFW packet logs on ESXi 8, NSX network-operations agent, ESXi 8 system services, VxRail manager services, ESXi Envoy proxy
- **New sources**: Lantronix (Uplogix) Local Manager, Cisco AP watchdog telemetry, HPE ProLiant Management Agent storage events

### Pipeline reliability

- Automated parser-coverage pipeline correctly recognizes already-handled formats; appliance-internal service chatter classified as diagnostics (never false security signal); advisory-scan and release-tag CI hardening

## v1.1.1 (2026-08-10)

Maintenance release covering everything since 1.1.0 — appliance reliability, broader VMware and Azure onboarding coverage, reporter and demo-data corrections, the WitFoo Console deployment option, and a security pass. Drop-in upgrade from 1.1.0; ships alongside **WFA 2.4.13**. [Full release notes.](https://github.com/witfoo/release-notes/blob/main/releases/1.1.1.md)

### Appliance reliability

- **Role changes complete cleanly** — reconfiguring an appliance from one role to another (e.g. Conductor → All-in-One) previously left the old role's containers running and holding their ports, so the new role's web front end could not start ("port is already allocated"). The agent now reclaims the previous role's containers before starting the new stack and on each reconcile pass, matching only WitFoo's own container names so anything else on the host is untouched. Requires WFA 2.4.13
- **Shutdown attempts every container** and reports all failures together, instead of abandoning the remainder at the first problem
- **Unused images and orphaned broker data reclaimed** automatically after upgrades or re-identification
- **Support packages** now capture the Conductor UI and both message brokers, and no longer include configuration secrets
- **All-in-One + Conductor appliances report pipeline health** — that role previously emitted no pipeline metrics in status reports
- **Disk-capacity enforcement clamped to warnings** while the measurement basis is corrected; alerts still fire
- **`wfa user-reset`** heals an older-install schema difference

### Data onboarding

- Widened **VMware ESXi / vCenter / NSX / vSAN** and **Dell VxRail** coverage from live unrecognized-traffic analysis
- New coverage for **Arista flow control**, **Stealthbits Activity Monitor**, and **CalPrivate**
- Corrected stream and event classifications for the 2026-08 device batch
- **Azure / Microsoft connector resilience** — Sentinel, Graph, Defender for Vulnerability Management and LimaCharlie now decode authentication token responses robustly
- **Log framing corruption fixed** for newline-delimited TCP; byte-window framing corruption is now classified as a transport problem rather than an unknown device type

### Deployment

- **WitFoo Console deployment option** — selectable as a node role during appliance configuration, licensed as its own no-cost option

### Reporter

- Report generation and date-range queries no longer hit the short request timeout that returned errors or empty pages; generation is restricted to administrators
- Demo cost-savings report no longer shows all zeros

### Security

- **Report access enforces role permissions** — the reporting endpoints checked authentication and organization but not the caller's role, so any signed-in organization member could read report snapshots and export CSV, including roles intended to have no reporting access. Every reporting route now requires the appropriate read or export permission, with an automated check preventing recurrence. Organization scoping was always enforced, so no cross-organization exposure was possible. **Upgrade recommended**
- **gRPC dependency updated** to its patched release (high-severity advisory)
- **Container build no longer fetches a CLI tool over the network** during the image build
- All open code-scanning findings reviewed — fixed or documented with a specific justification, with residual items owned rather than untriaged

### Monitoring

- Fleet-outage detection no longer depends on the telemetry an outage suppresses; alert thresholds count unbroken failure streaks; probes blocked by an intermediary report as unverified rather than healthy
- Approved device parsers propagate to customer-production images automatically

## v1.1.0 (2026-07-14)

Feature release on the 1.0.0 GA line — *from signal to evidence and decisive action*. Sharper investigations, the new **Certify** compliance-certification capability, scheduled report delivery, broader data onboarding, and a hardened, verified multi-tenant foundation. A recommended, drop-in upgrade for all 1.0.x deployments. **[Watch the 1.1.0 tour.](https://vimeo.com/1209183185)**

### Investigation

- **One-click CVE explanations** — click any CVE in a report or on a host for a plain-language explanation (severity, description, weakness type), served offline from a committed CVE library with no internet calls
- **Exploitability-aware threat scoring** — a live vulnerability on a host connected to an outside asset now raises incident suspicion and flags attacker and victim, with a new "Weak Edge" view (CVE × technique × attacker × victim) alongside Attack Chain
- **Verdict-first entity detail** — the node/entity panel leads with a clear verdict ("Suspicious · 39% · Medium") then why-flagged / where-who / related / activity, values humanized, raw JSON and schema behind an Advanced disclosure
- **In-panel relationship pivoting** — search all of an entity's relationships from its panel with a "Top relationships" shortlist (internal users first)
- **The true target of an attack is always visible** — the internal host under attack is no longer missing from a work unit's evidence and graph; attacker→victim is correctly linked

### Asset & Identity

- **Accurate internal-user classification** — a user counts as internal/managed only when sourced from a real identity system (Entra ID, AD, Okta, Ping…); log noise and failed logins no longer inflate the count
- **Open-port visibility on assets** — assets carry the observed network services (open ports), searchable and filterable from asset search
- **Full-scope range filtering** — min/max filters for an asset's port, vulnerability, and product counts now narrow the entire dataset, not just the rows on screen

### Compliance & Certify

- **Certify — audit certification packages (SOC 2 / ISO 27001 / CMMC)** — build an audit submission inside WitFoo with guided questions, malware-scanned attachments, and live-data auto-population, exported as one integrity-hashed package (report + attachments + manifest) streamed on demand (Pro/Max tiers)
- **One Auditor, many frameworks** — adds PCI DSS v4.0 and Essential Eight mappings beyond CIS Controls
- **ISO 27001 updated to the 2022 standard** — built-in ISO 27001 moves to the current :2022 Annex A (93 controls)
- **Honest compliance-readiness score** — partial control coverage now counts as partial, so the readiness percentage reflects reality

### Reporting & Data

- **Scheduled report delivery** — schedule reports and dashboards as offline PDFs delivered on a cadence to notification channels (email attaches the PDF; Slack and webhook get a link and summary)
- **Retention-ceiling visibility** — the health dashboard charts the oldest record's age against the enforced retention limit, per data type

### Integrations

- **LevelBlue / USM Anywhere ingest** — pull LevelBlue (AlienVault) USM Anywhere alarms and events via one API credential per tenant, with no endpoint or agent changes
- **VMware NSX-T log coverage** — recognizes and classifies NSX-T log sources that had been flooding the unknowns bucket
- **Accurate Integration Health** — a raw log-server listener is no longer shown as an API-pull integration; only genuine integrations appear
- **Self-monitoring of ingestion quality** — automated monitoring flags data-classification anomalies and opens a tracked issue on its own
- **vCenter Broker telemetry parser** — added, queued for human sign-off before activation

### Reliability & Demo

- **Dependable operations dashboard** — the Conductor dashboard no longer hangs on endless spinners; it shows data fast, fills charts from the last known-good view, marks stale data, and offers Retry on failure
- **Realistic, story-driven demo** — a coherent scenario around a believable regional-healthcare organization facing technique-mapped attacks replaces random demo noise

### Trust & Quality

- **Tamper-proof cross-cluster threat intel** — shared threat-intel messages between clusters are cryptographically sealed end to end (body, not just labels), rolled out to keep mixed-version clusters working during upgrades
- **Verified access-control enforcement** — automated safeguards confirm every part of the platform enforces the correct permissions; remaining gaps were closed
- **New permissions reach upgraded customers** — new permissions (Certify, graph, automation) converge to already-deployed environments on upgrade, with no admin hand-editing of roles
- **Quality & multi-tenant isolation hardening** — a structured program closed test-suite blind spots (notably one-tenant-cannot-see-another isolation) plus coverage, mobile, accessibility, and resilience checks
- **Delivery-pipeline hardening** — recurring release-process risks turned into automated guardrails (git-enforced pre-commit hooks, static guards, contract tests), with the release test suite rescoped to run reliably in CI while exhaustive validation continues on live lab and beta appliances

## v1.0.0 (2026-06-30)

General-availability (GA) release. Builds on the 0.9.8 baseline with two new executive reports, a major step up in AI provider control and cost governance, a real collaboration layer, responsive mobile/tablet support, and a dedicated pre-1.0 full code review. Ships alongside **WitFoo Management Console 1.9.0**, **Conductor 1.8.0**, and **WFA 2.4.2**. **Upgrade recommended.**

### Reporting & Compliance

- **Vulnerability Management report** — hosts ranked by severity-weighted exposure, with host↔CVE drill-down, all server-paginated for large estates
- **Threat Model report** — your security controls mapped against the MITRE ATT&CK matrix from real audit findings, with per-cell drill-down and an optional AI narrative
- **Reporter improvements** — correct dark-theme charts, interactive drill-down and paging on the threat and vulnerability views, and a reorganized Reporter navigation

### AI & Automation

- **AI Provider Enhancement** — per-provider model catalogs with best-practice defaults and an economy tier; pre-save live model interrogation (your key is validated, never logged); and a `best`/`economy` AI profile that auto-routes each purpose to an appropriate model, preserving operator pins
- **Improved AI tooling** — the assistant can use read-only platform tools to ground answers in your live data
- **MCP Authentication** — optional per-organization bearer/API-key auth for the Model Context Protocol integration (default off; keys hashed at rest, shown once)
- **AI summary caching** — on-demand summaries (including Auditor findings) cached per organization to cut cost and latency

### Collaboration & Profile

- **User Profile** — self-hosted avatar upload, self-service password and locale, presence and author cards, and one-click "message a user"
- **Chat Upgrade** — file attachments, emoji reactions, and a more robust realtime connection
- **CyberGrid community** — share Work Units and Work Collections to the community directory, a within- and cross-cluster User Directory, and a durable, self-healing directory-submission pipeline that reports its true status

### Detection & Pipeline

- **Azure Email Security** — Microsoft Defender for Office 365 phishing email and phishing-click signals now produce Work Units
- **VMware NSX-T parsing** — NSX-T operational and degraded-service events classified and actionable instead of landing in unknown
- **Conductor visibility** — per-agent up/down/health for Beats agents, expanded Integration Health detail, the Conductor link hidden on non-Conductor nodes, and corrected Cisco Umbrella configuration fields
- **Search & collections** — Work Unit search on client IP across source and destination addresses; Work Collections on hostnames, URLs, file names, and file hashes; plus facet, Client-IP-search, and pagination fixes

### Platform & Operations

- **Mobile & tablet support** — responsive Analytics, Conductor, and Console UIs with drawer navigation and touch-friendly controls below desktop widths
- **Sign-in** — the login page defaults to SAML single sign-on when enabled (local login always reachable); Azure/SAML SSO reliability fixes
- **Health dashboard** — a Data Retention card showing the actually-enforced retention, a corrected host Total Memory gauge, and a per-node Cassandra health view
- **Improved automated monitoring** — telemetry redacted at the source under a configurable policy (`off`/`standard`/`strict`); opt-in, PII-free cluster-problem reporting
- **Console node management** — Analytics nodes managed from the Console with an accurate last-seen-based online/offline indicator

### Infrastructure & Hardening

- **Pre-1.0 full code review** — external-dependency and vulnerability verification, Cassandra optimization (including a 5.0.8 upgrade with a per-node health monitor), an adversarial re-review of the entire 0.9.8→1.0.0 change set, deeper test and docker-log coverage, documentation accuracy, and an expanded certification curriculum
- Continued supply-chain and CI security-gate hardening (secret scanning, static analysis, dependency and image scanning, log-injection and SSRF call-site gates)

## v0.9.8 (2026-06-23)

Operational-resilience, AI-cost, and pipeline-coverage release with broad security hardening. Ships alongside **WitFoo Management Console 1.8.0**, **Conductor 1.7.0**, and **WFA 2.3.0**. **Upgrade recommended.**

### Security & Hardening

- Resolved a class of log-injection and outbound-request (anti-rebinding / SSRF) hardening findings across the platform and the management console; outbound connections now validate the destination host before any credentials are attached
- Tightened per-route access controls across the incident and configuration APIs, with a build-time guard that fails the pipeline on any newly ungated route
- Stronger TLS/certificate validation on appliance-to-Conductor health checks
- Refreshed dependency tree and supply-chain updates, plus new recurring-vulnerability prevention gates (secret scanning, app/image SAST, signed images and SBOMs) added to the build pipeline
- Azure / SAML single sign-on reliability — assertion-replay handling bounded to the provider acceptance window and request-binding fixes, so a valid login is no longer falsely rejected as a replay

### Operational Resilience

- **Compliance Readiness no longer strands at 0% after a redeploy** — a snapshot guard preserves the last healthy compliance figure and a startup probe waits for data readiness before regenerating, so a restart can never serve a collapsed 0% snapshot
- **AI cost optimization** — Anthropic prompt caching, a cheaper model tier for report and on-demand summaries, and demo-mode containment dramatically cut AI spend
- **Production Dashboards** — Custom Dashboard widgets now show real production data or an explicit empty state, never placeholder sample data in a live tenant (sample data renders only in the editor preview or under demo mode)
- **Monorepo consolidation** — one codebase with change-detected image builds for faster, more reliable releases and independent per-product versioning (no customer-visible behavior change)
- WFA broker-startup deadlock resilience — a node can no longer get permanently wedged during service initialization; the startup gate is now bounded, observable, and self-creating of its broker objects

### Conductor & Pipeline

- **Beats agent up/down/health tracking** — a new **Agents** page in Conductor, up/down/stale transition alerting, and agent status forwarded to the Console node view
- **Pipeline self-heal** — a parser present in the build but not yet enabled can no longer ship "dark"; absent first-party parsers auto-enable while respecting explicit operator disables (`PARSER_RECONCILE`)
- **Fleet-wide Parser Audit** — RFC 5424-compliant severity enforced at a single chokepoint, a five-way detection-metadata cross-reference quality gate, 50 product-mapping corrections, and broader Microsoft Graph / Defender coverage
- **New Microsoft parsers and parsing fixes** — Microsoft Defender Vulnerability Management, Azure security / Graph sign-ins, directory audits, and Defender incidents now parse instead of landing in unknown
- **New log auto-parsers** — apt daily, Microsoft Identity Protection, and ModemManager
- Resolved a Conductor-pipeline noise issue (idle Beats keep-alive connections) and a pipeline-wedge condition

### Features & UX

- **Reliable, consistent faceted search** — one unified filter sidebar across Signals, Nodes, Edges, Work Units, and Work Collections, with facet counts that match the result rows
- **Assign a Work Unit (or individual response tasks) to an AI Agent** — full AI autonomy with live investigation progress: the AI sets the unit to Investigating, works the playbook step-by-step, and closes the ticket (human attestation is preserved — the AI never silently attests a task)
- **Reporter ROI corrected** — ROI is now Total Protection Value ÷ Annual Security Spend (including insurance coverage), so zero-incident ROI is non-zero
- **AI Chat fixes** — work-unit context now reaches the assistant, the chat pop-out works, and direct messages resolve member names and authenticate correctly
- **Human-friendly names everywhere** — node Products and Frameworks show real names, the work-unit activity feed shows status labels and user names, and the "Configuration Auditor" is renamed **Auditor**
- **Signal Search from a node's detail view** — pivot on a stable node id to find all of a node's signals, regardless of changing IPs
- **Auditor UX fixes** — the filter list is reactive, the findings pager works, and the loading spinner renders inline in the correct place
- **Configuration Auditor connector fixes** — Microsoft 365, Google Cloud, and OCI connectors now add and test successfully
- Enhanced work-unit activity notes and per-task notes / evidence
- **Licensing improvements** — licensing.witfoo.com reliability, Dev Mode hidden in non-development deployments, and CyberGrid licensing management
- **User Profile build-out** — the account profile page is populated and integrated with chat

### Console

- **Configuration Generator + `wfa fetch`** — pre-build a customer node configuration and publish a one-time URL; the customer runs `wfa fetch <url>` for zero-touch provisioning (config encrypted at rest, single-use token, 72h TTL)
- **Deeper remote management of Analytics/Data nodes** — start / stop / restart / upgrade / pull-images from the Console, with Cassandra data-node safety guards (destructive actions on a data-bearing node require explicit confirmation)
- The Console now surfaces Beats agent status forwarded from connected appliances

### Upgrade Notes

- No database migration; no breaking API changes
- New optional operator settings: `PARSER_RECONCILE` (parser self-reconcile policy) and `BROKER_HEALTH_GATE_WARN_SECONDS` (broker-health startup-gate warning threshold). `WF_DEMO_MODE` now also gates AI spend on demo deployments

### Resolved issues

Issues #160, #207, #208, #209, #211, #212, #213, #214, #215, #216, #217, #218, #219, #220, #221, #222, #223, #224, #225, #226, #228, #229, #230, #231, #232, #238, #239, #244, #245, #246, #247, #249, #260, #265, #266, #267, #269, #283 (plus the #203 / #205 / #206 auto-parser additions).

## Console 1.8.0 (2026-06-23)

- **Configuration Generator + `wfa fetch`** — pre-built one-time node configuration for zero-touch provisioning (#244)
- **Remote node management** — lifecycle and upgrade actions on connected Analytics/Data nodes with data-node safety guards (#160)
- Beats agent status forwarded from appliances now shown on the node view (#269)

## Conductor 1.7.0 (2026-06-23)

- **Beats agent tracking** — Agents page, up/down/stale alerting, and Console forward (#269)
- **Pipeline self-heal** — parsers can no longer ship dark; absent first-party parsers auto-enable (#245/#246)
- **Parser Audit** — RFC 5424 severity, a metadata cross-reference quality gate, 50 mapping corrections, and broader Microsoft Graph / Defender coverage (#266)
- New Microsoft parsers and parsing fixes (Defender Vulnerability Management, Azure sign-ins, directory audits, Defender incidents) and new auto-parsers (apt daily, Microsoft Identity Protection, ModemManager) (#203/#205/#206/#208/#245/#246/#247)
- Idle Beats keep-alive connection noise fixed (#247)

## WFA 2.3.0 (2026-06-23)

- Service-init deadlock resilience — a node can't get permanently wedged at startup; the broker-health gate self-creates its broker objects, fails open on best-effort objects, and is bounded + observable (`BROKER_HEALTH_GATE_WARN_SECONDS`) (#283)
- Bounded broker connect across broker-dependent services, so a broker outage self-heals instead of stranding a service dark (#267)
- Console node-status forward now carries a bounded Beats agent summary (#269)
- common v1.5.39; apt/rpm publishing restored

## Conductor 1.5.0 (2026-02-22)

- **Notification System** — Email, Slack, and webhook alerting with rule-based event routing, cooldown, and delivery history
- **LDAP Security Hardening** — Injection fix (CWE-90), TLS 1.2+ enforcement, connection timeouts
- **Per-Exporter Predicate Filtering** — Shared predicate engine with UI forms on all exporter settings
- **18 New Integrations** — Tenable, Cortex XDR, Proofpoint, Netskope, Okta, LimaCharlie, Mimecast, Deep Instinct, Druva, Cisco Umbrella/Meraki/Duo/AMP, and more
- **6 Auto-Generated Parsers** — GreyNoise, Kafka, WitFoo Console, WitFoo Intel, Nginx, Filebeat
- **Performance Benchmarks** — Benchmarks across all pipeline services (Splunk HEC, STIX, JetStream, flow functions)
- **UI Improvements** — Settings icons, Beacon Yellow arrows, favicon, improved defaults

## Console 1.5.0 (2026-02-22)

- **Disconnected Network Support** — Self-hosted IBM Plex fonts for air-gapped deployments
- **CI Quality Gates** — Race detection, security scanning, release branch handling

## v0.9.7 (2026-05-29)

Security-hardening and operational-resilience release. Consolidates the hardening work delivered across the 0.9.4–0.9.7 line into a single recommended upgrade.

### Security & Hardening

- Tenant isolation — active organization is derived from the verified session, never from client-supplied request parameters; SAML/LDAP user lookups are scoped per-organization
- Conductor management UI reachable only through the authenticated reverse proxy; internal trust headers gated behind an IP allowlist (`WF_TRUSTED_PROXIES`)
- Mandatory secret-key enforcement — `JWT_SECRET` and `AUTH_CONFIG_ENCRYPTION_KEY` fail closed instead of falling back to insecure defaults; stored credentials and AI-provider keys encrypted at rest under a consolidated XChaCha20-Poly1305 key
- WebSocket authorization enforced before upgrade; origin checking tightened across real-time endpoints
- Attachment and user-rendered content hardened against script-injection (XSS)
- Input encoding and bounded query limits; log sanitization and on-disk path containment

### Operational Resilience & Self-Healing

- Startup-race sweep — service initialization moved to a level-triggered readiness model, eliminating a class of startup deadlocks
- Container environment-drift self-heal — a running container missing a newly required environment variable after a WFA upgrade is recreated automatically within ~60 seconds
- Missing-container self-heal — a configured-but-absent container is recreated automatically; image pulls fall back to a present local image during a brief registry outage

### Conductor & Pipeline

- New opt-in redaction pipeline tokenizes PII before export to downstream SIEMs (requires `REDACTION_MASTER_KEY`)
- Conductor WebSocket/API TLS and header-auth fix for AIO+Conductor deployments
- Tenable.io REST asset-inventory parser

### Infrastructure

- Go 1.26.3 and refreshed dependency tree — 22 CVEs closed
- WFA bumped to v2.1.17
- New build-discipline guardrails and three operator runbooks (build discipline, submodule pin management, environment-variable drift recovery)
- Encryption/secret-key configuration reference added

### Upgrade Notes

- `JWT_SECRET` and `AUTH_CONFIG_ENCRYPTION_KEY` are required on the API and Incident Engine (WFA generates them automatically; standalone/Compose deployments use `scripts/dev/generate-secrets.sh`)
- No database migration; no breaking API changes

## WFA 2.1.17 (2026-05-29)

- Container environment-drift self-heal and missing-container self-heal
- Startup-race hardening across agent and pipeline services
- Generated CA preserved across upgrades; `SSL_CERT_FILE` supplied to the reverse proxy for Conductor WebSocket TLS
- Go 1.26.3, common v1.5.20, dependency CVE remediations

## v0.9.3 (2026-03-12)

### Features

- SAML onboarding wizard with provider presets (Azure AD, Okta, OneLogin, PingIdentity)
- SAML wizard ported to conductor-ui and console-ui
- Microsoft Sentinel integration connector
- SAML auth fallback with redirect loop detection
- Te Reo Maori (mi) locale -- 7th supported language
- AI language awareness for summaries and chat
- Classification rules management page
- Features settings page
- SP key pair auto-generation for SAML
- SAML configuration test endpoint

### Bug Fixes

- 25 pre-release bug fixes (PR189) across AI, signals, playbooks, CyberGrid, and conductor
- Work unit layout consolidated from 10 to 5 tabs
- Production deployment hardening (HSTS, trusted proxies, security headers)

### Infrastructure

- Cassandra seeder consolidation (DDL/DML separation)
- WFA v2.0.36 with dependency updates
- 89 i18n keys across 7 locales for SAML wizard

## dev (Initial Release)

- Initial documentation site created
- Getting Started guide with architecture diagrams
- User Guide for all 6 modules (Signals, Graph, Observer, Reporter, CyberGrid, Health)
- Admin Guide with RBAC permissions reference
- API Reference for 150+ endpoints
- AI & MCP documentation
- Deployment guide for Docker, WFA, and Conductor
- Reference section with permissions, roles, and environment variables
