# Classi e interfacce

Questa pagina descrive le principali classi e interfacce del progetto, raggruppate per area di responsabilità. L’obiettivo è mostrare quale responsabilità ha ciascun componente e come le diverse parti collaborano.

## Modello di gioco

### `Entity`

Classe astratta che rappresenta le caratteristiche comuni a eroi e nemici: nome, salute corrente, salute massima, attacco e difesa. Gestisce anche il danno subito e il ripristino della salute.

### `Hero`

Classe astratta che estende `Entity`. Rappresenta un eroe e aggiunge l’inventario personale e lo stato di sblocco.

### `Enemy`

Classe astratta che estende `Entity`. Rappresenta un nemico e conserva la sua categoria e il livello al quale appartiene.

### `Party`

Rappresenta il gruppo di eroi che partecipa a un incontro. Conserva i membri nell’ordine di inserimento e verifica se esiste almeno un eroe vivo.

### `Encounter`

Rappresenta un combattimento fra un gruppo di eroi e una lista di nemici. Verifica se tutti i nemici sono stati sconfitti.

### `Level`

Rappresenta un livello del gioco e contiene la lista ordinata dei suoi incontri.

### `LevelNumber`

Enumerazione che identifica i tre livelli della campagna: `ONE`, `TWO` e `THREE`.

### `Inventory`

Rappresenta l’inventario di un eroe. Conserva gli oggetti nell’ordine in cui sono stati inseriti e consente di aggiungerli, rimuoverli o ripristinarli.

### `Item`

Classe base per gli oggetti utilizzabili dagli eroi.

### `Weapon`

Estende `Item` e rappresenta un’arma. Conserva il moltiplicatore base e l’efficacia contro le diverse categorie di nemici.

### `Potion`

Estende `Item` e rappresenta una pozione. Consente di curare un eroe ferito e viene consumata soltanto dopo un utilizzo riuscito.

## Combattimento

### `HeroAction`

Interfaccia che rappresenta una richiesta di azione associata a un eroe. Permette alla sessione di identificare l’eroe che intende agire senza conoscere il tipo concreto dell’azione.

### `AttackAction`

Record che implementa `HeroAction`. Rappresenta la richiesta di attaccare un nemico con una specifica arma.

### `PotionAction`

Record che implementa `HeroAction`. Rappresenta la richiesta di usare una pozione.

### `CombatEvent`

Record che rappresenta un messaggio prodotto dalla logica di combattimento. Le interfacce utente visualizzano questi messaggi senza conoscere i dettagli dell’azione eseguita.

### `CombatService`

Calcola e applica i danni degli attacchi degli eroi. La formula considera attacco, moltiplicatore dell’arma, efficacia contro il nemico e difesa del bersaglio.

### `RoundManager`

Esegue una singola azione di un eroe o di un nemico e produce gli eventi corrispondenti. Non decide quale personaggio debba agire né quando inizi un nuovo round.

### `CombatController`

Espone le operazioni di combattimento alla sessione e delega l’esecuzione delle azioni a `RoundManager`.

### `ActionAvailability`

Individua i bersagli attaccabili, le armi utilizzabili e le pozioni disponibili per un eroe. Condivide questi criteri fra sessione, console e interfaccia grafica.

## Gestione della partita

### `GameSession`

Coordina la partita: avvio, turni, avanzamento degli incontri, fine del combattimento e ripristino del turno. Delega le azioni al controllore di combattimento e restituisce eventi alle viste.

### `GameState`

Conserva i livelli della partita e la posizione corrente. Verifica la sconfitta del gruppo, il completamento del livello e la vittoria finale.

### `GameFactory`

Crea la struttura iniziale della partita: eroi, gruppi, livelli e incontri. Viene utilizzata anche come base per ricostruire una partita salvata.

### `GameSessionFactory`

Crea nuove sessioni oppure collega servizi a uno stato esistente. Centralizza la configurazione condivisa da console, JavaFX e caricamento dei salvataggi.

### `GameRunner`

Esegue il ciclo interattivo sincrono della modalità console. Legge una singola azione dall’eroe corrente oppure fa agire il prossimo nemico, mostrando subito gli eventi prodotti.

### `GameView`

Interfaccia che definisce le operazioni di presentazione e input per la modalità console. `ConsoleGameView` ne è l’implementazione.

### `LevelPreparation`

Prepara sblocchi e armi all’inizio di un livello e assegna le pozioni all’inizio di ogni incontro. Non gestisce turni, danni o persistenza.

### `TurnState`

Record che conserva la fase del round e gli indici necessari per riprendere una partita salvata.

## Persistenza

### `GamePersistence`

Interfaccia che definisce le operazioni per salvare e caricare una sessione su file.

### `GameSaveService`

Implementa `GamePersistence`. Gestisce la lettura e la scrittura dei file JSON in UTF-8, crea le cartelle mancanti e sostituisce il file di destinazione dopo la scrittura di un file temporaneo.

### `GameSaveMapper`

Converte una sessione attiva in dati salvabili e ricostruisce una nuova sessione a partire dai dati salvati. Verifica identificatori, salute, sblocchi, progressione e stato del turno.

### `GameSaveData`

Record che rappresenta la struttura dei dati persistiti. Contiene la versione del formato, la posizione nella partita, lo stato del turno, i dati degli eroi e la salute dei nemici di tutti gli incontri.

## Interfaccia utente

### `GameApplication`

Classe principale dell’applicazione JavaFX. Gestisce le schermate, le finestre di dialogo, il timer per le azioni dei nemici e il collegamento fra interfaccia, sessione e persistenza.

### `MainMenuView`

Costruisce il menu principale. Mostra le opzioni per avviare, continuare, caricare o uscire dal gioco, ma non contiene la logica di gioco.

### `CombatView`

Costruisce e aggiorna la schermata di combattimento. Mostra livello, incontro, stato dei partecipanti, eventi e pulsanti delle azioni disponibili.

### `ConsoleGameView`

Implementa `GameView` per la modalità testuale. Mostra stato ed eventi nella console e costruisce le richieste di azione a partire dalle scelte dell’utente.

## Punto di ingresso

### `Main`

Punto di ingresso dell’applicazione. Avvia JavaFX per impostazione predefinita oppure la modalità console quando viene passato l’argomento `--console`.