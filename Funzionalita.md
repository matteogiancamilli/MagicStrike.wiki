# Funzionalità

## Generalità

Magic Strike è un RPG a turni con interfaccia grafica desktop. Il giocatore sceglie una classe, affronta cinque scontri narrativi in sequenza, gestisce un inventario di oggetti e salva i progressi tra un livello e l'altro. La partita termina con una **vittoria** (tutti e cinque i mostri sconfitti) o con un **Game Over** (il personaggio viene sconfitto in battaglia, che ricarica automaticamente l'ultimo salvataggio).

---

## Funzionalità implementate

### Menu Principale

* Avvio di una nuova partita
* Caricamento di una eventuale partita salvata 
* Uscita dall'applicazione
* Finestra crediti

### Creazione del Personaggio

* Inserimento del nome tramite campo di testo
* Selezione della classe con descrizione aggiornata dinamicamente
* Creazione del personaggio con statistiche e abilità specifiche della classe scelta

Le classi attualmente disponibili sono: Guerriero, Arciere e Mago (Ognuna con differenti abilità)

### Schermata di Dialogo (Lore)

* Prima di ogni battaglia viene mostrata una schermata narrativa con il testo introduttivo del livello corrente
* Il giocatore può procedere alla battaglia o salvare ed uscire
* Il salvataggio viene eseguito automaticamente prima di passare al combattimento

### Combattimento a turni

* Il giocatore sceglie un'abilità da un elenco di quattro pulsanti con descrizione dinamica tramite Label
* Ogni abilità ha un costo in mana e un cooldown espresso in turni
* Il mostro risponde con un attacco dal danno randomizzato 
* Le barre HP si aggiornano in tempo reale con colore dinamico 
* Il mana si riduce a ogni abilità usata; abilità in cooldown o con mana insufficiente vengono disabilitate

### Gestione dell'Inventario in battaglia

* Tab dedicato agli oggetti durante il combattimento
* Ogni oggetto è colorato per tipo (cura, danno, attacco, difesa, raro)
* Popup di conferma prima dell'uso; l'oggetto viene rimosso dopo l'utilizzo
* L'uso di un oggetto non consuma il turno del giocatore

Gli oggetti disponibili (droppati casualmente a fine battaglia) attualmente implementati sono: Pozione Salva Vita, Pozione del Drago, Scudo del Paladino, Spada della Roccia, Sfera Rivelatrice, Giga Pozione

### Progressione e Drop

* A ogni mostro sconfitto il personaggio sale di livello (+10% vita massima, +5 mana massimo)
* Vita e mana vengono ripristinati al massimo al passaggio di livello
* Un oggetto casuale viene droppato con sistema di pesi (oggetti rari con probabilità ridotta)

### Salvataggio e Caricamento

* Salvataggio automatico prima di ogni battaglia e manuale tramite il pulsante "Salva ed Esci"
* Lo stato serializzato include: nome, classe, livello, vita massima, mana massimo, inventario
* In caso di sconfitta il salvataggio viene ricaricato automaticamente senza perdere progressi

## Condizioni di fine partita e caricamento dell'ultimo salvataggio

* **Vittoria** — tutti e cinque i livelli vengono completati
* **Sconfitta in battaglia** — l'HP del personaggio scende a 0; la partita ricarica l'ultimo salvataggio
* **Mana esaurito** — nessuna abilità è più utilizzabile; la partita ricarica l'ultimo salvataggio
