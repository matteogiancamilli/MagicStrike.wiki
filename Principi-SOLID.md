# Panoramica

Durante lo sviluppo del progetto si è puntato a mantenere il più possibile la correttezza del progetto rispetto ai Principi SOLID; di seguito elenco degli esempi dove questi sono stati trattati.

## S — Single Responsibility Principle

**`CreatoreSalvataggi`** è l'unica classe responsabile di tutta la lettura e scrittura su file. Nessun controller e nessuna classe del modello accede direttamente al filesystem. Se in futuro si vuole cambiare il formato di persistenza (es. da JSON a database), si modifica solo questa classe.

**`FileManager`** è responsabile esclusivamente delle operazioni di I/O fisico su disco (lettura, scrittura, verifica, eliminazione). `CreatoreSalvataggi` si occupa della serializzazione; `FileManager` si occupa dell'accesso al disco.

**`GestoreCombattimento`** è responsabile esclusivamente della risoluzione del turno di battaglia. Non si occupa di navigazione, di salvataggio né di aggiornamento della UI.

**`NavigatoreSchermate`** è l'unico componente che conosce la struttura delle scene FXML e le regole di navigazione tra di esse. I controller non sanno come vengono creati né come si naviga.


## O — Open/Closed Principle

**`TipoClasse`** è aperto all'estensione: aggiungere una nuova classe di personaggio richiede solo una nuova costante nell'enum con il relativo `Supplier<Classe>`. Nessuna modifica a `Personaggio`, `GestoreCombattimento` o ai controller.

**`Oggetto`** è aperto all'estensione: aggiungere un nuovo oggetto richiede solo una nuova costante nell'enum con la propria lambda `EffettoOggetto`. Nessuna modifica a `Inventario`, `Personaggio` o `ControllerBattaglia`.

**`Mostro`** è aperto all'estensione: aggiungere un nuovo nemico richiede solo una nuova costante nell'enum. `GestoreCombattimento` e `Missione` funzionano senza alcuna modifica.

## L — Liskov Substitution Principle

`Guerriero`, `Arciere` e `Mago` possono essere usati ovunque sia atteso un `Classe`: in `TipoClasse.crea()`, in `Personaggio`, in `ControllerNuovaPartita`. Nessuna sottoclasse viola il contratto della classe madre.

`CreatoreSalvataggi` può essere usato ovunque sia attesa una `GestoreSalvataggi` o una `PersistenzaSalvataggio`, poiché rispetta entrambi i contratti senza comportamenti inattesi.

## I — Interface Segregation Principle

L'interfaccia `PersistenzaSalvataggio` definisce solo `salva()`, `carica()` e `esisteSalvataggio()`, ovvero le operazioni strettamente necessarie per chi deve solo leggere e scrivere lo stato.

I metodi `nuovo()` e `resetSalvataggio()`, specifici per la gestione del ciclo di vita di una partita, sono separati in `GestoreSalvataggi` che estende `PersistenzaSalvataggio`. Un componente che ha bisogno solo di salvare e caricare non è costretto a conoscere `nuovo()` e `resetSalvataggio()`.

## D — Dependency Inversion Principle

**I controller** dichiarano `GestoreSalvataggi` come tipo delle proprie dipendenze, non `CreatoreSalvataggi`. Dipendono dall'astrazione.

**`NavigatoreSchermate`** usa il contratto `Inizializzabile` per iniettare le dipendenze nei controller, senza conoscere il tipo concreto del controller che ha di fronte.

**`GestoreCombattimento`** riceve `Personaggio` e `Nemico` dall'esterno (constructor injection); non istanzia nulla internamente, eliminando l'accoppiamento stretto con i dettagli di creazione.
