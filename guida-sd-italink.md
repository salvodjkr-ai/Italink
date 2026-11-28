# ItaLink: come preparare la scheda SD dall'immagine

Hai scaricato l'immagine di ItaLink per **Raspberry Pi** o **Orange Pi**. Questa guida ti porta dal file scaricato al gateway funzionante, in pochi passi. Non serve saper usare Linux.

## Che cosa ti serve

- Una **microSD da 16 GB o più** (meglio di marca, classe A1/A2).
- Un lettore di schede per il PC.
- Il Raspberry Pi o l'Orange Pi, con alimentatore adatto.
- Un **cavo di rete** collegato al router, per il primo avvio (l'immagine non ha nessuna rete Wi-Fi salvata).
- Per la radio: scheda audio USB con chip CM108 e i collegamenti di PTT e COS, vedi "Collegamenti" in fondo.

---

## 1. Scarica l'immagine

Dalla pagina di download scegli il file della tua scheda:

| Scheda | File |
|---|---|
| Raspberry Pi | `italink-raspberry.img.xz` |
| Orange Pi | `italink-orangepi.img.xz` |

**Non decomprimere il file `.xz`**: i programmi che scrivono la scheda lo leggono così com'è.

Se il file è diviso in più parti (`.part-aa`, `.part-ab`, …), mettile tutte nella stessa cartella e ricomponile:

- **Windows** (Prompt dei comandi, nella cartella dei file):
  ```
  copy /b italink-raspberry.img.xz.part-* italink-raspberry.img.xz
  ```
- **Linux o Mac:**
  ```
  cat italink-raspberry.img.xz.part-* > italink-raspberry.img.xz
  ```

---

## 2. Scrivi l'immagine sulla scheda SD

### Opzione A: Raspberry Pi Imager (consigliata per il Raspberry)

1. Scarica e installa **Raspberry Pi Imager** dal sito ufficiale del Raspberry Pi.
2. Inserisci la microSD nel lettore.
3. Premi **Scegli sistema operativo**, poi in fondo **Usa personalizzata**, e seleziona il file `.img.xz`.
4. Premi **Scegli archiviazione** e seleziona la tua microSD. Controlla bene la dimensione: tutto quello che c'è sulla scheda viene cancellato.
5. Se ti chiede di personalizzare il sistema, rispondi **No**: ItaLink è già configurato.
6. Premi **Scrivi** e attendi la fine (alcuni minuti).

### Opzione B: balenaEtcher (va bene per Raspberry e Orange Pi)

1. Scarica e installa **balenaEtcher**.
2. **Flash from file** → scegli il file `.img.xz`.
3. **Select target** → scegli la microSD.
4. **Flash!** e attendi la fine.

Al termine il programma verifica la scrittura. Quando dice "completato", espelli la scheda dal PC in modo sicuro.

---

## 3. Primo avvio

1. Inserisci la microSD nel Raspberry o nell'Orange Pi.
2. Collega il **cavo di rete** al router.
3. Collega l'alimentazione.
4. Aspetta **2-3 minuti**. Al primo avvio il sistema si allarga da solo a tutta la scheda e può riavviarsi una volta: è normale.

Il primo avvio è più lento dei successivi.

---

## 4. Trova l'indirizzo del gateway

Il modo più semplice: apri la pagina del tuo **router** (di solito `192.168.1.1`) e cerca nell'elenco dei dispositivi collegati quello chiamato **italink**, **raspberrypi** o **orangepi**. Annota l'indirizzo, per esempio `192.168.1.50`.

Dal PC, in alternativa, puoi provare direttamente:

```
http://italink.local/Italink/
```

(non funziona su tutte le reti).

---

## 5. Apri la dashboard

Dal browser apri:

```
http://INDIRIZZO-DEL-GATEWAY/Italink/
```

Per esempio `http://192.168.1.50/Italink/`.

1. Alla prima apertura ti chiede di **scegliere la password** della dashboard. Scegline una tua e conservala.
2. Entri nella pagina iniziale, che mostra lo stato di Reflector, FRN ed EchoLink.

---

## 6. Configura il tuo gateway

Tutto si fa dal menu in alto a sinistra (le tre lineette).

**a) Scegli il modulo.** Menu **SvxLink → Modulo**. Reflector, FRN ed EchoLink non possono lavorare insieme: seleziona quello che vuoi usare (o "Nessuno"), poi **Controlla le modifiche** e **Applica e riavvia SvxLink**.

