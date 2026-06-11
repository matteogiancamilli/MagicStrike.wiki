<html><body>
<html><head></head><body><h2>Panoramica</h2>
<p>La persistenza è gestita interamente dalla classe <code>CreatoreSalvataggi</code> tramite file JSON, usando la libreria <strong>Gson</strong>. Dopo il refactoring OCP, il <code>TypeAdapter</code> personalizzato per <code>TipoClasse</code> è stato rimosso: la classe viene ora serializzata come semplice chiave stringa e risolta a runtime tramite <code>RegistroClassi</code>.</p>
<hr>
<h2>File di dati statici (risorse di gioco)</h2>
<p>Questi file sono inclusi nel jar come risorse (<code>src/main/resources/data/</code>) e vengono letti una sola volta all'avvio dai registri singleton. Non vengono mai scritti a runtime.</p>

File | Contenuto | Caricato da
-- | -- | --
mostri.json | Statistiche e lore di ogni nemico | RegistroMostri
livelli.json | Progressione e testo narrativo di ogni livello | RegistroLivelli
classi.json | Statistiche e abilità di ogni classe giocabile | RegistroClassi
oggetti.json | Dati polimorfici ed effetti degli oggetti (deserializzati via Reflection) | RegistroOggetti


<hr>
<h2>File di salvataggio dinamico</h2>
<h3><code>savegame.json</code> <em>(generato a runtime)</em></h3>
<p>Contiene lo stato completo della partita serializzato. Viene creato alla prima partita, aggiornato automaticamente prima di ogni battaglia e letto al caricamento di una partita esistente.</p>
<p>Esempio di salvataggio generato:</p>
<pre><code class="language-json">{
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
</code></pre>
<blockquote>
<p><strong>Nota:</strong> il campo si chiama ora <code>classeChiave</code> (era <code>classe</code> nella versione precedente). Se si dispone di un salvataggio vecchio con <code>"classe": "Guerriero"</code>, il caricamento fallirà con grazia restituendo <code>null</code>, e il giocatore dovrà iniziare una nuova partita.</p>
</blockquote>
<hr>
<h2>Serializzazione della classe del personaggio</h2>
<h3>Prima del refactoring</h3>
<p>In <code>CreatoreSalvataggi</code> era registrato un <code>TypeAdapter&lt;TipoClasse&gt;</code> che serializzava l'enum come stringa (<code>"Guerriero"</code>) e lo deserializzava tramite <code>TipoClasse.daNome(String)</code>.</p>
<h3>Dopo il refactoring</h3>
<p><code>TipoClasse</code> non esiste più come enum. <code>Salvataggio</code> ora contiene il campo <code>classeChiave</code> (String). Al salvataggio viene scritta la chiave della classe (es. <code>"GUERRIERO"</code>); al caricamento viene chiamato <code>RegistroClassi.get().daChiave(data.getClasseChiave())</code>. Nessun adapter necessario: Gson gestisce le stringhe nativamente.</p>
<hr>
<h2>Serializzazione dell'inventario</h2>
<h3>Prima del refactoring</h3>
<p><code>Inventario</code> conteneva una <code>List&lt;Oggetto&gt;</code> dove <code>Oggetto</code> era un enum. Gson serializzava direttamente il nome della costante.</p>
<h3>Dopo il refactoring</h3>
<p><code>Inventario</code> contiene una <code>List&lt;String&gt;</code> di chiavi (es. <code>["POZIONESALVAVITA", "SCUDODELPALADINO"]</code>). Gson serializza e deserializza le stringhe nativamente senza adapter. Gli <code>OggettoDati</code> vengono risolti da <code>RegistroOggetti</code> (e dalle loro sottoclassi derivate dinamicamente) solo quando la UI ne ha bisogno, tramite <code>getOggetti()</code>.</p>
<hr>
<h2>Struttura del DTO <code>Salvataggio</code></h2>
<p>La classe <code>Salvataggio</code> è un DTO (Data Transfer Object) puro: nessuna logica, solo campi e getter. Serve esclusivamente come intermediario tra <code>Personaggio</code> (entità di dominio) e il file JSON, evitando di esporre la struttura interna di <code>Personaggio</code> al meccanismo di serializzazione.</p>
<hr>
<h2>Separazione delle responsabilità nell'I/O</h2>
<p>La lettura e scrittura su disco è delegata a <code>FileManager</code>, che usa <code>Files.writeString()</code> e <code>Files.readString()</code> di Java NIO. <code>CreatoreSalvataggi</code> si occupa solo della serializzazione/deserializzazione; non sa e non deve sapere come i byte arrivano su disco.</p></body></html></body>
</html>