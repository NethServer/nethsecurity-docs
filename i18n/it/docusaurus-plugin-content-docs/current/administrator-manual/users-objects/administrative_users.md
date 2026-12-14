---
title: "Utenti amministrativi"
sidebar_position: 2
---

# Utenti amministrativi {#administrative_users-section}

NethSecurity consente di assegnare agli utenti locali l'accesso amministrativo all'interfaccia web.

Ogni operatore deve usare un utente amministrativo personale per il lavoro quotidiano, in modo che ogni azione possa essere attribuita a una persona specifica nei log. Non condividere gli account amministrativi tra più operatori.

L'account `root` è riservato alle operazioni di emergenza e ripristino, e alle poche attività che solo `root` può eseguire, come la gestione degli utenti amministrativi. Non usarlo per le attività amministrative ordinarie.

## Ruoli e permessi {#admin_roles-section}

NethSecurity ha tre tipi di account:

- `root`: l'account di sistema locale, con il pieno controllo dell'unità.
- **Utenti amministrativi**: utenti locali con l'opzione **Utente amministratore** abilitata. Accedono all'interfaccia NethSecurity con un account personale e gestiscono il firewall, ma non possono gestire altri amministratori né eseguire operazioni che darebbero loro gli stessi poteri di `root`.
- **Utenti non amministrativi**: utenti locali o remoti utilizzati per servizi come VPN o autenticazione, senza accesso all'interfaccia NethSecurity.

Le seguenti operazioni sono riservate a `root`:

| Operazione | `root` | Utenti amministrativi |
|---|---|---|
| Creare, modificare o eliminare utenti amministrativi, o assegnare e rimuovere il ruolo di amministratore | Sì | No |
| Eliminare un database locale che contiene utenti amministrativi | Sì | No |
| Cambiare la password di `root` o di un altro utente amministrativo | Sì | No, solo la propria |
| Modificare le impostazioni e le chiavi SSH | Sì | No |
| Scaricare un backup, cifrato o no | Sì | No |
| Ripristinare un backup da file | Sì | No |
| Impostare o rimuovere la passphrase dei backup | Sì | No |
| Eseguire un backup cloud e ripristinare un backup cloud | Sì | Sì |
| Scaricare o eliminare un backup cloud | Sì | No |
| Aggiornare il sistema dai repository Nethesis | Sì | Sì |
| Installare un'immagine caricata manualmente | Sì | No |
| Migrare da NethServer 7 | Sì | No |
| Gestire gli utenti non amministrativi e il resto della configurazione | Sì | Sì |

Gli utenti amministrativi possono comunque cambiare la password degli utenti non amministrativi.

L'account del [NethSecurity Controller](../system/controller.md) e l'account del supporto remoto (`nethsupport`) hanno gli stessi permessi di `root`, tranne che il Controller non può modificare le impostazioni e le chiavi SSH.

