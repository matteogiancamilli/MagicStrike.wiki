# Uso dell'AI

Dichiaro di aver utilizzato strumenti di Intelligenza Artificiale durante lo sviluppo di questo progetto, privilegiando l'uso come obiettivo di "tutor" e supporto.

Nello specifico ho usato l'AI (Gemini di Google e Claude di Anthropic) per:
* **Troubleshooting iniziale:** Aiuto nella configurazione `build.gradle.kts` e gestione delle dipendenze di JavaFX.
* **Miglioramento dell'Interfaccia:** Scrivere i CSS di JavaFX (es. il file `battaglia.css`).
* **Supporto al Refactoring:** Individuare eventuali problemi di Clean Code e punti dove non si rispettavano i principi SOLID. In particolare:
  * Supporto nella diagnosi della violazione OCP causata dagli enum `Mostro`, `Livello`, `TipoClasse` e `Oggetto` con dati hardcodati.
  * Supporto nella progettazione del refactoring verso classi POJO, file JSON e registri singleton, inclusa la definizione di `FabbricaEffetti` come unico punto di dispatch per gli effetti degli oggetti.
* **Implementazione JavaFX:** Aiuto iniziale sull'implementazione degli eventi JavaFX.
* **Generazione dei testi (Lore):** Generazione di testi descrittivi che compaiono nei vari livelli.
* **Creazione degli Sprite di Gioco:** Generazione di immagini AI dedite a rappresentare Giocatore e Mostri all'interno del gioco.

Tutto il nucleo logico del progetto — inclusa l'architettura delle classi, la gestione dei flussi operativi e la meccanica dei combattimenti — è stato ideato, implementato e testato manualmente in maniera autonoma. L'accuratezza di ogni riga di codice è supportata da una totale comprensione delle logiche OOP e dei principi SOLID applicati. Il ricorso a strumenti di intelligenza artificiale è stato delegato esclusivamente a compiti di supporto (come la formattazione dei fogli di stile, il controllo sintattico di routine e la guida architetturale nei refactoring).