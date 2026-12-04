---
title: "Crittografia post-quantistica"
sidebar_position: 7
---

# Crittografia post-quantistica {#post-quantum-cryptography}

Un giorno un computer quantistico potrebbe rompere la crittografia usata oggi.
Il traffico registrato ora potrebbe essere decifrato in futuro. Gli algoritmi
post-quantistici proteggono da questo rischio.

NethSecurity usa uno scambio di chiavi ibrido post-quantistico quando l'altra
parte lo supporta: un algoritmo classico e uno post-quantistico insieme. I
client meno recenti continuano a funzionare solo con l'algoritmo classico.

- **Interfaccia web**: i browser recenti usano `X25519MLKEM768`.
- **SSH**: Dropbear usa uno scambio di chiavi post-quantistico con i client SSH
  recenti.

## Chiavi host post-quantistiche {#post-quantum-host-keys}

Lo scambio di chiavi protegge il traffico. La chiave host dimostra l'identità
del firewall, e Dropbear non ha chiavi host post-quantistiche. Per aggiungere
una chiave host ML-DSA post-quantistica, passa a OpenSSH come server SSH: vedi
[Server OpenSSH](../advanced-cli/openssh.md).
