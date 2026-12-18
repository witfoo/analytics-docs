# Installation

This guide covers deploying a WitFoo Appliance (WFA) — the production deployment method for WitFoo Analytics. The WFA daemon manages containers, configuration, and lifecycle for all node roles.

!!! tip "Upgrading an existing deployment?"
    Read [Upgrading to 1.2.2](../reference/upgrade-1.2.2.md) before you upgrade. If you are upgrading from 1.2.0, also read [Upgrading to 1.2.1](../reference/upgrade-1.2.1.md). These pages list what to install on WFA appliances and the steps that need action. If you are upgrading from 1.1.x, also read [Upgrading to 1.2.0](../reference/upgrade-1.2.0.md).

## Prerequisites

- Network access to the target host via SSH (port 22) and HTTPS (port 443)
- A WitFoo license key, or plan to request a 15-day trial during configuration
- Hardware meeting the minimum requirements for your chosen [deployment role](deployment-roles.md)

### Hardware Requirements

Each role has its own minimum RAM and CPU (logical CPUs), which the configuration wizard checks:

| Role | CPU (min) | RAM (min) | Disk (min) |
|------|-----------|-----------|------------|
| Analytics AIO + Conductor | 6 | 28 GB | 200 GB |
| Analytics AIO | 4 | 20 GB | 200 GB |
| Analytics Processing Node | 2 | 8 GB | 100 GB |
| Analytics Data Node | 2 | 12 GB | 500 GB |
| Conductor | 2 | 8 GB | — |
| Console | 1 | 4 GB | — |

For production, 16 CPU cores, 32 GB RAM and 1 TB of disk is recommended. See [WFA Deployment](../deployment/wfa.md) for details.

## Installation Overview

Deploying WitFoo Analytics follows three steps regardless of your infrastructure:

1. **Deploy** a WitFoo Appliance image or run an install script
2. **Configure** the appliance role with `sudo wfa configure`
3. **Access** the web UI via HTTPS (port 443) and complete the onboarding wizard

## Step 1: Deploy a WitFoo Appliance

