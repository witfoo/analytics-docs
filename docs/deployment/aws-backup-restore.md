# AWS Backup and Restore

This page explains how to back up a WitFoo Appliance that runs on Amazon EC2 from the AWS Marketplace image, and how to restore it.

The appliance keeps everything on one Amazon EBS volume: the operating system, the WitFoo containers, the appliance's configuration and keys, and the data it has collected. One EBS snapshot of that volume is a complete backup. You restore the appliance by putting a snapshot back in place of the volume.

WitFoo does not hold a copy of your appliance's data. Backups are yours to schedule, keep and protect, in your own AWS account.

!!! info "What we tested"
    WitFoo tested this page in December 2026 with the AWS Marketplace image (release 1.2.1-2, WFA 2.5.10) in `us-east-1`, on one encrypted gp3 volume. See [How we tested this](#how-we-tested-this).

## Before you start

- **Encrypt the volume.** Turn on EBS encryption when you launch the appliance, or turn on EBS encryption by default for your account and Region. Snapshots of an encrypted volume are encrypted with the same key.
- **Treat snapshots as sensitive.** A snapshot holds the appliance's configuration, including the keys and credentials the appliance uses, and the security data it has collected. Do not share a snapshot outside your organization or make it public. Use IAM to limit who can copy, share or restore snapshots, and keep the KMS key policy to the people and roles that need it.
- **Know what a restore gives back.** A restore returns the appliance to the moment of the snapshot, except for its container images: unless the appliance is in offline mode, it takes its release channel's newest images again when it starts. Anything the appliance received after that moment is not in the restored appliance unless your sources send it again.

## Back up the appliance

### Recommended: an AWS Backup plan

1. In the AWS Backup console, create a backup plan. For example, take daily backups and keep them for 35 days. Match the retention to your own policy.
2. Assign the appliance's EC2 instance, or its EBS volume, to the plan, by resource ID or by a tag such as `backup=witfoo`.
3. Store the backups in a vault whose access policy matches how sensitive the data is. To protect backups against deletion, consider AWS Backup Vault Lock and a copy to a second Region or account.

Amazon Data Lifecycle Manager policies work the same way if you already use them.

Scheduled backups are taken while the appliance is running. A snapshot taken while the appliance runs is crash-consistent: it holds what a sudden power loss would leave on the disk. WitFoo restored such a snapshot, and the appliance came back healthy with its stored data. But files written in the last minute or so before the snapshot may be incomplete or empty: in WitFoo's test, two files written about 40 seconds before the snapshot came back empty.

### Before an update or a change: an on-demand snapshot

Take a snapshot before you update the appliance or change its configuration, so you can restore it if the update or the change goes wrong. A restore does not keep the appliance on its earlier images; for the whole update and roll-back procedure, and what a restore does not roll back, see [Updating and Rolling Back an Appliance](update-rollback.md). For the most consistent copy, stop the appliance's services and flush pending writes to disk first:

```bash
sudo wfa stop
sync
```

If you cannot stop the services, run `sync` on its own just before the snapshot.

Then, in the EC2 console, open **Volumes**, select the appliance's volume, and choose **Actions > Create snapshot**. An EBS snapshot captures the volume as it is at the moment you create it, so you can start the services again as soon as the snapshot shows **Pending**:

```bash
sudo wfa start
```

The first snapshot of a volume copies every block in use and can take 15 to 30 minutes or more. Later snapshots copy only the blocks that changed. You can restore only from a snapshot that shows **Completed**.

## Restore the appliance

### Recommended: replace the root volume

This keeps the same instance, instance ID, private IP address, network interface, security group and any Elastic IP, so your log sources keep sending to the same address.

1. In the EC2 console, open **Snapshots** and check that the snapshot you want shows **Completed**.
2. Open **Instances**, select the appliance, and choose **Actions > Monitor and troubleshoot > Replace root volume**.
3. Choose **Restore using a snapshot** and select the snapshot. Leave the option to delete the replaced volume off until you have checked the restored appliance.
4. Choose **Create replacement task**. The instance restarts on the restored volume.
5. Check the appliance. See [Check the restored appliance](#check-the-restored-appliance).

**Replace root volume** accepts only snapshots of this instance's own root volume, taken now or earlier. To restore a snapshot onto a different instance, use one of the other ways below.

### Other ways to restore

You can also launch a new instance from an image (AMI) that you create from this instance, or from a snapshot of its root volume. [AWS documents](https://docs.aws.amazon.com/marketplace/latest/userguide/ami-getting-started.html) that such an image keeps the AWS Marketplace product code of the appliance, and that instances launched from it are billed at the product's hourly price. An image registered from a snapshot takes the snapshot's product codes ([RegisterImage](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_RegisterImage.html)).

- **Snapshot the root volume itself.** If you copy the appliance's data onto a fresh volume and build an image from that, the image does not carry the product code.
- **Check the image before you rely on it.** Run the following command. It should list a code whose type is `marketplace`:

    ```bash
    aws ec2 describe-images --image-ids <ami-id> --query 'Images[0].ProductCodes'
    ```

- **Mind the address.** A new instance has a new instance ID and a new private IP address. Move any Elastic IP to it, and point your log sources at its address if the address changed.
- **Retire the old instance.** When the new instance passes the checks below, stop or terminate the old one. While both run, both are billed.

## Check the restored appliance

Connect to the appliance and run:

```bash
sudo wfa status
sudo docker ps --format '{{.Names}} {{.Status}}'
```

All WitFoo containers should show **Up**, and those with health checks should show **healthy**, within about five minutes of the restart. Then sign in to the web interface and check that your data and settings are there. See [First Login](../getting-started/first-login.md).

If anything is not healthy after 15 minutes, open a ticket from the [WitFoo help center](https://witfoo.zendesk.com/hc/en-us/requests/new) or email <support@witfoo.com>. Include the output of `sudo wfa status`.

## Test your restores

A backup you have never restored is a hope, not a backup. At least once a year, and after any large change, restore a recent snapshot onto a test copy of the appliance. Record the date and the result.

## How we tested this

In December 2026 WitFoo launched the WitFoo Appliance from the AWS Marketplace image (release 1.2.1-2, WFA 2.5.10) on an encrypted EBS volume in `us-east-1`. We set it up as an **Analytics AIO + Conductor** node and sent it test log data. We took a snapshot while the appliance was running, changed the data, restored the snapshot with **Replace root volume**, and checked that:

- every change made after the snapshot was gone, and a file deleted after the snapshot was back;
- the appliance's stored data matched what it held at the moment of the snapshot, and its configuration file was unchanged;
- all WitFoo containers came back up and healthy about five minutes after the replacement task started, with the same instance and IP addresses.

Two small files written on the operating-system disk about 40 seconds before the snapshot came back empty, because their contents had not yet been written from memory to disk. That is why this page recommends `sync`, or stopping the services, before an on-demand snapshot.
