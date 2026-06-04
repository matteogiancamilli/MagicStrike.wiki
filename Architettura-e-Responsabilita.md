# Architettura e Responsabilità delle Classi

Ho cercato di tenere il codice il più ordinato possibile, ispirandomi al pattern **MVC (Model-View-Controller)** per non mischiare la grafica con la logica del gioco. 

* **Package 'Controller':** Qui ci sono classi come 'ControllerBattaglia' e 'ControllerStart'. La loro *unica* responsabilità è prendere gli input (es. il click su un bottone) dalla GUI in JavaFX e aggiornare le barre della vita o il testo. Non sanno nulla di come si calcolano i danni.
* **Package 'model':** È il cuore del progetto. Per non creare confusione, l'ho diviso in sotto-pacchetti:
  * 'personaggio' e 'classi': Contengono l'interfaccia 'Classe' (implementata da Mago, Guerriero, Arciere) e le entità come 'Personaggio' e 'Inventario'. Ognuno pensa a gestire i propri dati (es. la classe Mago definisce le proprie abilità iniziali).
  * 'nemici': Classi come 'Nemico' e l'Enum 'Mostro' per generare i cattivi del gioco.
  * 'gioco': Qui spicca il `GestoreCombattimento`. Questa classe fa da vero e proprio "arbitro": riceve le mosse, scala il mana, applica i danni, gestisce i contrattacchi del mostro e i cooldown.
* **Package 'interfaces':** Contiene tutte le interfaccie necessarie a mantenere validi i principi SOLID:
  * 'GestoreSalvataggi' e 'PersistenzaSalvatagio': Permettono di gestire i meccanismi per la persistenza dei dati