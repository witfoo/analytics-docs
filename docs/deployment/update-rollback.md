# Updating and Rolling Back an Appliance

This page is a runbook for updating a WitFoo Appliance and for rolling it back if the update goes wrong. In short: take a snapshot of the appliance, run the update, check the appliance, and if it is not healthy, restore the snapshot.

**A snapshot is the only rollback, and unless the appliance is in offline mode, it does not roll back the images on its own.** WFA has no command that returns an appliance to its earlier images or its earlier WFA version: see [`wfa update rollback` does not restore](#wfa-update-rollback-does-not-restore). Restoring a snapshot returns the appliance's data, configuration and WFA package, but unless the appliance is in offline mode, it takes its release channel's newest images again when it starts: see [After a restore, the appliance takes the newest images again](#after-a-restore-the-appliance-takes-the-newest-images-again). To roll back from new images and stay rolled back, contact WitFoo support before you restore.

Read the upgrade page for the release you are moving to before you start. It lists the steps to take before and after the upgrade: [Upgrading to 1.2.2](../reference/upgrade-1.2.2.md), and, from 1.2.0, also [Upgrading to 1.2.1](../reference/upgrade-1.2.1.md); from 1.1.x, also [Upgrading to 1.2.0](../reference/upgrade-1.2.0.md).

## How an appliance receives updates

An appliance receives two kinds of update:

- **Container images.** The appliance runs the WitFoo images for its release channel, the `branch` setting in `/witfoo/configs/node.json`. Unless the appliance is in offline mode (`offline_mode` in `node.json`), WFA pulls the channel's newest images each time it starts, and after that checks the registry for newer images about once a minute; when WitFoo publishes new images to the channel, WFA pulls them and recreates the containers that use them. This happens whatever the auto-update setting is.
- **The WFA package.** With auto-update on (the default in `wfa configure`), the appliance checks for package updates every hour and installs a new WFA release on its own. With auto-update off, you install it yourself (see [Run the update](#2-run-the-update)).

Because image updates arrive on their own, a snapshot taken just before you run an update does not always come before a new image. Keep a scheduled backup as well, so that you always have a recent restore point. On AWS, see [AWS Backup and Restore](aws-backup-restore.md#recommended-an-aws-backup-plan).

!!! note "Clusters"
    This page covers one appliance. If the appliance is one node of an Analytics cluster (Processing and Data Nodes), contact WitFoo support before you roll back: restoring one node's snapshot returns only that node to the moment of its snapshot.

## 1. Take a snapshot

Snapshot **every disk** the appliance uses. An appliance can keep its data on more than one volume, for example `/data`, `/docker` and `/cassandra_commit`; a snapshot of the operating-system disk alone is not a complete backup.

For the most consistent copy, stop the appliance's services and flush pending writes to disk first:

```bash
sudo wfa stop
sync
```

Take the snapshot the way your platform does it:

| Platform | How |
| --- | --- |
| AWS | An EBS snapshot of the appliance's volume. See [AWS Backup and Restore](aws-backup-restore.md#before-an-update-or-a-change-an-on-demand-snapshot) |
| Catalyst Cloud | A volume snapshot or backup (**Volumes > Snapshots**, or **Backups**). See [Catalyst Cloud](catalyst-cloud.md#availability-and-backups) |
| VMware, Hyper-V, QEMU/KVM and other hypervisors | A VM snapshot (a checkpoint in Hyper-V) that covers every virtual disk of the VM. A snapshot of the disks is enough; the VM's memory is not needed while the services are stopped |
| Other clouds | A snapshot of every disk attached to the instance, with your provider's tools |
| Bare metal | A full disk image or backup of every disk, with your own backup tool. Take it while the services are stopped |

Start the services again once the snapshot is taken:

```bash
sudo wfa start
```

Write down what the appliance runs now, so you can tell after the update what changed:

```bash
sudo wfa version
sudo docker ps -q | xargs sudo docker inspect --format '{{.Name}} {{.Image}}'
```

The second command lists each container with the ID of the image it runs. Record the IDs, not the image names: a new image arrives under the same name and tag as the one it replaces, so only the ID changes.

!!! warning "Treat snapshots as sensitive"
    A snapshot holds the appliance's configuration, including the keys and credentials it uses, and the security data it has collected. Keep it where only the people who restore appliances can reach it.

## 2. Run the update

Use one of these supported ways. A WFA update and a reboot both stop and start the appliance's containers, so ingestion pauses while they restart, and unless the appliance is in offline mode the containers start on the channel's newest images. Plan the update for a quiet period.

### Update WFA

On Ubuntu, install the `wfa` and `wfa-helper` packages together, so that both run the same release:

```bash
sudo apt update
sudo apt install wfa wfa-helper
```

On RHEL:

```bash
sudo dnf upgrade wfa
```

The package update restarts the WFA service if it is running.

### Update the operating system and reboot

`wfa reboot` stops the WFA services, runs system package updates (`apt update` and `apt upgrade -y` on Ubuntu, `dnf upgrade -y` on RHEL), and reboots. The reboot runs even if the package update fails.

```bash
sudo wfa reboot
```

### New container images

You do not run anything to take new images: the appliance takes them from its release channel as described in [How an appliance receives updates](#how-an-appliance-receives-updates). To take them at once, run:

```bash
sudo wfa restart
```

When WFA starts, it pulls the channel's newest images and recreates every container on them. The restart stops and starts every container. In offline mode it pulls nothing.

`sudo wfa images --pull` (WFA 2.5.7 and later) only downloads the images. The running containers keep their current images until WFA next starts, and the once-a-minute check does not recreate them, because the images it would pull are already there. Follow it with `sudo wfa restart`.

### Air-gapped appliances

Contact WitFoo support before you update an appliance that has no access to the registry.

Current WFA releases cannot apply an offline update package (`wfa update apply`) as they are shipped. `wfa update apply` checks a package's signature before it changes anything, and current WFA releases ship without the WitFoo key that it checks the signature against, so it refuses the package.

To bring new images to an appliance in offline mode, save them on a connected appliance of the same role and release channel and load them on the air-gapped one, as described under [`wfa images`](../conductor/wfa-cli.md#wfa-images) in the WFA CLI Reference. Load them with `sudo wfa images --load`, then run `sudo wfa restart`, so that the containers start on the loaded images. On a node that was commissioned while connected and has no route to `licensing.witfoo.com`, the restart also restarts the incident engine, whose license-gated features then answer 403 until its next successful license check (see [Air-Gap and Offline Mode](air-gap.md#commissioning-an-appliance)).

The optional virus scanner image (`clamav/clamav:1.4`) is not mirrored through WitFoo's registry. On an appliance in offline mode, WFA does not pull it: it looks for it, like every image of the node's role, in the local Docker image store. In WFA 2.5.12 it does not load a missing image from the archive by itself at start: run `sudo wfa images --load` first, which loads `/witfoo/images/<role>-images.tar`, the archive that `wfa images --save` writes on a connected appliance of the same role. If an image is still missing, the node does not start until every image is present: WFA logs a warning for each missing image, `sudo wfa images --list` shows which are missing, and `sudo wfa images --load` reports any image still missing after the load. The scanner container downloads its virus signatures itself, from `database.clamav.net`, and offline mode does not stop that download.

Offline mode is read only by WFA's node agent. It does not stop the Analytics and Console services from calling out when the appliance has a route. See [Air-Gap and Offline Mode](air-gap.md#what-offline-mode-does-not-cover).

## 3. Check the appliance

Connect to the appliance and run:

```bash
sudo wfa version
sudo wfa status
sudo docker ps --format '{{.Names}} {{.Status}}'
sudo docker ps -q | xargs sudo docker inspect --format '{{.Name}} {{.Image}}'
```

- `wfa version` shows the WFA version you expect.
- `wfa status` shows **Service Status** `running`, and few or no errors on its **Errors since service start** line.
- All WitFoo containers show **Up**, and those with health checks show **healthy**, within about five minutes of the update. On the first start after an upgrade the database can take longer.

Then sign in to the web interface and check that:

- you can sign in, and your settings and data are there (see [First Login](../getting-started/first-login.md));
- the **Health** page shows no new problems (see [Health](../user-guide/health/index.md));
- new signals are arriving from your log sources.

Compare the image IDs with the ones you wrote down in step 1. A container whose ID differs now runs a new image.

Finally, take the steps that Upgrading to 1.2.2 lists under [After you upgrade](../reference/upgrade-1.2.2.md#after-you-upgrade) (and, from 1.2.0, those in [Upgrading to 1.2.1](../reference/upgrade-1.2.1.md#after-you-upgrade)). If you upgraded from 1.1.x, also take the steps in [Upgrading to 1.2.0](../reference/upgrade-1.2.0.md) that apply to your appliance, such as running `sudo wfa restart` once the images are 1.2.0.

If the appliance is not healthy after 15 minutes, decide whether to roll back. If you are not sure, open a ticket from the [WitFoo help center](https://witfoo.zendesk.com/hc/en-us/requests/new) or email <support@witfoo.com> before you restore anything, and include the output of `sudo wfa status`.

## 4. Roll back: restore the snapshot

Restore the snapshot you took in step 1:

- **AWS:** replace the root volume with the snapshot. See [Restore the appliance](aws-backup-restore.md#restore-the-appliance).
- **Hypervisors:** revert the VM to its snapshot (apply the checkpoint in Hyper-V).
- **Other clouds and bare metal:** restore every disk from the snapshot or image with the same tool you took it with.

A restore returns the appliance's data, its configuration and its WFA package to the moment of the snapshot. Unless the appliance is in offline mode, it does not keep the container images it had then: see the next section. Anything the appliance received after that moment is not in the restored appliance unless your sources send it again.

Then check the restored appliance as in [step 3](#3-check-the-appliance).

Keep the snapshot until you are sure the update is good. On a hypervisor, delete the VM snapshot afterwards: a snapshot that is kept grows as the disk changes.

### After a restore, the appliance takes the newest images again

The restored appliance still follows its release channel. Unless it is in offline mode, WFA pulls the channel's newest images each time it starts, so the restored appliance runs them within minutes of starting, on the restored data. If you are rolling back from images the channel still serves, for example from 1.2.1 to 1.2.0 on a channel that now serves 1.2.1, the restored appliance takes those images again and the upgrade runs again on the restored data. A restore alone does not keep an appliance on its earlier images. To roll back and stay rolled back, contact WitFoo support **before** you restore.

The newer WFA package can come back too:

- With auto-update on, the appliance installs the newer WFA package again at its next hourly check. To keep the earlier WFA package, set `"auto_update": false` in `/witfoo/configs/node.json` as root and run `sudo wfa restart`. Turn auto-update back on the same way when you are ready to update again.
- Turning auto-update off stops only that hourly check. `sudo wfa reboot` runs the system package updates before it reboots, and they install the newer WFA package as well, as does an `apt upgrade` or `dnf upgrade` you run yourself. Ask WitFoo support before you run any of them on an appliance you have rolled back.

## `wfa update rollback` does not restore

`sudo wfa update rollback` does **not** roll an appliance back in current WFA releases. It applies only to offline update packages, and it never restores the earlier images or reinstalls the earlier WFA package. When an offline package was applied before and its earlier image versions were recorded at that time, it reports that they are recorded but that automated image restore is not yet implemented. Otherwise it reports that there is no applied update to roll back, or no recorded image versions to restore. Either way it exits with an error.

Restore the snapshot instead, as in [step 4](#4-roll-back-restore-the-snapshot).

## Related pages

- [Upgrading to 1.2.1](../reference/upgrade-1.2.1.md) -- Steps before and after the upgrade, and rollback notes
- [Upgrading to 1.2.0](../reference/upgrade-1.2.0.md) -- Steps for upgrading from 1.1.x
- [AWS Backup and Restore](aws-backup-restore.md) -- EBS snapshots and AWS Backup plans
- [WFA Deployment](wfa.md) -- The current WFA release and what it changes
- [WFA CLI Reference](../conductor/wfa-cli.md) -- The `wfa` commands as of WFA 2.5.7 (it does not cover `wfa update`)
