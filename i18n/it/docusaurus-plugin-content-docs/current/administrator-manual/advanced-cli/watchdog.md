---
title: "Watchdog hardware"
sidebar_position: 15
---

# Watchdog hardware

Un watchdog hardware è un timer che riavvia la macchina quando il sistema operativo smette di rispondere. Quando il watchdog è attivo, NethSecurity lo aggiorna ogni 5 secondi: se il sistema resta bloccato per più di 30 secondi, il watchdog lo riavvia senza che qualcuno debba spegnere e riaccendere l'apparato.

Il watchdog non è attivo di default. Per usarlo, installare il driver adatto al proprio hardware. I driver fanno parte dei pacchetti extra di NethSecurity, disponibili dalla versione 8.9.0, e si installano da riga di comando.

## Scegliere il driver

Installare **un solo** driver, quello adatto al proprio hardware. Se sono installati più driver, NethSecurity potrebbe usare un watchdog che non è in grado di riavviare la macchina.

| Hardware | Pacchetto |
|---|---|
| Chipset Intel con ICH o PCH meno recenti, molti sistemi Atom e Celeron | `kmod-itco-wdt` |
| Chipset AMD, incluse le schede PC Engines APU | `kmod-sp5100-tco` |
| Macchine virtuali su QEMU, KVM e Proxmox VE, con un dispositivo watchdog | `kmod-i6300esb-wdt` |
| Schede con chip Super I/O Winbond o Nuvoton | `kmod-w83627hf-wdt` |
| Schede con chip Super I/O ITE | `kmod-it87-wdt` |
| Schede con chip Super I/O Fintek | `kmod-f71808e-wdt` |
| Qualsiasi hardware, watchdog software | `kmod-softdog` |

Se l'hardware ha un chipset Intel o AMD supportato, preferire il driver del chipset. Usare un driver Super I/O solo se la documentazione della scheda indica che il watchdog si trova su quel chip.

:::warning

Non installare `kmod-ib700-wdt` a meno che la macchina non sia un single board computer IB700. Questo driver non controlla l'hardware: su qualsiasi altra macchina nasconde il watchdog reale, e il sistema non viene riavviato quando si blocca.

:::

Per identificare l'hardware, eseguire:

    lspci -nn | grep -iE 'isa bridge|lpc|smbus|watchdog'

- Un `LPC Interface Controller` o `ISA bridge` Intel: installare `kmod-itco-wdt`.
- Un `FCH SMBus Controller` AMD: installare `kmod-sp5100-tco`.
- Un `6300ESB Watchdog Timer`: installare `kmod-i6300esb-wdt`.

:::note

Alcuni chipset Intel recenti non sono supportati da `kmod-itco-wdt`.

Il watchdog software riavvia il sistema quando i processi smettono di rispondere, ma non quando si blocca il kernel stesso. Usarlo solo se l'hardware non ha un watchdog supportato.

VMware e Hyper-V non forniscono un watchdog virtuale supportato.

:::

### Proxmox VE

Aggiungere un dispositivo watchdog alla macchina virtuale, poi riavviarla. Dalla shell di Proxmox VE:

    qm set <vmid> --watchdog model=i6300esb,action=reset

Quindi installare `kmod-i6300esb-wdt` in NethSecurity.

## Abilitare il watchdog

Installare il driver, ad esempio su una PC Engines APU:

    apk update
    apk add kmod-sp5100-tco

Quindi riavviare il sistema. Il watchdog si avvia al boot:

    reboot

## Verificare lo stato

Dopo il riavvio, verificare che il driver abbia creato il dispositivo watchdog e che il kernel lo abbia caricato:

    ls -l /dev/watchdog*
    dmesg | grep -iE 'wdt|watchdog|tco'

Se `/dev/watchdog` non esiste, nessun driver watchdog è caricato: verificare che il driver installato sia adatto all'hardware.

## Disabilitare il watchdog

Per disabilitare il watchdog, rimuovere il driver e riavviare il sistema:

    apk del kmod-sp5100-tco
    reboot

:::note

Se il sistema continua a riavviarsi dopo la rimozione del driver, il watchdog potrebbe essere stato avviato dal BIOS o dal firmware. Disabilitarlo dal setup del BIOS.

:::

## Aggiornamento del sistema

Il driver è un pacchetto extra: dopo un aggiornamento del sistema viene reinstallato automaticamente, come descritto in [Ripristino pacchetti extra](../system/updates.md#restore_extra_packages-section). La reinstallazione richiede l'accesso a Internet. Il watchdog torna attivo dopo il riavvio successivo.
