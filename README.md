# ItaLink – Guida all'installazione e alla configurazione

ItaLink è una dashboard web per **SvxLink** che trasforma un Orange Pi Zero o un Raspberry Pi in un gateway radio collegato a **FRN** (Free Radio Network), **EchoLink** o a un **Reflector SvxLink**. Tutto si configura dal browser, senza dover modificare i file a mano.

> Progetto di Salvo IU3XKB.

---

## Indice

1. [Cosa serve](#1-cosa-serve)
2. [Scaricare e scrivere l'immagine](#2-scaricare-e-scrivere-limmagine)
3. [Primo avvio](#3-primo-avvio)
4. [Configurazione guidata](#4-configurazione-guidata)
5. [Dopo la configurazione](#5-dopo-la-configurazione)
6. [Altre impostazioni](#6-altre-impostazioni)
7. [Backup e inizializzazione](#7-backup-e-inizializzazione)
8. [Problemi comuni](#8-problemi-comuni)

---

## 1. Cosa serve

| Componente | Note |
|---|---|
| **Scheda** | Orange Pi Zero (H3) oppure Raspberry Pi 3 |
| **Scheda microSD** | almeno 8 GB, classe 10 |
| **Alimentatore** | 5 V, almeno 2 A |
| **Interfaccia radio** | una di quelle supportate (vedi sotto) o una costruita da te con GPIO |
| **Radio** | qualsiasi ricetrasmettitore con uscita audio, ingresso microfono e PTT |
| **Rete** | WiFi o cavo di rete |

### Interfacce supportate

La configurazione guidata riconosce da sola la scheda e propone solo i profili adatti.

| Profilo | Scheda | Squelch (COS) | PTT |
|---|---|---|---|
| **VR001_orange** | Orange Pi | GPIO 10 | GPIO 7 |
| **VR001_orange_VOX** | Orange Pi | VOX (senza cavetto COS) | GPIO 7 |
| **VR001 Orange SA818** | Orange Pi | GPIO 10 | GPIO 7 |
| **VR001_raspi** | Raspberry Pi | GPIO 22 | GPIO 27 |
| **VR001_raspi_VOX** | Raspberry Pi | VOX (senza cavetto COS) | GPIO 27 |
| **USB2Rig** | tutte e due | VOX | seriale USB (pin RTS) |
| **CM108** | tutte e due | pin HID della CM108 (VOL_DN) | pin HID della CM108 (GPIO3) |
| **Manuale** | tutte e due | GPIO a scelta o VOX | GPIO a scelta |

> Il **VOX** serve quando la radio non ha un'uscita squelch (COS): ItaLink apre il canale quando sente audio.

---

## 2. Scaricare e scrivere l'immagine

1. Scarica l'immagine per la tua scheda:
   - **Orange Pi Zero**: <!-- DA COMPLETARE: link immagine Orange Pi --> `[LINK_ORANGE](https://drive.google.com/file/d/1LWzVV4K0p_uXcjJ_D2Ni0NIp22qZJwxM/view?usp=sharing)`
   - **Raspberry Pi 3**: <!-- DA COMPLETARE: link immagine Raspberry --> `LINK_RASPBERRY`
2. Scrivila sulla microSD con **[balenaEtcher](https://etcher.balena.io/)**, **[USBImager](https://bztsrc.gitlab.io/usbimager/)** o **Win32 Disk Imager**.
3. Inserisci la microSD nella scheda, collega l'interfaccia radio e accendi.

---

## 3. Primo avvio

1. Aspetta 1-2 minuti che la scheda si avvii.
2. Trova l'indirizzo IP della scheda: lo vedi nella pagina del tuo router, nell'elenco dei dispositivi collegati. <!-- DA COMPLETARE: nome host (es. ItaLink) o altro metodo -->
3. Apri il browser e vai su `http://INDIRIZZO-IP/Italink/` <!-- DA COMPLETARE: verificare l'indirizzo esatto della dashboard -->

Al primo accesso ItaLink ti chiede di **scegliere la password della dashboard**. Ti servirà ogni volta che entri.

![Scelta della password](docs/img/01-password.png)

Subito dopo parte la **configurazione guidata**.

---

## 4. Configurazione guidata

La configurazione guidata ha 5 passi. In ogni momento puoi tornare indietro con **Indietro**. Se un dato è sbagliato, l'errore compare in alto e i campi restano compilati.

### Passo 1 – Nominativo e lingua

![Passo 1 – Nominativo e lingua](docs/img/02-wizard-nominativo.png)

- **Lingua**: vale per la dashboard e per la voce di SvxLink (italiano o inglese).
- **Nominativo**: il tuo nominativo, usato nella dashboard e da SvxLink per l'identificazione.
- **Nome del nodo**: il nome che compare nella dashboard (es. *ItaLink*, *Casa*, *Ponte Monte X*).

### Passo 2 – Scheda e interfaccia radio

![Passo 2 – Scheda e interfaccia radio](docs/img/03-wizard-hardware.png)

- In alto vedi la **scheda riconosciuta** (Orange Pi o Raspberry Pi).
- **Profilo hardware**: scegli la tua interfaccia dall'elenco (vedi la [tabella delle interfacce](#interfacce-supportate)). Imposta squelch (COS o VOX) e PTT.
- **Manuale (scegli i GPIO)**: se la tua interfaccia non è nell'elenco, compaiono i campi per scegliere tu:
  - **Squelch (COS)**: *su GPIO* (con chip, linea e "COS attivo basso") oppure *VOX* se la radio non ha il cavetto COS;
  - **PTT**: chip, linea e "PTT attivo basso".
- **Scheda audio**: la scheda audio a cui è collegata la radio (il segno ✓ indica quella in uso).

### Passo 3 – Modulo

![Passo 3 – Modulo](docs/img/04-wizard-modulo.png)

FRN, EchoLink e Reflector **funzionano uno alla volta**: scegli quello che vuoi usare. Potrai cambiarlo in qualsiasi momento dalla pagina **Modulo**.

| Modulo | A cosa serve |
|---|---|
| **FRN** | Free Radio Network: si collega da solo all'accensione |
| **EchoLink** | nodi e conferenze EchoLink: il modulo si attiva all'accensione, il nodo lo scegli tu |
| **Reflector** | collegamento a un reflector SvxLink (talkgroup) |
| **Nessuno** | solo la radio locale, senza collegamenti |

### Passo 4 – Dati del modulo

Se hai già un **backup della configurazione** (vedi [capitolo 7](#7-backup-e-inizializzazione)), in alto puoi caricarlo con **Scegli file → Ripristina da file**: i campi vengono compilati da soli e passi direttamente all'ultimo passo.

#### FRN

![Passo 4 – FRN](docs/img/05-wizard-frn.png)

- **Piattaforma**: *FRI (Free Radio Italia)*, *FRN-Italia* oppure *Personalizzato*. Per FRI e FRN-Italia vedi subito server e server di riserva; con *Personalizzato* inserisci tu server e porte.
- **Stanza FRN**: la stanza in cui entrare (es. *Test*, *Italiano*). Puoi cambiarla anche dopo da **FRN → Impostazioni**.
- **Email** e **Password FRN**: quelle con cui sei registrato su FRN.
- **Nominativo e nome**: come comparirai nella lista FRN (es. `IU3XKB, Salvo`).
- **Banda e canale**, **Città / zona**, **Descrizione**: facoltativi, compaiono agli altri utenti.

#### EchoLink

![Passo 4 – EchoLink](docs/img/06-wizard-echolink.png)

- **Nominativo EchoLink**: quello del nodo, di solito con `-L` per un link (es. `IU3XKB-L`).
- **Password EchoLink**: quella con cui hai registrato il nominativo su EchoLink.
- **Nome sysop** e **Località**: compaiono nell'elenco dei nodi EchoLink.

#### Reflector

Inserisci host e porta del server reflector, il nominativo del nodo, la chiave (password) e i talkgroup. I dati te li dà chi gestisce il reflector.

### Passo 5 – Avvio e riconnessione

![Passo 5 – Avvio e riconnessione](docs/img/07-wizard-avvio.png)

- **Avvialo all'accensione**: il modulo scelto parte da solo all'accensione e a ogni riavvio di SvxLink.
- **Riconnessione automatica**: ogni 2 minuti ItaLink controlla che il modulo sia collegato e, se serve, lo riattiva (aspetta 5 minuti dopo l'accensione e non interviene mentre si sta trasmettendo).

Premi **Fine**: la configurazione viene applicata e SvxLink si riavvia. Dopo circa 20 secondi il modulo scelto si attiva da solo.

Al termine arrivi alla **Home**:

![Home di ItaLink](docs/img/09-home.png)

- in alto: rete WiFi in uso, nome del nodo, temperatura e carico della scheda;
- al centro: l'ora e lo stato di SvxLink (*active* = in funzione);
- sotto: lo stato di **Reflector**, **FRN** ed **EchoLink**. Il modulo scelto risulta **ONLINE** (verde), gli altri **OFFLINE** (rosso). Sotto la scritta vedi l'ultimo evento (es. *IDLE* = collegato, nessuno in trasmissione);
- in alto a destra: il nominativo e il pulsante **DTMF**, per mandare comandi DTMF a SvxLink;
- il menu ☰ in alto a sinistra apre tutte le pagine.

> **Salta la configurazione guidata** (in fondo alla pagina) chiude il wizard senza applicare i passi mancanti: è pensato per chi preferisce configurare tutto a mano dalle pagine della dashboard.

---

## 5. Dopo la configurazione

| Pagina | Cosa ci trovi |
|---|---|
| **Home** | ora, stato di SvxLink e dei collegamenti ([vedi sopra](#passo-5--avvio-e-riconnessione)) |
| **SvxLink → Modulo** | cambiare modulo (FRN, EchoLink, Reflector, Nessuno), riconnessione automatica, avvio automatico |
| **FRN → Impostazioni** | stanza, attiva/esci dal modulo |
| **FRN → Configurazione** | preset del server, dati FRN, backup della configurazione |
| **EchoLink → Impostazioni / Ricerca** | attiva/esci dal modulo, ricerca e collegamento ai nodi |
| **EchoLink → Configurazione** | dati EchoLink, backup della configurazione |
| **SvxLink → Configurazione** | profilo hardware, scheda audio e tutti i parametri di `svxlink.conf` |
| **Memo** | pulsanti per i comandi DTMF più usati ([vedi sotto](#dtmf-e-memo)) |

### Cambiare modulo

Dal menu apri **SvxLink → Modulo**:

![Pagina Modulo](docs/img/10-modulo.png)

- Il modulo in uso ha il riquadro evidenziato e la scritta **ATTIVO**.
- Un modulo grigio con **Non configurato** non si può ancora scegliere: premi **configura** per aprire la sua pagina di configurazione, compila i dati e torna qui.
- Scegli il nuovo modulo e premi **Controlla le modifiche**: vedi le righe di `svxlink.conf` che cambiano. Confermando, SvxLink si riavvia e dopo circa 20 secondi il nuovo modulo si attiva da solo.
- In `svxlink.conf` resta sempre **un solo** modulo: quello scelto. Gli altri vengono disattivati, ma i loro dati restano salvati, quindi puoi tornare indietro quando vuoi.

Più in basso, nella stessa pagina, trovi:
- **Riconnessione automatica**: un solo interruttore, che vale per il modulo scelto, con le ultime azioni del controllo;
- **Avvio automatico dei moduli**: deve risultare *installato*, perché il modulo parta da solo all'accensione;
- i collegamenti alle pagine di configurazione di FRN, EchoLink e Reflector.

---

## 6. Altre impostazioni

### DTMF e Memo

Il pulsante **DTMF** in alto a destra apre un pannello laterale da cui mandi comandi a SvxLink senza usare la radio.

![DTMF e Memo](docs/img/11-dtmf-memo.png)

- **Memo**: pulsanti con i comandi che usi più spesso (es. *EchoLink* `2#`, *FRN* `7#`, collegamento a un nodo o a una conferenza EchoLink, avvio/arresto della registrazione dei QSO, *EXIT* `#`). Un clic e il comando parte.
- **Comandi DTMF di SvxLink**: l'elenco dei comandi principali, come promemoria.
- **Tastierino**: per comporre a mano qualsiasi codice.

I pulsanti Memo si modificano nella pagina **Memo**: per ognuno scegli il **nome** e il **codice DTMF**, e con le frecce ▲ ▼ ne cambi l'ordine.

### WiFi

![WiFi](docs/img/12-wifi.png)

- **Rete attuale**: la rete a cui è collegata la scheda e il suo indirizzo IP (utile per aprire la dashboard).
- **Reti salvate**: le reti memorizzate; con **Collega** passi a un'altra rete, con **Elimina** la togli.
- **Reti disponibili**: premi **Cerca reti**, scegli la rete, inserisci la password e collega.

> Se cambi rete, la scheda prende un nuovo indirizzo IP: ritrovalo nel router per riaprire la dashboard.

### Equalizzatore

Corregge il suono dell'audio ricevuto dalla radio prima che venga mandato in rete (per esempio un audio cupo o troppo acuto).

![Equalizzatore](docs/img/13-equalizzatore.png)

- 10 bande da 125 Hz a 6 kHz: alza o abbassa ciascuna banda; il grafico mostra la curva risultante e il **picco massimo**.
- Modalità **Semplice** (cursori) o **Avanzato** (tabella con i valori).

Più in basso c'è la sezione **Dinamica**:

![Dinamica](docs/img/14-dinamica.png)

- **Noise gate**: taglia il fruscio quando nessuno parla (sotto la soglia).
- **Compressore**: rende più uniforme il volume della voce (chi parla piano e chi parla forte).
- **Limitatore**: evita i picchi troppo alti.

Ogni effetto è attivo solo se spuntato.

### Annunci

![Annunci generali](docs/img/15-annunci.png)

- **Annuncio orario**: la voce dice l'ora ogni ora (sospeso se c'è un QSO in corso, con silenzio nelle ore notturne). Si attiva da **Annunci → Impostazioni**.
- **Annunci generali**: messaggi a orari fissi con file WAV caricati da te (**Nuovo annuncio**). Gli annunci dello stesso minuto vanno in coda e non si sovrappongono mai a quello orario.

### Alimentazione

![Alimentazione](docs/img/16-alimentazione.png)

- **Riavvia / Spegni** la scheda (il comando parte 3 secondi dopo il clic). Spegni sempre da qui prima di togliere la corrente, per non rovinare la microSD.
- **Riavvio automatico**: un riavvio programmato all'ora e nei giorni che scegli (es. ogni notte alle 23:59). Scegli un orario in cui il gateway non si usa.
- Più in basso: **avvio, arresto e riavvio di SvxLink** e dell'**audio monitor** ([vedi sotto](#audio-monitor-e-italink-spectrum)).

### Audio monitor e ItaLink Spectrum

L'**audio monitor** manda in rete locale l'audio che passa da ItaLink (la radio e, quando è attivo, il modulo FRN o EchoLink), così puoi vederlo sul PC con l'analizzatore di spettro **ItaLink Spectrum**. Serve per regolare livelli ed equalizzazione guardando la curva, invece di andare a orecchio.

**1. Avvia l'audio monitor** da **Alimentazione**:

![Audio monitor](docs/img/19-audio-monitor.png)

- **Avvia / Ferma / Riavvia**: accende o spegne lo streaming. Da fermo non esce niente.
- **Avvio all'accensione**: se vuoi che parta da solo a ogni accensione, premi **Attiva avvio automatico**. "Ferma" lo spegne solo fino al prossimo riavvio.

**2. Controlla la porta** in **Audio** (predefinita **9300**):

![Porta del server audio](docs/img/20-porta-websocket.png)

Se la cambi, il server audio si riavvia da solo; l'analizzatore deve usare la stessa porta.

**3. Collega ItaLink Spectrum** sul PC:

![ItaLink Spectrum](docs/img/21-italink-spectrum.png)

- **Sorgente**: *WebSocket svxlink*; nel campo accanto scrivi `INDIRIZZO-IP:9300` (l'IP della scheda, lo trovi in **WiFi**), poi **Avvia**. Con **Cerca** l'app prova a trovare ItaLink da sola nella rete.
- Il grafico mostra lo spettro dell'audio: le linee tratteggiate indicano la **banda FRN / EchoLink (300-3500 Hz)** e la fascia verde la **curva ideale ±3 dB**. Più la curva arancione sta dentro la fascia, più l'audio è equilibrato.
- **Mostra**: *Live*, *Media* e *Picco*; **Smussa** rende la curva più leggibile; **HOLD** congela il grafico; **Screenshot** salva l'immagine.
- **Acquisisci risposta**: registra la risposta di un gateway mentre qualcuno parla; le **risposte salvate** si confrontano tra loro (es. prima e dopo l'equalizzazione) e si possono **esportare per REW** per calcolare l'equalizzazione automatica.
- **REC** registra l'audio; **RX Monitor** lo fa ascoltare dal PC.

> <!-- DA COMPLETARE: link per scaricare ItaLink Spectrum --> ItaLink Spectrum si scarica da: `LINK_SPECTRUM`

### SA818

Solo per le schede con il modulo radio **SA818** (profilo *VR001 Orange SA818*).

![SA818](docs/img/17-sa818.png)

- **Connessione al modulo**: la porta seriale del modulo; **Leggi versione / test modulo** controlla che risponda.
- **Frequenza e toni**: frequenza, tono CTCSS e quando usarlo (solo in ricezione, in trasmissione o entrambi), larghezza di banda, livello di squelch (0-8) e *tail tone*.
- **Programma il modulo** scrive le impostazioni nel modulo. Con l'opzione spuntata SvxLink viene fermato durante l'operazione e poi riavviato.

> Usa solo frequenze su cui sei autorizzato a trasmettere.

### Ventola

![Ventola](docs/img/18-ventola.png)

Comanda una ventola di raffreddamento collegata a un GPIO:

- **Installa servizio ventola** la prima volta; poi il servizio gira in background e legge le impostazioni.
- **Modo di funzionamento**: spenta, sempre accesa, oppure automatica (si accende sopra una temperatura di soglia).
- **Collegamento GPIO**: metodo (libgpiod consigliato), chip e pin; *logica invertita* se la ventola si accende con il pin a livello basso.

> Il pin del GPIO dà solo 3,3 V e pochi milliampere: per la ventola usa un transistor/MOSFET o un modulo relè, non collegarla direttamente.

---

## 7. Backup e inizializzazione

### Backup della configurazione FRN / EchoLink

In **FRN → Configurazione** ed **EchoLink → Configurazione** trovi il riquadro **Backup della configurazione**:

- **Crea backup configurazione**: scarica sul PC un file `.json` con tutti i dati del modulo, **password comprese**. Conservalo al sicuro e non condividerlo.
- **Ripristina da file**: rimette i dati nella configurazione (con anteprima delle modifiche).

Il file si può usare anche nella configurazione guidata, al passo 4, per non riscrivere tutto.

### Inizializza ItaLink

In **Impostazioni ItaLink**, in fondo alla pagina:

![Inizializza ItaLink](docs/img/08-inizializza.png)

Riporta ItaLink come appena installato e fa ripartire la configurazione guidata. Vengono tolti: password della dashboard, nominativo, dati di FRN, EchoLink e Reflector, avvio automatico, riconnessione e memo. Restano WiFi, Tailscale, profilo hardware, annunci ed equalizzatore.

Per confermare scrivi **INIZIALIZZA** e premi **Inizializza**. Prima viene fatto in automatico un backup completo, che trovi nella pagina **Backup**.

> Consiglio: prima di inizializzare, crea il **backup della configurazione** di FRN ed EchoLink. Nel wizard ti basterà caricare il file.

---

## 8. Problemi comuni

**Non trovo la dashboard**
Controlla nel router l'indirizzo IP della scheda e che sia collegata alla stessa rete del PC.

**Lo squelch non si apre / la radio non va in trasmissione**
Rivedi il profilo hardware in **SvxLink → Configurazione → Scheda e profilo hardware**. Se la radio non ha il cavetto COS, usa un profilo **VOX**. Con un'interfaccia autocostruita prova il profilo **Manuale** e, se serve, "attivo basso".

**Il modulo non si collega all'accensione**
Nella pagina **Modulo** controlla che il riquadro **Avvio automatico dei moduli** risulti installato e che il modulo scelto sia quello giusto.

**FRN o EchoLink non accettano i dati**
Verifica email/nominativo e password: devono essere quelli registrati sulla piattaforma.

<!-- DA COMPLETARE: contatti, licenza, ringraziamenti -->
