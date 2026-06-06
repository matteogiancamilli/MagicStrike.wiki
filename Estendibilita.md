## Generalità

In questa sezione vengono descritti tutti punti principali da poter sfruttare in caso si vogliano estendere le funzionalità del gioco.

---

## Inserire classe di personaggio

1. Creare una nuova classe nel package `model/classi` che estende `Classe`
2. Nel costruttore, invocare `super(nome, vita, attacco, velocita, abilitaIniziali())` con i parametri desiderati
3. Definire il metodo statico privato `abilitaIniziali()` con le quattro abilità della classe
4. Aggiungere una nuova costante in `TipoClasse` con il `Supplier` corrispondente e i valori di vita, mana e descrizione

---

## Inserire nuova abilità

Le abilità sono istanze di `Abilita` create direttamente nei costruttori delle classi concrete. Per aggiungere o modificare un'abilità:

1. Aggiungere o modificare un elemento nell'array restituito da `abilitaIniziali()` della classe interessata
2. Il costruttore di `Abilita` accetta: nome, descrizione, danno (negativo per le cure), aumentaVelocita, costoMana, cooldownMax, ripristinoMana

---

## Inserire nuovo mostro

Aggiungere una nuova costante all'enum `Mostro`:

```java
NUOVOMOSTRO(6, 2.0, 400, 45, "Nuovo Mostro", "Testo introduttivo del mostro.");
```

I parametri sono: id, moltiplicatoreAttaccoMax, vitaMassima, attaccoBase, nome, introduzione.

Aggiungere la corrispondente costante in `Livello` se si vuole un sesto livello narrativo:

```java
LIVELLO6(6, "Testo narrativo del livello 6.");
```

---

## Inserire nuovo oggetto

Aggiungere una nuova costante all'enum `Oggetto`:

```java
NUOVOOGGETTO(7, "Descrizione effetto", TipoOggetto.ATTACCO, (p, n) -> p.aggiungiBonusAttacco(20));
```

Il sistema di drop pesato in `Drop` include automaticamente il nuovo oggetto con peso `PESO_NORMALE`. Per renderlo raro, assegnargli `TipoOggetto.RARO`.

---

## Inserire nuova schermata

1. Creare il file FXML in `src/main/resources/javafx/`
2. Creare il controller corrispondente nel package `controller/`
3. Se il controller deve ricevere un `Personaggio` e un `GestoreSalvataggi`, implementare `Inizializzabile`
4. Aggiungere un metodo di navigazione in `NavigatoreSchermate` o usare `NavigatoreSchermate.cambiaScena()`

---

## Portabilità del progetto
= La separazione netta tra `model` e `controller` rende possibile il riutilizzo del modello di dominio su qualsiasi altra piattaforma
