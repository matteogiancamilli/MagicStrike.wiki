# Interfaccia Grafica

## Generalità

* L'interfaccia grafica è realizzata con **JavaFX 25.0.3** usando file **FXML**, creati tramite Scene Builder, per la definizione dei layout, separati dalla logica applicativa contenuta nei controller.
* La navigazione tra le scene è gestita da `NavigatoreSchermate`.
* Ogni schermata ha un proprio file CSS con una palette coerente (`#1a1a2e` sfondo, `#0f3460` blu, `#e94560` rosso).

---

## Schermate implementate

### Menu Principale (`startingscreen.fxml`) permette di:

* Iniziare una nuova partita tramite il tasto "Nuova Partita"
* Continuare una partita, se presente un salvataggio, tramite il tasto "Continua Partita"
* Uscire dal gioco tramite il tasto "Esci"
* Visualizzare i crediti di sviluppo, tramite il tasto Crediti in basso a destra

---

### Creazione Personaggio (`nuovapartita.fxml`) permette di:
* Inserimento del Nome
* Selezione della classe con aggiornamento dinamico della descrizione
* TextArea dedita all'esposizione di messaggi di errore (es. Nome Vuoto)
* Pulsante "Inizia Partita"

---

### Schermata di Dialogo (`dialogscreen.fxml`) permette di:

* Visualizzare la lore di gioco rispetto al livello corrente
* Continuare la partita verso il prossimo livello tramite il tasto "Continua"
* Salvare ed uscire dal gioco tramite il tasto "Salva ed Esci"

---

### Combattimento (`battaglia.fxml`) permette di:

* Visualizzare immagine, barra della vita dinamica e nome del personaggio e del mostro contro cui si sta combattendo
* Accedere al menù di abilità disponibili, compresa la visualizzazione di mana necessario e cooldown corrente
* Accedere al menù degli oggetti ottenuti/utilizzabili
* Visualizzare il mana corrente
* Visualizzare in tempo reale gli avvenimenti del gioco
