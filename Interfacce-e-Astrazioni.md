## Generalità

Le interfaccie all'interno del progetto sono state usate per definire in modo consono i componenti, favorire polimorfismo ed estensione del progetto.

## Interfaccia `EffettoOggetto`

Interfaccia funzionale che modella l'effetto di un oggetto. Ogni costante dell'enum `Oggetto` fornisce la propria implementazione come lambda, eliminando la necessità di creare una classe concreta per ogni oggetto.

**Perché funzionale:** Gli effetti degli oggetti sono comportamenti senza stato, ideali per essere espressi come lambda. Questo semplifica drasticamente l'aggiunta di nuovi oggetti all'enum.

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

## Classe astratta `Classe`

Definisce la struttura comune a tutte le classi di gioco. Le sottoclassi (`Guerriero`, `Arciere`, `Mago`) si limitano a fornire i parametri concreti tramite `super(...)` e a definire le proprie abilità iniziali.

**Perché astratta:** `Classe` non deve essere istanziata direttamente; la differenziazione è espressa interamente dalle sottoclassi. Il polimorfismo è sfruttato da `TipoClasse`, che usa un `Supplier<Classe>` per creare l'istanza corretta.

## Enum `TipoClasse` come Factory

`TipoClasse` implementa il **Factory Pattern** tramite un `Supplier<Classe>` per ogni costante. Questo evita qualsiasi costrutto `switch` o `if/else` nella creazione delle classi di gioco, rispettando l'OCP: aggiungere una nuova classe richiede solo una nuova costante nell'enum.

## Enum `Oggetto` con comportamento

Gli oggetti non sono semplici dati ma entità con comportamento, espresso tramite la lambda `EffettoOggetto`. Questo elimina la necessità di una gerarchia di classi per gli oggetti, mantenendo tutta la logica in un unico posto e semplificando l'aggiunta di nuovi oggetti.

## Enum `Mostro` come catalogo comportamentale

Analogamente a `Oggetto`, `Mostro` incapsula non solo i dati del nemico ma anche la logica dell'attacco randomizzato tramite `getAttaccoEffettivo()`, che applica internamente un moltiplicatore variabile. Il catalogo dei nemici è interamente contenuto nell'enum senza file di configurazione esterni.