# Architettura del Progetto

Il progetto utilizza un'architettura a strati per separare nettamente l'interfaccia (JavaFX) dalla logica di gioco. I `controller` gestiscono unicamente gli eventi della UI e delegano ogni calcolo al `model`, che è completamente indipendente dalla grafica.

## Organizzazione dei Package

* **`MainFx.java`**: Entry point dell'applicazione (estende `Application`).
* **`controller/`**: Gestori delle schermate FXML (`Start`, `NuovaPartita`, `DialogScreen`, `Battaglia`).
* **`model/`**: Logica di business pura.
* **`NavigatoreSchermate`**: Orchestratore che gestisce i cambi di scena.
* **`classi/` e `personaggio/`**: Definizione delle classi giocabili (`ClasseDati` caricata da JSON), abilità, inventario e logica dell'entità giocante.
* **`nemici/` e `gioco/`**: Catalogo dei mostri (`MostroDati` caricato da JSON), sistema di progressione e `GestoreCombattimento`, il vero e proprio motore che calcola l'esito dei turni.
* **`registry/`**: Registro dei dati di gioco caricati da file JSON a runtime. Contiene `RegistroMostri`, `RegistroLivelli`, `RegistroClassi` e `RegistroOggetti`. I dati sono inizializzati una sola volta tramite il pattern _holder_ (lazy initialization thread-safe) e accessibili globalmente tramite `get()`.
* **`salvataggi/`**: Logica di I/O per serializzare/deserializzare lo stato su `savegame.json` (usando Gson).
* **`interfaces/`**: Contratti per l'inizializzazione dei controller e la gestione della persistenza.
* **`src/main/resources/data/`**: File JSON con i dati di gioco (`mostri.json`, `livelli.json`, `classi.json`, `oggetti.json`). Modificare questi file è l'unico intervento necessario per aggiungere contenuti al gioco.

## Gestione dello Stato (Dependency Injection)

Per evitare problemi di Clean Code delle variabili globali , il progetto usa la Dependency Injection.
Quando avviene un cambio di scena, il `NavigatoreSchermate` carica l'FXML, recupera il nuovo controller e gli "inietta" le dipendenze necessarie (es. l'istanza del `Personaggio` e del salvataggio) sfruttando il metodo `initDati()` dell'interfaccia `Inizializzabile`.

## Flusso del Gioco

1. **Avvio**: `MainFx` lancia il menu principale (Nuova Partita o Continua).
2. **Creazione Personaggio o Ripresa della Partita**: Il giocatore può creare un nuovo personaggio (e quindi una nuova partita), transizionando alla schermata di Creazione Personaggio (Gestita da ControllerNuovaPartita) oppure continuare quella precedentemente iniziata.
2. **Narrazione**: Transizione al `ControllerDialogScreen`, che mostra la lore del livello corrente (letta da `RegistroLivelli`) e forza un salvataggio automatico (Autosave).
3. **Scontro**: Passaggio al `ControllerBattaglia`.
* **Vittoria**: Il livello aumenta. Si torna alla schermata di dialogo del livello successivo (o compare il popup di fine gioco).
* **Sconfitta / Fine Mana**: Partita persa, si ricarica automaticamente l'ultimo salvataggio utile per riprovare.