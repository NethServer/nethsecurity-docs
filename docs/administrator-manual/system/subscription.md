---
title: "Subscription"
sidebar_position: 1
---

# Subscription {#subscription-section}

[Nethesis](https://www.nethesis.it) offers two types of subscription services for NethSecurity, which provides additional benefits and features:

- **Community subscription**: self-service registration mostly suited for IT consultant. For more info, see the [subscription plans](https://nethsecurity.org/subscription) page.

  Community subscription portal is available at [my.nethserver.com](https://my.nethserver.com)

- **Enterprise subscription**: service reserved to Nethesis resellers, please contact the [sales department](mailto:info@nethesis.it).

  Enterprise subscription portal is available at: [my.nethesis.it](https://my.nethesis.it). See the [my.nethesis.it manual](https://nethserver.github.io/my/) for more information.

Typical benefits of the subscription service include:

- **Monitoring portals**: subscribers can access monitoring portals to manage their subscription and receive [alerts](../monitoring/monitoring.md#alert-section) for registered servers. Alert mail notifications are available only with the Enterprise subscription, see [Alert notifications](../monitoring/alert_notifications.md).
- **Enhanced DPI signatures**: firewalls with a valid subscription have access to a much larger database of [DPI signatures](../security/dpi_filter.md) (approximately 2800 applications/protocols instead of 500) that are regularly updated.
- **Enterprise Block lists**: Firewalls with a valid subscription can purchase high-quality IP and DNS blocklists. These lists are actively maintained, updated very frequently, and exhibit high effectiveness while generating a very low number of false positives, they can be used in [IP](../security/threat_shield_ip.md) and [DNS](../security/threat_shield_dns.md) block lists.
- **Automatic remote backup**: subscribers can benefit from automatic remote backups of the firewall configuration. This feature is crucial for businesses that need to ensure the safety of their data and configurations.
- **Support**: subscribers can receive priority support on stable releases. This can be crucial for businesses relying on NethSecurity for their operations. See also [Remote support](./remote_support.md).
- **Consultation and customization**: subscribers could get consultation services and assistance with customization to tailor the server\'s functionalities according to specific business requirements.

It\'s important to note that while a subscription might not be required for normal use, businesses with specific needs or those seeking additional support and features might find value in subscribing to NethSecurity offer.

## Register the system {#register_subscription-section}

To register the system, follow the below steps:

- Access the Enterprise or Community portal, add a new server and copy the token
- Access the firewall and go to the `Subscription` page
- Paste the token inside the `Authentication token` field
- Click the **Register** button

The system will automatically register to the correct Enterprise or Community portal.

Please note that the registration process requires an active internet connection.

If the registration fails, see [Registration troubleshooting](../../tutorial/registration-troubleshooting-nethsecurity-8.md).

:::note
The token of a system can be used only once. After the registration it can't be shown or generated again: the **Regenerate Secret** action of the portal is refused for a system that is already registered.
If you lost the token before using it, or you need to register another machine, add a new system in the portal.
:::

## Replace a firewall {#replace_subscription-section}

To move the subscription to a new machine, for example after a hardware failure:

1. Add a new system in the Enterprise or Community portal and copy its token.
1. Register the new firewall as described in [Register the system](#register_subscription-section).
1. Delete the old system from the portal.

A configuration backup restored on the new machine also restores the registration.

## Updates and the new my.nethesis.it {#subscription_new_my-section}

Starting from NethSecurity 8.8.0, registered systems are migrated to the new my.nethesis.it portal.
After the update, the system may appear as inactive on the old portal: this is expected, the system is active on the new one and the services are not interrupted.

For the subscription after a migration from NethServer 7, see [Migration](../migration.md).

## Remove the subscription

When the subscription expires, or at the end of a trial period, click the **Cancel registration** button.
