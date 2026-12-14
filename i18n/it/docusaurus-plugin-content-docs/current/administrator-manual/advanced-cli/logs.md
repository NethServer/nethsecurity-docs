---
title: "Registri"
sidebar_position: 7
---

# Registri {#logs-section}

I registri vengono utilizzati per la risoluzione dei problemi, il monitoraggio operativo, l'analisi degli incidenti e la ricostruzione dell'audit.
A seconda del tipo di installazione e dei servizi disponibili, i log possono essere **archiviati su storage locale persistente** e/o **inoltrati a sistemi esterni** per raccolta centralizzata, conservazione e analisi, come:

- server syslog remoto
- NethSecurity Controller
- Nethesis Cloud Log Manager

Per audit, risoluzione dei problemi e conservazione a lungo termine, si raccomanda lo storage persistente o l'inoltro remoto dei log.

## Archiviazione dei log

NethSecurity può archiviare i log in modi diversi a seconda del tipo di installazione e dello storage disponibile.

### Appliance fisiche

Sulle appliance fisiche NethSecurity, **lo storage persistente è configurato automaticamente** e utilizzato per archiviare i log.
Quando lo storage persistente è disponibile, i log vengono salvati su disco da Victoria Logs, vedere [Consultare i log](#reading-logs).

### Macchine virtuali

Sulle macchine virtuali, lo storage persistente deve essere configurato esplicitamente.
Per audit, risoluzione dei problemi e conservazione a lungo termine, si raccomanda di collegare e configurare un disco virtuale dedicato per i log.

Per i dettagli su come impostare e verificare la configurazione dello storage, vedere [Archiviazione](../system/storage.md).

### Log in memoria

Se lo storage persistente non è configurato, i log vengono scritti in una directory temporanea in memoria.
Questo evita potenziali errori nel file system root in caso di guasto, ma non è adatto alla conservazione a lungo termine.
I log in memoria sono utili solo per la risoluzione di problemi a breve termine. Per le distribuzioni orientate all'audit, configurare lo storage persistente o l'inoltro remoto dei log.

## Consultare i log {#reading-logs}

Dalla versione 8.9.0, NethSecurity include Victoria Logs di default, sia con sia senza storage persistente. rsyslog gli inoltra ogni riga di log sulla porta 5514 di localhost, ed è da lì che i log si consultano. Usare la pagina **Logs** dell'interfaccia web o il comando `ns-logs`, invece di aprire `/var/log/messages`.

La pagina **Logs** mostra le righe più recenti e carica quelle più vecchie durante lo scorrimento. Le righe si possono filtrare per testo oppure, attivando **LogsQL**, con una query [LogsQL](https://docs.victoriametrics.com/victorialogs/logsql/), e l'intervallo di tempo si può limitare, ad esempio a **Since last boot**.

`ns-logs` funziona come `less`, `tail` e `grep` su `/var/log/messages`. Senza opzioni apre gli ultimi 7 giorni in `less`. Alcuni esempi:

    ns-logs -f                            # segue i nuovi log, come tail -f
    ns-logs -n 100 dnsmasq                # ultime 100 righe che contengono dnsmasq
    ns-logs -i error -v DHCPACK           # righe che contengono error, senza distinguere maiuscole, escluse quelle con DHCPACK
    ns-logs -a banIP -c --per 1d          # numero di righe di banIP al giorno nell'ultima settimana
    ns-logs --boot -1 -p err              # errori durante l'avvio precedente
    ns-logs --since 2026-10-01 --until "2026-10-02 12:00"
    ns-logs --info                        # primo e ultimo log, numero di righe e retention

Eseguire `ns-logs --help` per tutte le opzioni.

### Interfaccia web di Victoria Logs {#victoria-logs-web-ui}

Victoria Logs ha anche una propria interfaccia web, sulla porta 9428 (`/select/vmui`), accessibile solo da localhost. Per raggiungerla senza esporre il servizio, utilizzare il port forwarding SSH:

    ssh -L 9428:127.0.0.1:9428 root@<firewall-ip>

Quindi aprire `http://127.0.0.1:9428/select/vmui` nel browser.

## Cronologia delle connessioni OpenVPN

La cronologia delle connessioni OpenVPN viene salvata permanentemente su tutti i sistemi dotati di storage persistente.
Ciò consente agli amministratori di esaminare la cronologia delle connessioni VPN, supportare la risoluzione dei problemi e fornire prove durante audit o analisi di incidenti.

## Formato dei registri {#log-format}

Ogni riga di registro passa per la stessa pulizia prima di essere scritta, quindi `/var/log/messages`, i server syslog remoti, il NethSecurity Controller, il Nethesis Cloud Log Manager e il Victoria Logs locale ricevono tutti le stesse righe:

- il nome host è sempre quello configurato sul firewall, l'output di `uci get system.@system[0].hostname`, mai il nome risolto tramite DNS
- il nome dell'applicazione non contiene la versione, ad esempio i registri di banIP e adblock hanno come tag `banIP` e `adblock`
- le applicazioni che scrivono il proprio livello all'interno del messaggio, come Telegraf, Victoria Logs e Victoria Metrics, lo ottengono come severità syslog, e il loro timestamp duplicato viene rimosso
- le righe superflue, come ogni comando inviato all'interfaccia di gestione di OpenVPN, vengono scartate

La correzione della severità è visibile dove la severità viene inviata insieme alla riga: server remoti, Controller e Victoria Logs. I selettori come `*.info` filtrano ancora sulla severità impostata dall'applicazione.

Le regole personalizzate aggiunte a `/etc/rsyslog.conf` ricevono gli stessi registri ripuliti. Le azioni su file e di inoltro senza un `template` usano lo stesso formato di `/var/log/messages` e dei forwarder RFC 3164. Per usare un formato diverso, impostarlo nell'azione, ad esempio:

    action(type="omfwd" target="192.168.1.88" port="514" protocol="udp" template="RSYSLOG_TraditionalForwardFormat")

## Inoltro a un server remoto

È sufficiente configurare il database UCI con le opzioni desiderate, quindi eseguire il commit delle modifiche e infine riavviare il servizio. I registri temporanei continueranno a essere visibili in `/var/log/messages` e verranno anche inviati al server remoto.

La maggior parte dei server syslog è configurata per stare in ascolto sulla porta UDP 514 per impostazione predefinita.

Configurazione di esempio per l'invio di registri al server syslog con IP 192.168.1.88 sulla porta UDP 514. La configurazione è denominata `clm` (gestore registri personalizzato):

    uci set rsyslog.clm=forwarder
    uci set rsyslog.clm.source=*.* 
    uci set rsyslog.clm.protocol=udp
    uci set rsyslog.clm.port=514
    uci set rsyslog.clm.target=192.168.1.88

Una volta configurato, è sufficiente eseguire il commit delle modifiche con il comando: :

    uci commit rsyslog

E infine, riavviare il servizio: :

    /etc/init.d/rsyslog restart

Per impostazione predefinita, il forwarder invia i registri in formato RFC 3164, vedere [Formato dei registri](#log-format). È anche possibile configurare RFC 5424 utilizzando la stessa sintassi: :

    uci set rsyslog.clm.rfc=5424

È possibile configurare più forwarder ripetendo l'operazione utilizzando un nome di configurazione diverso come `clm2`.

## Inoltro a Nethesis Cloud Log Manager

:::note

Diritto di servizio richiesto

È necessario acquistare un abbonamento per il servizio CLM da Nethesis e ottenere l'identificatore del tenant. Il servizio è attualmente riservato ai clienti Enterprise. Per ulteriori informazioni, contattare il team di vendita di Nethesis.

:::

Il pacchetto `ns-clm` inoltra i messaggi syslog al servizio Nethesis Cloud Log Manager (CLM). Fornisce il daemon `ns-clm-forwarder`, che legge `/var/log/messages` e traccia la sua posizione di lettura in `/var/run/ns-clm/last_offset`. Le nuove righe syslog vengono analizzate, raggruppate e inviate in formato JSON tramite HTTP POST all'endpoint CLM. Il daemon esegue il polling delle nuove righe ogni 10 secondi, rileva automaticamente la rotazione dei registri e persiste l'offset all'arresto in modo da poter riprendere dopo un riavvio.

Il pacchetto non è incluso per impostazione predefinita su NethSecurity 8.7.2 o versioni precedenti, ma è disponibile nel repository dei pacchetti e può essere installato manualmente.

Se stai eseguendo NethSecurity 8.8, usa:

    apk update
    apk add ns-clm

Se stai eseguendo NethSecurity 8.7.2 o versioni precedenti, usa:

    opkg update
    opkg install ns-clm

La configurazione UCI è memorizzata in `/etc/config/ns-clm`:

<table>
<colgroup>
<col style="width: 20%" />
<col style="width: 30%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th>Opzione</th>
<th>Predefinito</th>
<th>Descrizione</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>enabled</code></td>
<td><code>0</code></td>
<td>Abilita (<code>1</code>) o disabilita (<code>0</code>) il forwarder</td>
</tr>
<tr>
<td><p><code>uuid</code></p></td>
<td><p>(vuoto)</p></td>
<td><p>Identificatore univoco del dispositivo, generato con <code>uuidgen</code> e preceduto da "L" per garantire che inizi con una lettera.</p>
<p>Questo è richiesto dal servizio CLM per identificare l'origine dei registri.</p>
<p>Esempio: <code>L3d50ca11-4415-4e46-9ee9-b1da0f62c337</code></p></td>
</tr>
<tr>
<td><code>address</code></td>
<td><code>https://nar.nethesis.it</code></td>
<td>Indirizzo del server CLM</td>
</tr>
<tr>
<td><code>tenant</code></td>
<td>(vuoto)</td>
<td>Identificatore del tenant CLM, disponibile all'interno del portale CLM, sotto <code>Users and Companies</code> -&gt; <code>Companies</code></td>
</tr>
<tr>
<td><code>debug</code></td>
<td><code>0</code></td>
<td>Abilita output di debug su stderr (<code>1</code>)</td>
</tr>
</tbody>
</table>

Per abilitare il forwarder e impostare l'identificatore del tenant, esegui: :

    uci set ns-clm.config.uuid="L$(uuidgen)"
    uci set ns-clm.config.enabled=1
    uci set ns-clm.config.tenant=<tenant_id>
    uci commit ns-clm
    reload_config

Puoi trovare l'identificatore del tenant nel portale CLM, sotto `Users and Companies` -\> `Companies`.

Per abilitare anche il servizio all'avvio: :

    /etc/init.d/ns-clm enable && /etc/init.d/ns-clm start

Per interrompere e disabilitare il forwarder: :

    /etc/init.d/ns-clm stop && /etc/init.d/ns-clm disable

## Ricezione dei log da dispositivi remoti {#receiving-logs-from-remote-devices}

NethSecurity esegue un input rsyslog che può ricevere messaggi di log da altri dispositivi tramite la rete.  
L'input UDP è abilitato di default sulla porta 514, mentre l'input TCP è disabilitato.

Per motivi di sicurezza, entrambi gli input sono associati all'interfaccia di loopback (`127.0.0.1`) di default, quindi il servizio non accetta log da dispositivi remoti a meno che non venga configurato esplicitamente. L'indirizzo di binding è controllato dalle opzioni `udp_input_address` e `tcp_input_address` della configurazione `syslog`.

Per ricevere log da dispositivi remoti, configurare l'input per ascoltare su tutte le interfacce (`0.0.0.0`) o su un indirizzo IP locale specifico. Esempio per l'input UDP sulla porta 514: ::

`uci set rsyslog.syslog.udp_input_address=0.0.0.0`  
`uci commit rsyslog`  
`/etc/init.d/rsyslog restart`

Lo stesso vale per l'input TCP utilizzando l'opzione `tcp_input_address`. L'accesso a questo servizio deve essere gestito a livello di firewall, aggiungendo le regole appropriate per consentire il traffico in entrata sulla porta scelta.

## Rotazione dei registri {#log-rotation-section}

I registri vengono ruotati per gestire lo spazio su disco e garantire che i file di registro non crescano indefinitamente.

### Rotazione dei registri di archiviazione {#storage-log-rotation-section}

Quando si utilizza l'archiviazione persistente, i registri vengono archiviati da Victoria Logs in `/mnt/data/victoria-logs-data` e conservati per 1 anno.

Fino alla versione 8.8, i log venivano scritti anche in `/mnt/data/log/messages` e ruotati settimanalmente da `logrotate`. Dalla versione 8.9.0 quel file non viene più scritto né ruotato. I file esistenti restano sul disco e possono essere rimossi con:

    rm -rf /mnt/data/log

### Rotazione dei registri in memoria

Il file di registro `/var/log/messages` viene sempre memorizzato nella RAM, anche quando è presente uno storage persistente, e ruotato in base alle dimensioni. Una volta raggiunto un limite predefinito, il registro viene ruotato e compresso per conservare spazio. Il registro ruotato viene salvato come `/var/log/messages.1.gz` in formato gzip. Il sistema conserva solo due versioni del registro: il file attivo e l'ultimo file ruotato e compresso. Dalla versione 1.4.0, per impostazione predefinita, la soglia di rotazione è impostata al 10% del file system tmpfs montato in `/tmp`, con un minimo di 50 MB.

Senza storage persistente, Victoria Logs mantiene i dati in RAM in `/var/lib/victoria-logs-data`, per 7 giorni e fino a 50 MB.

## Raccomandazioni per audit e conformità

Per le distribuzioni orientate all'audit e alla conformità, usare lo storage persistente o l'inoltro remoto dei log.

Configurazione raccomandata:

- sulle appliance fisiche, usare lo storage configurato automaticamente;
- sulle macchine virtuali, configurare un disco virtuale dedicato per i log;
- configurare l'inoltro remoto via syslog, Controller o Cloud Log Manager quando è richiesta la conservazione centralizzata;
- verificare che l'ora di sistema sia sincronizzata con NTP;
- definire una policy di retention allineata ai requisiti di sicurezza dell'organizzazione;
- proteggere i log remoti da accessi non autorizzati o eliminazioni;
- verificare periodicamente che i log siano raccolti e inoltrati correttamente;
- revisionare periodicamente gli accessi amministrativi, le modifiche di configurazione, gli accessi VPN e gli eventi di sicurezza rilevanti.

Lo storage locale persistente fornisce informazioni storiche utili, ma per requisiti di audit più stringenti si raccomanda di inoltrare i log a un sistema esterno come un server syslog, SIEM, Controller o Cloud Log Manager.

## Informazioni correlate

Le azioni amministrative eseguite tramite l'interfaccia NethSecurity vengono registrate e si possono consultare dalla pagina **Logs** o con `ns-logs`, vedere [Consultare i log](#reading-logs).
Per i dettagli sugli utenti amministrativi, i log di audit e come ricostruire l'attività degli amministratori, vedere [Utenti amministrativi](../users-objects/administrative_users.md).