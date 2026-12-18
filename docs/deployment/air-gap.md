# Air-Gap and Offline Mode

This page covers running a WitFoo Analytics or Console appliance in a disconnected enclave, and what the `offline_mode` setting does and does not do. Where a procedure does not exist, this page says so.

The section [What offline mode does not cover](#what-offline-mode-does-not-cover) describes Analytics 1.2.1 and 1.2.2 with WFA 2.5.7 and later. The statements about WFA on this page were checked against the WFA 2.5.12 source; an earlier WFA version may differ in detail.

For the asset side of disconnected support (self-hosted fonts, bundled country boundaries, no CDN calls), see [Disconnected network behavior](#disconnected-network-behavior) below.

## Summary

| Procedure | Status |
| --- | --- |
| Runtime with zero egress (pipeline, SIEM, compliance, local AI inference) | **Supported** |
| Container image transfer on removable media | **Supported, unauthenticated** |
| Certificate issuance and service-to-service trust | **Supported** |
| Threat-intelligence refresh | **Partial**: customer-hosted TAXII only |
| Time synchronization | **Not supported**: no product mechanism |
| Certificate revocation (CRL/OCSP) | **Not checked** |
| License issuance, verification, renewal | **Not supported on 2.5.12**: the offline bundle command has no signing key to check against, and a node commissioned while connected loses license-gated features at the next incident-engine restart with no route to `licensing.witfoo.com` (see [Commissioning an appliance](#commissioning-an-appliance)) |
| Local AI model acquisition and update | **Not supported** |
| Support-bundle export without upload | **Partial**: only on a node whose `node.json` holds no license key (see [Support bundles](#support-bundles)) |
| MCP relay (optional, off by default) | **Not available**: needs one outbound HTTPS connection |
| `offline_mode` in the Analytics and Console services | **Not honored**: they can still call WitFoo hosts; see [What offline mode does not cover](#what-offline-mode-does-not-cover) |

## Commissioning an appliance

!!! danger "On a stock WFA 2.5.12, an air-gapped site cannot commission an appliance by itself"
    The interactive `wfa configure` wizard requires a successful call to `licensing.witfoo.com` before it will write `node.json`. The organization identity comes from that response. The licensing address is a fixed value with no override. Registry credentials do not come from the response: WFA derives them from the license key when it pulls images, unless you provide your own registry.

    `wfa configure --license-file <bundle>` exists for enclaves: it verifies a signed offline license bundle with no network call, refuses an expired one, and sets `offline_mode` to true. But the 2.5.12 build does not carry WitFoo's offline-signing key, so it refuses every bundle ("no trusted offline signing key") until a release embeds one. Do not plan around it. It merges the bundle's organization, product, tier and `offline_mode` into an existing `node.json`, or writes a skeletal one with no role, no appliance ID and no secrets, so the role and network fields have to come from an existing `node.json` or a seeded template.

If you need to run inside an enclave, contact WitFoo before purchase. Until a release embeds the signing key, an appliance has to be commissioned while it still has connectivity and moved afterwards. What happens at license renewal inside the enclave is not addressed here.

!!! warning "A node commissioned while connected loses license-gated features at the next incident-engine restart with no route to licensing.witfoo.com"
    A node moved into an enclave keeps its license-gated features (SOAR playbooks and responder jobs, AI playbooks, the Advanced Auditor, Certify and the Threat Model report) only while its incident engine keeps running. After any incident-engine restart with no route to `licensing.witfoo.com` and no bundle the service can use, those features answer 403 (forbidden) until the next successful license check (hourly by default) or an incident-engine restart with a route. Ingestion, parsing, scoring, work units and the core reports stay local; the Audit report and the Threat Model report are gated like the other features, and so is their scheduled generation: a due schedule that includes an Audit or Threat Model report is held for one delivery interval (60 minutes by default, `REPORT_DELIVERY_INTERVAL_MINUTES`) after a restart and is then delivered without them; a schedule that holds only those reports sends nothing and is retried later. Contact WitFoo before relying on this.

## Runtime with zero egress

Once commissioned, the platform runs disconnected, with the exception described in [Commissioning an appliance](#commissioning-an-appliance): the incident engine's license-gated features stop working after a restart that has no route to the licensing service. Ingestion, parsing, deduplication, the graph, work units, compliance scoring and the core reports are all local. The UI ships its own fonts and country boundary data, requests no map tiles by default and makes no CDN calls. Scheduled PDF reports render offline.

Local AI inference works. With an Ollama endpoint reachable on the enclave network, the entire AI loop (chat, tool calling, autonomous analysis) runs on-premises with no external API key in play. Configure it in **AI Setup**, provider `ollama`, with the `base_url` of your Ollama host. See [AI Configuration](../ai/configuration.md). The limit is acquiring the model: see [Local AI models](#local-ai-models).

## Container images

Container images move on removable media:

```bash
# On a connected appliance of the SAME role
sudo wfa images --save        # writes /witfoo/images/<role>-images.tar

# Carry the tar into the enclave, then
sudo wfa images --load
sudo wfa images --list        # confirm every required image is FOUND
```

Setting `offline_mode` to `true` in `/witfoo/configs/node.json` makes the stack start from local images without attempting a registry pull. See [`wfa images`](../conductor/wfa-cli.md#wfa-images) and [Updating an air-gapped appliance](update-rollback.md#air-gapped-appliances).

!!! warning "This transfer is not authenticated"
    There is no signature, manifest or checksum on the tar, and `--load` only confirms afterwards that the expected tags are present. If your enclave requires a controlled supply chain, treat the tar as untrusted input and verify it by your own means in transit.

## Threat intelligence

**Partial.** What works is a customer-hosted TAXII 2.1 server inside the enclave. Configure it in the Conductor UI under artifact-filter, **STIX Threat Intelligence**, **Custom TAXII Feeds**, giving the LAN URL of your own OpenCTI, MISP or other TAXII 2.1 server. Nothing restricts the address to the public internet, and the feed-sync worker polls on the interval you set. The artifact is STIX 2.1 objects over TAXII 2.1.

What does not work:

- **WitFoo's own intelligence has no air-gap path and no mirror option.** GeoIP, IOC reputation, framework, MO, lead-rule and ATT&CK metadata, and CVE detail are all served from `intel.witfoo.com`, whose address is compiled into the Analytics services, on the Docker Compose bundle as on a WFA-managed appliance. There is no supported way to point an appliance at an enclave-local mirror. With egress blocked, these enrichments stop; the platform keeps running with reduced enrichment.
- **There is no file, bundle or media import of threat intelligence.** No CLI verb, no API route and no UI upload accepts an offline indicator bundle.

A static baseline (ATT&CK taxonomy, frameworks, observations and products) ships inside the container images and is applied at start, so a newer image carries newer baseline content. That is install-time content, not an operator-driven refresh. CVE detail is not part of it: the appliance fetches a CVE's detail from the Intel service the first time someone opens it and keeps it for 30 days. The incident naming dictionaries are not part of the baseline either: the incident engine writes them once per organization, and after that they belong to the operator, so a newer image does not change them.

!!! warning "Do not rely on the Signals Enrichment Settings STIX/TAXII feed for this"
    That configuration surface exists, but the poller behind it is not started in any shipped release, and its client refuses a private (LAN) server address under the outbound address policy. Use the Conductor artifact-filter path described above, which is a separate client.

## Time and certificates

**Supported.** The internal PKI is fully local: certificate generation, the local CA, the CA bundle, service-to-service chain validation and trust-on-first-use peer trust all work with zero egress. Operator commands:

```bash
sudo wfa certs                      # status
sudo wfa certs --refresh            # reissue
sudo wfa trust list|show|reset      # peer trust
```

**Not supported.**

- **Time synchronization has no product mechanism.** The appliance relies on whatever the host operating system provides. In an enclave you must supply an internal NTP source and configure it yourself; nothing in WitFoo does this or reports on clock drift. Certificate validity and correlation windows both depend on it.
- **Revocation is not checked.** There is no CRL or OCSP validation, which in a disconnected enclave would fail anyway. A compromised certificate must be handled by reissuing and redistributing trust, not by revocation.

## Local AI models

Inference with a local model is supported (see [Runtime with zero egress](#runtime-with-zero-egress)). **Getting the model into the enclave has no first-party path.** Nothing in the product ships, stages, imports or updates a model file, and the provider catalog listing a model does not imply any ability to obtain it offline. In practice the operator transfers the model to the Ollama host by their own means, and updates it the same way.

## Support bundles

`wfa support` collects a full diagnostic bundle using only local commands, and that part works with zero egress. **It takes no flags. On a node whose `node.json` holds a license key it then attempts to upload the bundle to `intel.witfoo.com`; if the upload fails, the bundle is deleted with the temporary directory when the command ends. On a node whose `node.json` holds no license key, it skips the upload and saves a copy of the bundle in the directory you ran the command from.**

A node that holds a license key keeps nothing when the upload fails, and `offline_mode` does not change that. To keep a bundle from a node that cannot reach `intel.witfoo.com`, run `wfa support` on a node whose `node.json` holds no license key. Otherwise collect diagnostics manually: container logs, `/witfoo/status/report.json`, and the WFA journal.

On an appliance with a very large `/var/log`, files that would exceed the `/var/log` budget (128 MiB before compression in WFA 2.5.12, with the last 16 MiB of any one file) are left out and listed in `COLLECTION-MANIFEST.txt`, so the bundle can be incomplete in exactly the situation that most needs it.

## The MCP relay

The [MCP relay](../ai/mcp/relay.md) lets an AI marketplace reach an appliance's MCP endpoint without an inbound port. It is off by default and is turned on only on the appliance, and it is **not available inside an air gap**: the appliance keeps one outbound connection open to the relay.

The outbound host and port are `mcp-relay.witfoo.com`, TCP 443 (HTTPS). That is the only host. An HTTP proxy is not used, whether configured or ambient, and nothing can name another host. Registering also needs a successful call to that host, so an appliance in offline mode cannot register. An enclave should leave the relay off.

## What offline mode does not cover

`offline_mode` in `/witfoo/configs/node.json` is read by the WFA node agent and its Docker manager (registry pulls and image updates). **The Analytics and Console services do not read it.** No code in the api, incident-engine, graph-processor, artifact-ingestion or analytics UI services, and none in the Console server, changes what it does when `offline_mode` is set. The Console's node settings and its Deployment Config wizard only set and display the value. WFA also gives the Analytics containers the license key, and the incident-engine container the Intel address, whatever the mode.

The three offline-mode prompts in `wfa configure` (the general optional-features step, the Console step and the Data Node step) all say "Prevent this node from making any outbound internet connections." and "Only enable this for air-gapped or isolated environments."; the general step adds "Disables: auto-updates, cloud licensing, Intel API sync, CyberGrid." For the Analytics and Console services, the lists below are what the code does.

So an Analytics or Console appliance in offline mode makes each call below, when the condition stated for that call is met and it has a route to the host. The lists cover the calls found in the code of Analytics 1.2.1 and the 1.2.2 line, and make no claim to be complete. The destinations include `licensing.witfoo.com`, `intel.witfoo.com`, `app.vrax.io`, the apt site `witfoo-dev.github.io` (which WitFoo operates), `library.witfoo.com`, and the third-party hosts named below (Docker Hub, `database.clamav.net`, the default DNS resolver `8.8.8.8` and Grafana Cloud). The lists do not include destinations an operator configures: AI providers, notification channels such as email, Slack and webhooks, SAML identity-provider metadata, cloud audit connectors and CyberGrid peers.

Where a call has no route it fails. The license check, the Intel reference fetch, the Intel sync and the enrichment lookup log a warning and carry on (the license check keeps only what it held in memory, so after an incident-engine restart the license-gated features answer 403 until its next successful check, which runs hourly by default); the framework and control lookups answer an empty list; and a CVE lookup that is not in the local cache answers "CVE detail unavailable".

### Calls that make no request when the license key is empty

Each service reads the key from `WF_LICENSE`, and WFA sets it whenever `node.json` holds a license. License removal is not offered as a procedure here: `wfa configure` requires a license, and `wfa configure --license-file` requires a verified signed bundle; it never sets the license field in `node.json` (see [Commissioning an appliance](#commissioning-an-appliance)).

- **License check (incident engine, hourly).** `GET https://licensing.witfoo.com/api/v1/licenses/<license key>`, with the key in the URL path and no request body, once at start and then every hour by default. It reads back the license's company name, product type, tier and expiry. WFA does not set `LICENSING_API_URL`, so the default host applies. With an empty key the checker makes no request and records "no license key configured".
- **Intel reference fetch (graph processor, every 15 minutes).** At start and then every 15 minutes, `GET https://intel.witfoo.com/api/v1/meta/frameworks` and `/api/v1/meta/products`, with the license key in an `X-License-Key` header and no body. The host is fixed in the code. With an empty key the graph processor logs "WF_LICENSE not set - product enrichment disabled" and starts no fetch.
- **Intel metadata sync (api, once per start).** One pass at api start (60-second limit) of `GET` requests under `https://intel.witfoo.com/api/v1/meta/` for frameworks, products, MO definitions, lead rules, behavioral sets, MO connection definitions and the ATT&CK taxonomy, with the license key in `X-License-Key`. With an empty key the api logs "Intel meta sync disabled" and makes no request.
- **Framework and control lookups (api, per request).** `GET https://intel.witfoo.com/api/v1/meta/products` or `/api/v1/meta/frameworks` with `X-License-Key`, when the api's `/licensing-frameworks`, `/licensing-frameworks-detail` or `/controls` route is called. With an empty key they answer an empty list without a request.
- **CyberGrid directory delivery (api, after a publish opt-in).** Only when a user opts in to the directory submission while creating an enabled CyberGrid publication: `POST https://licensing.witfoo.com/api/v1/directory/candidates` with `X-License-Key` and a JSON body of company name, website, description, country and the publication's feed types. The submission is queued in a durable outbox and retried with exponential backoff (30 seconds, doubling, capped at one hour), eight attempts at most. With an empty key nothing is queued. Not opting in sends nothing.

### Calls that are not stopped by an empty license key

The request is still sent, with an empty `X-License-Key` header.

- **Enrichment and GeoIP (graph processor, per organization).** When the graph processor enriches an asset node that has an external address, and the organization's IOC feed enrichment setting is enabled: `GET https://intel.witfoo.com/api/v1/lookup/combined/<IP address>` with `X-License-Key`. Internal addresses (RFC 1918, loopback, link-local) are skipped. The seeded defaults create that setting enabled. To stop it, switch every IOC feed row off on the Node Enrichment page (Search menu, Node Enrichment; the page title is Node Enrichment Settings; it needs `signals:manage`). Each organization has its own settings, and the graph processor reads them again every five minutes, so a change takes effect within about that time.

    The same page holds the DNS lookup setting, seeded enabled. For an asset node with an external address and no hostname, the graph processor sends a reverse DNS lookup over UDP to the setting's DNS server, whatever the offline mode. The server is not a WitFoo host and is not covered by the hosts above. The default is Google's public resolver, `8.8.8.8:53`. To stop the lookup, switch the DNS lookup row off on the same page, or enter an internal resolver's address in it.
- **CVE detail (api, on a cache miss).** `GET https://intel.witfoo.com/api/v1/meta/cve/<CVE id>` with `X-License-Key`, when a user opens the detail of a CVE that is not yet in the appliance's local CVE cache. A cached CVE is served locally; a cache row expires after 30 days, and the next lookup of that CVE goes to Intel again. There is no switch.

### Calls a user starts

- **CyberGrid directory browsing (incident engine).** Opening the CyberGrid directory sends `GET` requests to `<WF_INTEL_API_URL>/api/v1/directory/listings` (and per-listing paths), with `X-License-Key` when a license key is set. WFA sets `WF_INTEL_API_URL` to `https://intel.witfoo.com` on the incident-engine container. There is no switch; it runs only when someone opens the directory.
- **CyberGrid library IOC search and submission (api).** Searching the library sends `GET https://intel.witfoo.com/api/ioc/search?q=<query>&limit=<n>`; submitting an indicator sends `POST https://intel.witfoo.com/api/ioc/submit` with the indicator type, value, confidence, tags, first-seen time and `"source": "witfoo-analytics"`. Both carry `X-License-Key`, and neither sends anything unless the organization has turned the CyberGrid library setting on. The setting is off by default for a new organization. It is switched off on the CyberGrid **Anonymous Submissions** page (it needs `cybergrid:manage`), and the CyberGrid step of onboarding writes the same setting, so an organization that enabled it there has it on.
- **Console deployment configuration (Console).** Creating a deployment configuration in the Console's Deployment Config wizard calls `https://licensing.witfoo.com/api/v1/` in either license mode: a new trial is a `POST /trial_license` carrying the company name, contact name, contact email, product type, tier and the Console's licensing secret, and an existing license is a `GET /licenses/<license key>`. The wizard's own "Offline mode" toggle only sets `offline_mode` in the configuration it builds; it does not skip this call. To avoid the call, do not create deployment configurations in the Console.
- **Vrax threat-intelligence import (incident engine).** The appliance connects to `app.vrax.io` over HTTPS (a fixed host in the code) when an administrator presses **Test connection** on the Vrax card, or while a Vrax connection (the importer with a saved login, or the MISP feed with a saved feed credential) is enabled and pulling. Nothing is sent until one of those happens, and offline mode does not change it. Blocking `app.vrax.io` stops Vrax and nothing else. See [Vrax](../user-guide/signals/vrax.md).

### The virus scanner container

WFA starts the optional attachment scanner from the upstream `clamav/clamav:1.4` image on the node roles whose container set includes it. The image is not mirrored through WitFoo's registry.

With `offline_mode` on, every place in the node agent that builds the Docker manager (the container manager, the `wfa images` command and the handler for remote jobs) builds it without a registry, and a manager without a registry refuses an image pull with the error `operation not supported in offline mode`. WFA's start-up does not attempt one. Instead the container manager looks for every image of the node's role in the local Docker image store, the scanner's included. In WFA 2.5.12 it does not load a missing image from `/witfoo/images/<role>-images.tar` by itself: run `sudo wfa images --load` first, which loads the archive that `wfa images --save` writes on a connected node of the same role. At start the container manager logs a warning for each missing image and fails with an error that names an archive file the node cannot find, the service framework puts the container manager back in initialization, and no container of the node starts until every image is present. `sudo wfa images --list` shows which images are missing, and `sudo wfa images --load` reports any image still missing after the load.

One exception: when `local_metrics` is on and the Prometheus or Grafana images are missing, the container manager logs a warning, turns local metrics off for that start and does not require them. In WFA 2.5.7 and later the scanner container is optional for an online start only: in offline mode the image is checked like the role's others, and no background pull of it is run.

With `offline_mode` off, the manager has a registry configured: it logs in to that registry first and, if the login works, asks the Docker daemon to pull the bare name `clamav/clamav:1.4`, which resolves to Docker Hub (`registry-1.docker.io`), with no credentials. In WFA 2.5.7 and later the scanner image is pulled in the background on a persisted schedule, and a failed pull does not hold the start of the node's other containers.

Inside the running container, the upstream image's `freshclam` downloads the virus signatures from `database.clamav.net` at start, because `/var/lib/clamav` is a bind mount of the host directory `/data/clamav`, which starts empty. That download is made by the container, not by WFA, and `offline_mode` does not reach it. The `freshclam` behavior comes from the upstream image and was not measured on a blocked site. What a site sees when each host is blocked is described under [Attachment virus scanning egress](#attachment-virus-scanning-egress).

### WFA's own calls

These are made by the node agent and not by the Analytics services, and they depend on the WFA version. The descriptions below were read in WFA 2.5.7, 2.5.8 and 2.5.12.

- **Intel agent.** When `node.json` holds a license key, the agent calls `intel.witfoo.com`, authenticated by the license key, every 60 seconds to ask for remote support jobs, sending the node's appliance ID, IP address, role, hostname and agent version. A support-pack, log-collection or diagnostic job uploads an archive to `intel.witfoo.com`; update-and-reboot and trust-reset jobs run on the node. The same agent also files problem reports: every 10 minutes it reads the node's status report and, when a container is down (restarting, reported unhealthy, exited or dead, other than one stopped on purpose or one WFA itself is stopping, updating or starting), or when the report's error-line count reaches five and its log lines include a recognized error type, it sends a report to `intel.witfoo.com` with the appliance ID, node role, severity, a signature, a one-line summary of counts, error types and down container names (no raw log text) and the agent version, at most once per signature in six hours. The time a signature was last reported is held in the agent's memory, so restarting the agent clears the limit. It attaches a support pack to a report only when `problem_report_support_pack` is set in `node.json` and the redaction policy is not `strict`; the setting is off unless set. In WFA 2.5.7 and later the agent is not started when `offline_mode` is on, so in offline mode neither the job calls nor the problem reports are made. In those versions `staff_jobs_opt_out` in `node.json` also stops the job calls and uploads, but not the problem reports; `wfa configure` asks whether WitFoo staff may request jobs, with "no" as the default on a new appliance.
- **Legacy job scripts.** The legacy `support_pack` and `repair` job scripts, when run, upload to `library.witfoo.com`, whatever `offline_mode` says.
- **Metrics and log export.** When `export_metrics` is on and no `metrics_password` or `loki_write_key` is provisioned, the Grafana agent and the log bridge relay through `intel.witfoo.com`, authenticated by the license key; a provisioned key sends them to Grafana Cloud instead. `offline_mode` is not checked at those points. Leave `export_metrics` off in an enclave.
- **Where the node agent addresses Intel.** The Intel agent's job calls, problem reports and support-pack uploads use the address compiled into WFA, `https://intel.witfoo.com`. When the metrics and log relay go through Intel (no key provisioned, above), their base address is the `WF_INTEL_API_URL` environment variable of the node agent's own process if it is set, and `https://intel.witfoo.com` otherwise. In WFA 2.5.7 and later, the registry host WFA derives for image pulls, where no Console is configured and no custom registry with its own credentials is, is `intel.witfoo.com` or the host part of the same variable. Nothing else on the node agent reads the variable. It moves those calls only and does not provide a mirror of Intel.
- **Host auto-update.** `auto_update` is its own setting; no code on that path looks at `offline_mode`. With it on, WFA configures the host to upgrade every hour. On an apt host that has unattended-upgrades installed (WFA skips the change when it is not) it adds the apt site `witfoo-dev.github.io` (`https://witfoo-dev.github.io/apt/`) to the origins unattended-upgrades may install from, in a configuration file of its own. It also enables the removal of unused kernels and dependencies and the distribution's `-updates` origin in the host's `50unattended-upgrades` file, and overrides the apt timers so that `apt-get update` and `unattended-upgrade` run every hour. `apt-get update` refreshes the sources the host's apt configuration lists, so which other hosts the hourly update contacts is set by those sources and not by WFA, whose auto-update code names only `witfoo-dev.github.io`; WFA does not add `download.docker.com` to the origins. On a dnf host, WFA writes a `witfoo-auto-update` service and hourly timer that run `dnf --refresh -y --exclude=docker-ce,docker-ce-cli,containerd.io upgrade`, which refreshes every repository enabled on the host; WFA's auto-update code names none. Leave `auto_update` off in an enclave.
- **What `wfa configure` offers.** The general step asks the export and auto-update questions after the offline-mode question, whatever the answer to it. The Console and Data Node steps ask only the auto-update question and set `export_metrics` off without asking. In WFA 2.5.7 and later the export-metrics question has no default (a blank line asks again) and `auto_update` defaults to "yes".

### The Docker Compose bundle

The bundle under `deploy/compose` is not managed by WFA, so the WFA calls above do not apply to it. What its own files show: `./wf init` reads the license record from `https://licensing.witfoo.com` (or the `LICENSING_API_URL` of that command's environment) unless `--org-id` is passed; `./wf pull` logs in to the image registry (`WF_REGISTRY`, default `intel.witfoo.com/witfoo-dev`) with the license as the credential and pulls each image by the digest in `images.lock`, and `./wf lock` reads the registry's manifests; every `image:` line of `compose.yml` names that registry. When the stack runs, its services make the calls listed above that apply to them, with the license key from `WF_LICENSE`.

`.env.example` lists `WF_INTEL_API_URL` (default `https://intel.witfoo.com`) as an optional setting and `compose.yml` passes it to the incident engine only. In the Analytics services only the incident engine reads it, and it sets the address of the CyberGrid directory calls. It is not a way to mirror Intel. The other Intel calls listed above use an address compiled into the Analytics services, on the Compose bundle as on a WFA-managed appliance. The bundle has no ClamAV service (`CLAMAV_ENABLED` is `false`; attachments are not scanned).

### What WFA passes to Analytics

Whatever the mode, WFA gives the ingestion, graph-processor, incident-engine, api, dispatcher, reverse-proxy and UI containers `WF_LICENSE` when `node.json` holds a license, and gives the incident-engine container `WF_INTEL_API_URL=https://intel.witfoo.com`, a fixed value that no `node.json` field feeds. Those two settings are what the calls above read. When the saved bundle `/witfoo/configs/license-bundle.json` exists, WFA 2.5.12 also gives the incident-engine and api containers `WF_LICENSE_FILE`, with the path `/configs/license-bundle.json` inside the container. The Analytics 1.2.2 services do not read it, so it has no effect on them.

The MCP relay is separate and is covered in [The MCP relay](#the-mcp-relay).

## Disconnected network behavior

The web interface makes no calls to outside hosts for its own assets. Fonts (IBM Plex Sans, IBM Plex Mono and Poppins), country flags, the world country boundary data and the graph node icons are all bundled with the product.

**Map tiles.** The world map draws the country boundaries from data bundled with the product and, by default, requests no map tiles from anywhere: there is no tile layer and no outside request, and the countries are shown with their coloring, hover, click and zoom. A tile layer exists only on an image built with `PUBLIC_MAP_TILE_URL` set to a Leaflet tile URL template (with `{z}`, `{x}` and `{y}` placeholders). It is a build-time setting of the web interface, read when the image is built, so setting it on a shipped image or in `compose.yml` changes nothing. On an image built with it, after three tile load failures the tile layer is removed and an informational banner reads "Offline Mode - Map tiles unavailable"; the boundaries stay visible.

**Links that leave the network.** Two links in the navigation bar open outside sites when a user clicks them: the Training Portal (`witfoo.myabsorb.com`) and the Support Portal (`witfoo.zendesk.com`). Both are marked "(external)".

### Attachment virus scanning egress

The appliance's attachment scanner is the optional `clamav/clamav:1.4` container that WFA runs beside Analytics. Two outbound connections, made by the appliance and not the browser, decide whether it can run:

| Host | Port | What needs it |
| --- | --- | --- |
| `registry-1.docker.io` | 443 | WFA pulls the ClamAV image from Docker Hub when `offline_mode` is off (it is not mirrored through WitFoo's registry). A Docker Hub pull also contacts its token service `auth.docker.io` and its blob CDN `production.cloudflare.docker.com` |
| `database.clamav.net` | 443 | `freshclam` downloads the virus signatures when the container starts. `/var/lib/clamav` is a bind mount of the empty `/data/clamav`, which hides any database inside the image, so a first start needs this host (from the upstream image's behavior; not measured on a blocked site) |

With `offline_mode` on, only the second applies: WFA does not pull the image. You load it with `sudo wfa images --load` from `/witfoo/images/<role>-images.tar`, as described under [The virus scanner container](#the-virus-scanner-container). The signature download is made by the container and `offline_mode` does not reach it.

What a site sees when one of these hosts is blocked:

- **Image cannot be pulled** (Docker Hub blocked, `offline_mode` off). In WFA 2.5.7 and later, WFA reports the container `not_pulled`, starts the node's other containers without it and retries the pull in the background; the node has no scanner until the image arrives. On a node that starts without the scanner, the incident engine finds the scanner's name unresolved for 10 minutes and turns scanning **off for that node**: attachments are stored and downloadable, marked "Not scanned", and the Health page shows a warning. When the image arrives and the container starts, scanning turns on and the files stored meanwhile are held until the rescan scans them. How the name goes unresolved depends on the site's DNS: Docker's embedded resolver forwards a name no running container holds to the host's upstream resolver, which answers NXDOMAIN when it can be reached and **times out** when it cannot (the usual disconnected site, including a host with no resolver configured). A timeout counts as "unresolved" only while the incident engine's own Cassandra (else NATS) name resolves in the same look, which shows the resolver is answering; if that name times out too, nothing is decided and files stay held. A node whose files recorded a scan result (clean or infected) in the last 7 days is treated as having a scanner: after an incident-engine restart, its files stay held as in any scanner outage, until the scanner answers again or until a restart at least 7 days after the last scan.
- **Image pulled, signatures blocked** (with `offline_mode` on or off, because the container downloads them). `freshclam` cannot download the signatures, `clamd` exits, and Docker restarts the container. Its name resolves only while it is up. Whether files stay held depends on how long the container stays up between restarts. If the incident engine sees the name resolve once, the scanner counts as present and files stay held. But if the container stays up for seconds at a time and Docker's restart backoff spaces the restarts a minute or more apart, the name can go unresolved for a whole 10-minute window first, and the incident engine then turns scanning off (files are served marked "Not scanned") until the next time the name resolves, when the hold returns. Which one a site sees depends on timing. Allow `database.clamav.net`, or provide the signatures another way, wherever the image is allowed.

Allow both hosts, or neither: allowing only the registry leaves the node's attachment downloads depending on timing.

## What to ask before deploying into an enclave

1. Can the appliance be commissioned while connected, and moved afterwards? On a stock WFA 2.5.12 an enclave cannot commission itself (the offline bundle command has no signing key to check against), and a node moved into an enclave loses its license-gated features (playbooks, responder jobs, Advanced Auditor, Certify, Threat Model report) at the next incident-engine restart with no route to `licensing.witfoo.com`. If not, [commissioning](#commissioning-an-appliance) is a blocker.
2. What is the license renewal term, and what is the agreed behavior at renewal inside the gap?
3. Does your enclave supply NTP, and is the drift policy documented on your side?
4. Do you require a signed software-transfer chain? If so, [container image transfer](#container-images) does not meet it today.
5. Will you host a TAXII server inside the enclave for indicator refresh?
6. How will diagnostics leave the enclave for support, given [support bundles](#support-bundles) (a node with no license key keeps the bundle locally; one with a key does not)?
7. Does your enclave block the calls in [What offline mode does not cover](#what-offline-mode-does-not-cover), and does your use of the product depend on any of them?
