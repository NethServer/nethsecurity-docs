---
title: "Crittografia post-quantistica"
sidebar_position: 7
---

# Crittografia post-quantistica {#post-quantum-cryptography}

Un giorno un computer quantistico potrebbe rompere gli algoritmi a chiave
pubblica usati oggi, come RSA, ECDH ed ECDSA. Il traffico registrato ora
potrebbe essere decifrato in futuro. Gli algoritmi post-quantistici resistono ai
computer quantistici. Oggi sono standard: ML-KEM per lo scambio di chiavi e
ML-DSA per le firme.

NethSecurity passa agli algoritmi post-quantistici un passo alla volta:

- li supporta dove il software è pronto, e li usa solo quando anche l'altra
  parte li supporta, quindi client e peer meno recenti continuano a funzionare;
- nuove installazioni, nuovi certificati e nuove VPN ricevono impostazioni
  predefinite più robuste;
- un aggiornamento non modifica chiavi, certificati o VPN esistenti, quindi
  niente smette di funzionare: questa pagina spiega come aggiornarli quando si è
  pronti.

La protezione post-quantistica del traffico (scambio di chiavi) è già
disponibile. L'autenticazione post-quantistica (certificati) non ancora: vedi
[Traffico e autenticazione](#traffic-and-authentication).

## Algoritmi consigliati {#recommended-algorithms}

Seguire queste regole quando si creano chiavi, certificati e VPN, sul firewall e
dall'altra parte della connessione:

| | Da usare | Transitorio | Da dismettere |
|---|---|---|---|
| Scambio di chiavi | ML-KEM, come ibrido `X25519MLKEM768` | ECDH P-384 (`ecp384`), DH da 3072 bit o più | X25519 o P-256 da soli, gruppi DH sotto i 3072 bit |
| Firme e certificati | ML-DSA | RSA 4096, ECDSA P-384 | ECDSA P-256, Ed25519, RSA 2048, DSA |

Per cifratura e hash mantenere AES-256 e SHA-384 o superiori. I computer
quantistici li indeboliscono molto meno degli algoritmi a chiave pubblica.

## Scambio di chiavi in NethSecurity {#key-exchange-in-nethsecurity}

Da NethSecurity 8.9, il firewall offre uno scambio di chiavi ibrido
post-quantistico in questi punti:

- **Interfaccia web e reverse proxy**: i browser recenti usano
  `X25519MLKEM768`.
- **SSH**: Dropbear usa `mlkem768x25519-sha256` con i client SSH recenti, come
  OpenSSH 10.
- **Aggiornamenti, download dei pacchetti e mail di avviso**: il firewall si
  collega ai server con `X25519MLKEM768` quando il server lo supporta.
- **Controller**: la VPN verso il [controller](../system/controller.md) usa
  `X25519MLKEM768`.
- **VPN**: OpenVPN e WireGuard, con le impostazioni della sezione [VPN](#vpn).
  IPsec non supporta gli algoritmi post-quantistici.

## VPN {#vpn}

Una VPN trasporta spesso dati che devono restare segreti per anni, quindi il
traffico VPN registrato è un bersaglio primario. Entrambe le estremità di un
tunnel devono supportare gli stessi algoritmi: verificare anche l'altra parte.

### OpenVPN {#vpn-openvpn}

Le nuove istanze [road warrior](../vpn/openvpn_roadwarrior.md) e i nuovi
[tunnel](../vpn/openvpn_tunnels.md) offrono prima `X25519MLKEM768`, poi X25519 e
P-384 per i client meno recenti. Richiedono TLS 1.3 e usano certificati RSA
4096.

- **Client**: OpenVPN 2.7 o successivo usa lo scambio di chiavi
  post-quantistico. I client meno recenti si collegano comunque, con uno scambio
  classico: aggiornarli.
- **Cipher**: `AES-256-GCM`.
- **Digest**: SHA 384 o SHA 512.
- **Versione minima di TLS**: TLS 1.3. Abbassarla a TLS 1.2 solo per i client
  senza TLS 1.3, come NethServer 7.
- **Topologia**: usare `subnet`, con i certificati. Evitare `p2p`: la sua
  modalità a chiave statica è deprecata da OpenVPN.

### WireGuard {#vpn-wireguard}

WireGuard non ha uno scambio di chiavi post-quantistico. Una chiave
pre-condivisa viene mescolata nello scambio di chiavi: anche con un computer
quantistico, il traffico registrato non può essere decifrato senza di essa.

- Abilitare la **Chiave pre-condivisa** di ogni peer
  [WireGuard](../vpn/wireguard.md). I nuovi peer ne ricevono una di default.
- Usare una chiave pre-condivisa diversa per ogni peer.
- Tenere segreti i file di configurazione dei peer: contengono la chiave
  pre-condivisa.

### IPsec {#vpn-ipsec}

I tunnel IPsec di NethSecurity non supportano gli algoritmi post-quantistici: il
traffico registrato non è protetto da un computer quantistico. Per dati che
devono restare segreti a lungo, preferire OpenVPN o WireGuard.

Nel frattempo, scegliere le impostazioni classiche più robuste nei
[tunnel IPsec](../vpn/ipsec_tunnels.md), su entrambe le estremità:

- **Versione IKE**: IKEv2.
- **Cifratura**: AES 256.
- **Integrità**: SHA384 o SHA512.
- **Gruppo Diffie-Hellman**: ECP384 (DH-20).
- **Da evitare**: MD5, SHA1, 3DES, Blowfish, gruppi Diffie-Hellman sotto i
  3072 bit, ECP256 e Curve 25519.
- **Chiave pre-condivisa**: lunga e casuale, per esempio l'output di
  `openssl rand -base64 32`. Dimostra solo l'identità dei peer: a differenza
  della chiave pre-condivisa di WireGuard, non protegge il traffico.

## Configurazioni esistenti {#existing-setups}

Un aggiornamento non modifica chiavi, certificati e VPN esistenti: entrambe le
estremità di una connessione devono cambiare insieme. Aggiornarli quando si è
pronti:

- **OpenVPN**: istanze e tunnel esistenti mantengono le loro impostazioni.
  Creare una nuova istanza o un nuovo tunnel, che riceve le nuove impostazioni
  predefinite, poi spostarvi i client.
- **WireGuard**: abilitare la **Chiave pre-condivisa** di ogni peer che ne è
  privo, poi consegnare la nuova configurazione al peer.
- **IPsec**: applicare le [impostazioni IPsec](#vpn-ipsec) su entrambi i firewall.
- **Certificati Let's Encrypt**: i nuovi certificati usano RSA 4096, quelli
  esistenti mantengono la loro chiave. Richiedere un nuovo certificato per gli
  stessi domini, impostarlo come predefinito se serve, poi eliminare il vecchio.
  Vedi [Certificati](../network/reverse_proxy.md#certificates-section).
- **Chiavi host SSH**: vedi
  [Chiavi host post-quantistiche](#post-quantum-host-keys).

## Chiavi host post-quantistiche {#post-quantum-host-keys}

La chiave host SSH dimostra l'identità del firewall, e Dropbear non ha chiavi
host post-quantistiche. Per aggiungere una chiave host ML-DSA post-quantistica,
passa a OpenSSH come server SSH: vedi [Server OpenSSH](../advanced-cli/openssh.md).

## Verificare lo scambio di chiavi {#check-key-exchange}

Da un computer con OpenSSL 3.5 o successivo, verificare lo scambio di chiavi
dell'interfaccia web:

``` bash
openssl s_client -connect FIREWALL:443 -tls1_3 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

L'output mostra `X25519MLKEM768`.

Da un computer con OpenSSH 10 o successivo, verificare lo scambio di chiavi SSH:

``` bash
ssh -v root@FIREWALL true 2>&1 | grep 'kex: algorithm'
```

L'output mostra `mlkem768x25519-sha256`.

## Traffico e autenticazione {#traffic-and-authentication}

Ogni connessione cifrata svolge due compiti diversi, con algoritmi diversi:

- Lo **scambio di chiavi** protegge il **traffico**. Le due parti concordano una
  chiave segreta che cifra i dati. Se un attaccante registra il traffico oggi e
  in futuro rompe lo scambio di chiavi con un computer quantistico, può leggere i
  dati. Per questo lo scambio di chiavi è la parte più urgente.
- L'**autenticazione** dimostra **chi** c'è dall'altra parte: il certificato di
  un server web, la chiave host di un server SSH, i certificati di una VPN. Usa
  le firme. Per falsificare una firma un attaccante ha bisogno di un computer
  quantistico durante la connessione, e romperla in seguito non serve: il
  traffico registrato resta al sicuro.

| | Scambio di chiavi (traffico) | Autenticazione (firme) |
|---|---|---|
| Rischio | Traffico registrato decifrato in futuro | Qualcuno si spaccia per il firewall, quando i computer quantistici esisteranno |
| Algoritmo post-quantistico | ML-KEM, come ibrido `X25519MLKEM768` | ML-DSA |
| In NethSecurity | Già disponibile per la maggior parte dei servizi, vedi [sopra](#key-exchange-in-nethsecurity) | Solo chiavi host SSH, con [OpenSSH](../advanced-cli/openssh.md); per i certificati bisogna [attendere](#post-quantum-certificates) |

Un algoritmo **ibrido** usa insieme un algoritmo classico e uno
post-quantistico. Resta sicuro finché almeno uno dei due regge. Per questo
`X25519MLKEM768` è sicuro anche se X25519 da solo non lo è.

## Certificati post-quantistici {#post-quantum-certificates}

I certificati con chiavi ML-DSA non sono ancora supportati. Servono:

- un'autorità di certificazione che li emetta: Let's Encrypt prevede di iniziare
  nel 2027, senza una data certa;
- browser e altri client che li accettino;
- il supporto nel firewall, per richiederli e servirli.

NethSecurity li supporterà quando lo faranno Let's Encrypt e i browser. Fino ad
allora, usare certificati RSA 4096 o ECDSA P-384. Sono una scelta transitoria
sicura: un attacco quantistico a un certificato richiede un computer quantistico
al momento della connessione, e il traffico è già protetto dallo scambio di
chiavi post-quantistico.