**b) Inserisci i tuoi dati.** Nel menu del modulo scelto apri **Configurazione**:
- **Reflector:** server, nominativo, chiave di autenticazione.
- **FRN:** server, porta, email, password, nominativo e utente, stanza.
- **EchoLink:** nominativo (con il suffisso `-L` o `-R`), password, nome e località.

Prima di applicare vedi sempre l'anteprima delle righe che cambiano.

**c) Imposta il Wi-Fi.** Menu **Altre impostazioni → Impostazioni di sistema → Wi-Fi**: cerca la tua rete, inserisci la password e collega. Quando funziona puoi scollegare il cavo di rete.

**d) Controlla l'audio.** Menu **… → Audio**: regola i livelli di ingresso e uscita. Fai una prova con un'altra stazione e correggi se serve.

---

## 7. Metti al sicuro il gateway

L'immagine è uguale per tutti: **cambia le password**.

1. Quella della dashboard l'hai già scelta al primo accesso. Se vuoi cambiarla, vai in **… → Password**.
2. Quella di **sistema** (per il collegamento SSH) è quella indicata nella pagina di download. Cambiala subito: collegati con SSH (`ssh UTENTE@INDIRIZZO-DEL-GATEWAY`), poi esegui:
   ```
   passwd
   ```

---

## 8. Se qualcosa non va

| Problema | Cosa fare |
|---|---|
| Non trovo l'indirizzo del gateway | Controlla che il cavo di rete sia collegato e il LED lampeggi. Riavvia il gateway e cerca di nuovo nel router |
| Il gateway non si avvia (nessun LED) | Controlla alimentatore e scheda: riscrivi l'immagine su un'altra microSD |
| La pagina non si apre | Controlla che l'indirizzo finisca con `/Italink/` (con la I maiuscola) |
| Pagina bianca o errore | Aspetta un minuto dopo l'avvio e ricarica con `Ctrl+F5` |
| La Home dice "Log non leggibile" | Aspetta che SvxLink sia avviato; se resta, vai in **Altre impostazioni → ItaLink** e controlla il percorso del log |
| Non sento l'audio / non va il PTT | Controlla scheda audio USB e collegamenti (vedi sotto), poi la pagina **Audio** |
| Ho dimenticato la password della dashboard | Collegati con SSH e dai: `rm /var/www/html/Italink/data/auth.json`. Alla riapertura potrai sceglierne una nuova |

---

## Collegamenti (Raspberry Pi)

L'immagine è preparata per:

- **Audio:** scheda USB con chip **CM108**.
- **PTT:** **GPIO 27** (numerazione BCM).
- **COS / squelch:** **GPIO 22** (numerazione BCM).

Collega PTT e COS con una interfaccia adatta (per esempio con optoisolatori) e non direttamente alla radio.
L'immagine è stata provata su **Raspberry Pi 3**. Il Raspberry Pi 5 usa un gestore GPIO diverso (`gpiochip4`), quindi PTT e COS vanno adattati nella configurazione di SvxLink.

*(Orange Pi: i pin di PTT e COS di quest'immagine sono da indicare qui dall'autore.)*

---

## Informazioni utili

- **Utente e password di sistema predefiniti:** `[DA COMPLETARE]`
- Il gateway ha un solo modulo attivo alla volta, scelto in **SvxLink → Modulo**.
- Aggiornamenti e codice: pagina di ItaLink su GitHub.

*by Salvo IU3XKB*
