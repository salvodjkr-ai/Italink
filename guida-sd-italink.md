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

