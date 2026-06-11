# Struttura e Responsabilità delle Classi (SRP)

## `model/classi`

* **Persona**: Astratta. Dati anagrafici base (solo nome).
* **ClasseDati**: POJO che rappresenta i dati di una classe giocabile caricati da `classi.json`. Espone `abilitaIniziali()` per costruire l'array di `Abilita` pronte all'uso. Sostituisce la gerarchia `Classe` / `TipoClasse` / `Guerriero` / `Arciere` / `Mago`, ora rimossa.

## `model/personaggio`

* **Personaggio**: L'entità giocante (estende `Persona`). Centralizza HP, mana, livello, inventario e bonus. Contiene la logica attiva di scontro (`subisciDanno`, `usaMana`, `eseguiFineTurno`). Ora riferisce `ClasseDati` invece dell'ex enum `TipoClasse`.
* **Abilita**: Definisce danno/cura e costo. Gestisce autonomamente lo stato della propria ricarica (`tickCooldown`, `abilitaPronta`).
* **AbilitaDati**: DTO deserializzato da Gson per ogni abilità contenuta in `classi.json`. Espone `toAbilita()` per convertirsi nella classe di dominio `Abilita`. Responsabilità unica: trasporto dati dal JSON al dominio.
* **Inventario**: Lista dinamica che persiste le chiavi stringa degli oggetti (es. `"POZIONESALVAVITA"`) invece dei riferimenti all'enum. Risolve le istanze polimorfiche di `OggettoDati` da `RegistroOggetti` solo quando servono alla UI.


## `model/personaggio`
* **OggettoDati**: Classe base astratta. Sostituisce la vecchia versione POJO e l'enum `Oggetto`. Definisce il contratto polimorfico `applicaEffetto(Personaggio p, Nemico n)` che ogni sottoclasse specifica (es. `PozioneSalvaVita`, `SpadaDellaRoccia`) deve implementare per iniettare la propria logica unica.
* **OggettoAdapter**: Implementa `JsonDeserializer` di Gson. È responsabile dell'istanziazione dinamica degli oggetti a runtime: legge il percorso della classe dalla proprietà `"classeJava"` del JSON e la istanzia sfruttando la Reflection di Java (`Class.forName()`).
* **Drop**: Utility statica per la generazione del loot. Legge la lista degli oggetti da `RegistroOggetti` invece di iterare valori di enum.

## `model/nemici`

* **MostroDati**: POJO caricato da `mostri.json`. Sostituisce l'enum `Mostro`. Contiene statistiche, testo introduttivo e la logica per randomizzare il danno d'attacco tramite `getAttaccoEffettivo()`.
* **Nemico**: Istanza concreta del mostro in combattimento, necessaria per tracciare gli HP correnti slegandoli da quelli massimi di `MostroDati`.

## `model/gioco`

* **GestoreCombattimento**: Motore della battaglia. Riceve input e processa `eseguiTurno()`, restituendo uno stato netto (`OK`, `MANA_INSUFFICIENTE`, vittorie o sconfitte) per la UI. Usa le istanze derivate da `OggettoDati` al posto dell'enum `Oggetto`.
* **Missione**: Risolve il nemico del livello corrente interrogando `RegistroLivelli` e `RegistroMostri` tramite la chiave `chiaveMostro`.
* **LivelloDati**: POJO caricato da `livelli.json`. Sostituisce l'enum `Livello`. Contiene l'id, la chiave del mostro associato e il testo di lore.

## `model/registry`

Package introdotto nel refactoring OCP. Ogni classe è un singleton che carica una risorsa JSON a runtime e la espone tramite `get()`.

* **RegistroMostri**: Carica `mostri.json`. Espone `daChiave(String)` e `daIndice(int)`.
* **RegistroLivelli**: Carica `livelli.json`. Espone `daIndice(int)` e `dimensione()`.
* **RegistroClassi**: Carica `classi.json`. Espone `daChiave(String)` e `tutte()`.
* **RegistroOggetti**: Carica `oggetti.json` avvalendosi del custom `OggettoAdapter`. Espone `daChiave(String)` e `tutti()`.

Tutti i registri usano il pattern _holder_ per l'inizializzazione lazy e thread-safe, e restituiscono liste non modificabili.

## `model/salvataggi`

* **CreatoreSalvataggi**: Modulo di I/O. Usa Gson per leggere/scrivere `savegame.json`. La classe giocata viene serializzata come semplice chiave stringa (es. `"GUERRIERO"`) e deserializzata tramite `RegistroClassi.get().daChiave()`.
* **FileManager**: Responsabile esclusivamente delle operazioni di I/O fisico su disco (lettura, scrittura, verifica, eliminazione). Invariato.
* **Salvataggio**: DTO minimale per la serializzazione JSON. Ora contiene `classeChiave` (String) invece di un riferimento all'enum `TipoClasse`.

## `controller`

* **Start & NuovaPartita**: Menu principale e setup iniziale del personaggio. `ControllerNuovaPartita` ora popola la `ChoiceBox` leggendo le classi da `RegistroClassi.get().tutte()` invece da `TipoClasse.values()`.
* **DialogScreen**: Schermata narrativa. Forza un autosave prima del combattimento e legge il testo di lore da `RegistroLivelli` invece dall'enum `Livello`.
* **Battaglia**: Controller principale. Gestisce barre HP, pulsanti abilità/cooldown, log testuale e timing delle transizioni.
* **NavigatoreSchermate**: Orchestratore unico per i cambi scena. Determina la condizione di vittoria confrontando il livello del personaggio con `RegistroLivelli.get().dimensione()`.