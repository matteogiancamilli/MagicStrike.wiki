# Struttura e Responsabilità delle Classi (SRP)

## `model/classi`

* **Persona**: Astratta. Dati anagrafici base (solo nome).
* **ClasseDati**: POJO che rappresenta i dati di una classe giocabile caricati da `classi.json`. Espone `abilitaIniziali()` per costruire l'array di `Abilita` pronte all'uso. Sostituisce la gerarchia `Classe` / `TipoClasse` / `Guerriero` / `Arciere` / `Mago`, ora rimossa.

## `model/personaggio`

* **Personaggio**: L'entità giocante (estende `Persona`). Centralizza HP, mana, livello, inventario e bonus. Contiene la logica attiva di scontro (`subisciDanno`, `usaMana`, `eseguiFineTurno`). Ora riferisce `ClasseDati` invece dell'ex enum `TipoClasse`.
* **Abilita**: Definisce danno/cura e costo. Gestisce autonomamente lo stato della propria ricarica (`tickCooldown`, `abilitaPronta`).
* **AbilitaDati**: DTO deserializzato da Gson per ogni abilità contenuta in `classi.json`. Espone `toAbilita()` per convertirsi nella classe di dominio `Abilita`. Responsabilità unica: trasporto dati dal JSON al dominio.
* **OggettoDati**: POJO caricato da `oggetti.json`. Sostituisce l'enum `Oggetto`. Delega la risoluzione dell'effetto a `FabbricaEffetti` con inizializzazione lazy (campo `transient`).
* **FabbricaEffetti**: Factory statica che mappa la chiave stringa `tipoEffetto` (letta dal JSON) alla lambda `EffettoOggetto` corrispondente. È l'unico punto del progetto da modificare quando si introduce un effetto genuinamente nuovo.
* **Inventario**: Lista dinamica che ora persiste le chiavi stringa degli oggetti (es. `"POZIONESALVAVITA"`) invece dei riferimenti all'enum. Risolve gli `OggettoDati` da `RegistroOggetti` solo quando servono alla UI.
* **Drop**: Utility statica per la generazione del loot. Ora legge la lista degli oggetti da `RegistroOggetti` invece di iterare `Oggetto.values()`.

## `model/nemici`

* **MostroDati**: POJO caricato da `mostri.json`. Sostituisce l'enum `Mostro`. Contiene statistiche, testo introduttivo e la logica per randomizzare il danno d'attacco tramite `getAttaccoEffettivo()`.
* **Nemico**: Istanza concreta del mostro in combattimento, necessaria per tracciare gli HP correnti slegandoli da quelli massimi di `MostroDati`.

## `model/gioco`

* **GestoreCombattimento**: Motore della battaglia. Riceve input e processa `eseguiTurno()`, restituendo uno stato netto (`OK`, `MANA_INSUFFICIENTE`, vittorie o sconfitte) per la UI. Ora usa `OggettoDati` al posto dell'enum `Oggetto`.
* **Missione**: Risolve il nemico del livello corrente interrogando `RegistroLivelli` e `RegistroMostri` tramite la chiave `chiaveMostro`.
* **LivelloDati**: POJO caricato da `livelli.json`. Sostituisce l'enum `Livello`. Contiene l'id, la chiave del mostro associato e il testo di lore.

## `model/registry`

Package introdotto nel refactoring OCP. Ogni classe è un singleton che carica una risorsa JSON a runtime e la espone tramite `get()`.

* **RegistroMostri**: Carica `mostri.json`. Espone `daChiave(String)` e `daIndice(int)`.
* **RegistroLivelli**: Carica `livelli.json`. Espone `daIndice(int)` e `dimensione()`.
* **RegistroClassi**: Carica `classi.json`. Espone `daChiave(String)` e `tutte()`.
* **RegistroOggetti**: Carica `oggetti.json`. Espone `daChiave(String)` e `tutti()`.

Tutti i registri usano il pattern _holder_ per l'inizializzazione lazy e thread-safe, e restituiscono liste non modificabili.

## `model/salvataggi`

* **CreatoreSalvataggi**: Modulo di I/O. Usa Gson per leggere/scrivere `savegame.json`. Il `TypeAdapter` per `TipoClasse` è stato rimosso: la classe viene ora serializzata come semplice chiave stringa (es. `"GUERRIERO"`) e deserializzata tramite `RegistroClassi.get().daChiave()`.
* **FileManager**: Responsabile esclusivamente delle operazioni di I/O fisico su disco (lettura, scrittura, verifica, eliminazione). Invariato.
* **Salvataggio**: DTO minimale per la serializzazione JSON. Ora contiene `classeChiave` (String) invece di un riferimento all'enum `TipoClasse`.

## `controller`

* **Start & NuovaPartita**: Menu principale e setup iniziale del personaggio. `ControllerNuovaPartita` ora popola la `ChoiceBox` leggendo le classi da `RegistroClassi.get().tutte()` invece da `TipoClasse.values()`.
* **DialogScreen**: Schermata narrativa. Forza un autosave prima del combattimento e legge il testo di lore da `RegistroLivelli` invece dall'enum `Livello`.
* **Battaglia**: Controller principale. Gestisce barre HP, pulsanti abilità/cooldown, log testuale e timing delle transizioni. Usa `OggettoDati` al posto dell'enum `Oggetto`.
* **NavigatoreSchermate**: Orchestratore unico per i cambi scena. Determina la condizione di vittoria confrontando il livello del personaggio con `RegistroLivelli.get().dimensione()` invece di `Livello.values().length`.