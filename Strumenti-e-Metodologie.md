# Strumenti e Metodologie

## Linguaggio e piattaforma

**Java 25** — build gestito da **Gradle 9.3.0** (file `build.gradle.kts`).

---

## Librerie esterne

* **JavaFX 25.0.3** — framework per l'interfaccia grafica desktop
  * Moduli utilizzati: `javafx.controls`, `javafx.fxml`
  * Layout definiti in file FXML, separati dalla logica dei controller
  * Stile gestito tramite file CSS dedicati per ogni schermata

* **Gson 2.11.0** (Google) — serializzazione e deserializzazione JSON
  * Usato con `setPrettyPrinting()` per la leggibilità del file di salvataggio `savegame.json`
  * Usato dai registri (`RegistroMostri`, `RegistroLivelli`, `RegistroClassi`, `RegistroOggetti`) per deserializzare i file di dati statici all'avvio
  * Utilizzato con un `JsonDeserializer` personalizzato (`OggettoAdapter`) che fa uso della Reflection di Java (`Class.forName()`) per caricare dinamicamente le sottoclassi polimorfiche di `OggettoDati` lette dai file JSON, garantendo la completa adesione all'Open/Closed Principle

* **JUnit Jupiter 6.0.0** — framework per i test unitari (configurato, integrabile)

---

## Version Control

* **Git** — gestione del codice sorgente
* **GitHub** — repository pubblico per la consegna del progetto

---

## IDE

**IntelliJ IDEA** — ambiente di sviluppo principale, come consigliato dalla specifica del corso.
