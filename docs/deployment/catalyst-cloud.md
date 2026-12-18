# Catalyst Cloud

This page explains how to run WitFoo Analytics in [Catalyst Cloud](https://catalystcloud.nz/), the New Zealand cloud, and how to scale it there. You don't need a marketplace image. Launch an instance from Catalyst's own Ubuntu 24.04 image, then run the WitFoo [bare-metal install script](../getting-started/installation.md#option-c-bare-metal) and `sudo wfa configure`.

!!! info "What we tested"
    WitFoo tested this page in December 2026 with WFA 2.5.10 in the `nz-por-1` region. We used Catalyst's public `ubuntu-24.04-x86_64` image, `c1` compute flavors and `b1.standard` volumes. Catalyst Cloud also offers the `nz-hlz-1` region. The steps are the same in both regions.

## Supported topologies

| Topology | Nodes | When to use it |
|---|---|---|
| Single node | One **Analytics AIO + Conductor** or **Analytics AIO** | Evaluation, and most small and medium deployments |
| Processing and data split | One **Analytics Processing Node** and one **Analytics Data Node** | When you want to size compute and storage separately, or grow the database without touching the processing node |
| Remote collection | Add **Conductor** nodes to either topology | Data sources in other networks or sites. See [Deployment roles](../getting-started/deployment-roles.md) |

!!! warning "Multi-node data clusters are not available yet"
    In WFA 2.5.10 a deployment supports **one** Analytics Data Node. The wizard asks for seed addresses on a Data Node, but each Data Node still starts as a separate single-node database. Several Data Nodes do not join into one cluster, and the database keeps one copy of each record (replication factor 1). Don't deploy more than one Data Node per deployment until the release notes say that clustering is supported. A separate Data Node also gives no redundancy: it holds the only copy of the data, just as a single node does. Grow the Data Node vertically instead (see [Scaling](#scaling)).

Run one Processing Node per Data Node, however many organizations it serves. More than one Processing Node on the same Data Node is not supported (WFA does not stop you from adding one, but a secret saved through one Processing Node cannot be opened by another, because each node seals the secrets it stores under its own key). Each Processing Node works on every organization in the database, so a second one would repeat its work and its scheduled reports. It would also defeat the incident engine's duplicate guard, which is held in each engine's own memory, so two engines would not see each other's artifacts.

## Sizing with Catalyst flavors

Catalyst flavor names give the vCPU count and RAM: `c1.c4r16` has 4 vCPUs and 16 GB of RAM. The configuration wizard checks each role's minimum CPU and RAM when you choose the role.

| Role | Wizard minimum | Smallest flavor that meets it | Recommended starting flavor |
|---|---|---|---|
| Analytics AIO + Conductor | 6 vCPU, 28 GB | `c1.c8r32` | `c1.c16r32` |
| Analytics AIO | 4 vCPU, 20 GB | `c1.c4r24` | `c1.c16r32` |
| Analytics Processing Node | 2 vCPU, 8 GB | `c1.c2r8` | `c1.c4r16` (tested) |
| Analytics Data Node | 2 vCPU, 12 GB | `c1.c2r16` (tested) | `c1.c4r16` (tested) |
| Conductor | 2 vCPU, 8 GB | `c1.c2r8` | `c1.c4r16` |
| Console | 1 vCPU, 4 GB | `c1.c1r4` | `c1.c2r8` |

For production, WitFoo recommends 16 vCPUs, 32 GB of RAM and 1 TB of disk for an Analytics node (see [Installation](../getting-started/installation.md#hardware-requirements)). Start there and adjust from what **Admin > Health** shows. We tested `c1` flavors. We have not tested the burstable `c2-burst` flavors with WitFoo.

## Storage

Boot each instance from a volume (**Source > Create New Volume: Yes**). The flavor's 10 GB root disk is too small. Size the boot volume for the role:

| Role | Minimum | Production guidance |
|---|---|---|
| Analytics AIO, AIO + Conductor | 200 GB | 1 TB to 8 TB, depending on ingest and retention |
| Analytics Data Node | 500 GB | 1 TB to 8 TB, depending on ingest and retention |
| Analytics Processing Node | 100 GB | 100 GB to 200 GB |
| Conductor, Console | 100 GB | 200 GB |

For production, follow the **Disk Partition Layout** in the [witfoo-appliances README](https://github.com/witfoo/witfoo-appliances#disk-partition-layout). Give `/docker`, `/var/log`, `/var/log/audit`, `/cassandra_commit` and `/data` their own volumes, and mount them before you run the install script. In Catalyst, create each one under **Volumes > Create Volume**, attach it to the instance, then format it and add it to `/etc/fstab`. If these paths are not separate volumes, the install script warns you and carries on. WitFoo runs that way (our test did), but one full volume can then starve the others.

Use one of the NVMe-backed `b1.sr-r3-nvme-*` volume types for `/data` and `/cassandra_commit` on Data Nodes and AIO nodes. Catalyst's documentation lists the performance of each type. Keep `/data` at least 50% free so the database can compact.

## Network and security groups

Create one security group for the deployment and attach it to every WitFoo instance. Do not put WitFoo nodes in a group that other systems share.

| Rule | Port | Source | Why |
|---|---|---|---|
| SSH | 22/tcp | Your administration addresses only | Administration |
| HTTPS | 443/tcp | Your users' addresses | Web UI and API on Analytics AIO and Processing Nodes |
| Database | 9042/tcp | The Processing Node | Processing Node to Data Node |
| Artifact ingestion | 8443/tcp | Your Conductors | Conductor to Analytics (see [WFA Configure Wizard](../getting-started/wfa-configure.md)) |
| Signal collection | As configured | Your data sources | On Conductor roles only. See [Log Server Configuration](../conductor/ui/log-servers.md) |

A simple way to allow traffic between WitFoo nodes is an ingress rule for all TCP with the security group itself as the remote. Give a floating IP only to the instances people or Conductors must reach from outside: the Analytics AIO or Processing Node, and any Conductor. A Data Node needs no floating IP. Reach it over SSH through another node (`ssh -J`).

## Install a node

Repeat these steps for each node.

1. **Key pair.** Under **Compute > Key Pairs**, import your public key or create a key pair.
2. **Launch the instance.** Under **Compute > Instances > Launch Instance**:
    - **Source:** image `ubuntu-24.04-x86_64`, **Create New Volume: Yes**, and a volume size from [Storage](#storage).
    - **Flavor:** a flavor from [Sizing](#sizing-with-catalyst-flavors).
    - **Networks:** your private network.
    - **Security Groups:** the WitFoo group only.
    - **Key Pair:** your key pair.
3. **Floating IP.** If the node needs one, use **Associate Floating IP**.
4. **Connect.** The Catalyst Ubuntu image's user is `ubuntu`:

    ```bash
    ssh ubuntu@<floating-ip>
    ```

5. **Install.** Run the Ubuntu install script as in [Installation, Option C](../getting-started/installation.md#option-c-bare-metal):

    ```bash
    curl -fsSL https://raw.githubusercontent.com/witfoo/witfoo-appliances/main/ubuntu-install.sh -o ubuntu-install.sh
    chmod +x ubuntu-install.sh
    sudo ./ubuntu-install.sh
    ```

    The script installs Docker, WFA and their dependencies, and upgrades the system packages. It takes about six minutes on a 2 vCPU instance. SSH may refuse connections for a few seconds while OpenSSH is upgraded. The script does not create a `witfooadmin` user on the Catalyst image, so keep using `ubuntu`.
6. **Reboot if asked.** If `/var/run/reboot-required` exists, run `sudo reboot` and reconnect.
7. **Configure.** Run `sudo wfa configure` and choose the role. See [WFA Configure Wizard](../getting-started/wfa-configure.md) for every prompt.

## Processing Node and Data Node

Configure the Data Node first.

1. On the Data Node, run `sudo wfa configure` and choose **Analytics Data Node**. At **Seed node IPs**, enter the Data Node's own private IP, then press Enter for the listen address.
2. When the Data Node is up, read the Cassandra password the wizard generated. The wizard does not display it:

    ```bash
    sudo jq -r .cassandra_password /witfoo/configs/node.json
    ```

    Treat this value as a secret.
3. On the Processing Node, run `sudo wfa configure` and choose **Analytics Processing Node**. At **Data node addresses**, enter `<data-node-private-ip>:9042`. Then enter the Cassandra password from step 2.
4. Check that the Data Node's database has finished starting before you expect the UI to work:

    ```bash
    sudo docker ps --format '{{.Names}} {{.Status}}'
    sudo docker logs analytics-cassandra-svc 2>&1 | grep 'schema initialization complete'
    ```

The wizard's **System Initialization** screen can stay on "Pulling container images" after the services have started. Check the services with the commands under [Verify](#verify) instead.

## Verify

```bash
sudo wfa status
sudo docker ps --format '{{.Names}} {{.Status}}'
```

On an Analytics AIO or Processing Node, every `analytics-*` container should report `healthy` within about ten minutes. Open `https://<floating-ip>` and sign in as described in [First Login](../getting-started/first-login.md).

## Scaling

### Vertical: change the flavor

Use **Resize Instance** on the instance, choose the new flavor, then **Confirm Resize/Migrate** once the instance is running again. The instance restarts and WFA starts every service again.

In our test, resizing the Data Node from `c1.c2r16` to `c1.c4r16` took about three minutes. The Processing Node reconnected by itself, with no change to its configuration. While the Data Node was down, the web UI and API returned errors. Plan resizes of a Data Node or a single node for a maintenance window.

### Vertical: grow storage

Extend the volume in Catalyst (**Volumes > Extend Volume**), then grow the partition and file system on the instance. [EXPAND_DISK.md](https://github.com/witfoo/witfoo-appliances/blob/main/EXPAND_DISK.md) in the witfoo-appliances repository has the steps. Catalyst may require you to detach a volume, or shut down the instance for a boot volume, before you can extend it.

### Horizontal: add Conductors

Add Conductor nodes to collect from more networks or sites. Each one forwards to the Analytics AIO or Processing Node on 8443/tcp. Adding Data Nodes is not available yet (see the warning under [Supported topologies](#supported-topologies)).

## Availability and backups

With one Data Node, or one single node, the database has one copy of the data. If that instance stops, Analytics stops serving until it is back. Take volume snapshots or backups in Catalyst (**Volumes > Snapshots**, or **Backups**) before resizes and upgrades, and on a schedule that matches your retention needs.

## Support

When you contact WitFoo about a Catalyst deployment, include the following:

- the output of `sudo wfa status` and `dpkg-query -W wfa wfa-helper`
- the role, the Catalyst flavor and region, and the volume sizes and types
- a support pack: `sudo wfa support` creates one and uploads it to WitFoo with the appliance's licence. See [WFA CLI Reference](../conductor/wfa-cli.md).

New installs turn off the jobs WitFoo support staff can request, such as support packs, log collection and diagnostics. To let WitFoo staff request them, run `sudo wfa staff-jobs on`. Run `sudo wfa staff-jobs off` to stop them again.

Open a ticket from the [WitFoo help centre](https://witfoo.zendesk.com/hc/en-us/requests/new) or email <support@witfoo.com>.
