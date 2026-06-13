# Persistenza dei Dati

## Panoramica

La persistenza è gestita interamente dalla classe `CreatoreSalvataggi` tramite file JSON, usando la libreria **Gson**. Dopo il refactoring OCP, il `TypeAdapter` personalizzato per `TipoClasse` è stato rimosso: la classe viene ora serializzata come semplice chiave stringa e risolta a runtime tramite `RegistroClassi`.

---

## File di dati statici (risorse di gioco)

Questi file sono inclusi nel jar come risorse (`src/main/resources/data/`) e vengono letti una sola volta all'avvio dai registri singleton. Non vengono mai scritti a runtime.

| File | Contenuto | Caricato da |
|---|---|---|
| `mostri.json` | Statistiche e lore di ogni nemico | `RegistroMostri` |
| `livelli.json` | Progressione e testo narrativo di ogni livello | `RegistroLivelli` |
| `classi.json` | Statistiche e abilità di ogni classe giocabile | `RegistroClassi` |
| `oggetti.json` | Dati polimorfici ed effetti degli oggetti (deserializzati via Reflection) | `RegistroOggetti` |

---

## File di salvataggio dinamico

### `savegame.json` *(generato a runtime)*

Contiene lo stato completo della partita serializzato. Viene creato alla prima partita, aggiornato automaticamente prima di ogni battaglia e letto al caricamento di una partita esistente.

Esempio di salvataggio generato:

```json
{
  "nomePersonaggio": "Arthas",
  "classeChiave": "GUERRIERO",
  "livelloPersonaggio": 2,
  "vitaMax": 440,
  "manaMax": 85,
  "inventario": {
    "chiavi": [
      "POZIONESALVAVITA",
      "SCUDODELPALADINO"
    ]
  }
}
```

> **Nota:** il campo si chiama ora `classeChiave` (era `classe` nella versione precedente). Se si dispone di un salvataggio vecchio con `"classe": "Guerriero"`, il caricamento fallirà con grazia restituendo `null`, e il giocatore dovrà iniziare una nuova partita.

---

## Serializzazione della classe del personaggio

`TipoClasse` non esiste più come enum. `Salvataggio` ora contiene il campo `classeChiave` (String). Al salvataggio viene scritta la chiave della classe (es. `"GUERRIERO"`); al caricamento viene chiamato `RegistroClassi.get().daChiave(data.getClasseChiave())`. Nessun adapter necessario: Gson gestisce le stringhe nativamente.

---

## Serializzazione dell'inventario

`Inventario` contiene una `List<String>` di chiavi (es. `["POZIONESALVAVITA", "SCUDODELPALADINO"]`). Gson serializza e deserializza le stringhe nativamente senza adapter. Gli `OggettoDati` vengono risolti da `RegistroOggetti` (e dalle loro sottoclassi derivate dinamicamente) solo quando la UI ne ha bisogno, tramite `getOggetti()`.

---

## Struttura del DTO `Salvataggio`

La classe `Salvataggio` è un DTO (Data Transfer Object) puro: nessuna logica, solo campi e getter. Serve esclusivamente come intermediario tra `Personaggio` (entità di dominio) e il file JSON, evitando di esporre la struttura interna di `Personaggio` al meccanismo di serializzazione.

---

## Separazione delle responsabilità nell'I/O

La lettura e scrittura su disco è delegata a `FileManager`, che usa `Files.writeString()` e `Files.readString()` di Java NIO. `CreatoreSalvataggi` si occupa solo della serializzazione/deserializzazione; non sa e non deve sapere come i byte arrivano su disco.
