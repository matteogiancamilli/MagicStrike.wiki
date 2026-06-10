## Generalità

Le interfacce all'interno del progetto sono state usate per definire in modo consono i componenti, favorire polimorfismo ed estensione del progetto.

## Interfaccia `EffettoOggetto`

Interfaccia funzionale che modella l'effetto di un oggetto. Dopo il refactoring OCP, le implementazioni concrete non si trovano più come lambda nelle costanti di un enum, ma vengono create da `FabbricaEffetti` in base alla chiave `tipoEffetto` letta dal JSON.

**Perché funzionale:** gli effetti degli oggetti sono comportamenti senza stato, ideali per essere espressi come lambda. `FabbricaEffetti` centralizza tutte le implementazioni in un unico posto, rendendo immediato trovare e modificare qualsiasi effetto.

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

## Classi POJO di dati (`ClasseDati`, `MostroDati`, `LivelloDati`, `OggettoDati`, `AbilitaDati`)

Queste classi sostituiscono gli enum `TipoClasse`, `Mostro`, `Livello` e `Oggetto`. Sono POJO puri (Plain Old Java Objects): nessuna logica di business propria, solo campi e getter. Gson li deserializza direttamente dai file JSON. Questa separazione tra dati e comportamento rende il sistema aperto all'estensione: aggiungere un'entità è una modifica al JSON, non al codice.

**`ClasseDati`** espone `abilitaIniziali()` come unica logica di convenienza: crea le istanze di `Abilita` convertendo i `AbilitaDati` tramite `toAbilita()`.

**`OggettoDati`** delega la risoluzione dell'effetto a `FabbricaEffetti` con inizializzazione lazy sul campo `transient effetto`: l'effetto viene costruito solo alla prima chiamata di `applicaEffetto()` e non viene mai serializzato da Gson.

## Classe `FabbricaEffetti`

Factory statica con un unico metodo `crea(String tipoEffetto, int parametro)`. Implementa il **Factory Method Pattern** per la creazione delle lambda `EffettoOggetto`. È l'unico punto del progetto da modificare quando si introduce un tipo di effetto genuinamente nuovo, soddisfacendo SRP (una sola ragione di modifica) e minimizzando la violazione OCP.

## Registri singleton (`RegistroMostri`, `RegistroLivelli`, `RegistroClassi`, `RegistroOggetti`)

Implementano il **Singleton Pattern** tramite il pattern _holder_ (classe statica interna), che garantisce inizializzazione lazy e thread-safety senza `synchronized`. Espongono un'interfaccia stabile basata su chiavi stringa (`daChiave`) o indici (`daIndice`), isolando il resto del codice dal dettaglio che i dati provengano da JSON.