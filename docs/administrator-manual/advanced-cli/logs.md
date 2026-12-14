---
title: "Logs"
sidebar_position: 7
---

# Logs {#logs-section}

Logs are used for troubleshooting, operational monitoring, incident analysis, and audit reconstruction.
Depending on the installation type and available services, logs can be **stored on persistent local storage** and/or **forwarded to external systems** for centralized collection, retention, and analysis, such as:

- remote syslog server
- NethSecurity Controller
- Nethesis Cloud Log Manager

For audit, troubleshooting, and long-term retention, persistent storage or remote log forwarding is recommended.

## Log storage

NethSecurity can store logs in different ways depending on the installation type and the available storage.

### Physical appliances

On NethSecurity physical appliances, **persistent storage is configured automatically** and used to store logs.
When persistent storage is available, logs are saved on disk by Victoria Logs, see [Reading logs](#reading-logs).

### Virtual machines

On virtual machines, persistent storage must be configured explicitly.
For audit, troubleshooting, and long-term retention, it is recommended to attach and configure a dedicated virtual disk for logs.

For details about how to set and verify storage configuration, see [Storage](../system/storage.md).

### In-memory logs

If persistent storage is not configured, logs are written to a temporary in-memory directory.
This prevents potential errors on the root file system in case of failure, but it is not suitable for long-term retention.
In-memory logs are useful for short-term troubleshooting only. For audit-oriented deployments, configure persistent storage or remote log forwarding.

## Reading logs {#reading-logs}

From version 8.9.0, NethSecurity ships Victoria Logs by default, both with and without persistent storage. rsyslog forwards every log line to it on localhost port 5514, and logs are read from there. Use the **Logs** page of the web interface or the `ns-logs` command, instead of opening `/var/log/messages`.

The **Logs** page shows the latest lines and loads older ones while scrolling. Lines can be filtered by text or, enabling **LogsQL**, with a [LogsQL](https://docs.victoriametrics.com/victorialogs/logsql/) query, and the time range can be limited, for example to **Since last boot**.

`ns-logs` works like `less`, `tail` and `grep` on `/var/log/messages`. Without options it opens the last 7 days in `less`. Some examples:

    ns-logs -f                            # follow new logs, like tail -f
    ns-logs -n 100 dnsmasq                # last 100 lines containing dnsmasq
    ns-logs -i error -v DHCPACK           # lines containing error, case-insensitive, without DHCPACK
    ns-logs -a banIP -c --per 1d          # number of banIP lines per day in the last week
    ns-logs --boot -1 -p err              # errors during the previous boot
    ns-logs --since 2026-10-01 --until "2026-10-02 12:00"
    ns-logs --info                        # first and last log, line count and retention

Run `ns-logs --help` for all the options.

### Victoria Logs web interface {#victoria-logs-web-ui}

Victoria Logs also has its own web interface, on port 9428 (`/select/vmui`), accessible only from localhost. To reach it without exposing the service, use SSH port forwarding:

    ssh -L 9428:127.0.0.1:9428 root@<firewall-ip>

Then open `http://127.0.0.1:9428/select/vmui` in your browser.

## OpenVPN connection history

OpenVPN connection history is permanently saved on all systems equipped with persistent storage.
This allows administrators to review historical OpenVPN connection activity, support troubleshooting, and provide evidence during audit or incident analysis.

## Log format {#log-format}

Every log line goes through the same cleanup before being written anywhere, so `/var/log/messages`, remote syslog servers, the NethSecurity Controller, the Nethesis Cloud Log Manager and the local Victoria Logs all get the same lines:

- the hostname is always the one configured on the firewall, the output of `uci get system.@system[0].hostname`, never the name resolved through DNS
- the application name doesn't carry a version, for example banIP and adblock logs are tagged `banIP` and `adblock`
- applications that write their own level inside the message, like Telegraf, Victoria Logs and Victoria Metrics, get it as the syslog severity, and their duplicated timestamp is removed
- noisy lines, like every command sent to the OpenVPN management interface, are dropped

The severity fix is visible where the severity is sent along with the line: remote servers, Controller and Victoria Logs. Selectors like `*.info` still filter on the severity set by the application.

Custom rules added to `/etc/rsyslog.conf` receive the same cleaned logs. File and forward actions without a `template` use the same format of `/var/log/messages` and of the RFC 3164 forwarders. To use a different format, set it in the action, for example:

    action(type="omfwd" target="192.168.1.88" port="514" protocol="udp" template="RSYSLOG_TraditionalForwardFormat")

## Forwarding to a remote server

It is sufficient to configure the UCI database with the desired options, then commit the changes, and finally restart the service. Temporary logs will continue to be visible in `/var/log/messages` and will also be sent to the remote server.

Most syslog servers are configured to listen on UDP port 514 by default.

Example configuration for sending logs to the syslog server with IP 192.168.1.88 on UDP port 514. The configuration is named `clm` (custom log manager):

    uci set rsyslog.clm=forwarder
    uci set rsyslog.clm.source=*.*
    uci set rsyslog.clm.protocol=udp
    uci set rsyslog.clm.port=514
    uci set rsyslog.clm.target=192.168.1.88

Once configured, simply commit the changes with the command: :

    uci commit rsyslog

And finally, restart the service: :

    /etc/init.d/rsyslog restart

By default the forwarder sends the logs in RFC 3164 format, see [Log format](#log-format). It is possible also to configure RFC 5424 using the same syntax: :

    uci set rsyslog.clm.rfc=5424

It is possible to configure multiple forwarders by repeating the operation using a different configuration name like `clm2`.

## Forwarding to Nethesis Cloud Log Manager

:::note

Service entitlement required

You need to purchase a subscription for the CLM service from Nethesis and obtain the tenant identifier. The service is currenlty reserved to Enterprise customers. For more information, please contact Nethesis sales.

:::

The `ns-clm` package forwards syslog messages to the Nethesis Cloud Log Manager (CLM) service. It provides the `ns-clm-forwarder` daemon, which tails `/var/log/messages` and tracks its read position in `/var/run/ns-clm/last_offset`. New syslog lines are parsed, batched, and sent as JSON via HTTP POST to the CLM endpoint. The daemon polls for new lines every 10 seconds, detects log rotation automatically, and persists the offset on shutdown so it can resume after a restart.

The package is not included by default on NethSecurity 8.7.2 or earlier, but it is available in the package repository and can be manually installed.

If you are running NethSecurity 8.8, use:

    apk update
    apk add ns-clm

If you are running NethSecurity 8.7.2 or older, use:

    opkg update
    opkg install ns-clm

The UCI configuration is stored in `/etc/config/ns-clm`:

<table>
<colgroup>
<col style="width: 20%" />
<col style="width: 30%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th>Option</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>enabled</code></td>
<td><code>0</code></td>
<td>Enable (<code>1</code>) or disable (<code>0</code>) the forwarder</td>
</tr>
<tr>
<td><p><code>uuid</code></p></td>
<td><p>(empty)</p></td>
<td><p>Unique identifier for the device, generated with <code>uuidgen</code> and prefixed with "L" to ensure it starts with a letter.</p>
<p>This is required for the CLM service to identify the source of the logs.</p>
<p>Example: <code>L3d50ca11-4415-4e46-9ee9-b1da0f62c337</code></p></td>
</tr>
<tr>
<td><code>address</code></td>
<td><code>https://nar.nethesis.it</code></td>
<td>CLM server address</td>
</tr>
<tr>
<td><code>tenant</code></td>
<td>(empty)</td>
<td>CLM tenant identifier, available inside the CLM portal, under <code>Users and Companies</code> -&gt; <code>Companies</code></td>
</tr>
<tr>
<td><code>debug</code></td>
<td><code>0</code></td>
<td>Enable debug output to stderr (<code>1</code>)</td>
</tr>
</tbody>
</table>

To enable the forwarder and set the tenant identifier, run: :

    uci set ns-clm.config.uuid="L$(uuidgen)"
    uci set ns-clm.config.enabled=1
    uci set ns-clm.config.tenant=<tenant_id>
    uci commit ns-clm
    reload_config

You can find the tenant identifier in the CLM portal, under `Users and Companies` -\> `Companies`.

To also enable the service at boot: :

    /etc/init.d/ns-clm enable && /etc/init.d/ns-clm start

To stop and disable the forwarder: :

    /etc/init.d/ns-clm stop && /etc/init.d/ns-clm disable

## Receiving logs from remote devices

NethSecurity runs an rsyslog input that can receive log messages from other devices over the network.
The UDP input is enabled by default on port 514, while the TCP input is disabled.

For security reasons, both inputs are bound to the loopback interface (`127.0.0.1`) by default, so the service
does not accept logs from remote devices unless explicitly configured. The bind address is controlled by the
`udp_input_address` and `tcp_input_address` options of the `syslog` configuration.

To receive logs from remote devices, set the input to listen on all interfaces (`0.0.0.0`) or on a specific
local IP address. Example for the UDP input on port 514: ::

uci set rsyslog.syslog.udp_input_address=0.0.0.0
uci commit rsyslog
/etc/init.d/rsyslog restart

The same applies to the TCP input using the `tcp_input_address` option. Access to this service must be
handled at firewall level, by adding the appropriate rules to allow inbound traffic on the chosen port.

## Log rotation {#log-rotation-section}

Logs are rotated to manage disk space and ensure that log files do not grow indefinitely.

### Storage log rotation {#storage-log-rotation-section}

When using persistent storage, logs are stored by Victoria Logs under `/mnt/data/victoria-logs-data` and kept for 1 year.

Up to version 8.8, logs were also written to `/mnt/data/log/messages` and rotated weekly by `logrotate`. From version 8.9.0 that file is no longer written or rotated. Existing files are left on the disk and can be removed with:

    rm -rf /mnt/data/log

### In-memory log rotation

The `/var/log/messages` log file is always stored in RAM, also when persistent storage is present, and rotated based on size. Once it reaches a predefined size limit, the log is rotated and compressed to conserve space. The rotated log is saved as `/var/log/messages.1.gz` in gzip format. The system retains only two versions of the log: the active log file and the latest rotated, compressed file. From version 1.4.0, by default, the log rotation threshold is set to 10% of the tmpfs filesystem mounted at `/tmp`, with a minimum of 50 MB.

Without persistent storage, Victoria Logs keeps its data in RAM under `/var/lib/victoria-logs-data`, for 7 days and up to 50 MB.

## Audit and compliance recommendations

For audit and compliance-oriented deployments, use persistent storage or remote log forwarding.

Recommended setup:

- on physical appliances, use the automatically configured storage;
- on virtual machines, configure a dedicated virtual disk for log storage;
- configure remote syslog forwarding, Controller forwarding, or Cloud Log Manager when centralized retention is required;
- verify that system time is synchronized with NTP;
- define a retention policy aligned with the organization security requirements;
- protect remote logs from unauthorized access or deletion;
- periodically verify that logs are correctly collected and forwarded;
- periodically review administrative access, configuration changes, VPN access, and relevant security events.

Local persistent storage provides useful historical information, but for stronger audit requirements it is recommended to forward logs to an external system such as a syslog server, SIEM, Controller, or Cloud Log Manager.

## Related information

Administrative actions performed through the NethSecurity UI are logged and can be looked up from the **Logs** page or with `ns-logs`, see [Reading logs](#reading-logs).
For details about administrative users, audit logs, and how to reconstruct administrator activity, see [Administrative users](../users-objects/administrative_users.md).
