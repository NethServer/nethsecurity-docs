---
title: "Post-quantum cryptography"
sidebar_position: 7
---

# Post-quantum cryptography {#post-quantum-cryptography}

A quantum computer could one day break the encryption used today. Traffic
recorded now could then be decrypted later. Post-quantum algorithms protect
against this.

NethSecurity uses a hybrid post-quantum key exchange when the other side
supports it: a classic algorithm and a post-quantum one together. Older clients
keep working with the classic algorithm only.

- **Web interface**: recent browsers use `X25519MLKEM768`.
- **SSH**: Dropbear uses a post-quantum key exchange with recent SSH clients.

## Post-quantum host keys {#post-quantum-host-keys}

The key exchange protects the traffic. The host key proves the identity of the
firewall, and Dropbear has no post-quantum host keys. To add a post-quantum
ML-DSA host key, switch the SSH server to OpenSSH: see
[OpenSSH server](../advanced-cli/openssh.md).