Tutte le azioni, incluse quelle negate, vengono registrate: vedere [Registro delle attività amministrative](#admin_logging-section).

Solo `root` può accedere tramite SSH. Gli utenti amministrativi non hanno un account di sistema, quindi non possono accedere alla shell.

I nomi utente `root`, `nethsupport` e il nome utente dell'account del Controller sono riservati e non possono essere usati per gli utenti locali.

### Sessioni e 2FA degli amministratori rimossi

Quando un utente amministrativo viene eliminato, o l'opzione **Utente amministratore** viene disabilitata, tutte le sue sessioni attive vengono chiuse non appena le modifiche vengono applicate. L'utente viene disconnesso immediatamente e non può più usare l'interfaccia né le API.

Allo stesso tempo viene eliminata la configurazione 2FA dell'utente: se l'utente torna amministratore, la 2FA va configurata da zero.

Cambiare la password di un utente amministrativo non chiude le sue sessioni attive. Per disconnettere subito un operatore, eliminare l'utente o disabilitare l'opzione **Utente amministratore**.

### Avvisi nella dashboard

La dashboard avvisa `root` quando:

- `root` usa ancora la password predefinita;
- non esiste nessun utente amministrativo oltre a `root`.

Entrambi gli avvisi scompaiono non appena la condizione viene risolta. Il secondo si può anche nascondere con **Non mostrare più**. Creare un account amministrativo personale per ogni operatore e tenere `root` per le operazioni di ripristino.

## Creazione degli utenti amministrativi

Gli utenti amministrativi vengono creati dal database utenti locale.

Per creare un utente amministrativo, accedi come `root`:

1. Crea un utente locale.
2. Imposta una password per l'utente.
3. Abilita l'opzione **Utente amministratore**.
4. Salva e applica la configurazione.

Per informazioni generali sui database utenti locali e remoti, vedere [Database utenti](./users_databases.md).

## 2FA NethSecurity UI {#2fa-section}

Proteggere l'account amministratore di NethSecurity è fondamentale. L'autenticazione a due fattori (2FA) aggiunge un ulteriore livello di sicurezza oltre alla sola password: invece di inserire solo la password, è necessario anche un codice temporaneo generato da un'app separata sullo smartphone o tablet. Questo riduce significativamente il rischio di accesso non autorizzato anche in caso di compromissione della password.

Abilitazione della 2FA su NethSecurity UI:

- Accedi all'interfaccia web di NethSecurity.
- Fai clic sull'icona dell'utente nell'angolo in alto a destra e seleziona **Impostazioni account**.
- Trova l'opzione Autenticazione a due fattori e fai clic su **Configura 2FA**.

Configurazione dell'app di autenticazione:

- Scarica un'app di autenticazione sullo smartphone o tablet. Le opzioni più diffuse includono FreeOTP, Google Authenticator e Microsoft Authenticator.
- Apri l'app e scansiona il codice QR visualizzato nell'interfaccia web di NethSecurity.
- Inserisci il codice a 6 cifre visualizzato dall'app nel campo One-Time Password (OTP).

Il sistema fornisce anche una serie di codici di backup, utilizzabili per accedere in caso di perdita dello smartphone o dell'app di autenticazione. Conservali in modo sicuro, preferibilmente offline.

### Disabilita la 2FA tramite l'interfaccia web

Se l'amministratore può ancora accedere all'interfaccia web:

1. Fai clic sull'icona dell'utente nell'angolo in alto a destra e seleziona **Impostazioni account**.
2. Scorri fino alla sezione **Autenticazione a due fattori**.
3. Fai clic su **Revoca 2FA**.
4. Appare una finestra di dialogo di conferma che avverte della riduzione del livello di sicurezza. Fai clic su **Revoca 2FA** per confermare.
5. Se richiesto, inserisci la password attuale per autorizzare la modifica.

Dopo la conferma, il badge di stato cambia in disabilitato e l'accesso successivo non richiederà più un OTP.

### Disabilita la 2FA dalla riga di comando (recupero di emergenza)

Se un amministratore ha perso sia il dispositivo OTP che i codici di recupero e non può più accedere all'interfaccia web, la 2FA può essere ripristinata direttamente dalla shell come `root` via SSH.

Eseguire i seguenti comandi, sostituendo `<username>` con il nome dell'account amministratore (usare `root` per l'amministratore predefinito):

```bash
SECRETS_DIR=/etc/ns-api-server
USERNAME=root   # cambia con il nome utente interessato

rm -f  "${SECRETS_DIR}/${USERNAME}/secret"
rm -f  "${SECRETS_DIR}/${USERNAME}/codes"
printf '0' > "${SECRETS_DIR}/${USERNAME}/status"
```

Dopo questi comandi l'utente può accedere con sola password. La 2FA può essere riabilitata in qualsiasi momento dall'interfaccia web.
Solo `root` può accedere alla shell, quindi gli utenti amministrativi non possono recuperare il proprio account via SSH: `root` deve eseguire i comandi sopra per loro conto.

## Registro delle attività amministrative {#admin_logging-section}

NethSecurity registra le attività amministrative eseguite tramite l'interfaccia web in `/var/log/messages`. I log amministrativi supportano la risoluzione dei problemi, l'analisi degli incidenti e la ricostruzione dell'audit.

### Dove trovare i log amministrativi

I log vengono scritti in `/var/log/messages` e ruotati settimanalmente. Sono visibili dall'interfaccia nella sezione dedicata. Per visualizzare gli eventi amministrativi dell'interfaccia, usare il filtro `nethsecurity-api`.

Per la conservazione a lungo termine e l'audit centralizzato, configura lo storage persistente per i log, l'inoltro remoto via syslog, l'inoltro tramite Controller o Cloud Log Manager. Per i dettagli vedere [Log](../advanced-cli/logs.md).

### Ricostruzione delle azioni degli amministratori

I log amministrativi consentono di rispondere a domande come:

