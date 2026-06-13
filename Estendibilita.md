# Estendibilità

## Generalità

In questa sezione vengono descritti tutti i punti principali da poter sfruttare in caso si vogliano estendere le funzionalità del gioco.

Grazie al refactoring OCP, la maggior parte delle estensioni richiede **solo la modifica dei file JSON** in `src/main/resources/data/`, senza toccare alcun file `.java`.

---

## Inserire una nuova classe di personaggio

1. Aprire `src/main/resources/data/classi.json`
2. Aggiungere un nuovo oggetto JSON seguendo la struttura esistente:

```json
{
  "chiave": "PALADINO",
  "nome": "Paladino",
  "descrizione": "Descrizione",
  "vita": 350,
  "mana": 90,
  "velocita": 2,
  "abilita": [
    {
      "nome": "Colpo Sacro",
      "descrizione": "Infligge danno con la luce divina.",
      "danno": 40,
      "costoMana": 12,
      "cooldownMax": 0,
      "ripristinoMana": 0,
      "aumentaVelocita": 0
    }
  ]
}
```

Nessuna modifica al codice Java è necessaria: `RegistroClassi` la caricherà automaticamente, e `ControllerNuovaPartita` la mostrerà nella `ChoiceBox`.

---

## Inserire una nuova abilità

Le abilità sono definite direttamente nell'array `"abilita"` della classe in `classi.json`. Per aggiungere o modificare un'abilità basta modificare quell'array.

I campi del costruttore sono: `nome`, `descrizione`, `danno` (negativo per le cure), `costoMana`, `cooldownMax`, `ripristinoMana`, `aumentaVelocita`.

---

## Inserire un nuovo mostro

1. Aprire `src/main/resources/data/mostri.json`
2. Aggiungere un nuovo oggetto JSON:

```json
{
  "id": 6,
  "chiave": "LICANTROPO",
  "nome": "Licantropo",
  "vitaMassima": 420,
  "attacco": 48,
  "moltiplicatoreMassimo": 2.8,
  "introduzione": "Testo introduttivo."
}
```

Nessuna modifica al codice Java. `RegistroMostri` lo caricherà in automatico.

---

## Inserire un nuovo livello

1. Aprire `src/main/resources/data/livelli.json`
2. Aggiungere un nuovo oggetto JSON (la `chiaveMostro` deve corrispondere alla chiave di un mostro in `mostri.json`):

```json
{
  "id": 6,
  "chiaveMostro": "LICANTROPO",
  "introduzione": "Testo narrativo."
}
```

`RegistroLivelli.dimensione()` si aggiorna automaticamente, e `NavigatoreSchermate` rileva la nuova condizione di vittoria senza modifiche.

---

## Inserire un nuovo oggetto

L'aggiunta di un nuovo oggetto sfrutta la Reflection. Il processo richiede due passaggi:

1. Creare una nuova classe Java nel package `it.unicam.cs.mpgc.rpg129380.model.oggetti` che estenda la classe astratta `OggettoDati` e implementi il metodo `applicaEffetto(Personaggio p, Nemico n)`.
2. Aprire `src/main/resources/data/oggetti.json` e aggiungere un nuovo oggetto JSON specificando il percorso esatto della classe nel campo `"classeJava"`:

```json
{
  "classeJava": "it.unicam.cs.mpgc.rpg129380.model.oggetti.ElmoDiFerro",
  "chiave": "ELMODIFERRO",
  "nomeVisuale": "Elmo di Ferro",
  "descrizione": "Aumenta del 20% la difesa",
  "tipoOggetto": "DIFESA",
  "parametro": 20,
  "raro": false
}
```

Nessuna altra classe esistente deve essere modificata. Il sistema di drop pesato in `Drop` include automaticamente il nuovo oggetto con peso `PESO_NORMALE`. Per renderlo raro, impostare `"raro": true`.

---

## Inserire una nuova schermata

1. Creare il file FXML in `src/main/resources/javafx/`
2. Creare il controller corrispondente nel package `controller/`
3. Se il controller deve ricevere un `Personaggio` e un `GestoreSalvataggi`, implementare `Inizializzabile`
4. Aggiungere un metodo di navigazione in `NavigatoreSchermate` o usare `NavigatoreSchermate.cambiaScena()`

---

## Portabilità del progetto

La separazione netta tra `model` e `controller` rende possibile il riutilizzo del modello di dominio su qualsiasi altra piattaforma. I dati di gioco risiedono in file JSON indipendenti dal codice, rendendo possibile in futuro alimentarli da una sorgente esterna (API REST, database) modificando solo i registri.
