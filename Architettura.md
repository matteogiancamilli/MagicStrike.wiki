# Architettura del Progetto

Il progetto utilizza un'architettura a strati per separare nettamente l'interfaccia (JavaFX) dalla logica di gioco. I `controller` gestiscono unicamente gli eventi della UI e delegano ogni calcolo al `model`, che è completamente indipendente dalla grafica.

## Organizzazione dei Package

* **`MainFx.java`**: Entry point dell'applicazione (estende `Application`).
* **`controller/`**: Gestori delle schermate FXML (`Start`, `NuovaPartita`, `DialogScreen`, `Battaglia`).
* **`model/`**: Logica di business pura.
* **`NavigatoreSchermate`**: Orchestratore che gestisce i cambi di scena.
* **`classi/` e `personaggio/`**: Definizione delle classi giocabili tramite `ClasseDati` (caricata da JSON), abilità, inventario e logica dell'entità giocante (inclusi gli oggetti polimorfici e il relativo Adapter per la deserializzazione JSON).
* **`nemici/` e `gioco/`**: Catalogo dei mostri tramite `MostroDati` (caricato da JSON), sistema di progressione tramite `LivelloDati` e `GestoreCombattimento`, il vero e proprio motore che calcola l'esito dei turni.
* **`registry/`**: Package introdotto nel refactoring OCP. Contiene i quattro registri singleton che caricano i dati di gioco dai file JSON a runtime: `RegistroMostri`, `RegistroLivelli`, `RegistroClassi` e `RegistroOggetti`. Ogni registro usa il pattern _holder_ per garantire inizializzazione lazy e thread-safety senza `synchronized`. I dati vengono letti una sola volta all'avvio e rimangono immutabili.
* **`salvataggi/`**: Logica di I/O per serializzare/deserializzare lo stato su `savegame.json` (usando Gson).
* **`interfaces/`**: Contratti per l'inizializzazione dei controller e la gestione della persistenza.
* **`src/main/resources/data/`**: File JSON con i dati di gioco (`mostri.json`, `livelli.json`, `classi.json`, `oggetti.json`). Aggiungere un mostro, un livello, una classe o un oggetto richiede solo l'aggiunta di una voce in questi file, senza modificare il codice Java.

## Gestione dello Stato (Dependency Injection)

Per evitare il problemi di Clean Code delle variabili globali (Global State), il progetto usa la Dependency Injection.
Quando avviene un cambio di scena, il `NavigatoreSchermate` carica l'FXML, recupera il nuovo controller e gli "inietta" le dipendenze necessarie (es. l'istanza del `Personaggio` e del salvataggio) sfruttando il metodo `initDati()` dell'interfaccia `Inizializzabile`.

## Flusso del Gioco

1. **Avvio**: `MainFx` lancia il menu principale (Nuova Partita o Continua).
2. **NuovaPartita**: Se non si è mai giocato al gioco, l'unica scelta disponibile sarà "Nuova Partita", che permetterà al giocatore di creare un nuovo personaggio e partire dal livello 1. Se il giocatore ha già giocato al gioco, sarà disponibile usare il tasto "Continua Partita" per riprendere dal salvataggio precedente.
3. **Narrazione**: Transizione al `ControllerDialogScreen`, che mostra la lore del livello corrente (letta da `RegistroLivelli`) e forza un salvataggio automatico (Autosave).
4. **Scontro**: Passaggio al `ControllerBattaglia`.
* **Vittoria**: Il livello aumenta. Si torna alla schermata di dialogo del livello successivo (o compare il popup di fine gioco).
* **Sconfitta / Fine Mana**: Partita persa, si ricarica automaticamente l'ultimo salvataggio utile per riprovare.