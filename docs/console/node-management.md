# Remote Node Lifecycle Management

The WitFoo Console provides remote lifecycle management capabilities for Analytics and Conductor nodes directly from the web interface. This feature enables administrators to perform essential maintenance operations such as starting, stopping, restarting, upgrading, and pulling container images without direct SSH access to the appliances.

## Overview

Remote node management is a key administrative feature that allows **ORG_ADMIN** and above to control node operations from a centralized location. This is particularly useful in multi-appliance deployments where direct access to individual nodes may be restricted or inconvenient.

### Requirements

- **User Role:** ORG_ADMIN or above
- **WFA Version:** 2.2.0 or later
- **Node Status:** Connected to the Console
- **Network:** Bidirectional connectivity between Console and target node

## Accessing Node Management

To manage a node's lifecycle:

1. Navigate to **Admin** > **Nodes**
2. Click on the target node to open its details panel
3. Select the **Node Actions** tab
4. Choose the desired action from the available options

## Available Actions

### Start Node

Starts a stopped or halted node.

- **Use case:** Bringing a node back online after maintenance or planned downtime
- **Impact:** Node services initialize and become available
- **Duration:** Typically 2-5 minutes depending on role and configuration

### Stop Node

Gracefully stops all services on the node.

- **Use case:** Planned maintenance or taking a node offline temporarily
- **Impact:** All services shut down; node becomes unavailable
- **Duration:** 30-60 seconds for graceful shutdown

### Restart Node

Performs a graceful restart of all services on the node.

- **Use case:** Applying configuration changes or recovering from service issues
- **Impact:** Temporary service interruption (2-5 minutes)
- **Cluster Impact:** For Analytics data nodes, temporary Cassandra quorum adjustment during restart

### Upgrade Node

Upgrades the node to a new WFA version.

- **Use case:** Deploying security patches, feature updates, or bug fixes
- **Impact:** Services restart with new version; configuration is preserved
- **Duration:** 5-10 minutes depending on services and role
- **Version Check:** Console validates compatibility before upgrade

### Pull Images

Pulls the latest container images for all services on the node.

- **Use case:** Ensuring the node has the most recent image builds without restarting
- **Impact:** New images are downloaded; running services continue until explicitly restarted
- **Duration:** 2-5 minutes depending on image sizes and network bandwidth

## Data Node Cluster Considerations

!!! warning "Data Node (Cassandra) Restart Impact"
    When restarting or upgrading an Analytics node configured as a **data node** (Cassandra), the following applies:

    - **Quorum Impact:** The node temporarily leaves the Cassandra cluster, reducing quorum availability
    - **Confirmation Required:** You must confirm cluster impact before proceeding with the restart or upgrade
    - **Cluster Validation:** The operation checks that the cluster can tolerate the node's absence
    - **Multi-Node Clusters:** In clusters with 3+ data nodes, quorum is maintained; in 2-node clusters, operations require explicit confirmation

## Job Result Tracking

Each remote management action creates a job that can be tracked in real-time:

1. After initiating an action, a notification appears with a job ID
2. Navigate to **Admin** > **Jobs** or **Health** > **Jobs** to view job status
3. Click the job to view:
   - Current status (Running, Completed, Failed)
   - Start and end times
   - Detailed logs from the WFA daemon
   - Any warnings or errors encountered

### Job States

| State | Description |
| --- | --- |
| **Running** | Action is in progress on the node |
| **Completed** | Action finished successfully |
| **Failed** | Action encountered an error; check logs for details |
| **Timeout** | Action did not complete within expected time window |

## Node Settings and Recent Config Changes

A node's **Settings** tab has one form, **Node Configuration**, and a **Recent Config Changes** table that shows whether the node acknowledged its recent configuration pushes. Staff users can see the table; applying a change needs ORG_ADMIN or above.

The **Operational Settings** form was removed in Console 1.11.0, because no version of WFA applies operational settings. The Console API answers a push to `/api/v1/nodes/:uuid/config/operational` with `400` and the code `operational_settings_unsupported`, and stores and sends nothing.

### Node Configuration

The Console cannot read a node's current `node.json`, so the form cannot show the node's current values. Every field starts as **Keep current (not sent)** (number fields start empty). Only the fields you set are sent; every other field on the node keeps its value.

1. Set the fields you want to change. The form has Auto Update, Branch, Profile, Offline Mode, Client Port, Leaf Port, Max Data (MB), Local Port, Local Metrics, Export Metrics, Reverse Proxy Port and Disable TLS. The Branch list offers `stable`, `beta`, `staging`, `lab` and `main`, and choosing `lab` or `staging` shows a pre-release warning when the Console image includes it; the Profile list offers `production` and `development`. The form no longer has Reverse Proxy Protocol or Artifact Retention, because no service on the node reads them.
2. Select **Apply Node Config**. It stays disabled until you have set a field, and while a number is outside its range.
3. Check the confirmation. It lists exactly the keys and values that will be sent, says whether they are sent now (the node is connected) or wait until the node connects, and reminds you that every change except Auto Update takes effect only when the node's WFA service next starts. Select **Send to node** to send them, or **Cancel** to send nothing.

While a push is still queued for a node that is not connected, a second push from the same operator is merged into it, and the later value of a key wins.

### Recent Config Changes

The table lists the node's pushes that are still pending or sent, and its ten most recently settled pushes. A push that is queued or sent and not yet acknowledged reads **Pending** or **Sent**. A settled push shows one of these outcomes:

