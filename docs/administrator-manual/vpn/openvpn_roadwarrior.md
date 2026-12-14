---
title: "OpenVPN Road Warrior"
sidebar_position: 1
---

# OpenVPN Road Warrior {#openvpn_roadwarrior-section}

Road Warrior refers to a specific configuration of the OpenVPN VPN tailored for remote users, allowing them secure access to a private network from anywhere on the internet. This setup is particularly useful for businesses and organizations with employees or collaborators spread across different locations, ensuring encrypted communication and data privacy.

OpenVPN is a protocol supported by the most widely used platforms, with [free clients](#client_software-section) available for Windows, MacOS, Linux, Android, and iOS systems.

:::note

Before configuring the OpenVPN Road Warrior, make sure you have read the chapter related to the [user database](../users-objects/users_databases.md).

:::

## Server configuration

An OpenVPN server is running on NethSecurity waiting for remote clients to contact it and establish a connection. It must be reachable from the internet on its specific port (default: `1194/UDP`). Multiple clients can connect to the server, authenticate themselves and gain access to the private network; however, the clients do not need to be reachable on the internet. Each connecting client, after authentication, receives an IP address with which it will present itself to the remote network.

An OpenVPN server on NethSecurity is closely tied to a user database, which can be local or remote. The association with the database is defined during server creation and cannot be modified later.

The server configuration is straightforward because NethSecurity automatically sets most fields to sane defaults, which usually only need verification.

To configure a new OpenVPN server, click **Create Server** button and configure the proposed fields:

- `Server name`: give a name to this OpenVPN server
- `User database`: choose the user database to use for authentication, it can be a local database or a remote one (e.g. LDAP or Active Directory)
- `Create an account for each user`: this is a special field and won\'t be shown again in the future, it allows you to automatically create a VPN account for each user present in the database. All accounts created will have a certificate valid for 3650 days.
- `Mode`: bridged or routed; routed mode is the default one and the most common, it allows to create a virtual network where clients are connected to the server and can communicate with each other. Bridged mode is less common and allows to connect the clients to the server as if they were connected to the same LAN this mode is useful when the clients need to access resources that are not directly accessible from the server. If unsure, select routed mode.
- `Authentication mode`: several authentication modes are supported:
  - `Username and password`: the connecting client must provide a valid username and password; only users with a password set can use this mode
  - `Certificate`: the connecting client must have its own certificate to authenticate; this is the recommended mode for most cases
  - `Username password and certificate`: the connecting client must provide a valid username, password and certificate
  - `Username, certificate and OTP`: the connecting client must provide a valid username, certificate and also an OTP code used as a password. This mode requires additional configuration in the client to receive to OTP code

:::note

When using `Username, certificate and OTP mode`, the password isn't checked. You just need to provide the username and, when asked for the password, enter the OTP code **only**.
If an incorrect code is entered, the client may report an error related to `static-challenge`.

:::

- `VPN Network`: the virtual network used by clients; every client will receive an IP address taken from this network. NethSecurity already suggests an uncommon network to avoid overlaps with other networks used by the firewall
- `Dynamic range IP start`: the first IP address that will be assigned to clients connecting to the server; the address must be part of the VPN network. When adding an IP reservation to client, make sure that the IP address is outside the dynamic range.
- `Dynamic range IP end`: the last IP address that will be assigned to clients connecting to the server
- `Public IP/hostname of this unit`: NethSecurity automatically fills out this field with the public IP address of each configured WAN interface. These IPs/hostnames will go into the client configuration. The order of the elements is crucial because the connecting client will start contacting the IPs/hostnames beginning with the first in the list and then progressing down the list in case of unavailability.

Click on the **Create** button to create the server. After that, main server details will be shown in the Web UI.

### Advanced settings

If needed, you can also customize some advanced options:

- `Protocol`: UDP (default), TCP
- `Port`: 1194 (default)
- `Route all client traffic through VPN`: if enabled, all traffic from the client will be routed into the VPN tunnel, even standard internet traffic. It can be used for monitoring and control purposes, but is typically disabled because it introduces increased latency and consumes bandwidth.
- `Push network routes`: a list of networks that the client should route in the VPN tunnel; the LAN networks are automatically added, but they can also be removed and other networks can be added in the same way
- `Allow client-to-client network traffic`: allows all connected clients to exchange traffic between them; it is recommended to leave it disabled.
- `Compression`: compress the OpenVPN tunnel traffic to save bandwidth. However, it is now a less useful option and, in some cases, can be detrimental. It is highly recommended to leave it disabled. When this option is modified, it is necessary to download the client configuration again.
- `Digest`: the digest authenticates data channel packets (default SHA 256)
- `Cipher`: encryption cipher used (default AES-256-GCM)
- `Enforce a minimum TLS version`: allows connection only for clients using a TLS version equal to or greater than the one specified. New instances require TLS 1.3, see [Post-quantum defaults](#post-quantum-defaults).
- `Data Channel Offload (DCO)`: processes the VPN traffic in the kernel, see [Data Channel Offload](#dco-section).
- `Custom DHCP options`: pass specific DHCP options to the client (e.g. DOMAIN, DNS, WINS and so on)

#### DHCP options

The DHCP options are used to pass specific configuration parameters to the client. Available DHCP options are:

1.  `DNS [addr]`: set primary and secondary DNS server addresses (IPv4 or IPv6). Repeat the option to set multiple addresses.
2.  `WINS [addr]`: set primary and secondary Windows Internet Name Service Server (NetBIOS over TCP/IP Name Server) addresses. Repeat the option to set multiple addresses.
3.  `NBDD [addr]`: set primary and secondary NetBIOS Datagram Distribution Server (NetBIOS over TCP/IP Datagram Distribution Server) addresses. Repeat the option to set multiple addresses.
4.  `NTP [addr]`: set primary and secondary Network Time Protocol server addresses. Repeat the option to set multiple addresses.
5.  `NBT [type]`: set NetBIOS over TCP/IP ode type:
    - `1`: Broadcast
    - `2`: Point-to-point (uses WINS)
    - `4`: Mixed (broadcast, then query name server)
    - `8`: Hybrid (query name server, then broadcast)
6.  `NBS [scope-id]`: set NetBIOS Scope ID to isolate NetBIOS traffic and allow unique computer names across different scopes.
7.  `DISABLE-NBT [1]`: Turn off NetBIOS over TCP/IP. The parameter is simply `1` to enable the option.

## VPN accounts

Now that the server has been configured, it is necessary to create the accounts for the connecting clients. To do this, click on **Add VPN Account** and fill out the form:

- `User`: each account is associated with only one user from the chosen database, select the user for this account
- `Reserved IP`: specify an IP address that is part of the defined VPN network but outside the dynamic range. The entered IP address will always be assigned to this specific account, this can be very useful for creating firewall rules. Leave it blank to assign a random IP address on every connection. The reserved IP can not be removed while the user is used as a [firewall object](../users-objects/objects.md#vpn-users), for example in a host set or in a DPI rule: the error message lists where the user is used.
- `Certificate expiration (days)`: specify a certificate duration (default 3650 days)

Once the account is created, it is necessary to export the configuration and load it into the client that needs to connect. To do this, simply click on the menu of the specific account and choose `Download configuration`. This action downloads the ready-to-use file, simply to be loaded into the client. This file is dynamically generated based on the current configuration of the OpenVPN server and already contains all the necessary information, including configuration details (server addresses, port, etc.) and required certificates. In case the server\'s operating mode is changed (e.g., if the authentication mode is altered), it is necessary to download the file again.

Other available actions are:

- `Disable`: disable the account; the account can be re-enabled at any time.

:::note

If a client is already connected to the roadwarrior server, the `Disable` action on the respective account causes an immediate disconnection from the server, interrupting the communication.

:::

- `Regenerate certificate`: recreate the personal certificate for the account; if the current certificate has not expired, it will be revoked, and it will be necessary to use the new one. After recreating the certificate, it is necessary to update it on the client by either re-downloading the entire configuration or just the certificate.
- `Delete`: delete the account and its certificate, this operation is irreversible and the certificate is not recoverable.

### Client behavior

Some information about the behavior of the clients:

- Clients connected to the Road Warrior VPN are assigned to the `rwopenvpn` zone, which is inherently trusted. By default, this zone has privileged access to both LAN and WAN zones within the network infrastructure.
- Connection backup: in case of multiple WANs, clients will connect using the first IP/hostname of the server configuration, if it\'s unavailable they will use the second IP/hostname and so on.
- For security reasons, it is not possible to connect multiple clients with the same account. Each account can be used by only one client at a time. If a new client attempts to connect with an account that is already connected to the system, the first account will be disconnected.

### Client software {#client_software-section}

All major platforms are supported. Here are some references to download the necessary software:

- Windows Systems: [OpenVPN WebSite](https://openvpn.net/community-downloads/)
- MacOS Systems: [TunnelBlick](https://tunnelblick.net/) or the [Official Client](https://openvpn.net/client-connect-vpn-for-mac-os/)
- Linux Systems: usually already available in most distribution software section, sources are available at [OpenVPN WebSite](https://openvpn.net/community-downloads/)
- Android Systems: [OpenVPN Connect on Play Store](https://play.google.com/store/apps/details?id=net.openvpn.openvpn)
- iOS Systems: [OpenVPN Connect on App Store](https://apps.apple.com/it/app/openvpn-connect-openvpn-app/id590379981)

## Managing certificate expiration {#managing-openvpn-certificate-expiration}

An OpenVPN Road Warrior instance uses TLS certificates for authentication. To avoid connectivity issues, it is crucial to monitor the expiration dates of the certificates used across the entire infrastructure.

When a new OpenVPN Road Warrior server is created, the system generates a new `PKI (Public Key Infrastructure)`, which is composed of:

- a **CA** (**Certificate Authority**) certificate
- a **server** certificate

Client certificates are generated for each user in the database selected during the server setup or when a user is added later.

Each of these elements (client, server, and CA) has its own certificate with a specific expiration date, and all of them must be valid to allow connection.

You can check the expiration dates directly on the UI. The CA and server dates (which belong to the OpenVPN instance) are shown on the server detail section, the clients ones (which belongs to the user accounts created for that instance) are shown in the clients table.

Near each date two different icons can be shown:

- a yellow triangle exclamation icon, which means that the certificate will expire in less than 30 days
- a red circle exclamation icon, which means that the certificate has already expired.

By default, all certificates are generated with a validity of 3650 days (10 years).

A connection between the OpenVPN Road Warrior server and its clients will be interrupted when at least one certificate expires, so it is important to monitor expiration dates and renew certificates before they expire. In particular, these are the possible scenarios:

- the CA certificate has expired
- the server certificate has expired
- the client certificate has expired

Below are the steps to renew certificates in each scenario and restore the connection.

### Client certificate expired

In this scenario, the client certificate must be regenerated using the **Regenerate certificate** option on the server side (as mentioned above). Then, the new client configuration/certificate must be downloaded and imported on the client side.

### Server certificate expired

In this scenario, the server certificate must be renewed on the server side.

The server certificate can be renewed using the dedicated option **Renew server certificate**, available on the **︙** menu on the right of the server details section.

This operation will revoke the existing server certificate, create a new one without affecting the CA certificate, and then restart the *openvpn* service to apply the changes. In this scenario, if the client certificates are still valid, you can continue using the existing client configuration.

:::warning

When regerating the server certificate, the clients certificates remain valid (if not expired). If the certificate renewal is done while clients are connected, it\'s necessary for the client to disconnect and then reconnect to the server to restore the connection. If the certificate renewal is done while **clients are disconnected (recommended way)**, the connection will be automatically restored when they will try to connect again.

:::

### CA certificate expired

In this scenario, certificate regeneration is not possible because the CA certificate is the one that signs both the server and client certificates. Therefore, a completely new PKI must be generated.

To generate a new PKI, the **Regenerate all certificates** option is available on the **︙** menu on the right of the server details section. The user has then to type the server name to confirm the operation.

This operation will generate a new CA certificate, as well as new server and client certificates signed by the new CA. In this scenario, it is **mandatory** to download and import the new client configuration on the client side to restore the connection, so make sure to do it as soon as possible to minimize downtime.

:::warning

When the CA certificate has expired, the only way to restore the connection is to generate a new PKI and import the new client configuration on the client side. If the client and server certificates are still valid (for example, you regenerated the client certificate using the **Regenerate certificate** option and renewed the server certificate using the **Renew server certificate** option above) but the CA certificate has expired, the connection will not be restored until a new CA certificate is generated and the new client configuration is imported on the client side. Therefore, if your client can no longer connect to the server due to certificate expiration, make sure to check which certificate has expired and follow the correct procedure to restore the connection.

:::

## Post-quantum defaults {#post-quantum-defaults}

From NethSecurity 8.9.0, new instances use a hybrid post-quantum key exchange (`X25519MLKEM768`), require TLS 1.3 and use RSA 4096 certificates. Clients with OpenVPN 2.7 or later use the post-quantum key exchange, older clients still connect with a classic one.

Clients without TLS 1.3 can't connect: for them, set `Enforce a minimum TLS version` to `1.2`. Instances created on earlier versions keep their settings after the update. For details, see [Post-quantum cryptography](../security/post_quantum.md#vpn-openvpn).

## Data Channel Offload (DCO) {#dco-section}

Data Channel Offload (DCO) moves the encryption of the VPN traffic from the OpenVPN process into the Linux kernel. Packets no longer go back and forth between the kernel and OpenVPN, so the instance reaches a higher throughput with less CPU.

From NethSecurity 8.9.0, DCO is enabled on new instances. Instances created on earlier versions keep it disabled after the update.

To enable or disable it, edit the instance and use the `Data Channel Offload (DCO)` toggle under `Advanced settings`. Disable it only to troubleshoot connection issues. From the command line:

    uci set openvpn.ns_<name>.disable_dco='1'
    uci commit openvpn.ns_<name>
    /etc/init.d/openvpn restart ns_<name>

Set `disable_dco` to `0` to enable it again.

## MTU issue and packet fragmentation

By default, OpenVPN Road Warrior server instances created on NethSecurity are initialized with the following values:

- Maximum Transmission Unit - `tun_mtu` = `1500`
- Maximum Segment Size - `mssfix` = `1450`.

These are default values from OpenVPN which are generally suitable for most network environments that should be changed only if you experience connectivity issues due to packet fragmentation.

VPN users may experience connectivity issues due to packet fragmentation. The LAN interface has an MTU of 1500 by default, but when packets are encrypted for VPN transmission, the size increases, leading to packet drops. To resolve this, the MTU and the MSS on the OpenVPN RW server must be lowered. No changes are required on the client side.

The values of MTU and MSS can be adjusted directly on the UI, when creating the OpenVPN RW server for the first time or later when editing it using the `Edit` button, under the `Advanced options` section in the drawer. Alternatively, you can adjust the two configuration values using the command line interface on the firewall:

    uci set openvpn.ns_<name>.tun_mtu='1300'
    uci set openvpn.ns_<name>.mssfix='1250'
    uci commit openvpn.ns_<name>
    /etc/init.d/openvpn restart ns_<name>

The `tun_mtu` and `mssfix` values may need to be adjusted based on your specific network environment. A lower MTU ensures that packets fit within the limits of the OpenVPN tunnel without fragmentation. Depending on factors like network latency or overhead, you might find that slightly different values work better for your setup.

For more specific information please see the [official OpenVPN documentation](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual.html).

## Connection history

Every time a client connects or disconnects from the server, the event is saved inside a SQLite database. Such event history can be viewed by clicking on tab `Connection History` available on the top of the page.

By default the page will display all connections from current day, but it is possible to filter the results by date and time and account name.

To download all history in CSV format, click on the button **Download server history**. The header of the CSV file explains the meaning of each column, including the units of measure.

History is read from an SQLite database that can be stored in:

- **RAM**: stored in RAM (not persistent); it will be lost when the firewall reboots.
- **Storage**: stored on persistent storage; it will survive a reboot.

By default, if persistent storage is available and configured, connection events are stored in the storage database, otherwise they are stored in the RAM database.

If a RoadWarrior server is already configured and a new storage device is connected, the history is automatically moved from RAM to storage, making it persistent and able to survive reboots. Conversely, if the storage is removed, new connection events will be stored in the RAM database and will be visible in the Connections History section. If the storage is then reconnected, the histories from RAM and storage are merged without data loss.

If the server is connected to a [Controller](../system/controller.md), the history is sent to the controller and can be viewed inside the [Historical monitoring](../monitoring/monitoring.md#historical_monitoring-section).
