## 1. Primo avvio

1. Inserisci la microSD nel Raspberry o nell'Orange Pi.
2. Collega il **cavo di rete** al router.
3. Collega l'alimentazione.
4. Aspetta **2-3 minuti**. Al primo avvio il sistema si allarga da solo a tutta la scheda e può riavviarsi una volta: è normale.

Il primo avvio è più lento dei successivi.

---

## 2. Trova l'indirizzo del gateway

Il modo più semplice: apri la pagina del tuo **router** (di solito `192.168.1.1`) e cerca nell'elenco dei dispositivi collegati quello chiamato **italink**, **raspberrypi** o **orangepi**. Annota l'indirizzo, per esempio `192.168.1.50`.

Dal PC, in alternativa, puoi provare direttamente:

```
http://italink.local/Italink/
```

(non funziona su tutte le reti).

---

## 3. Apri la dashboard

Dal browser apri:

```
http://INDIRIZZO-DEL-GATEWAY/
```

Per esempio `http://192.168.1.50/

1. Alla prima apertura ti chiede di **scegliere la password** della dashboard. Scegline una tua e conservala.
2. Entri nella pagina iniziale, che mostra lo stato di Reflector, FRN ed EchoLink.

---

## 4. Configura il tuo gateway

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

## 5. Metti al sicuro il gateway

L'immagine è uguale per tutti: **cambia le password**.

1. Quella della dashboard l'hai già scelta al primo accesso. Se vuoi cambiarla, vai in **… → Password**.


## 6. Se qualcosa non va

| Problema | Cosa fare |
|---|---|
| Non trovo l'indirizzo del gateway | Controlla che il cavo di rete sia collegato e il LED lampeggi. Riavvia il gateway e cerca di nuovo nel router |
| Il gateway non si avvia (nessun LED) | Controlla alimentatore e scheda: riscrivi l'immagine su un'altra microSD |
| La pagina non si apre | Controlla che l'indirizzo finisca con `/Italink/` (con la I maiuscola) |
| Pagina bianca o errore | Aspetta un minuto dopo l'avvio e ricarica con `Ctrl+F5` |
| La Home dice "Log non leggibile" | Aspetta che SvxLink sia avviato; se resta, vai in **Altre impostazioni → ItaLink** e controlla il percorso del log |
| Non sento l'audio / non va il PTT | Controlla scheda audio USB e collegamenti (vedi sotto), poi la pagina **Audio** |
| Ho dimenticato la password della dashboard | Collegati con SSH e dai: `rm /var/www/html/Italink/data/auth.json`. Alla riapertura potrai sceglierne una nuova |


*by Salvo IU3XKB*
