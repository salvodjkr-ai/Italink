# ItaLink

<img width="1916" height="880" alt="2026-11-28 14_14_30-ItaLink-casa · Home" src="https://github.com/user-attachments/assets/02aa91fa-85dd-480c-a92a-bd54232a4ec6" />


Dashboard web per gateway radioamatoriali basati su **SvxLink**. Mostra lo stato del gateway in tempo reale e permette di configurare tutto dal browser, senza modificare i file a mano da terminale.

Scritta in PHP (compatibile con PHP 7.4), senza database: le impostazioni sono salvate in file JSON. Funziona su **Orange Pi** e su **Raspberry Pi**, con **Apache**.

## Cosa fa

**Pagina iniziale**
- Stato di Reflector, FRN ed EchoLink: online/offline, chi sta trasmettendo (con nominativo) e, per EchoLink, il nodo o la conferenza collegata.
- Orologio, nome della rete Wi-Fi, temperatura e carico della CPU.
- Pulsanti DTMF (Memo) per inviare i codici a SvxLink con un tocco.

**Modulo attivo**
Reflector, FRN ed EchoLink non possono lavorare insieme. Dal menu **SvxLink → Modulo** scegli quale usare (o nessuno): ItaLink mostra l'anteprima delle modifiche a `svxlink.conf`, le applica e riavvia SvxLink.

<img width="1918" height="879" alt="2026-11-28 14_15_53-ItaLink-casa · SvxLink · Modulo" src="https://github.com/user-attachments/assets/de646f42-c46a-4cbe-a739-f952bf35645f" />


**Configurazione dei moduli**
Per Reflector, FRN ed EchoLink c'è un modulo con due modi di modifica:
- **form** con i campi principali (server, porta, nominativo, password, ecc.);
- **modifica classica** del file di configurazione, come in un editor di testo.

<img width="1919" height="882" alt="2026-11-28 14_17_10-" src="https://github.com/user-attachments/assets/9ce2b694-13dc-49ab-8ed6-e8937ecf0f69" />


In entrambi i casi vedi l'anteprima delle righe cambiate prima di applicare. Una copia di sicurezza del file viene salvata prima di ogni modifica; se SvxLink non riparte, il file precedente viene rimesso a posto.

**Moduli**
- **Reflector:** server, porta, nominativo, chiave, talkgroup.
- **FRN:** server, stanza, utenti collegati, riconnessione automatica.
- **EchoLink:** ricerca dei nodi, stato, configurazione.

**Impostazioni di sistema**
- **Wi-Fi:** reti salvate e connessione, tramite `nmcli`.
- **Audio** ed **equalizzatore**.
- **SA818:** programmazione del modulo radio.
- **Ventola:** controllo di una ventola su GPIO in base alla temperatura.
- **Alimentazione:** riavvio e spegnimento.
- **Password** della dashboard.
- **Backup e ripristino** delle impostazioni.
- **VPN Tailscale** con nome dell'host.

<img width="1920" height="872" alt="2026-11-28 14_18_39-ItaLink-casa · Home" src="https://github.com/user-attachments/assets/d400d4a1-ac66-4bf5-a9d4-ed0fd5974f5f" />


**Altro**
- **Annunci audio:** annunci automatici all'ora e annunci personalizzati.
- **Log** di SvxLink consultabile dal browser.
- **QSO** e memo configurabili.
- **Lingue:** italiano e inglese; per aggiungerne una basta copiare un file in `lang/`.

## Come funziona
- La dashboard gira con l'utente `svxlink` e legge lo stato dal log di SvxLink.
- Le operazioni che richiedono permessi di root passano da due piccoli script in `system/`, `italink-conf` (per i file di SvxLink) e `italink-sys` (Wi-Fi, ventola, ecc.). Sono invocati con `sudo` e accettano solo un elenco ristretto di comandi.
- Accesso con password scelta al primo avvio, con protezione CSRF sui moduli.

## Hardware provato
- Orange Pi con SvxLink 1.9 (armhf).
- Raspberry Pi 3 con Raspberry Pi OS Lite 64 bit.
- Scheda audio USB con chip CM108, PTT e COS via GPIO.

---
*by Salvo IU3XKB*

per raspberry
https://drive.google.com/file/d/1rdNjKGdJFBUqMHPG1d5hawhATDoJORvr/view?usp=sharing

per orange
https://drive.google.com/file/d/1z1I9E3Ez9GKEgE-AdZyqiZ0Z5Q4fhbgX/view?usp=sharing
