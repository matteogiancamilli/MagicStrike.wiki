## Panoramica

La persistenza è gestita interamente dalla classe `CreatoreSalvataggi` tramite file JSON, usando la libreria **Gson** con un `TypeAdapter` personalizzato per la serializzazione di `TipoClasse`.

---

## File di dati

### `savegame.json` *(generato a runtime)*

Contiene lo stato completo della partita serializzato. Viene creato alla prima partita, aggiornato automaticamente prima di ogni battaglia e letto al caricamento di una partita esistente.

Esempio di salvataggio generato:

```json
{
  "nomePersonaggio": "Arthas",
  "classe": "Guerriero",
  "livelloPersonaggio": 2,
  "vitaMax": 440,
  "manaMax": 85,
  "inventario": {
    "oggetti": [
      "POZIONESALVAVITA",
      "SCUDODELPALADINO"
    ]
  }
}
```

---

## Serializzazione di `TipoClasse`

### Il problema

Gson serializza gli oggetti in base al tipo effettivo a runtime. `TipoClasse` è un enum: senza un adapter personalizzato verrebbe serializzato con tutti i suoi campi (nome, descrizione, vita, factory, ecc.), producendo un JSON ridondante e difficile da gestire.

### La soluzione: `TypeAdapter<TipoClasse>`

In `CreatoreSalvataggi` viene registrato un `TypeAdapter` che serializza `TipoClasse` come semplice stringa con il nome della classe (`"Guerriero"`, `"Arciere"`, `"Mago"`) e la deserializza tramite il metodo statico `TipoClasse.daNome(String)`.

Questo approccio produce un JSON compatto e leggibile, e disaccoppia la rappresentazione su file dalla struttura interna dell'enum.

---

## Struttura del DTO `Salvataggio`

La classe `Salvataggio` è un DTO (Data Transfer Object) puro: nessuna logica, solo campi e getter. Serve esclusivamente come intermediario tra `Personaggio` (entità di dominio) e il file JSON, evitando di esporre la struttura interna di `Personaggio` al meccanismo di serializzazione.

---

## Separazione delle responsabilità nell'I/O

La lettura e scrittura su disco è delegata a `FileManager`, che usa `Files.writeString()` e `Files.readString()` di Java NIO. `CreatoreSalvataggi` si occupa solo della serializzazione/deserializzazione; non sa e non deve sapere come i byte arrivano su disco.

---
