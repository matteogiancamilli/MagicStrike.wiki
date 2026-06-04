# Principi SOLID ed Estendibilità

Ho cercato di rispettare il più possibile il paradigma a oggetti e i principi SOLID per rendere il codice facilmente estendibile (come richiesto dalle specifiche).

* **Single Responsibility Principle:** Come detto nell'architettura, ogni classe fa una cosa sola. Il `GestoreCombattimento` fa combattere, il `CreatoreSalvataggi` scrive su file, i controller gestiscono la schermata. 
* **Open/Closed Principle:** Ho sfruttato molto l'ereditarietà e il polimorfismo. Ad esempio, se domani volessi aggiungere la classe "Paladino", mi basterà creare una classe `Paladino extends Classe`, definirne le statistiche e aggiungerla alla UI. Non dovrò toccare *nemmeno una riga* della logica di combattimento.
* **Interfacce:** Ho usato diverse interfacce come `GestoreSalvataggi` o `EffettoOggetto` per mantenere basso l'accoppiamento.

**E per il futuro?**
Siccome tutto il pacchetto `model` è totalmente indipendente da JavaFX, se un giorno si volesse trasformare questo gioco in un'app per Android o in un gioco Web, si potrebbero "ridefinire" i controller attuali, adattandoli al sistema per il quale dobbiamo sviluppare il gioco, mantenendo intatta tutta la logica di gioco nel model, e svilupparci sopra una nuova interfaccia grafica.