# Alerts

Alert rules for container metrics. You can create and save them, but in 1.2.1 they are not evaluated and no alert is sent.

!!! warning "Container alert rules do not send notifications in 1.2.1"
    Container alert rules are stored, but nothing checks container metrics against them. No alert is raised or recorded, and no email or Slack message is sent, whatever the rule's thresholds and switches. To be notified about the appliance's health, use [notification rules](#notifications-that-are-sent) instead.

## Alert Configurations

The **Health Dashboard Settings** page lists the saved alert configurations. It has no menu entry: open `/ui/admin/settings/health` in the analytics UI.

| Alert type | Fields |
| --- | --- |
| **Container Down** | Container name |
| **High CPU Usage** | Container name, threshold (%), duration (minutes) |
| **High Memory Usage** | Container name, threshold (%), duration (minutes) |
| **High Restart Count** | Container name, restart count, time window (minutes) |

Every configuration also has a name, a severity, a cooldown in minutes, an **Enabled** switch, and **Email Notifications** and **Slack Notifications** switches. These values are saved with the configuration and have no effect in 1.2.1.

To add one, click **Create Alert Configuration**, fill in the form, and click **Create Alert**. To change one, edit it and click **Update Alert**. The alert type cannot be changed after the configuration is created; to change it, delete the configuration and create a new one. Opening the Health Dashboard Settings page requires the `health:manage` permission, which is also needed to create, change or delete a configuration. Without it, you are sent to the **Access Not Permitted** page.

!!! note "Leave the Severity field unchanged"
    In 1.2.1 the form cannot save a severity that you choose. If you change the **Severity** field, the configuration is not saved and the form shows an error. Leave the field as it is. A new configuration is saved with severity Warning, although the field shows Info; an edited configuration keeps its severity.

## Notifications That Are Sent

Notification rules send email, Slack or webhook notifications for these system events once a channel and a rule are configured:

| Event | Sent when |
| --- | --- |
| **Disk Capacity Warning** | Disk capacity reaches the warning level. |
| **Disk Capacity Critical** | Disk capacity reaches the critical level. |
| **Disk Capacity Resolved** | Disk capacity returns to normal. |
| **License Expiring** | The license nears its expiry date. |
| **License Expired** | The license has expired. |
| **License Renewed** | An expired license becomes active again. |
| **Artifacts Lost Before Storage** | Artifacts were discarded before they were stored. |
| **Artifact Loss Ended** | The artifact loss is reported as ended. |
| **Artifact Loss State Unknown** | The artifact-loss state could not be read for 15 minutes in a row. |

To set them up:

1. Add an email, Slack or webhook channel, and click **Test** to check it.
2. Create a notification rule that selects the events and the channel.

!!! note "Multi-tenant appliances"
    Create rules for system events in the appliance's own organization. A system-event rule saved in another organization is never sent.

See [Notifications](../../admin-guide/settings/notifications.md) for the channel settings, each event in detail, cooldowns and known limitations.
