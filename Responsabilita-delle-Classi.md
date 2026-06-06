# Struttura e Responsabilità delle Classi (SRP)

## `model/classi`

* **Persona**: Astratta. Dati anagrafici base (solo nome).
* **Classe**: Astratta. Scheletro delle statistiche di combattimento (HP, velocità, abilità).
* **Guerriero, Arciere, Mago**: Sottoclassi di configurazione. Definiscono le stats iniziali e le abilità specifiche, senza aggiungere nuova logica.
* **TipoClasse (Enum)**: Factory di istanziazione. Mappa le descrizioni e usa `crea()` (tramite Supplier) per generare le classi concrete.

## `model/personaggio`

* **Personaggio**: L'entità giocante (estende `Persona`). Centralizza HP, mana, livello, inventario e bonus. Contiene la logica attiva di scontro (`subisciDanno`, `usaMana`, `eseguiFineTurno`).
* **Abilita**: Definisce danno/cura e costo. Gestisce autonomamente lo stato della propria ricarica (`tickCooldown`, `abilitaPronta`).
* **Inventario & Oggetto**: L'inventario è una lista dinamica. `Oggetto` (Enum) usa delle lambda (`EffettoOggetto`) per applicare direttamente gli effetti. `TipoOggetto` classifica gli item per il CSS della UI.
* **Drop**: Utility statica per la generazione del loot basata su un sistema a pesi (drop comuni: 10, rari: 1).

## `model/nemici`

* **Mostro (Enum)**: Catalogo statico dei nemici. Contiene statistiche massime, lore e la logica per randomizzare il danno d'attacco.
* **Nemico**: Istanza concreta del mostro in combattimento, necessaria per tracciare gli HP correnti slegandoli da quelli massimi dell'Enum.

## `model/gioco`

* **GestoreCombattimento**: Motore della battaglia. Riceve input e processa `eseguiTurno()`, restituendo uno stato netto (`OK`, `MANA_INSUFFICIENTE`, vittorie o sconfitte) per la UI.
* **Missione & Livello (Enum)**: Mappano la progressione, associando l'indice del livello al nemico da affrontare e ai testi di lore dei dialoghi.

## `model/salvataggi`

* **CreatoreSalvataggi & FileManager**: Modulo di I/O. Usano Gson per leggere/scrivere `savegame.json` e gestiscono le eliminazioni. Implementano un TypeAdapter custom per l'Enum delle classi.
* **Salvataggio**: DTO (Data Transfer Object) minimale usato esclusivamente per la serializzazione JSON del personaggio.

## `controller`

* **Start & NuovaPartita**: Menu principale (controlla l'esistenza di salvataggi per sbloccare "Continua") e setup iniziale del personaggio.
* **DialogScreen**: Schermata narrativa di intermezzo. Forza un autosave prima del combattimento.
* **Battaglia**: Controller principale dell'interfaccia. Gestisce barre HP, pulsanti abilità/cooldown, log testuale e timing delle transizioni.
* **NavigatoreSchermate**: Orchestratore unico per i cambi scena. Carica i file FXML e inietta le dipendenze tra i vari controller.