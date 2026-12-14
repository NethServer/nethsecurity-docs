---
title: "Threat shield IP"
sidebar_position: 2
---

# Threat shield IP {#threat_shield_ip-section}

NethSecurity è dotato di vari strumenti e integrazioni utili per contrastare le minacce provenienti da internet. Uno di questi strumenti è Threat Shield IP, che blocca qualsiasi traffico proveniente da indirizzi IP compromessi o ad essi destinato, nonché qualsiasi richiesta indirizzata a nomi host potenzialmente dannosi.

Il servizio può caricare liste di blocco mantenute dalla comunità oppure può affidarsi a liste di blocco di alta qualità, frequentemente aggiornate e mantenute da [Nethesis](https://www.nethesis.it) e [Yoroi](https://yoroi.company), un'azienda leader specializzata in CyberSecurity e membro di [Cyber Threat Alliance](https://www.cyberthreatalliance.org). Le liste nere di Yoroi garantiscono un'efficacia straordinaria e un'elevata affidabilità, minimizzando la possibilità di falsi positivi.

Si noti che per accedere alle liste di blocco di Nethesis e Yoroi, la macchina deve disporre di un valido diritto aggiuntivo per questo servizio.

## Configurazione

Il servizio è disabilitato per impostazione predefinita. Per abilitarlo, navigare alla pagina `Threat shield IP` nella sezione `Sicurezza`. Accedere alla scheda `Impostazioni` e attivare l'interruttore `Stato`.

La pagina ha queste schede, in quest'ordine: `Ban da blocklist`, `Ban per brute force`, `Blocklist feed`, `Allowlist feed`, `Blocklist locale`, `Allowlist locale`, `Geoblocking` e `Impostazioni`. La pagina si apre sulla scheda `Ban da blocklist`.

Quando il servizio è abilitato, la scheda `Blocklist feed` mostrerà tutte le liste di blocco disponibili. Puoi abilitare o disabilitare ogni lista di blocco utilizzando l'interruttore sul lato destro dell'elenco. Le liste di blocco abilitate verranno aggiornate automaticamente a intervalli regolari. NethSecurity 8 consente l'utilizzo di liste di blocco Community, Enterprise e [personalizzate](#custom_blocklist-section).

Le modifiche fatte nelle schede `Blocklist feed` e `Allowlist feed` vengono applicate solo dopo aver salvato la configurazione: fai clic su **Modifiche non salvate** nella barra in alto, poi su **Applica le modifiche**.

### Liste di blocco Community

Le liste di blocco Community provengono da contributori della comunità e coprono varie aree: blocco degli annunci, blocco del malware, blocco dello spam, blocco dei tracker e così via. NethSecurity le rende disponibili così come sono.

Le liste Community non forniscono una metrica "Affidabilità" standardizzata, pertanto l'interfaccia utente mostra la loro affidabilità come "Sconosciuta". Come euristica pratica, quando il nome della lista contiene un indicatore di gravità o affidabilità (ad esempio "lvl 1", "level 1"), generalmente denota il tasso di falsi positivi più basso e la massima affidabilità; al contrario, i livelli indicati più alti (ad esempio "lvl 2", "lvl 3", "lvl 4") tipicamente implicano una minore affidabilità e un rischio più elevato di voci aggressive o scorrette. Tuttavia, le convenzioni di denominazione variano e non tutti i provider della comunità includono tali indicatori, quindi rivedi sempre i contenuti e lo scopo di una lista della comunità prima di abilitarla in produzione. Il tipo di licenza di utilizzo può variare a seconda del provider, quindi se l'utilizzo non è personale, potrebbe essere necessario contattare il provider.

**Manutenzione delle liste Community**

Ogni lista di blocco è mantenuta dal suo provider specifico. NethSecurity include già gli URL per scaricare i feed, che sono validi al momento del rilascio. Tuttavia, poiché questi URL sono hard-coded, se il provider li modifica, alcune blocklist potrebbero non essere più scaricabili.

### Liste di blocco Enterprise

:::note

È richiesto un abbonamento

Questa funzione è disponibile solo se il firewall ha un valido [abbonamento Community o Enterprise](../system/subscription.md).

:::

Le liste di blocco Enterprise sono specificamente focalizzate sulla sicurezza e offrono diversi vantaggi rispetto alle liste di blocco mantenute dalla comunità:

1.  **Qualità e accuratezza**: Le liste di blocco Enterprise, come quelle fornite da Nethesis e Yoroi, sono curate e mantenute da rispettabili aziende di cybersicurezza. Queste aziende hanno team dedicati che monitorano e aggiornano continuamente le liste di blocco per garantire che siano accurate ed efficaci nel bloccare il traffico dannoso. Ciò si traduce in un livello più elevato di qualità e accuratezza rispetto alle liste di blocco mantenute dalla comunità, che potrebbero non ricevere lo stesso livello di attenzione e aggiornamenti.
2.  **Tempestività**: Le liste di blocco Enterprise vengono aggiornate frequentemente per includere le minacce più recenti e gli indirizzi IP dannosi. Aziende di cybersicurezza come Nethesis e Yoroi tracciano attivamente le minacce emergenti e le aggiungono prontamente alle loro blocklist. Questo assicura che il tuo sistema sia protetto contro le minacce più recenti e in evoluzione.
3.  **Riduzione dei falsi positivi**: I falsi positivi si verificano quando il traffico legittimo viene bloccato per errore. Le liste di blocco Enterprise sono progettate per minimizzare i falsi positivi curando e verificando attentamente gli indirizzi IP e i nomi host elencati. Le aziende dietro alle blocklist Enterprise hanno processi robusti in atto per garantire che solo le entità dannose siano incluse nelle blocklist. Questo riduce le possibilità che il traffico legittimo venga bloccato, minimizzando i disturbi alla tua rete o ai tuoi servizi.
4.  **Supporto Enterprise**: Le liste di blocco Enterprise spesso vengono fornite con supporto e servizi aggiuntivi personalizzati per ambienti aziendali. Questo include l'accesso al supporto tecnico, alla documentazione e all'assistenza di integrazione. Se riscontri problemi o hai domande durante l'utilizzo delle blocklist Enterprise, puoi affidarti al supporto fornito dalle aziende di cybersicurezza per risolverli efficacemente.

### Direzione {#direction-section}

Ogni feed della blocklist agisce su una specifica direzione del traffico:

- **In entrata**: il feed blocca le connessioni provenienti da internet, sia quelle destinate al firewall stesso sia quelle instradate verso gli host delle reti locali. La maggior parte dei feed di sicurezza, che elencano indirizzi noti come malevoli o compromessi, lavora in questa direzione.
- **In uscita**: il feed blocca le connessioni originate dalle reti locali e dirette verso internet. Questa direzione è usata tipicamente dai feed che impediscono ai client locali di raggiungere una specifica categoria di host remoti, più che proteggere il perimetro da attaccanti esterni.
- **In entrata e in uscita**: il feed viene applicato in entrambe le direzioni.

Il traffico scambiato tra reti locali non viene mai ispezionato, indipendentemente dalla direzione del feed: viene confrontato solo il traffico che attraversa il firewall da o verso internet.

### Porte

Alcuni feed non si applicano a tutto il traffico, ma solo a protocolli e porte di destinazione specifici. Se non è indicata alcuna restrizione, il feed viene confrontato con tutto il traffico.

Questo è frequente per i feed che riguardano un singolo servizio. Ad esempio, un feed che elenca i resolver DNS pubblici viene confrontato solo sulle porte TCP e UDP 53 e 853, mentre un feed che elenca i server DNS-over-HTTPS viene confrontato solo sulle porte TCP e UDP 80 e 443. In entrambi i casi un indirizzo in elenco resta raggiungibile su qualsiasi altra porta: lo scopo è impedire ai client di aggirare il resolver configurato sul firewall, non bloccare completamente l'host.

Tienilo presente quando un feed non sembra produrre l'effetto atteso: un indirizzo in elenco ancora raggiungibile potrebbe semplicemente essere contattato su una porta fuori dall'ambito del feed.

### Affidabilità

Le liste di blocco Enterprise includono un punteggio "Affidabilità" mostrato nell'interfaccia utente. Il punteggio è espresso come un valore da 1 a 10 e rappresenta la valutazione del provider sulla qualità della lista: valori più alti indicano un'affidabilità maggiore e una minore probabilità di falsi positivi. Questa metrica "Affidabilità" è disponibile solo per le liste Enterprise; le liste Community vengono presentate "così come sono" e mostrano "Sconosciuta" per l'affidabilità.

Le blocklist di Yoroi e Nethesis sono blocklist Enterprise. Questi elenchi verranno visualizzati solo se la macchina ha un valido [abbonamento Enterprise o Community](../system/subscription.md) e un valido diritto per il servizio Threat Shield IP.

### Lista di blocco Nethesis community {#nethesis_community-section}

Gli attaccanti di solito colpiscono molti firewall contemporaneamente. I sistemi NethSecurity e NethServer con una sottoscrizione condividono gli indirizzi IP degli attaccanti che bloccano, così ogni altro sistema può bloccarli prima che attacchino.

Come funziona:

- Quando Threat Shield IP blocca un indirizzo IP con la [protezione brute force](#brute_force-section), il firewall invia subito quell'indirizzo a Nethesis. Vengono inviati solo indirizzi pubblici: gli indirizzi privati, CGNAT e link-local non vengono inviati.
- Quando abbastanza sistemi segnalano lo stesso indirizzo, Nethesis lo aggiunge alla lista di blocco `Nethesis community - Level 2`.
- I firewall con l'add-on Threat Shield possono abilitare questa lista dalla scheda `Blocklist feed`, come le altre liste di blocco Enterprise. È disabilitata di default.

I firewall registrati applicano anche la allowlist globale di Nethesis. Gli indirizzi in questa lista, come i server delle sottoscrizioni Nethesis, non vengono mai bloccati. La scheda [Allowlist feed](#allowlist_feeds-section) mostra se è abilitata.

Il comportamento dipende dalla sottoscrizione:

| Firewall | Invia gli indirizzi bloccati | Allowlist globale Nethesis | Lista di blocco `Nethesis community - Level 2` |
|---|---|---|---|
| Non registrato | No | No | Non disponibile |
| Registrato | Sì | Sì | Non disponibile |
| Registrato con l'add-on Threat Shield | Sì | Sì | Disponibile, disabilitata di default |

Non serve alcuna configurazione. L'invio parte quando registri il firewall e si ferma quando annulli la registrazione. Un firewall non registrato non invia nulla.

#### Lista di blocco collettiva gratuita {#nethesis_community_free-section}

I firewall registrati senza l'add-on Threat Shield possono usare una versione gratuita della lista di blocco `Nethesis community - Level 2`. Contiene gli stessi indirizzi, ma con 48 ore di ritardo.

Per usarla, aggiungi un [blocklist feed personalizzato](#custom_blocklist-section), per esempio chiamato `collective`, con `Direzione` impostata su `In entrata` e questo URL sia in `URL lista IPv4` sia in `URL lista IPv6`:

```
https://<system_id>:<secret>@insights.nethesis.it/blocklist/v1/basic-feed
```

Sostituisci `<system_id>` e `<secret>` con le credenziali della subscription. Per leggerle, esegui questi comandi in una shell di root del firewall:

```
uci get ns-plug.config.system_id
uci get ns-plug.config.secret
```

Se annulli la registrazione del firewall e lo registri di nuovo, le credenziali cambiano: modifica il feed e aggiorna gli URL. Con l'add-on Threat Shield, abilita invece `Nethesis community - Level 2`, che non ha ritardo.

#### Interrompere l'invio degli indirizzi bloccati {#nethesis_community_push-section}

L'invio degli indirizzi bloccati a Nethesis è abilitato di default per i firewall registrati. Per disattivarlo, esegui questi comandi in una shell di root del firewall:

```
uci set banip.global.ns_insights_report=0
uci commit banip
```

La modifica vale dal blocco successivo: non serve riavviare alcun servizio. Gli indirizzi vengono comunque bloccati sul firewall, semplicemente non vengono inviati a Nethesis.

Questa impostazione è disponibile solo da riga di comando. Le liste di blocco Enterprise, compresa `Nethesis community - Level 2`, e la allowlist globale di Nethesis continuano a funzionare.

Per riprendere l'invio degli indirizzi bloccati, rimuovi l'impostazione:

```
uci delete banip.global.ns_insights_report
uci commit banip
```

:::warning

Prima di NethSecurity 8.9.0, l'invio si disattivava con l'opzione `banip.global.ban_blockhook`. Questa opzione non interrompe più l'invio. Se l'avevi usata, esegui di nuovo i comandi sopra dopo l'aggiornamento.

:::

### Blocklist feed personalizzati {#custom_blocklist-section}

Puoi aggiungere blocklist tue, scaricate da un server web. Le blocklist personalizzate funzionano con o senza sottoscrizione.

Per aggiungere una blocklist personalizzata:

1. Apri la scheda `Blocklist feed` e fai clic su **Crea feed personalizzato**.
2. Compila i campi:
   - `Stato`: abilita o disabilita la lista.
   - `Nome`: da 3 a 16 lettere minuscole e cifre, iniziando con una lettera. I nomi che iniziano con `yoroi` o `nethesis`, e i nomi `allowlist` e `blocklist`, sono riservati. Il nome non deve essere già usato da un'altra lista e non può essere cambiato in seguito.
   - `Descrizione`: facoltativa.
   - `Direzione`: `In entrata`, `In uscita` o `In entrata e in uscita`. Vedi [Direzione](#direction-section).
   - `URL lista IPv4` e `URL lista IPv6`: l'indirizzo di un file di testo semplice con un indirizzo o una rete IPv4 o IPv6 per riga. Inserisci almeno uno dei due. Sono accettati solo URL `http` e `https`.
3. Fai clic su **Crea**.
4. Salva la configurazione.

Le blocklist personalizzate compaiono per prime, con tipo `Personalizzata`. Usa l'interruttore nella colonna `Stato` per abilitare o disabilitare una lista, fai clic su **Modifica** per cambiarla, oppure apri il menu alla fine della riga e fai clic su **Elimina** per rimuoverla.

Se un file non può essere scaricato, viene usata l'ultima copia scaricata fino al prossimo riavvio.

:::warning

Se un URL contiene nome utente e password, per esempio `https://user:password@example.com/list.txt`, vengono salvati in chiaro. Chiunque abbia accesso alla configurazione del firewall o ai suoi backup può leggerli.

:::

### Allowlist feed {#allowlist_feeds-section}

Threat Shield IP non blocca mai gli indirizzi IP e le reti contenuti nelle allowlist abilitate. La scheda `Allowlist feed` elenca:

- `Allowlist globale Nethesis`: una riga predefinita. Viene abilitata automaticamente quando il firewall ha una sottoscrizione ed è disabilitata senza. Non può essere disabilitata, modificata o eliminata. Vedi [Lista di blocco Nethesis community](#nethesis_community-section).
- Le allowlist personalizzate, scaricate da un server web. Funzionano con o senza sottoscrizione.

Per aggiungere una allowlist personalizzata:

1. Apri la scheda `Allowlist feed` e fai clic su **Crea feed personalizzato**.
2. Compila i campi:
   - `Stato`: abilita o disabilita la lista.
   - `Nome`: stesse regole dei [blocklist feed personalizzati](#custom_blocklist-section).
   - `Descrizione`: facoltativa.
   - `URL della lista`: l'indirizzo di un file di testo semplice con un indirizzo IP o una rete per riga. Le voci IPv4 e IPv6 possono essere mescolate. Sono accettati solo URL `http` e `https`.
3. Fai clic su **Crea**.
4. Salva la configurazione.

Usa l'interruttore nella colonna `Stato` per abilitare o disabilitare una allowlist personalizzata, fai clic su **Modifica** per cambiarla, oppure apri il menu alla fine della riga e fai clic su **Elimina** per rimuoverla. Come per le blocklist personalizzate, se un file non può essere scaricato viene usata l'ultima copia scaricata fino al prossimo riavvio, e le credenziali nell'URL vengono salvate in chiaro.

Per consentire singoli indirizzi, usa l'[Allowlist locale](#local_allowlist-section).

### Logging

La funzione Threat Shield IP include funzionalità avanzate di logging per monitorare e tracciare le minacce potenziali. La sezione di logging consente di configurare quali tipi di pacchetti bloccati vengono registrati:

1.  **Log dei pacchetti bloccati nella chain di pre-routing**: quando abilitata, questa opzione registra i pacchetti bloccati nella catena pre-routing, che elabora i pacchetti prima che entrino nella tabella di routing.
2.  **Log dei pacchetti bloccati in entrata (da Internet)**: se abilitata, questa opzione registra i pacchetti bloccati provenienti dall'interfaccia WAN, sia quelli diretti al firewall stesso (catena WAN-input) sia quelli instradati verso host interni (catena WAN-forward), tipicamente servizi esposti tramite port forwarding. Si noti che abilitare questa opzione può generare un gran numero di log, soprattutto quando il firewall è esposto a traffico intenso o potenzialmente malevolo.
3.  **Log dei pacchetti bloccati inoltrati dalle reti locali verso Internet**: se abilitata, questa opzione registra i pacchetti bloccati originati dalle reti locali e instradati attraverso il firewall verso internet (catena LAN-forward).

Queste opzioni di logging forniscono un controllo granulare su quali pacchetti bloccati vengono registrati, consentendo di esporre metriche all'interno della sezione [monitoraggio in tempo reale](../monitoring/monitoring.md#real_time_monitoring-section) e [monitoraggio storico](../monitoring/monitoring.md#historical_monitoring-section).

### Ban da blocklist {#blocklist_bans-section}

La scheda `Ban da blocklist` mostra gli indirizzi IP bloccati dalle blocklist nell'ultima ora. C'è una riga per ogni indirizzo, blocklist e direzione, e le righe con più hit compaiono per prime. La scheda mostra al massimo 500 righe.

La tabella ha queste colonne:

- `Indirizzo IP`: l'indirizzo bloccato.
- `Blocklist`: la blocklist che contiene l'indirizzo. `Blocklist locale` indica la [blocklist locale](#local_blocklist_ip-section).
- `Direzione`: `In entrata` per il traffico che arriva da internet, `In uscita` quando un host di una rete locale ha provato a raggiungere l'indirizzo.
- `Hit`: quante volte l'indirizzo è stato bloccato.
- `Ultima attività`: quando l'indirizzo è stato bloccato l'ultima volta.

Fai clic su **Dettagli** per vedere le ultime righe di log registrate per quella riga. Fai clic su **Aggiorna** per ricaricare l'elenco.

I dati vengono dalle righe di log che banIP scrive quando scarta un pacchetto, conservate nell'archivio dei log del firewall ([Victoria Logs](../advanced-cli/logs.md#reading-logs)). Per questo:

- compaiono solo le direzioni registrate nei log: abilita `Log dei pacchetti bloccati in entrata (da Internet)` e `Log dei pacchetti bloccati inoltrati dalle reti locali verso Internet` nella scheda `Impostazioni`. Entrambe le opzioni sono abilitate di default.
- banIP limita quante righe di log scrive, quindi `Hit` può essere più basso del numero reale di pacchetti bloccati.

### Allowlist locale {#local_allowlist-section}

A volte potrebbe essere necessario consentire l'accesso a determinati indirizzi IP. Per farlo è possibile utilizzare la scheda `Allowlist locale`. Usa il pulsante **Aggiungi indirizzo** per aggiungere un nuovo indirizzo all'elenco. L'indirizzo può essere un indirizzo IPv4/IPv6 valido con notazione CIDR opzionale, un indirizzo MAC o un nome host completamente qualificato (FQDN).

Ad esempio, l'indirizzo può essere:

- Indirizzo IPv4: 192.168.0.1
- Indirizzo IPv6: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
- Indirizzo IPv4 con notazione CIDR: 192.168.0.0/24
- Indirizzo MAC: 00:0a:95:9d:68:16
- Nome host completamente qualificato: example.com

Un commento può essere associato a ciascun indirizzo per facilitarne la gestione.

Puoi aggiungere un commento per fornire informazioni aggiuntive sull'indirizzo, come il suo scopo o il proprietario. Questo può aiutare nell'organizzazione e nella gestione efficace dell'allowlist.

### Blocklist locale {#local_blocklist_ip-section}

Threat Shield IP include una funzionalità di blocklist locale, che ti consente di specificare manualmente gli indirizzi che devono essere sempre bloccati. Questo fornisce un ulteriore livello di personalizzazione della tua configurazione di sicurezza.

Per accedere e personalizzare la blocklist, vai alla scheda `Blocklist locale` nell'interfaccia Threat Shield IP. Usa il pulsante **Aggiungi indirizzo** per includere nuove voci. Ogni voce è composta da un indirizzo e una descrizione. La sintassi valida per l'indirizzo è la stessa dell'[Allowlist locale](#local_allowlist-section).

Quando aggiungi indirizzi alla blocklist locale, assicurati di inserirli correttamente per evitare di bloccare accidentalmente il traffico legittimo. È anche una buona pratica includere un commento descrittivo per ogni voce per aiutare nella futura gestione e auditing della tua blocklist.

## Geoblocking {#geoblocking-section}

La scheda `Geoblocking` permette di bloccare il traffico di rete in base all'origine geografica degli indirizzi IP, usando feed di indirizzi IP suddivisi per paese. È utile per tenere fuori il traffico proveniente da paesi con cui non prevedi di avere alcuna interazione.

La funzionalità è disabilitata per impostazione predefinita. Per abilitarla, apri la scheda `Geoblocking` e attiva l'interruttore `Geo IP Blocking`. Perché il geoblocking funzioni, Threat Shield IP deve essere abilitato.

I paesi sono organizzati in regioni (Africa, Americhe, Asia, Europa, Oceania e Altri), ognuna mostrata come una card che riporta il numero di paesi attualmente bloccati. Selezionando una regione viene mostrato l'elenco dei suoi paesi, dove puoi:

- bloccare o consentire i singoli paesi con la relativa casella di controllo;
- usare i pulsanti **Blocca tutti** e **Consenti tutti** per agire su tutta la regione in una volta;
- filtrare l'elenco per nome del paese o per stato (bloccato / non bloccato).

Fai clic su **Salva** per applicare la configurazione.

:::warning

Evita di bloccare le regioni in cui si trovano i tuoi utenti, altrimenti il traffico legittimo potrebbe essere scartato.

:::

### Direzione del blocco

Per impostazione predefinita, il geoblocking blocca solo le connessioni **in entrata**, cioè il traffico avviato dai paesi selezionati verso il firewall e le tue reti. Le connessioni in uscita (traffico avviato dai client locali verso host nei paesi selezionati) restano consentite.

Se vuoi bloccare anche le connessioni **in uscita** verso i paesi selezionati, aggiungi il feed `country` alla proprietà `ban_feedinout`, che applica il feed alla catena LAN-forward. Da riga di comando:

```bash
uci add_list banip.global.ban_feedinout='country'
uci commit banip
/etc/init.d/banip restart
```

## Blocca gli attacchi brute force {#brute_force-section}

Dalla versione 8.9.0 di NethSecurity, la protezione brute force si basa su [fail2ban](https://github.com/fail2ban/fail2ban). Quando Threat Shield IP è abilitato, fail2ban legge il log di sistema e banna gli indirizzi che falliscono l'accesso troppe volte. Ogni servizio protetto ha una propria jail, con una propria soglia.

Per configurarla, apri la scheda `Impostazioni` della pagina `Threat shield IP` e vai alla sezione `Blocca attacchi brute force`:

- `Blocca attacchi brute force`: abilita o disabilita la protezione.
- `Tempo di ban`: per quanto tempo un indirizzo resta bannato. Il valore predefinito è 30 minuti.
- `Servizi protetti`: i servizi da proteggere. Ognuno è una jail, e sono tutti abilitati di default.

| Servizio protetto | Jail | Rileva | Banna dopo |
|---|---|---|---|
| `Brute force SSH` | `ns-ssh` | Accessi SSH falliti e disconnessioni prima dell'accesso | 3 errori in 10 minuti |
| `Brute force interfaccia web` | `ns-webui` | Accessi falliti all'interfaccia web e alle API | 8 errori in 1 ora |
| `Brute force OpenVPN` | `ns-openvpn` | Autenticazioni e handshake TLS falliti di OpenVPN Road Warrior | 6 errori in 10 minuti |
| `Login falliti sul reverse proxy` | `ns-proxy-auth` | Risposte 403 del reverse proxy e risposte 401 dell'autenticazione Basic | 6 errori in 10 minuti |
| `Scansione web` | `ns-proxy-scan` | Risposte 404 del reverse proxy e dell'interfaccia web, esclusi i file statici | 20 errori in 2 minuti |

Un ban scarta tutto il traffico di quell'indirizzo, sia verso il firewall sia inoltrato verso altri host. I ban restano attivi dopo un reload del firewall. Con lo [storage persistente](../system/storage.md) restano attivi anche dopo un riavvio, altrimenti vengono persi.

Questi indirizzi non vengono mai bannati:

- gli indirizzi di loopback
- le reti statiche delle interfacce non WAN, quindi gli accessi falliti dalle reti locali non vengono mai bloccati
- gli indirizzi del firewall stesso
- gli indirizzi nell'[allowlist locale](#local_allowlist-section) e negli [allowlist feed](#allowlist_feeds-section)

Ogni nuovo ban viene inviato anche a Nethesis, vedi [Lista di blocco Nethesis community](#nethesis_community-section). Su un cluster in [alta affidabilità](../high-availability/ha_overview_features_limitations.md), fail2ban è in esecuzione solo sul nodo primario.

Gli indirizzi bannati si possono controllare e sbloccare dalla scheda [Ban per brute force](#brute_force_bans-section). Lo stesso si può fare da una shell root del firewall:

    fail2ban-client status
    fail2ban-client status ns-webui
    fail2ban-client unban IP_ADDRESS

fail2ban scrive nel log di sistema i ban, gli sblocchi e gli errori, non ogni tentativo fallito. Per vederli, cerca `fail2ban` nella pagina [Log](../advanced-cli/logs.md#reading-logs) o esegui `ns-logs fail2ban`.

### Ban per brute force {#brute_force_bans-section}

La scheda `Ban per brute force` elenca i ban della protezione brute force, dal più recente. Per ogni ban mostra:

- `Bloccato il`: quando l'indirizzo è stato bannato.
- `Indirizzo IP`: l'indirizzo bannato.
- `Motivo`: il servizio protetto che ha causato il ban.
- `Stato`: `Bannato` se il ban non ha scadenza, `Bannato fino a <data>` se è ancora attivo, `Ban scaduto` altrimenti.
- `Tentativi falliti`: i tentativi falliti che hanno portato al ban.

Usa il campo di ricerca per filtrare l'elenco. Fai clic su **Dettagli** per vedere le righe di log corrispondenti, e su **Sblocca** per rimuovere subito il ban. Fai clic su **Aggiorna** per ricaricare l'elenco.

### NethSecurity 8.8 e precedenti

Su NethSecurity 8.8 e precedenti, la protezione brute force fa parte di banIP. Per impostazione predefinita, i servizi monitorati includono l'accesso SSH e l'accesso all'interfaccia utente di NethSecurity. Il sistema rileva i tentativi di accesso e blocca automaticamente gli IP che non hanno inserito le credenziali corrette.

Per abilitare o disabilitare la protezione brute force, vai alla sezione `Blocca gli attacchi brute force` nell'interfaccia Threat Shield IP, nella scheda `Impostazioni` e usa l'interruttore per attivare o disattivare la funzione.

La protezione brute force si basa sulle stesse catene usate dai feed delle blocklist, che ispezionano solo il traffico che attraversa il firewall da o verso internet. I tentativi di accesso originati da una rete locale vengono rilevati e l'indirizzo sorgente viene aggiunto alla blocklist, ma l'indirizzo non viene effettivamente bloccato, perché nessuna regola ispeziona il traffico inviato da una rete locale al firewall stesso.

La funzione può essere personalizzata regolando le seguenti impostazioni:

- `Blocca dopo N accessi non riusciti`: questa impostazione determina il numero di tentativi di accesso non riusciti consentiti prima che un indirizzo IP venga bloccato. Il valore predefinito è generalmente 3, ma può essere regolato secondo necessità. Un valore più basso aumenta la sicurezza ma può anche aumentare il rischio di falsi positivi, come bloccare utenti legittimi che digitano male le loro credenziali.

- `Schemi per rilevare gli attacchi`: questo campo consente di specificare gli schemi che il sistema utilizza per identificare potenziali attacchi brute force. Gli schemi comuni includono:

  - *Exit before auth from*: rileva i tentativi di autenticazione non riusciti al servizio SSH
  - *authentication failed for user*: identifica i tentativi di autenticazione non riusciti all'interfaccia web di NethSecurity
  - *TLS Auth Error*, *TLS handshake failed*, *AUTH_FAILED*: rileva i tentativi di autenticazione non riusciti al servizio OpenVPN

  Puoi aggiungere schemi aggiuntivi utilizzando il pulsante **Aggiungi schema** per personalizzare il meccanismo di rilevamento. Ogni schema può essere un'espressione regolare *grep* valida.

- `Tempo di blocco`: questa impostazione determina la durata per la quale un indirizzo IP rimane bloccato dopo aver superato il numero di tentativi non riusciti consentiti. L'impostazione predefinita è spesso 30 minuti, ma può essere regolata in base ai tuoi requisiti di sicurezza.

Puoi eseguire ulteriori azioni utilizzando la riga di comando; questi sono i comandi supportati:

- Visualizza tutti gli indirizzi IP attualmente nella blocklist: `/etc/init.d/banip survey blocklistv4`
- Cerca un IP specifico nella blocklist: `/etc/init.d/banip search IP_ADDRESS`
- Sblocca un indirizzo IP: `nft delete element inet banIP blocklistv4 { IP_ADDRESS }`

Tieni presente che devi specificare la blocklist corretta nei comandi quando richiesto (`blocklistv4` per IPv4, `blocklistv6` per IPv6).

### Blocca DoS

Threat Shield IP include anche la protezione contro vari tipi di attacchi Denial of Service (DoS). La protezione DoS limita il traffico eccessivo di protocolli specifici, bloccando quel tipo di traffico finché la situazione non si normalizza. Monitora tutto il traffico in entrata WAN per rilevare e bloccare gli attacchi DoS basati su WAN.

- `Blocca DoS ICMP`: quando abilitata, questa opzione protegge dagli attacchi DoS che utilizzano il protocollo ICMP (Internet Control Message Protocol). Il limite è impostato a 100 pacchetti al secondo.
- `Blocca DoS TCP SYN`: questa opzione, quando attivata, protegge dagli attacchi DoS basati su TCP limitando il numero di nuove connessioni al secondo. Un pacchetto potrebbe essere considerato non valido se non fa parte di una connessione stabilita o se fa parte di una connessione che è stata chiusa. Il limite è impostato a 10 connessioni al secondo.
- `Blocca DoS UDP`: quando abilitata, questa opzione protegge dagli attacchi DoS basati su User Datagram Protocol (UDP). Il limite è impostato a 100 pacchetti al secondo.
