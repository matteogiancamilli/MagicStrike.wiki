# Interfacce e Astrazioni

## Generalità

Le interfacce e le astrazioni all'interno del progetto sono state usate per definire in modo consono i componenti, favorire polimorfismo ed estensione del progetto, garantendo la flessibilità per aggiornamenti futuri.

## Interfaccia `PersistenzaSalvataggio`

Definisce il contratto di base per la persistenza. Separa il contratto dall'implementazione concreta (`CreatoreSalvataggi`), rendendo possibile sostituire il meccanismo di salvataggio (es. da JSON a database) senza modificare il codice che usa questa interfaccia.

## Interfaccia `GestoreSalvataggi`

Estende `PersistenzaSalvataggio` aggiungendo le operazioni specifiche per la gestione del ciclo di vita di una partita. È il tipo dichiarato in tutti i controller, che dipendono dall'astrazione e non dall'implementazione concreta.

## Interfaccia `Inizializzabile`

Contratto per l'inizializzazione dei controller JavaFX. `NavigatoreSchermate` usa questa interfaccia per iniettare le dipendenze dopo aver caricato ogni scena FXML, senza conoscere il tipo concreto del controller.

Implementazioni: `ControllerNuovaPartita`, `ControllerDialogScreen`.

## Classe astratta `Persona`

Classe radice della gerarchia del personaggio. Contiene solo il nome, separando la responsabilità di denominazione da quella di gioco.

**Perché astratta e non interfaccia:** `Persona` ha stato condiviso (il campo `nome`) e logica comune (getter/setter), quindi la classe astratta è la scelta corretta. L'interfaccia sarebbe appropriata solo se non ci fosse stato.

## Classe astratta `OggettoDati` e Polimorfismo

A differenza di classi puramente dati come `ClasseDati` o `MostroDati` (che delegano l'azione di combattimento centralizzata al `GestoreCombattimento`), gli oggetti di gioco incapsulano comportamenti profondamente diversi l'uno dall'altro (cure, potenziamenti, auto-danni). Per questo motivo, `OggettoDati` funge da classe base astratta che impone il contratto polimorfico `applicaEffetto()`. Le sottoclassi concrete (es. `PozioneSalvaVita`, `SpadaDellaRoccia`) contengono la logica di business univoca. Gson, tramite un Adapter personalizzato e l'uso della Reflection di Java (`Class.forName()`), si occupa di istanziare a runtime la classe corretta leggendone il path configurato nel JSON.

## Classi POJO di dati (`ClasseDati`, `MostroDati`, `LivelloDati`, `AbilitaDati`)

Queste classi definiscono la struttura dei dati statici caricati in modo data-driven. Sono POJO puri (Plain Old Java Objects): nessuna logica di business propria, solo campi e getter. Gson li deserializza direttamente dai file JSON. Questa separazione tra dati e comportamento rende il sistema aperto all'estensione: aggiungere un'entità statica è una modifica al JSON, non al codice.

**`ClasseDati`** espone `abilitaIniziali()` come unica logica di convenienza: crea le istanze di `Abilita` convertendo i `AbilitaDati` tramite `toAbilita()`.

## Registri singleton (`RegistroMostri`, `RegistroLivelli`, `RegistroClassi`, `RegistroOggetti`)

Implementano il **Singleton Pattern** tramite il pattern _holder_ (classe statica interna), che garantisce inizializzazione lazy e thread-safety senza `synchronized`. Espongono un'interfaccia stabile basata su chiavi stringa (`daChiave`) o indici (`daIndice`), isolando il resto del codice dal dettaglio che i dati provengano da JSON.
