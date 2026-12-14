---
title: "Server OpenSSH"
sidebar_position: 14
---

# Server OpenSSH {#openssh-server}

NethSecurity usa Dropbear come server SSH. Dropbear usa già uno scambio di chiavi
post-quantistico, ma le sue chiavi host non sono post-quantistiche. OpenSSH, già
installato per l'assistenza remota, può sostituire Dropbear e aggiungere una
chiave host ML-DSA post-quantistica (`ssh-mldsa44-ed25519`).

Il cambio è manuale: l'interfaccia web non lo supporta.

Requisiti:

- NethSecurity 8.9 o successivo, con OpenSSH 10.6
- accesso alla console del firewall, nel caso SSH smetta di funzionare

:::warning

Non usare questa procedura su un cluster in [alta affidabilità](../high-availability/ha_overview_features_limitations.md):
la modifica non viene copiata sul nodo di backup.

:::

## Passare a OpenSSH {#switching-to-openssh}

1. Aprire un terminale sul firewall.
2. Copiare le chiavi host di Dropbear in OpenSSH, così i client vedono le stesse
   chiavi host, e creare la chiave host ML-DSA:

``` bash
for t in ed25519 rsa; do
  dropbearconvert dropbear openssh /etc/dropbear/dropbear_${t}_host_key /etc/ssh/ssh_host_${t}_key
  chmod 600 /etc/ssh/ssh_host_${t}_key
  ssh-keygen -y -f /etc/ssh/ssh_host_${t}_key > /etc/ssh/ssh_host_${t}_key.pub
done
ssh-keygen -q -N "" -t mldsa44-ed25519 -f /etc/ssh/ssh_host_mldsa44_ed25519_key
```

3. Configurare OpenSSH per usare la chiave ML-DSA e le chiavi SSH dell'interfaccia
   web, conservare i suoi file durante l'aggiornamento, poi verificare la
   configurazione:

``` bash
cat > /etc/ssh/sshd_config.d/nethsecurity.conf <<EOF
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
AuthorizedKeysFile /etc/dropbear/authorized_keys
PermitRootLogin yes
EOF
echo /etc/ssh/ >> /etc/sysupgrade.conf
mkdir -p -m 0700 /var/empty && sshd -t && echo OK
```

   Per consentire solo l'accesso con chiave SSH, impostare
   `PermitRootLogin prohibit-password` invece di `yes`.

4. Aggiungere queste righe a `/etc/rc.local`, prima di `exit 0`, così OpenSSH
   resta attivo anche dopo un riavvio o un aggiornamento:

``` bash
# use OpenSSH instead of Dropbear
/etc/init.d/dropbear stop
/etc/init.d/dropbear disable
/etc/init.d/sshd enable
/etc/init.d/sshd start
```

5. Cambiare il server. Il comando gira in background, quindi termina anche se la
   sessione SSH corrente cade:

``` bash
setsid sh -c "sleep 2; /etc/init.d/dropbear disable; /etc/init.d/dropbear stop; /etc/init.d/sshd enable; /etc/init.d/sshd start" >/dev/null 2>&1 </dev/null &
```

6. Aprire una nuova sessione SSH per verificare che l'accesso funzioni prima di
   chiudere quella corrente.

## Protezione dagli attacchi brute force {#openssh-brute-force-protection}

La protezione SSH del [blocco degli attacchi brute force](../security/threat_shield_ip.md#brute_force-section)
legge solo i log di Dropbear. Per bloccare anche gli host che sbagliano l'accesso
a OpenSSH, creare il file `/etc/fail2ban/jail.d/95-openssh.local`:

``` ini
[openssh]
enabled = true
filter = sshd[_daemon="sshd(?:-session)?", mode=aggressive]
maxretry = 3
action = %(ns_banaction)s
         ns-insights[scenario=nethsecurity/ssh-bruteforce]
```

Poi applicarlo:

``` bash
/usr/libexec/ts-fail2ban
/etc/init.d/fail2ban restart
```

La regola funziona solo quando la protezione brute force è attiva, e viene
conservata durante l'aggiornamento.

## Client {#openssh-clients}

I client con OpenSSH 10.6 o successivo imparano la chiave ML-DSA con:

``` bash
ssh -o UpdateHostKeys=yes root@FIREWALL true
```

Di default i client verificano ancora prima la chiave Ed25519. Per verificare la
chiave ML-DSA, aggiungere queste righe al file `~/.ssh/config` del client:

``` text
Host FIREWALL
    HostKeyAlgorithms ^ssh-mldsa44-ed25519
```

## Limiti {#openssh-limits}

- Le impostazioni SSH dell'interfaccia web, come la porta e l'accesso con
  password, non hanno effetto. Modificare invece
  `/etc/ssh/sshd_config.d/nethsecurity.conf`, poi eseguire
  `/etc/init.d/sshd restart`. La pagina delle chiavi SSH funziona ancora.
- Durante l'avvio, Dropbear resta attivo finché `/etc/rc.local` non passa a
  OpenSSH.
- Il monitoraggio dei servizi non controlla OpenSSH.
- La regola `openssh` conta anche gli accessi falliti al server
  dell'[assistenza remota](../system/remote_support.md).

## Tornare a Dropbear {#switching-back-to-dropbear}

1. Rimuovere le righe aggiunte a `/etc/rc.local`.
2. Cambiare il server:

``` bash
setsid sh -c "sleep 2; /etc/init.d/sshd stop; /etc/init.d/sshd disable; /etc/init.d/dropbear enable; /etc/init.d/dropbear start" >/dev/null 2>&1 </dev/null &
```

3. Facoltativamente, rimuovere `/etc/fail2ban/jail.d/95-openssh.local`,
   `/etc/ssh/sshd_config.d/nethsecurity.conf` e la riga `/etc/ssh/` in
   `/etc/sysupgrade.conf`.