| Status | Meaning |
| --- | --- |
| **Applied** | An Auto Update push that the node acknowledged with WFA 2.5.9 or later and nothing to report. WFA 2.5.9 and later name their version in every acknowledgement and report the result of the host step; earlier versions do not |
| **Saved on node - takes effect after restart** | The node wrote the fields to `node.json`. Every field except Auto Update takes effect when the node's WFA service next starts |
| **Saved on node; not configured on the host** | The node wrote Auto Update to `node.json` but could not set up automatic updates on the host. The node's reason is shown in amber beside the status |
| **Saved on node; host result not reported by this agent version** | An Auto Update push to a node on WFA 2.5.8 or earlier. Those versions do not say whether the host step worked, so such a push never reads **Applied** |
| **Saved on node; host result not confirmed** | The node sent text about the host step that the Console does not recognize. The text is shown beside the status |
| **auto_update applied; other fields take effect after restart**, **auto_update not configured on the host; other fields take effect after restart** | A push that carried Auto Update and other fields |
| **Not applied (not supported by the node)** | An Operational Settings push made before Console 1.11.0. No service on the node applies operational settings |
| **Failed** | The node could not apply the push. The reason is shown beside the status |
| **Not resent (sent before upgrade)** | The push was sent before the Console was upgraded and never acknowledged, so it was expired at the upgrade instead of being sent again |
| **Expired at upgrade (not resent)** | The Console expired the push at an upgrade and will not send it. The Console did not record whether the node received it before the upgrade, so push the change again if you still want it |

While a listed push is pending or sent, the table refreshes every 5 seconds, for up to 2 minutes after the page opens or after the last push.

Delivery rules:

- **Pushes made while the node's configuration helper restarts** are delivered when the helper reconnects. If a newer change of the same kind was pushed in the meantime, only one change of that kind is resent at each reconnection, normally the newer one. A resent push does not overwrite a setting that a newer push, already confirmed by the node, carries, but it can overwrite a change made on the node itself since that push (in `node.json` or with `wfa configure`).
- **Pushes left sent with no acknowledgement at the upgrade** are marked expired by a one-time migration and are not resent. They show as **Not resent (sent before upgrade)**. Pending, applied and failed pushes are not changed by the migration.
- **A push whose configuration was written but whose automatic-update setting could not be applied** is recorded as applied, with the reason kept, so a newer push is not undone when the node reconnects. It shows as **Saved on node; not configured on the host**.
- **Queued pushes from the 1.2.1 form are expired at the upgrade to Console 1.11.0.** The 1.2.1 form always sent all fourteen fields from fixed starting values. At its first start, Console 1.11.0 expires every queued (pending or sent) push that holds exactly those fourteen fields, and every queued Operational Settings push, so a node that reconnects is not reset to the form's values. A deliberate fourteen-field push that you made through the API is expired too: push it again. Each expiry is written to the audit log.

The config status endpoint, `GET /api/v1/nodes/:uuid/config/status`, also returns the node's ten most recently settled pushes (applied, failed or not resent), not only pending and sent ones. Update anything that reads that endpoint and expects only unsettled pushes.

!!! warning "Known limitations of the node settings form"
    - The **Node Configuration** form does not load the node's current settings, so it cannot show them. It sends only the fields you set, so one change does not write the other fields.
    - A change applied from the form is written to the node's `/witfoo/configs/node.json`. Apart from Auto Update, it takes effect when the node's WFA service next starts: use **Restart** under **Node actions**, or run `wfa restart` on the node. A **Pull images** or **Upgrade** job keeps the node's earlier Branch and Offline Mode values until the WFA helper itself restarts.
    - An Auto Update push to a node on WFA 2.5.8 or earlier never reads **Applied**, because those versions do not report the result of the host step. It reads **Saved on node; host result not reported by this agent version**.

    To change a setting that the form does not offer, edit it in `/witfoo/configs/node.json` on the node as root and run `wfa restart`. This stops and recreates every container on the node. If the edited file is not valid JSON, the WFA service does not start, so check the file before restarting.

## Best Practices

- **Maintenance Windows:** Schedule node operations during low-traffic periods
- **Data Nodes:** In production Cassandra clusters, coordinate data node restarts to maintain quorum
- **Sequential Operations:** Allow previous operations to complete before starting new ones on the same node
- **Monitor Health:** Check the **Health** dashboard after operations complete
- **Backup:** For critical operations like upgrades, ensure recent backups are available

## Troubleshooting

### Node Appears Disconnected

If a node shows as disconnected and you cannot perform actions:

1. Verify network connectivity between Console and node
2. Check the node's WFA daemon status: `sudo wfa health`
3. Review Console logs for connection errors
4. Restart the Console if the node remains unreachable

### Action Fails With Timeout

If an action times out:

1. Check the node's actual status via SSH: `sudo wfa [role] status`
2. Review the job logs in the Console for specific error messages
3. Verify the node has sufficient disk space and resources
4. Retry the operation during a lower-load period

### Cassandra Quorum Warnings

If you see quorum warnings when restarting a data node:

1. Verify all other data nodes are healthy
2. Ensure bidirectional connectivity between data nodes
3. Check Cassandra cluster status via nodetool on one of the data nodes
4. In 2-node clusters, explicitly confirm the restart operation

## Related Documentation

- [Admin Guide](../admin-guide/index.md)
- [Deployment - WFA Integration](../deployment/wfa.md)
- [WFA CLI Reference](../conductor/wfa-cli.md)
