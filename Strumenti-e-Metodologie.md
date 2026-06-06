## Linguaggio e piattaforma = Java 25

## Build tool = Gradle 9.3.0 (`build.gradle.kts`)

---

## Librerie esterne
* **JavaFX 21.0.2** — framework per l'interfaccia grafica desktop
  * Moduli utilizzati: `javafx.controls`, `javafx.fxml`
  * Layout definiti in file FXML, separati dalla logica dei controller
  * Stile gestito tramite file CSS dedicati per ogni schermata

* **Gson 2.11.0** (Google) — serializzazione e deserializzazione JSON
  * Configurato con `GsonBuilder` e `TypeAdapter` personalizzato per `TipoClasse`
  * Usato con `setPrettyPrinting()` per la leggibilità del file di salvataggio

* **JUnit Jupiter 6.0.0** — framework per i test unitari (configurato, integrabile)

---

## Version Control 

* **Git** — gestione del codice sorgente
* **GitHub** — repository pubblico per la consegna del progetto

---

##  IDE

* **IntelliJ IDEA** — ambiente di sviluppo principale, come consigliato dalla specifica del corso
