# Organizzazione dei dati e persistenza

La persistenza consente di conservare lo stato di una partita in corso e di riprenderla in un secondo momento. Il salvataggio è memorizzato in un file JSON locale, separato dal codice sorgente e non incluso nel repository Git.

## File di salvataggio

L’interfaccia grafica utilizza un unico slot di salvataggio, memorizzato nel file:

```text
saves/partita.json
```

Il percorso è relativo alla directory di avvio dell’applicazione. Se la cartella `saves` non esiste, viene creata automaticamente durante il salvataggio.

Il file viene scritto in UTF-8 e formattato in modo leggibile. Durante il salvataggio, il servizio scrive prima un file temporaneo e successivamente sostituisce il file di destinazione. Questo riduce il rischio di lasciare un salvataggio incompleto se si verifica un errore durante la scrittura.

## Dati conservati

Il salvataggio conserva soltanto i dati variabili della partita. Le statistiche fisse e la struttura dei livelli vengono ricreate da `GameFactory` durante il caricamento.

I dati principali sono:

| Dato | Descrizione |
|---|---|
| `formatVersion` | Versione del formato del salvataggio. |
| `currentLevelIndex` | Indice del livello corrente. |
| `currentEncounterIndex` | Indice dell’incontro corrente nel livello. |
| `turn` | Fase del round e indici del turno. |
| `heroes` | Stato di tutti gli eroi. |
| `encounters` | Salute dei nemici di tutti gli incontri. |

## Struttura del salvataggio

Il record principale è `GameSaveData`. Contiene:

- La versione del formato.
- La posizione corrente nella partita.
- Lo stato del turno.
- I dati di tutti gli eroi.
- La salute dei nemici di tutti gli incontri.

### Stato del turno

`TurnState` conserva:

- Se è il turno dei nemici.
- L’indice dell’eroe corrente.
- L’indice del prossimo nemico che deve agire.

Questi dati permettono di riprendere la partita esattamente dal punto in cui era stata salvata, anche durante la fase dei nemici.

### Dati degli eroi

Per ogni eroe vengono conservati:

- L’identificatore.
- La salute corrente.
- Lo stato di sblocco.
- Gli identificatori degli oggetti presenti nell’inventario.

Gli oggetti non vengono salvati come istanze Java, ma come identificatori testuali. Durante il caricamento, `GameSaveMapper` ricrea gli oggetti riconosciuti e li inserisce nell’inventario dell’eroe.

### Dati degli incontri

Per ogni incontro vengono conservati:

- L’indice del livello.
- L’indice dell’incontro.
- La lista delle salutedi tutti i nemici, nell’ordine previsto dalla factory.

Una salute pari a zero indica un nemico già sconfitto.

## Processo di salvataggio

Quando il giocatore seleziona **Salva partita**:

1. `GameApplication` verifica che esista una sessione attiva.
2. `GameSaveService` richiede a `GameSaveMapper` la conversione della sessione in `GameSaveData`.
3. `GameSaveMapper` verifica che i dati possano essere ricaricati.
4. `GameSaveService` serializza i dati in JSON.
5. Il JSON viene scritto in un file temporaneo.
6. Il file temporaneo sostituisce `saves/partita.json`.

Se la validazione fallisce, il salvataggio precedente non viene sovrascritto.

## Processo di caricamento

Quando il giocatore seleziona **Carica**:

1. `GameSaveService` legge il file JSON.
2. Verifica la sintassi e i campi obbligatori dello stato del turno.
3. Converte il JSON in `GameSaveData`.
4. `GameSaveMapper` ricostruisce la struttura del gioco tramite `GameFactory`.
5. Ripristina posizione, salute degli eroi, inventari, salute dei nemici e stato del turno.
6. Restituisce una nuova sessione indipendente.

La sessione attualmente aperta viene sostituita soltanto dopo un caricamento riuscito. In caso di file mancante, JSON non valido o dati incoerenti, la sessione precedente viene conservata.

## Validazione dei dati

Il caricamento non si limita a leggere il JSON: verifica anche la coerenza dei dati con la struttura del gioco.

In particolare, il sistema rifiuta un salvataggio se:

- La versione del formato non è supportata.
- Mancano campi obbligatori del turno.
- Gli indici del turno sono negativi, frazionari o fuori dai limiti.
- Mancano eroi o incontri previsti dalla struttura del gioco.
- Sono presenti eroi o incontri duplicati.
- La salute di un eroe è negativa o superiore alla sua salute massima.
- La salute di un nemico è negativa.
- Un incontro precedente non è stato completato.
- L’incontro corrente risulta già completato.
- Un incontro futuro contiene nemici già danneggiati.

## Separazione delle responsabilità

La persistenza è suddivisa in tre responsabilità:

- **`GameSaveService`** gestisce il file, la serializzazione JSON e la lettura dal disco.
- **`GameSaveMapper`** converte lo stato della partita in dati salvabili e ricostruisce una sessione dai dati caricati.
- **`GameSaveData`** rappresenta la struttura dei dati persistiti, separata dalle classi di gioco.

Questa separazione impedisce che la logica di combattimento dipenda direttamente dal formato JSON e consente di modificare il sistema di persistenza senza alterare le regole del gioco.