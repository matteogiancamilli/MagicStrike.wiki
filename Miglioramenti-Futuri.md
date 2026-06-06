# Riporto di Seguito le possibili implementazioni future

## Personalizzazione della giocabilità

* **Nuove classi di personaggio** — aggiungibili con una nuova costante in `TipoClasse` e una nuova sottoclasse di `Classe`, senza modifiche al codice esistente
* **Nuovi mostri e livelli** — aggiungibili con nuove costanti in `Mostro` e `Livello`
* **Nuovi oggetti** — aggiungibili con nuove costanti in `Oggetto` e la relativa lambda `EffettoOggetto`
* **Sistema di esperienza** — punti esperienza e soglie di livello con sblocco di nuove abilità
* **Combattimento interattivo** — il mostro potrebbe avere abilità proprie, stati alterati (stordimento, veleno) o schemi di attacco variabili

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
* **Migrazione a database** — sostituzione del file JSON con SQLite o simili, modificando solo `CreatoreSalvataggi` e `FileManager` grazie all'architettura a strati

---

## Portabilità
= Implementazione di una versione WEB e Mobile
