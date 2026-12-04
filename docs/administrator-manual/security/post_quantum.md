---
title: "Post-quantum cryptography"
sidebar_position: 7
---

# Post-quantum cryptography {#post-quantum-cryptography}

A quantum computer could one day break the public-key algorithms used today,
like RSA, ECDH and ECDSA. Traffic recorded now could then be decrypted later.
Post-quantum algorithms resist quantum computers. They are standard now:
ML-KEM for key exchange and ML-DSA for signatures.

NethSecurity moves to post-quantum algorithms step by step:

- it supports them where the software is ready, and uses them only when the
  other side supports them too, so older clients and peers keep working;
- new installations, new certificates and new VPNs get the stronger defaults;
- an update does not change existing keys, certificates or VPNs, so nothing
  stops working: this page explains how to move them when you are ready.

Post-quantum protection of the traffic (key exchange) is available now.
Post-quantum authentication (certificates) is not yet: see
[Traffic and authentication](#traffic-and-authentication).

## Recommended algorithms {#recommended-algorithms}

Use these rules when you create keys, certificates and VPNs, on the firewall
and on the other side of a connection:

| | Use | Interim | Phase out |
|---|---|---|---|
| Key exchange | ML-KEM, as hybrid `X25519MLKEM768` | ECDH P-384 (`ecp384`), DH 3072 bit or larger | X25519 or P-256 alone, DH groups smaller than 3072 bit |
| Signatures and certificates | ML-DSA | RSA 4096, ECDSA P-384 | ECDSA P-256, Ed25519, RSA 2048, DSA |

For encryption and hashing keep AES-256 and SHA-384 or stronger. Quantum
computers weaken them much less than public-key algorithms.

## Key exchange in NethSecurity {#key-exchange-in-nethsecurity}

From NethSecurity 8.9, the firewall offers a hybrid post-quantum key exchange
in these places:

- **Web interface and reverse proxy**: recent browsers use `X25519MLKEM768`.
- **SSH**: Dropbear uses `mlkem768x25519-sha256` with recent SSH clients, like
  OpenSSH 10.
- **Updates, package downloads and alert mail**: the firewall connects to
  servers with `X25519MLKEM768` when the server supports it.
- **Controller**: the VPN to the [controller](../system/controller.md) uses
  `X25519MLKEM768`.
- **VPN**: OpenVPN and WireGuard, with the settings in [VPN](#vpn). IPsec does
  not support post-quantum algorithms.

## VPN {#vpn}

A VPN often carries data that must stay secret for years, so recorded VPN
traffic is a main target. Both ends of a tunnel must support the same
algorithms: check the other side too.

### OpenVPN {#vpn-openvpn}

New [road warrior](../vpn/openvpn_roadwarrior.md) instances and new
[tunnels](../vpn/openvpn_tunnels.md) offer `X25519MLKEM768` first, then X25519
and P-384 for older clients. They require TLS 1.3 and use RSA 4096
certificates.

- **Clients**: OpenVPN 2.7 or later uses the post-quantum key exchange. Older
  clients still connect, with a classic key exchange: update them.
- **Cipher**: `AES-256-GCM`.
- **Digest**: SHA 384 or SHA 512.
- **Enforce a minimum TLS version**: TLS 1.3. Lower it to TLS 1.2 only for
  clients without TLS 1.3, like NethServer 7.
- **Topology**: use `subnet`, with certificates. Avoid `p2p`: its static key
  mode is deprecated by OpenVPN.

### WireGuard {#vpn-wireguard}

WireGuard has no post-quantum key exchange. A pre-shared key is mixed into the
key exchange: even with a quantum computer, recorded traffic cannot be
decrypted without it.

- Enable the **Pre-shared key** of every [WireGuard](../vpn/wireguard.md) peer.
  New peers get one by default.
- Use a different pre-shared key for each peer.
- Keep the peer configuration files secret: they contain the pre-shared key.

### IPsec {#vpn-ipsec}

IPsec tunnels on NethSecurity do not support post-quantum algorithms: recorded
traffic is not protected against a quantum computer. For data that must stay
secret for a long time, prefer OpenVPN or WireGuard.

Meanwhile, choose the strongest classic settings in
[IPsec tunnels](../vpn/ipsec_tunnels.md), on both ends:

- **IKE version**: IKEv2.
- **Encryption**: AES 256.
- **Integrity**: SHA384 or SHA512.
- **Diffie-Hellman group**: ECP384 (DH-20).
- **Avoid**: MD5, SHA1, 3DES, Blowfish, Diffie-Hellman groups smaller than
  3072 bit, ECP256 and Curve 25519.
- **Pre-shared key**: long and random, for example the output of
  `openssl rand -base64 32`. It only proves the identity of the peers: unlike
  the WireGuard pre-shared key, it does not protect the traffic.

## Existing setups {#existing-setups}

An update does not change existing keys, certificates and VPNs: both ends of a
connection must change together. Move them when you are ready:

- **OpenVPN**: existing instances and tunnels keep their settings. Create a new
  instance or tunnel, which gets the new defaults, then move the clients to it.
- **WireGuard**: enable the **Pre-shared key** of each peer without one, then
  give the new configuration to the peer.
- **IPsec**: apply the [IPsec settings](#vpn-ipsec) on both firewalls.
- **Let's Encrypt certificates**: new certificates use RSA 4096, existing ones
  keep their key. Request a new certificate for the same domains, set it as
  default if needed, then delete the old one. See
  [Certificates](../network/reverse_proxy.md#certificates-section).
- **SSH host keys**: see [Post-quantum host keys](#post-quantum-host-keys).

## Post-quantum host keys {#post-quantum-host-keys}

The SSH host key proves the identity of the firewall, and Dropbear has no
post-quantum host keys. To add a post-quantum ML-DSA host key, switch the SSH
server to OpenSSH: see [OpenSSH server](../advanced-cli/openssh.md).

## Check the key exchange {#check-key-exchange}

From a computer with OpenSSL 3.5 or later, check the key exchange of the web
interface:

``` bash
openssl s_client -connect FIREWALL:443 -tls1_3 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

The output shows `X25519MLKEM768`.

From a computer with OpenSSH 10 or later, check the key exchange of SSH:

``` bash
ssh -v root@FIREWALL true 2>&1 | grep 'kex: algorithm'
```

The output shows `mlkem768x25519-sha256`.

## Traffic and authentication {#traffic-and-authentication}

Every encrypted connection does two different jobs, with different algorithms:

- **Key exchange** protects the **traffic**. The two sides agree on a secret
  key that encrypts the data. If an attacker records the traffic today and breaks
  the key exchange later with a quantum computer, the attacker can read the data.
  This is why key exchange is the most urgent part.
- **Authentication** proves **who** is on the other side: the certificate of a
  web server, the host key of an SSH server, the certificates of a VPN. It uses
  signatures. To fake a signature an attacker needs a quantum computer during
  the connection, and breaking it later is useless: recorded traffic stays safe.

| | Key exchange (traffic) | Authentication (signatures) |
|---|---|---|
| Risk | Recorded traffic decrypted later | Someone pretends to be the firewall, once quantum computers exist |
| Post-quantum algorithm | ML-KEM, as hybrid `X25519MLKEM768` | ML-DSA |
| In NethSecurity | Available now for most services, see [below](#key-exchange-in-nethsecurity) | Only SSH host keys, with [OpenSSH](../advanced-cli/openssh.md); certificates must [wait](#post-quantum-certificates) |

A **hybrid** algorithm uses a classic algorithm and a post-quantum one together.
It stays safe as long as one of the two holds. This is why `X25519MLKEM768` is
safe even if X25519 alone is not.

## Post-quantum certificates {#post-quantum-certificates}

Certificates with ML-DSA keys are not supported yet. They need:

- a certificate authority that issues them: Let's Encrypt plans to start in
  2027, with no firm date;
- browsers and other clients that accept them;
- support in the firewall, to request and serve them.

NethSecurity will support them when Let's Encrypt and the browsers do. Until
then, use RSA 4096 or ECDSA P-384 certificates. They are a safe interim choice:
a quantum attack on a certificate needs a quantum computer at the time of the
connection, and the traffic itself is already protected by the post-quantum key
exchange.
