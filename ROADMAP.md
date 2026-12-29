---
repo: LightYagami28/hp-probook-640-g1-opensource
tags: [roadmap]
---

# Roadmap

## Obiettivo

Port coreboot open source e reverse engineering hardware per HP ProBook 640 G1,
per farlo funzionare come server headless h24.

## In corso

- PR #43 aperta: pulizia della configurazione SonarCloud.
- Sostituzione preventiva dell'HDD SATA `/dev/sda` (settori pendenti SMART) con
  un SSD da 500 GB, con backup speculare.
- Clone locale indietro di 7 commit rispetto alla main remota (al 2026-11-28).

## Problemi noti

- Il port coreboot non è mai stato compilato.
- CI rossa su main (Sonar/Codacy) per token vecchio.
- `data.vbt` non è incluso nel repository.
- Il disco del target ha settori non correggibili: niente flash finché non è
  sostituito.

## Blocchi

- Token Codacy nuovo e accesso a GitLab.
- Dati BIOS mancanti: non procedere al flash finché non sono identificati e
  acquisiti.
- Macchina target `archlinux` (100.71.22.93), pinza Pomona e programmatore
  CH341A per il flash.
- Decisione di Light sul momento del flash.

## Prossimi passi aggiuntivi

- Major arretrata: coreboot 26.09 da compilare e verificare.
- Acquisire i dati BIOS mancanti in modo verificabile prima di qualsiasi
  scrittura.

Stato aggiornato al 2026-11-21. I limiti noti del port sono in
[SPEC.md](SPEC.md).

## Stato attuale

Mappatura dei 15 sottosistemi, estrazione e decompilazione delle tabelle ACPI,
dump della topologia hardware, analisi del descrittore SPI, script del lettore
di impronte VFS495 con test automatici.

Verifiche eseguite sul repository:

- `python3 -m pytest -q`: 22 test superati, 0 errori, 0 warning.
- `ruff check .`: tutti i controlli superati, 0 errori (ordinamento degli
  import corretto).
- `npx --yes markdownlint-cli2 "**/*.md"`: 47 file, 0 problemi.

## Obiettivi

- Rendere il port coreboot compilabile e verificabile in modo riproducibile.
- Mantenere la documentazione hardware accurata e priva di dati proprietari
  non autorizzati.
- Mantenere zero errori e zero warning nei controlli automatici.

## Prossimi passi

1. **Compilare il port su coreboot 26.09.** Oggi non è mai stato
   compilato: aspettarsi errori di API da correggere.
   Vedi [docs/sviluppo.md](docs/sviluppo.md).
2. **Estrarre `data.vbt`** dalla macchina reale: non è inclusa nel repository
   (vedi [NOTICE.md](NOTICE.md)).
3. **Flash in-circuit** con payload SeaBIOS e validazione
   dell'avvio Linux con la sola inizializzazione grafica nativa,
   seguendo [guida al flashing](security_and_flashing/FLASHING_GUIDE.md).
4. **Neutralizzazione di Intel ME** nell'immagine finale, secondo
   l'analisi del descrittore in
   [analisi SPI](firmware_dump/DESCRIPTOR_ANALYSIS.md).