- chi ha effettuato l'accesso;
- quando l'amministratore ha acceduto al firewall;
- quali pagine dell'interfaccia o funzioni API sono state utilizzate;
- quali aree di configurazione sono state modificate;
- quali valori sono stati inviati;
- se una modifica è stata committata;
- se un'operazione è stata negata;
- se l'azione è stata seguita da errori di servizio o eventi di sicurezza.

Esempio di evento di accesso per l'utente `goofy`:

```bash
Jun 21 09:43:19 NethSec nethsecurity-api[5376]: nethsecurity_api 2024/06/21 09:43:19 middleware.go:78: [INFO][AUTH] authentication success for user goofy
Jun 21 09:43:19 NethSec nethsecurity-api[5376]: nethsecurity_api 2024/06/21 09:43:19 middleware.go:186: [INFO][AUTH] login response success for user goofy
```

Esempio di evento di disconnessione per l'utente `goofy`:

```bash
Jun 21 09:46:13 NethSec nethsecurity-api[5376]: nethsecurity_api 2024/06/21 09:46:13 middleware.go:214: [INFO][AUTH] logout response success for user goofy
```

Esempio di azione eseguita dall'utente `goofy`:

```bash
Jun 21 09:43:19 NethSec nethsecurity-api[5376]: nethsecurity_api 2024/06/21 09:43:19 middleware.go:170: [INFO][AUTH] authorization success for user goofy. POST /api/ubus/call {"path":"ns.dashboard","method":"service-status","payload":{"service":"internet"}}
```

Esempio di operazione negata all'utente `goofy`, che ha tentato di eliminare l'utente amministrativo `donald`:

```bash
Nov 24 14:35:55 NethSec nethsecurity-api[6091]: [AUTH] authorization success for user goofy. POST /api/ubus/call {"path":"ns.users","method":"delete-local-user","payload":{"name":"donald","database":"main"}}
Nov 24 14:35:55 NethSec nethsecurity-api[6091]: [UBUS][RESPONSE] ubus application error: Message='forbidden', Data='{"error":"forbidden"}'
```

La riga `forbidden` non contiene il nome utente: si riferisce alla richiesta registrata subito prima.

## Raccomandazioni per audit e conformità

Per le distribuzioni orientate all'audit:

- creare un account amministrativo personale per ogni operatore;
- evitare account amministrativi condivisi;
- abilitare la MFA per tutti gli utenti amministrativi;
- riservare `root` alle operazioni di emergenza o ripristino quando possibile;
- usare password robuste e proteggere i codici di recupero;
- configurare lo storage persistente per i log o l'inoltro remoto;
- inviare i log a un server syslog remoto, SIEM, Controller o Cloud Log Manager;
- verificare che l'inoltro dei log funzioni correttamente;
- assicurarsi che data, ora e fuso orario siano corretti, preferibilmente usando NTP;
- definire la retention dei log in base alla politica di sicurezza dell'organizzazione;
- proteggere i log remoti da accessi non autorizzati o eliminazioni;
- revisionare periodicamente i log di accesso amministrativo e le modifiche di configurazione.

I log di NethSecurity supportano la ricostruzione dell'audit e l'analisi degli incidenti. I processi organizzativi come l'approvazione delle modifiche, la revisione periodica, la classificazione degli incidenti e la conservazione delle prove rimangono responsabilità dell'organizzazione che gestisce il firewall.

## Limitazioni attuali

- NethSecurity non fornisce attualmente un modello RBAC locale completo per gli amministratori web: gli utenti amministrativi possono modificare qualsiasi parte della configurazione, tranne le operazioni riservate a `root`.
- Un ruolo amministratore locale in sola lettura non è attualmente disponibile.
- Gli utenti amministrativi devono quindi essere assegnati solo a operatori di fiducia.
- Alcune voci di log potrebbero richiedere la correlazione con i log di commit della configurazione o i log di servizi correlati.
- Un evento di autorizzazione indica che la richiesta API è stata consentita, ma è necessario verificare i log correlati per confermare l'effetto finale dell'operazione.
- Non tutte le voci di log contengono necessariamente gli stessi campi.
- I log in memoria locale possono andare persi dopo un riavvio o una rotazione, a meno che non sia configurato lo storage persistente o l'inoltro remoto.

Per requisiti di audit a lungo termine, usare l'inoltro remoto dei log o Cloud Log Manager in aggiunta allo storage locale.
