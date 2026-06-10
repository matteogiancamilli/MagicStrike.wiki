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
  "descrizione": "Descrizione della classe...",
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
  "chiave": "LICATROPO",
  "nome": "Licatropo",
  "vitaMassima": 420,
  "attacco": 48,
  "moltiplicatoreMassimo": 2.8,
  "introduzione": "Testo introduttivo del mostro."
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
  "chiaveMostro": "LICATROPO",
  "introduzione": "Testo narrativo del livello 6..."
}
```

`RegistroLivelli.dimensione()` si aggiorna automaticamente, e `NavigatoreSchermate` rileva la nuova condizione di vittoria senza modifiche.

---

## Inserire un nuovo oggetto

1. Aprire `src/main/resources/data/oggetti.json`
2. Aggiungere un nuovo oggetto JSON:

```json
{
  "chiave": "ELMOFERRO",
  "nomeVisuale": "Elmo di Ferro",
  "descrizione": "Aumenta del 20% la difesa",
  "tipoOggetto": "DIFESA",
  "tipoEffetto": "BONUS_DIFESA",
  "parametro": 20,
  "raro": false
}
```

Se il `tipoEffetto` è già presente in `FabbricaEffetti` (es. `BONUS_DIFESA`), non serve toccare nessun file Java. Se l'effetto è genuinamente nuovo, aggiungere un solo `case` in `FabbricaEffetti.crea()`.

Il sistema di drop pesato in `Drop` include automaticamente il nuovo oggetto con peso `PESO_NORMALE`. Per renderlo raro, impostare `"raro": true`.

---

## Inserire una nuova schermata

1. Creare il file FXML in `src/main/resources/javafx/`
2. Creare il controller corrispondente nel package `controller/`
3. Se il controller deve ricevere un `Personaggio` e un `GestoreSalvataggi`, implementare `Inizializzabile`
4. Aggiungere un metodo di navigazione in `NavigatoreSchermate` o usare `NavigatoreSchermate.cambiaScena()`

---

## Portabilità del progetto

La separazione netta tra `model` e `controller` rende possibile il riutilizzo del modello di dominio su qualsiasi altra piattaforma. I dati di gioco risiedono in file JSON indipendenti dal codice, rendendo possibile in futuro alimentarli da una sorgente esterna (API REST, database) modificando solo i registri.