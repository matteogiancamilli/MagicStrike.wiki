# Panoramica

Durante lo sviluppo del progetto si è puntato a mantenere il più possibile la correttezza del progetto rispetto ai Principi SOLID; di seguito elenco degli esempi dove questi sono stati trattati.

## Single Responsibility Principle

**`CreatoreSalvataggi`** è l'unica classe responsabile di tutta la lettura e scrittura su file. Nessun controller e nessuna classe del modello accede direttamente al filesystem. Se in futuro si vuole cambiare il formato di persistenza (es. da JSON a database), si modifica solo questa classe.

**`FileManager`** è responsabile esclusivamente delle operazioni di I/O fisico su disco (lettura, scrittura, verifica, eliminazione). `CreatoreSalvataggi` si occupa della serializzazione; `FileManager` si occupa dell'accesso al disco.

**`GestoreCombattimento`** è responsabile esclusivamente della risoluzione del turno di battaglia. Non si occupa di navigazione, di salvataggio né di aggiornamento della UI.

**`NavigatoreSchermate`** è l'unico componente che conosce la struttura delle scene FXML e le regole di navigazione tra di esse. I controller non sanno come vengono creati né come si naviga.

**`FabbricaEffetti`** ha un'unica responsabilità: tradurre la chiave stringa `tipoEffetto` (letta dal JSON) nella lambda `EffettoOggetto` corrispondente. Nessun'altra classe conosce questa mappatura.

**I registri (`RegistroMostri`, `RegistroLivelli`, `RegistroClassi`, `RegistroOggetti`)** hanno ognuno un'unica responsabilità: caricare e rendere accessibili i dati di un solo file JSON. Non contengono logica di gioco.

## Open/Closed Principle

**`ClasseDati` e `RegistroClassi`** sono aperti all'estensione: aggiungere una nuova classe di personaggio richiede solo una nuova voce in `classi.json`. Nessuna modifica a `Personaggio`, `GestoreCombattimento`, ai controller o a qualsiasi classe Java esistente.

**`OggettoDati`, `FabbricaEffetti` e `RegistroOggetti`** sono aperti all'estensione: aggiungere un nuovo oggetto con un effetto già esistente richiede solo una nuova voce in `oggetti.json`. Solo se l'effetto è genuinamente nuovo occorre aggiungere un `case` in `FabbricaEffetti` — che rimane comunque l'unico punto di modifica.

**`MostroDati`, `LivelloDati` e i rispettivi registri** sono aperti all'estensione: aggiungere un nuovo nemico o un nuovo livello richiede solo nuove voci in `mostri.json` e `livelli.json`. `GestoreCombattimento`, `Missione` e `NavigatoreSchermate` funzionano senza alcuna modifica.

## Liskov Substitution Principle

`CreatoreSalvataggi` può essere usato ovunque sia attesa una `GestoreSalvataggi` o una `PersistenzaSalvataggio`, poiché rispetta entrambi i contratti senza comportamenti inattesi.

Tutti i registri restituiscono `List` non modificabili: il chiamante può iterare i dati senza rischiare di alterare lo stato condiviso del registro.

## Interface Segregation Principle

L'interfaccia `PersistenzaSalvataggio` definisce solo `salva()`, `carica()` e `esisteSalvataggio()`, ovvero le operazioni strettamente necessarie per chi deve solo leggere e scrivere lo stato.

I metodi `nuovo()` e `resetSalvataggio()`, specifici per la gestione del ciclo di vita di una partita, sono separati in `GestoreSalvataggi` che estende `PersistenzaSalvataggio`. Un componente che ha bisogno solo di salvare e caricare non è costretto a conoscere `nuovo()` e `resetSalvataggio()`.

## Dependency Inversion Principle

**I controller** dichiarano `GestoreSalvataggi` come tipo delle proprie dipendenze, non `CreatoreSalvataggi`. Dipendono dall'astrazione.

**`NavigatoreSchermate`** usa il contratto `Inizializzabile` per iniettare le dipendenze nei controller, senza conoscere il tipo concreto del controller che ha di fronte.

**`GestoreCombattimento`** riceve `Personaggio` e `Nemico` dall'esterno (constructor injection); non istanzia nulla internamente, eliminando l'accoppiamento stretto con i dettagli di creazione.

**`Missione`** non crea direttamente i dati del mostro: li richiede a `RegistroLivelli` e `RegistroMostri`, dipendendo dai registri come astrazioni stabili invece che dall'enum concreto.