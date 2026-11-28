# ItaLink

Dashboard web per gateway radioamatoriali basati su **SvxLink**. Mostra lo stato del gateway in tempo reale e permette di configurare tutto dal browser, senza modificare i file a mano da terminale.

Scritta in PHP (compatibile con PHP 7.4), senza database: le impostazioni sono salvate in file JSON. Funziona su **Orange Pi** e su **Raspberry Pi**, con **Apache**.

## Cosa fa

**Pagina iniziale**
- Stato di Reflector, FRN ed EchoLink: online/offline, chi sta trasmettendo (con nominativo) e, per EchoLink, il nodo o la conferenza collegata.
- Orologio, nome della rete Wi-Fi, temperatura e carico della CPU.
- Pulsanti DTMF (Memo) per inviare i codici a SvxLink con un tocco.

**Modulo attivo**
Reflector, FRN ed EchoLink non possono lavorare insieme. Dal menu **SvxLink → Modulo** scegli quale usare (o nessuno): ItaLink mostra l'anteprima delle modifiche a `svxlink.conf`, le applica e riavvia SvxLink.

**Configurazione dei moduli**
Per Reflector, FRN ed EchoLink c'è un modulo con due modi di modifica:
- **form** con i campi principali (server, porta, nominativo, password, ecc.);
- **modifica classica** del file di configurazione, come in un editor di testo.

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

**Altro**
- **Annunci audio:** annunci automatici all'ora e annunci personalizzati.
- **Log** di SvxLink consultabile dal browser.
- **QSO** e memo configurabili.
- **Lingue:** italiano e inglese; per aggiungerne una basta copiare un file in `lang/`.

## Come funziona
- La dashboard gira con l'utente `svxlink` e legge lo stato dal log di SvxLink.
- Le operazioni che richiedono permessi di root passano da due piccoli script in `system/`, `italink-conf` (per i file di SvxLink) e `italink-sys` (Wi-Fi, ventola, ecc.). Sono invocati con `sudo` e accettano solo un elenco ristretto di comandi.
- Accesso con password scelta al primo avvio, con protezione CSRF sui moduli.

## Installazione (in breve)
1. Installa Apache e PHP: `sudo apt install apache2 php libapache2-mod-php php-mbstring`.
2. Copia la cartella in `/var/www/html/Italink`.
3. Dai i permessi: `sudo chown -R svxlink:svxlink /var/www/html/Italink`.
4. Installa i due script di `system/` in `/usr/local/bin/` e la regola `sudoers` (vedi `README`).
5. Apri `http://<indirizzo-del-gateway>/Italink/` e scegli la password al primo accesso.

## Hardware provato
- Orange Pi con SvxLink 1.9 (armhf).
- Raspberry Pi 3 con Raspberry Pi OS Lite 64 bit.
- Scheda audio USB con chip CM108, PTT e COS via GPIO.

---
*by Salvo IU3XKB*
