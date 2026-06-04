# Persistenza dei Dati

Per salvare la partita ho scelto di utilizzare un file JSON (`savegame.json`). E' stata utilizzata la libreria **Gson** di Google, semplificando la serializzazione degli oggetti rispetto allo scrivermi un parser a mano.

Ho isolato tutta questa parte nel package `salvataggi`:
1. Ho creato un'interfaccia `PersistenzaSalvataggio` che definisce i metodi `salva()` e `carica()`.
2. L'ho implementata nella classe `CreatoreSalvataggi`.
3. Ho isolato in un'altra classe helper (`FileManager`) la scrittura e lettura fisica sul disco.

Se un domani si decidesse di salvare le partite su un database relazionale, basterebbe creare un `DatabaseManager implements PersistenzaSalvataggio`.