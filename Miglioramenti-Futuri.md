# Possibili miglioramenti futuri

## Personalizzazione della giocabilità

* **Nuove classi di personaggio** — aggiungibili con una nuova voce in `classi.json`, senza modifiche al codice esistente
* **Nuovi mostri e livelli** — aggiungibili con nuove voci in `mostri.json` e `livelli.json`
* **Nuovi oggetti** — aggiungibili sviluppando specifiche sottoclassi di `OggettoDati` e referenziandole dinamicamente nelle nuove voci in `oggetti.json` tramite Reflection.
* **Sistema di esperienza** — punti esperienza e soglie di livello con sblocco di nuove abilità
* **Combattimento interattivo** — il mostro potrebbe avere abilità proprie (definibili in `mostri.json`), stati alterati (stordimento, veleno) o schemi di attacco variabili

---

## Interfaccia grafica

* **Animazioni di combattimento** — effetti visivi sugli sprite al momento dell'attacco o della cura
* **Schermata di riepilogo partita** — statistiche a fine gioco (danni totali, oggetti usati, turni impiegati)
* **Inventario consultabile fuori dalla battaglia** — schermata dedicata accessibile dalla dialog screen
* **Musica e effetti sonori** — integrazione tramite `MediaPlayer` di JavaFX

---

## Salvataggi

* **Slot di salvataggio multipli** — supporto a più partite salvate contemporaneamente
* **Salvataggio dello stato delle abilità** — preservare i cooldown correnti al salvataggio
* **Migrazione a database** — sostituzione del file JSON con SQLite o simili, modificando solo `CreatoreSalvataggi` e `FileManager` grazie all'architettura a strati; i file JSON di gioco (`mostri.json`, `classi.json`, ecc.) potrebbero essere sostituiti da tabelle o da chiamate a una API REST, modificando solo i registri

---

## Portabilità
Implementazione di una versione WEB e Mobile. L'assenza di dipendenze da enum hardcodati nel modello e la lettura dei dati da file JSON rendono più semplice alimentare i registri da sorgenti esterne (es. API REST) in una versione web o mobile.