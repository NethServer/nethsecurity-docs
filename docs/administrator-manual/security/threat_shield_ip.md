---
title: "Threat shield IP"
sidebar_position: 2
---

# Threat shield IP {#threat_shield_ip-section}

NethSecurity is equipped with various tools and integrations useful for countering threats coming from the internet. One of these tools is Threat Shield IP, which blocks any traffic coming from compromised IP addresses or destined to them as well as any requests addressed to hostnames that could be malicious.

The service can load community-maintained blocklists or can rely on high-quality blocklists very frequently updated and maintained by [Nethesis](https://www.nethesis.it) and [Yoroi](https://yoroi.company) a leading company focused on CyberSecurity and member of [Cyber Threat Alliance](https://www.cyberthreatalliance.org). Yoroi blacklists ensure great effectiveness and high confidence, minimizing the possibility of false positives.

Please note that to access the Nethesis and Yoroi blocklists, the machine must have a valid extra entitlement for this service.

## Configuration

The service is disabled by default, to enable it navigate to the `Threat shield IP` page under the `Security` section. Access the `Settings` tab and activate the `Status` switch.

When the service is enabled, the `Blocklist feeds` tab will display all available blocklists. You can enable or disable each blocklist by using the switch on the right side of the list. Enabled blocklists will be automatically updated at regular intervals. NethSecurity 8 allows the use of Community and Enterprise blocklists.

### Community blocklists

Community blocklists are sourced from community contributors and cover various areas: Ads blocking, Malware blocking, Spam blocking, Tracker blocking, and so on. NethSecurity makes them available as they are.

Community lists do not provide a standardized \"Confidence\" metric, therefore the UI shows their confidence as \"Unknown\". As a practical heuristic, when the list name contains a severity or trust indicator (e.g. \"lvl 1\", \"level 1\"), it generally denotes the lowest false positive rate and the highest confidence; conversely, higher indicated levels (e.g. \"lvl 2\", \"lvl 3\", \"lvl 4\") typically imply lower confidence and a higher risk of aggressive or incorrect entries. However, naming conventions vary and not all community providers include such indicators, so always review a community list\'s contents and purpose before enabling it in production. The type of usage license may vary depending on the provider, so if the use is not personal, you may need to inquire with the provider.

**Community lists maintenance**

Each blocklist is maintained by its specific provider. NethSecurity already includes the URLs for downloading the feeds, which are valid at the time of the release. However, because these URLs are hard-coded, if the provider changes them, some blocklists may no longer be downloadable.

### Enterprise blocklists

:::note

Subscription required

This feature is available only if the firewall has a valid [Community or Enterprise subscription](../system/subscription.md).

:::

Enterprise blocklists are specifically focused on security and offer several advantages over community-maintained blocklists:

1.  **Quality and accuracy**: Enterprise blocklists, such as the ones provided by Nethesis and Yoroi, are curated and maintained by reputable cybersecurity companies. These companies have dedicated teams that continuously monitor and update the blocklists to ensure they are accurate and effective in blocking malicious traffic. This results in a higher level of quality and accuracy compared to community-maintained blocklists, which may not receive the same level of attention and updates.
2.  **Timeliness**: Enterprise blocklists are frequently updated to include the latest threats and malicious IP addresses. Cybersecurity companies like Nethesis and Yoroi actively track emerging threats and promptly add them to their blocklists. This ensures that your system is protected against the most recent and evolving threats.
3.  **Reduced false positives**: False positives occur when legitimate traffic is mistakenly blocked. Enterprise blocklists are designed to minimize false positives by carefully curating and verifying the listed IP addresses and hostnames. The companies behind Enterprise blocklists have robust processes in place to ensure that only malicious entities are included in the blocklists. This reduces the chances of legitimate traffic being blocked, minimizing disruptions to your network or services.
4.  **Enterprise support**: Enterprise blocklists often come with additional support and services tailored for enterprise environments. This includes access to technical support, documentation, and integration assistance. If any issues or questions arise while using the Enterprise blocklists, you can rely on the support provided by the cybersecurity companies to help you address them effectively.

### Direction

Each blocklist feed acts on a specific traffic direction:

- **Inbound**: the feed blocks connections coming from the internet, both those destined to the firewall itself and those routed towards hosts in the local networks. Most security feeds, which list known malicious or compromised addresses, work in this direction.
- **Outbound**: the feed blocks connections originated by the local networks and directed to the internet. This direction is typically used by feeds that prevent local clients from reaching a specific category of remote hosts, rather than protecting the perimeter from external attackers.
- **Inbound and outbound**: the feed is applied in both directions.

Traffic exchanged between local networks is never inspected, regardless of the feed direction: only traffic crossing the firewall towards or from the internet is matched.

### Ports

Some feeds do not apply to every kind of traffic, but only to specific protocols and destination ports, when no restriction is shown, the feed is matched against any traffic.

This is common for feeds that target a single service. For example, a feed listing public DNS resolvers is matched only on TCP and UDP ports 53 and 853, while a feed listing DNS-over-HTTPS servers is matched only on TCP and UDP ports 80 and 443. In both cases a listed address remains reachable on any other port: the purpose is to prevent clients from bypassing the
resolver configured on the firewall, not to block the host entirely.

Keep this in mind when a feed does not seem to produce the expected effect: a listed address that is still reachable may simply be contacted on a port outside the feed scope.

### Confidence

Enterprise blocklists include a \"Confidence\" score which is shown in the UI. The score is expressed as a value from 1 to 10 and represents the provider\'s assessment of the list quality: higher values indicate higher confidence and a lower likelihood of false positives. This \"Confidence\" metric is available only for Enterprise lists; Community lists are presented \"as is\" and display \"Unknown\" for confidence.

Yoroi and Nethesis blocklists are Enterprise blocklists. These lists will be listed only if the machine has a valid [Enterprise or Community subscription](../system/subscription.md) and a valid entitlement for the Threat Shield IP service.

### Nethesis community blocklist {#nethesis_community-section}

Attackers usually target many firewalls at once. NethSecurity and NethServer systems with a subscription share the IP addresses of the attackers they block, so every other system can block them before being targeted.

It works this way:

- When Threat Shield IP blocks an IP address with the [brute force protection](#brute_force-section), the firewall sends that address to Nethesis. Only public addresses are sent. The firewall sends them every 5 minutes.
- When enough systems report the same address, Nethesis adds it to the `Nethesis community - Level 2` blocklist. This feature is also known as Collective Defense.
- Firewalls with the Threat Shield add-on can enable this blocklist from the `Blocklist feeds` tab, like the other Enterprise blocklists. It is disabled by default.

Registered firewalls also apply the Nethesis global allowlist. The addresses in this list, such as the Nethesis subscription servers, are never blocked.

What happens depends on the subscription:

| Firewall | Sends blocked addresses | Nethesis global allowlist | `Nethesis community - Level 2` blocklist |
|---|---|---|---|
| Not registered | No | No | Not available |
| Registered | Yes | Yes | Not available |
| Registered with the Threat Shield add-on | Yes | Yes | Available, disabled by default |

No configuration is needed. Reporting starts when you register the firewall and stops when you unregister it. A firewall that is not registered sends nothing.

#### Stop sending blocked addresses {#nethesis_community_push-section}

Sending blocked addresses to Nethesis is enabled by default for registered firewalls. To turn it off, run these commands in a root shell of the firewall:

```
uci set banip.global.ban_blockhook=/bin/true
uci commit banip
/etc/init.d/banip restart
```

This setting is available only from the command line. The Enterprise blocklists, including `Nethesis community - Level 2`, and the Nethesis global allowlist keep working.

To send blocked addresses again, remove the setting and restart the service:

```
uci delete banip.global.ban_blockhook
uci commit banip
ts-ip
/etc/init.d/banip restart
```

### Logging

The Threat Shield IP feature includes advanced logging capabilities to monitor and track potential threats. The logging section allows you to configure which types of blocked packets are logged:

1. **Log packets blocked in pre-routing chain**: when enabled, this option logs packets that are blocked in the pre-routing chain, where traffic is processed before routing decisions are made.
2. **Log blocked inbound packets (from the Internet)**: when enabled, this option logs blocked packets arriving from the WAN interface, both those destined to the firewall itself (WAN input) and those routed towards internal hosts (WAN forward). This includes traffic directed to the firewall itself as well as traffic targeting exposed internal services, typically through port forwarding. Please note that enabling this option may generate a large number of log entries, especially when the firewall is exposed to heavy or potentially malicious traffic.
3. **Log blocked outbound packets (from local networks)**: when enabled, this option logs blocked packets originating from local networks and routed through the firewall towards the Internet (LAN forward).

These logging options provide granular control over which blocked packets are recorded, allowing to expose metrics inside the [real-time monitoring](../monitoring/monitoring.md#real_time_monitoring-section) and [historical monitoring](../monitoring/monitoring.md#historical_monitoring-section) sections.

### Local allowlist {#local_allowlist-section}

Sometimes it may be necessary to allow access to certain IP addresses, to do this you can use the `Local allowlist` tab. Use the **Add address** button to add a new address to the list. The address can be a valid IPv4/IPv6 address with optional CIDR notation, a MAC address, or a fully qualified hostname (FQDN).

For example, the address can be:

- IPv4 address: 192.168.0.1
- IPv6 address: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
- IPv4 address with CIDR notation: 192.168.0.0/24
- MAC address: 00:0a:95:9d:68:16
- Fully qualified hostname: example.com

A comment can be associated with each address to facilitate management.

You can add a comment to provide additional information about the address, such as its purpose or owner. This can help in organizing and managing the allowlist effectively.

### Local blocklist {#local_blocklist_ip-section}

Threat Shield IP includes a local blocklist functionality, which allows you to manually specify addresses that should always be blocked. This provides an additional layer of customization to your security setup.

To access and customize the blocklist, navigate to the `Local blocklist` tab in the Threat Shield IP interface. Use the **Add address** button to include new entries. Each entry is composed by an address and a description. Valid syntax for the address is the same as for the [Local allowlist](#local_allowlist-section).

When adding addresses to the local blocklist, ensure you enter them correctly to avoid accidentally blocking legitimate traffic. It\'s also a good practice to include a descriptive comment for each entry to help with future management and auditing of your blocklist.

## Geoblocking {#geoblocking-section}

The `Geoblocking` tab allows you to block network traffic based on the geographic origin of the IP addresses, relying on country-based IP feeds. This is useful to keep out traffic coming from countries you never expect to interact with.

The feature is disabled by default. To enable it, open the `Geoblocking` tab and turn on the `Geo IP Blocking` switch. Threat Shield IP must be enabled for geoblocking to work.

Countries are organized into regions (Africa, Americas, Asia, Europe, Oceania and Others), each shown as a card reporting the number of currently blocked countries. Selecting a region displays the list of its countries, where you can:

- block or allow individual countries using their checkbox;
- use the **Block all** and **Allow all** buttons to act on the whole region at once;
- filter the list by country name or by status (blocked / not blocked).

Click **Save** to apply the configuration.

Geoblocking applies to all ports and protocols: it is not possible to limit it to a single port or to a specific port forward, and you cannot use it to allow only some countries on a service. To restrict who can reach a port forward, use the `Restrict access to` field of the [port forward](../firewall/port_forward.md), which accepts IP addresses, CIDR blocks and objects.

:::warning

Avoid blocking the regions where your own users are located, otherwise legitimate traffic may be dropped.

:::

### Blocking direction

By default, geoblocking only blocks **incoming** connections, i.e. traffic initiated from the selected countries towards your firewall and networks. Outgoing connections (traffic initiated by your local clients towards hosts in the selected countries) are still allowed.

If you also want to block **outgoing** connections to the selected countries, add the `country` feed to the `ban_feedinout` property, which applies the feed to the LAN-forward chain. From the command line:

```bash
uci add_list banip.global.ban_feedinout='country'
uci commit banip
/etc/init.d/banip restart
```

## Block brute force attacks {#brute_force-section}

Starting from NethSecurity 8.9.0, brute force protection is based on [fail2ban](https://github.com/fail2ban/fail2ban). When Threat Shield IP is enabled, fail2ban reads the system log and bans the addresses that fail to authenticate too many times. Each protected service has its own jail, with its own threshold.

To configure it, open the `Settings` tab of the `Threat shield IP` page and go to the `Block brute force attacks` section:

- `Block brute force attacks`: the switch that enables or disables the protection.
- `Ban time`: how long an address stays banned. The default is 30 minutes.
- `Protected services`: the services to protect. Each one matches a jail, and you can enable only the ones you need.

| Protected service | Jail | Detects | Bans after |
|---|---|---|---|
| `SSH brute force` | `ns-ssh` | SSH login failures and disconnections before login | 3 attempts in 10 minutes |
| `Web UI brute force` | `ns-webui` | Web interface and API login failures | 8 attempts in 1 hour |
| `OpenVPN brute force` | `ns-openvpn` | OpenVPN Road Warrior authentication and TLS handshake failures | 6 attempts in 10 minutes |
| `Reverse proxy login failures` | `ns-proxy-auth` | Reverse proxy 403 responses and Basic authentication 401 responses | 6 attempts in 10 minutes |
| `Web scan` | `ns-proxy-scan` | Reverse proxy and web interface 404 responses, static files excluded | 20 attempts in 2 minutes |

A ban drops all traffic from that address, including replies to connections opened by the firewall or by local hosts. Bans are lost on reboot and survive firewall reloads.

These addresses are never banned:

- the loopback interface
- the static networks of the non-WAN interfaces, so login attempts from your local networks are never blocked
- the firewall's own addresses
- the addresses in the [local allowlist](#local_allowlist-section) and in the allowlist feeds

Adding an address that is already banned to the local allowlist unbans it. The ban can return if you remove the address from the allowlist before the ban expires.

To check the jails and the banned addresses, run these commands in a root shell of the firewall:

```
fail2ban-client status
fail2ban-client status ns-webui
nft list table inet f2b-table
```

To unban an address:

```
fail2ban-client unban IP_ADDRESS
```

fail2ban logs bans, unbans and errors in `/var/log/messages`, not every failed attempt.

### NethSecurity 8.8 and older

On NethSecurity 8.8 and older, the settings and commands below apply.

When Threat Shield IP is enabled, the system automatically starts checking for brute force attack attempts on firewall services. By default, the monitored services include SSH access and the login to NethSecurity UI. The system detects login attempts and automatically blocks IPs that have failed to enter the correct credentials.

To enable or disable the brute force protection, navigate to the `Block brute force attacks` section in the Threat Shield IP interface, under the `Settings` tab and use the switch to activate or deactivate the feature.

Brute force protection relies on the same enforcement chains used by the blocklist feeds, which only inspect traffic crossing the firewall from or towards the internet. Login attempts originated from a local network are detected and the source address is added to the blocklist, but the address is not actually blocked, since no rule inspects traffic sent from a local network to the firewall itself.

The feature can be customized by adjusting the following settings:

- `Ban after N failed accesses`: this setting determines the number of failed login attempts allowed before an IP address is banned. The default value is typically 3, but can be adjusted as needed. A lower value increases security but may also increase the risk of false positives, like blocking legitimate users who mistype their credentials.

- `Patterns to detect attacks`: this field allows you to specify patterns that the system uses to identify potential brute force attacks. Common patterns include:

  - *Exit before auth from*: detects bad authentication attempts to SSH service
  - *authentication failed for user*: identifies failed authentication attempts to NethSecurity web interface
  - *TLS Auth Error*, *TLS handshake failed*, *AUTH_FAILED*: detects failed authentication attempts to OpenVPN service

  You can add additional patterns using the **Add pattern** button to customize the detection mechanism. Each pattern can be a valid *grep* regular expression.

- `Ban time`: this setting determines the duration for which an IP address remains banned after exceeding the allowed number of failed attempts. The default is often set to 30 minutes, but can be adjusted based on your security requirements.

You can perform further actions using the command line; these are the supported commands:

- View all IP addresses currently on the blocklist: `/etc/init.d/banip survey blocklistv4`
- Look up a specific IP in the blocklist: `/etc/init.d/banip search IP_ADDRESS`
- Unban an IP address: `nft delete element inet banIP blocklistv4 { IP_ADDRESS }`

Bear in mind that you need to specify the correct blocklist in commands when prompted (`blocklistv4` for IPv4, `blocklistv6` for IPv6).

### Block DoS

Threat Shield IP also includes protection against various types of Denial of Service (DoS) attacks. DoS protection limits excessive traffic of specific protocols, blocking that kind of traffic until the situation normalizes. It monitors all incoming WAN traffic to detect and block WAN-based DoS attacks.

- `Block ICMP DoS`: when enabled, this option protects against DoS attacks using the Internet Control Message Protocol (ICMP). The limit is set to 100 packets per second.
- `Block TCP SYN DoS`: this option, when activated, guards against TCP-based DoS attacks limiting the number of new connections per second. A packet could be considered bad if it is not part of an established connection or if it is part of a connection that has been closed. The limit is set to 10 connections per second.
- `Block UDP DoS`: Enabling this protects against User Datagram Protocol (UDP) based DoS attacks. The limit is set to 100 packets per second.
