---
title: "Abbonamento"
sidebar_position: 1
---

# Abbonamento {#subscription-section}

[Nethesis](https://www.nethesis.it) offre due tipi di servizi di abbonamento per NethSecurity, che forniscono vantaggi e funzionalità aggiuntive:

- **Abbonamento Community**: registrazione self-service principalmente adatta per consulenti IT. Per ulteriori informazioni, consulta la pagina [piani di abbonamento](https://nethsecurity.org/subscription).

  Il portale di abbonamento Community è disponibile su [my.nethserver.com](https://my.nethserver.com)

- **Abbonamento Enterprise**: servizio riservato ai rivenditori Nethesis, contatta il [reparto vendite](mailto:info@nethesis.it).

  Il portale di abbonamento Enterprise è disponibile su: [my.nethesis.it](https://my.nethesis.it). Consultare il [manuale di my.nethesis.it](https://nethserver.github.io/my/it/) per maggiori informazioni.

I vantaggi tipici del servizio di abbonamento includono:

- **Portali di monitoraggio**: gli abbonati possono accedere ai portali di monitoraggio per gestire il loro abbonamento e ricevere [avvisi](../monitoring/monitoring.md#alert-section) per i server registrati. Le notifiche via mail degli avvisi sono disponibili solo con l'abbonamento Enterprise, consultare [Notifiche degli avvisi](../monitoring/alert_notifications.md).
- **Firme DPI migliorate**: i firewall con un abbonamento valido hanno accesso a un database molto più ampio di [firme DPI](../security/dpi_filter.md) (circa 2800 tra applicazioni e protocolli invece di 500) che vengono aggiornate regolarmente.
- **Blocklist Enterprise**: i firewall con un abbonamento valido possono acquistare blocklist IP e DNS di alta qualità. Questi elenchi sono attivamente mantenuti, aggiornati molto frequentemente e mostrano un'elevata efficacia generando un numero molto basso di falsi positivi, possono essere utilizzati nelle blocklist [IP](../security/threat_shield_ip.md) e [DNS](../security/threat_shield_dns.md).
- **Backup remoto automatico**: gli abbonati possono beneficiare di backup remoti automatici della configurazione del firewall. Questa funzione è fondamentale per le aziende che hanno bisogno di garantire la sicurezza dei loro dati e configurazioni.
- **Supporto**: gli abbonati possono ricevere supporto prioritario sui rilasci stabili. Questo può essere cruciale per le aziende che si affidano a NethSecurity per le loro operazioni. Vedi anche [Supporto remoto](./remote_support.md).
- **Consulenza e personalizzazione**: gli abbonati potrebbero ottenere servizi di consulenza e assistenza con la personalizzazione per adattare le funzionalità del server secondo i requisiti aziendali specifici.

È importante notare che sebbene un abbonamento potrebbe non essere richiesto per un uso normale, le aziende con esigenze specifiche o quelle che cercano supporto aggiuntivo e funzionalità potrebbero trovare valore nell'abbonamento all'offerta di NethSecurity.

## Registrare il sistema {#register_subscription-section}

Per registrare il sistema, segui i passaggi seguenti:

- Accedi al portale Enterprise o Community, aggiungi un nuovo server e copia il token
- Accedi al firewall e vai alla pagina `Subscription`
- Incolla il token nel campo `Authentication token`
- Fai clic sul pulsante **Register**

Il sistema si registrerà automaticamente al portale Enterprise o Community corretto.

Tieni presente che il processo di registrazione richiede una connessione Internet attiva.

## Stato dell'abbonamento

La pagina `Subscription` mostra lo stato di un sistema registrato:

- **Active**: il portale ha confermato un abbonamento valido.
- **Inactive**: il portale ha segnalato l'abbonamento come scaduto, sospeso o rimosso.
- **Not verified**: il firewall non ha ancora raggiunto il portale, ad esempio subito dopo un avvio o un aggiornamento dell'immagine senza connessione Internet. Il firewall continua a riprovare e la pagina si aggiorna da sola appena il portale risponde.

Il firewall controlla lo stato all'avvio e ogni 4 ore. Se il portale non è raggiungibile, l'ultimo stato noto viene mantenuto per un massimo di un giorno.

## Rimuovere l'abbonamento

Quando l'abbonamento scade o alla fine di un periodo di prova, fai clic sul pulsante **Cancel registration**.
