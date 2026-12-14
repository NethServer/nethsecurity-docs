---
title: "Live trace"
sidebar_position: 4
---

# Live trace {#live_trace-section}

Quando un client non riesce a raggiungere un sito o un servizio, Live trace indica cosa blocca il suo traffico: una regola firewall, la policy predefinita di una zona, [Threat Shield IP](../security/threat_shield_ip.md), il [filtro DPI](../security/dpi_filter.md), l'IPS, il filtro DNS, il binding MAC o una rotta mancante. Segue il traffico di un client per un tempo limitato, così il problema si trova senza accesso alla shell.

Live trace è disponibile da NethSecurity 8.9.0, in `Monitoraggio` > `Live trace`. È contrassegnato come beta.

## Avviare una sessione

1. In `Indirizzo IP del client`, scegli un client dall'elenco o scrivi il suo indirizzo IP. Deve essere l'indirizzo di un client, non del firewall.
2. Se vuoi, imposta una `Porta` e un `Protocollo` (`TCP` o `UDP`) per tracciare solo quel traffico. Il ping non viene tracciato se porta o protocollo sono impostati.
3. Scegli la `Durata`: 1, 2, 5 o 10 minuti.
4. Fai clic su **Avvia trace**, poi chiedi all'utente di riprovare la connessione.

Mentre la sessione è in corso, la pagina mostra il tempo rimanente e aggiorna i risultati ogni pochi secondi. La sessione termina da sola, oppure fai clic su **Ferma trace** per terminarla prima.

Sul firewall può essere in corso una sola sessione alla volta. Al termine, la pagina mantiene i risultati dell'ultima sessione.

## Risultati

I risultati sono divisi in tre schede.

**Traffico bloccato** elenca il traffico scartato, con:

- `Ultima occorrenza`, `Protocollo`, `Sorgente` e `Destinazione` del traffico bloccato
- `Bloccato da`: la parte del firewall che lo ha bloccato, come `Regola firewall`, `Threat Shield IP (banIP)`, `DPI`, `IPS (Snort)`, `Filtro DNS`, `Binding MAC` o `Routing`, con la regola, la lista o l'applicazione coinvolta
- `Interfacce` e `Tentativi`

Per una regola firewall, fai clic su **Dettagli** per vedere la regola e aprire la pagina delle regole firewall. Per le altre parti del firewall, la riga ha un pulsante per aprire la loro pagina.

La scheda segnala anche il traffico che il firewall non riesce a instradare (`Nessuna rotta verso la destinazione`), e avvisa quando il traffico verso una rete privata esce dalla WAN. Di solito significa che una rotta o un tunnel VPN verso quella rete manca o non è attivo.

**Connessioni** elenca le connessioni aperte del client, con applicazione, velocità e stato. Al termine della sessione, mantiene le connessioni consentite e la regola che le ha accettate.

**Query DNS** elenca le query DNS del client con il loro risultato, incluse quelle bloccate dal filtro DNS.

Fai clic su **Copia risultati** per copiare un riepilogo testuale della sessione, pronto da incollare in un ticket di supporto.

:::note

Una sessione traccia al massimo un numero fisso di connessioni, elementi bloccati e query DNS. Quando raggiunge questi limiti la pagina mostra `Parte del traffico non è stata tracciata`: imposta una porta o un protocollo per restringere il trace.

:::