Choose the deployment method that matches your infrastructure. All appliance images and scripts are available from the [witfoo-appliances](https://github.com/witfoo/witfoo-appliances) repository.

### Option A: On-Premises VM

Pre-built Ubuntu 24 virtual machine images are available for the following hypervisors:

1. Download the appropriate image from [github.com/witfoo/witfoo-appliances](https://github.com/witfoo/witfoo-appliances):
    - **VMware** — OVA format
    - **Hyper-V** — VHDX format
    - **QEMU/KVM** — QCOW2 format

2. Import the image into your hypervisor and allocate resources according to the [hardware requirements](#hardware-requirements) for your intended role.

3. Boot the virtual machine. The appliance will start with a default network configuration using DHCP.

4. Connect via SSH to the appliance:

    ```bash
    ssh witfooadmin@<appliance-ip>
    ```

!!! danger "Change Default Credentials Immediately"
    The default SSH credentials are `witfooadmin` / `F00theN0ise!`. Change these immediately after first login. See [First Login](first-login.md) for details.

!!! note "Red Hat Enterprise Linux"
    WitFoo does not provide RHEL images. To run an appliance on RHEL in your hypervisor, install RHEL 9 or 10 yourself with your own Red Hat subscription and follow the RHEL steps in [Option C](#option-c-bare-metal).

### Option B: Cloud Marketplace

WitFoo Appliances are available on major cloud marketplaces:

1. Launch a WitFoo Appliance instance from your cloud provider's marketplace:
    - **AWS Marketplace** — Search for "WitFoo Appliance"
    - **Azure Marketplace** — Search for "WitFoo Appliance"
    - **Google Cloud Marketplace** — Search for "WitFoo Appliance"

2. Select an instance size that meets the [hardware requirements](#hardware-requirements) for your intended role.

3. Configure your security group or firewall rules. Open only the ports your node's role uses, and only from the sources that need them:
    - **22/tcp** (SSH), from your administrators' addresses only.
    - **443/tcp** (HTTPS web UI), from your administrators' networks.
    - **Conductor and Analytics AIO + Conductor nodes**, from your log sources only: **6514/tcp** (syslog over TLS, recommended), **7514/tcp** (syslog with octet counting), **5044-5045/tcp** (Beats), **514** TCP and UDP (syslog without encryption) only for sources that cannot send syslog over TLS, and **2055/udp** (NetFlow and IPFIX) only if you turn that listener on in the Conductor UI. See [Signal Server](../conductor/signal-server.md#choosing-a-syslog-port).
    - **Analytics and Reporter nodes that receive from Conductors on other hosts**: **8443/tcp** (artifact ingestion over TLS), from those Conductors only.
    - **Analytics Data nodes**: **9042/tcp** (Cassandra), from the other Analytics nodes in your cluster only.

4. Marketplace images ship with no default password and with password SSH logins off. Log in with an SSH key:
    - **AWS:** log in as `witfooadmin` with the key pair you chose at launch.
    - **Azure:** log in as the admin user you named when you deployed the VM, with its SSH key. If the deployment chose a password instead, Azure turns password logins on, so use an SSH key.
    - **Google Cloud:** log in with an SSH key from the instance or project metadata, or with OS Login.

!!! tip "Backups on AWS"
    On AWS, back up the appliance with EBS snapshots or an AWS Backup plan, and take a snapshot before each update. See [AWS Backup and Restore](../deployment/aws-backup-restore.md).

!!! tip "Cloud Instance Sizing"
    An Analytics AIO + Conductor node needs at least 6 vCPUs and 28 GB RAM; an Analytics AIO node needs at least 4 vCPUs and 20 GB RAM. For production workloads, 16 vCPUs and 32 GB RAM with 1 TB disk is recommended.

### Option C: Bare Metal

Install the WitFoo Appliance on a physical server, or on a VM or cloud instance you installed yourself, using the provided install scripts. The scripts install Docker CE and the WitFoo Agent; the operating system's users and SSH settings stay as you set them, so there is no default WitFoo password.

!!! tip "Catalyst Cloud"
    In Catalyst Cloud, launch an instance from Catalyst's `ubuntu-24.04-x86_64` image and run the Ubuntu script below. See [Catalyst Cloud](../deployment/catalyst-cloud.md) for sizing, storage, security groups and scaling.

**Ubuntu 24:**

1. Start with a fresh Ubuntu 24 server installation.

2. Download and run the install script:

    ```bash
    curl -fsSL https://raw.githubusercontent.com/witfoo/witfoo-appliances/main/ubuntu-install.sh -o ubuntu-install.sh
    chmod +x ubuntu-install.sh
    sudo ./ubuntu-install.sh
    ```

3. The script installs Docker CE and its dependencies, then installs the WitFoo Agent (WFA).

**RHEL 9 or 10:**

WitFoo does not provide RHEL images: you supply the RHEL 9 or 10 system and its Red Hat subscription. Rebuilds such as Rocky Linux, AlmaLinux and Oracle Linux are not supported. The full guide, with a kickstart partitioning example, is [Install on RHEL 9 or 10](https://github.com/witfoo/witfoo-appliances/blob/main/RHEL_INSTALL.md).

1. Install RHEL 9 or 10 (x86_64, Minimal Install or Server) with the [partition layout](https://github.com/witfoo/witfoo-appliances#disk-partition-layout): `/docker`, `/var/log`, `/var/log/audit`, `/cassandra_commit` and `/data` each on their own volume. Log in with the admin account you created when you installed RHEL: the script creates no user and sets no WitFoo password.

2. Make sure the system can install packages from the BaseOS and AppStream repositories. With your own Red Hat subscription, register it; on a cloud provider's pay-as-you-go RHEL image, the provider's repositories are already enabled. Then check that both repositories are listed:

    ```bash
    sudo subscription-manager register   # not on a pay-as-you-go cloud image
    sudo dnf repolist
    ```

3. Download the install script and check the system. `--check-only` checks the operating system, the repositories, internet access, CPU, memory, disk and partition layout against the role you name, and changes nothing:

    ```bash
    curl -fsSL https://raw.githubusercontent.com/witfoo/witfoo-appliances/main/rhel-install.sh -o rhel-install.sh
    chmod +x rhel-install.sh
    sudo ./rhel-install.sh --check-only --role aio-conductor
    ```

    The roles are `aio-conductor`, `aio`, `processing`, `data`, `conductor` and `console`. Fix anything reported as `FAILED`.

4. Run the install with the same role:

    ```bash
    sudo ./rhel-install.sh --role aio-conductor
    ```

    The script updates the system, replaces podman with Docker CE (it asks first if podman has containers or images), checks Docker's and WitFoo's package signing keys against their published fingerprints, keeps Docker's data in `/docker` (labelled for SELinux, which stays enforcing) and installs the WitFoo Agent. It never turns firewalld on; if firewalld is running, it keeps SSH allowed and opens the ports the role serves. The WitFoo Agent opens further ports itself when it starts, so to limit which systems can reach the appliance, use a network firewall or your cloud provider's security group. Every run is logged to `/var/log/witfoo-install.log`. Run `sudo ./rhel-install.sh --help` for every option.

## Step 2: Configure the Appliance

Once the appliance is deployed, run the interactive configuration wizard to select a role and configure services:

```bash
sudo wfa configure
```

The wizard walks you through licensing, product and role selection, networking, certificates, the administrator account, and optional features. Your organization is taken from the license. It generates the configuration file at `/witfoo/configs/node.json`.

For a detailed walkthrough of every prompt and option, see [WFA Configure Wizard](wfa-configure.md).

## Step 3: Access the Web UI

After configuration completes, the WFA daemon starts all services for your selected role. For Analytics nodes:

1. Open a web browser and navigate to:

    ```text
    https://<appliance-ip>
    ```

2. Log in with the web UI administrator account:
    - **Email:** `admin@witfoo.com`
    - **Password:** `F00theN0ise!`, the shipped default, unless WFA has already applied the password from the wizard's Admin Account step (below)

3. Complete the onboarding wizard to configure your organization, users, and integrations.

See [First Login](first-login.md) for detailed instructions on the onboarding process.

!!! danger "Change Default Passwords"
    Change the web UI default password immediately after first login. If you logged in over SSH with the published default password (the downloadable VM images), change that password too; cloud marketplace images have no SSH password. See [First Login](first-login.md) for instructions.

!!! info "WFA 2.5.1 and later may set the administrator password"
    On the first start of WFA 2.5.1 or later, if `admin@witfoo.com` still has the shipped default password and the password file from the wizard's **Admin Account** step is still on the node, WFA applies that password to the account. If you cannot sign in, run `sudo wfa user-reset` on the node. See [WFA Configure Wizard](wfa-configure.md).

## Verifying the Installation

After completing configuration, verify that services are running:

```bash
sudo wfa analytics status
```

This command lists the services the role runs. To see their state, run `sudo wfa status` and `sudo docker ps`. All services should be running within a few minutes of configuration completing.

!!! tip "Cassandra Startup Time"
    The Cassandra database may take 2–5 minutes to fully initialize on first boot. Other services will wait for Cassandra before becoming available.

## Next Steps

- [Choose a deployment role](deployment-roles.md) if you haven't already
- [Walk through the configure wizard](wfa-configure.md) in detail
- [Complete first login and onboarding](first-login.md)
- [Understand the architecture](architecture.md)
- [Upgrade an existing deployment to 1.2.2](../reference/upgrade-1.2.2.md) (from 1.2.0, see also [Upgrading to 1.2.1](../reference/upgrade-1.2.1.md))
- [Upgrade an existing deployment to 1.2.1](../reference/upgrade-1.2.1.md) (from 1.1.x, see also [Upgrading to 1.2.0](../reference/upgrade-1.2.0.md))

---

!!! note "For Developers"
    This guide covers production deployment via WitFoo Appliances. If you are a developer working on WitFoo Analytics itself, see the **Deployment** section of the documentation for Docker Compose development workflows.
