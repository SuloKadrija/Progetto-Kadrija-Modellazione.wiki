# Responsabilità e architettura

Il progetto è organizzato in cinque aree principali: modello, combattimento, gestione della partita, persistenza e interfaccia utente. Ogni area ha responsabilità ben distinte, così che le regole del gioco non dipendano dalla modalità di presentazione né dal formato dei salvataggi.

## Architettura generale

```text
Interfaccia utente
        |
        v
   GameSession
        |
        v
CombatController -> RoundManager -> CombatService
        |
        v
     GameState -> Level -> Encounter -> Party / Enemy
        |
        v
GameSaveService -> GameSaveMapper -> GameSaveData -> JSON
```

L’interfaccia utente raccoglie le scelte del giocatore e mostra i risultati. La sessione coordina i turni e l’avanzamento. Il sistema di combattimento esegue le azioni e calcola i danni. La persistenza converte lo stato della partita in dati salvabili e lo ripristina quando necessario.

## Modello di gioco

Il package `model` contiene le entità e le strutture che rappresentano il mondo di gioco.

- **`Entity`** rappresenta le caratteristiche comuni a eroi e nemici: nome, salute, attacco, difesa e stato di vita.
- **`Hero`** estende `Entity` e aggiunge inventario e stato di sblocco.
- **`Enemy`** estende `Entity` e aggiunge categoria e livello di appartenenza.
- **`Party`** rappresenta il gruppo di eroi che partecipa a un incontro.
- **`Encounter`** rappresenta un combattimento fra un gruppo di eroi e una lista di nemici.
- **`Level`** raggruppa gli incontri di un livello.
- **`LevelNumber`** identifica il livello di appartenenza.
- **`Inventory`** conserva gli oggetti di un eroe.
- **`Item`**, **`Weapon`** e **`Potion`** rappresentano gli oggetti disponibili agli eroi.

Le classi del modello non gestiscono turni, interfaccia grafica, input dell’utente o file JSON. Si limitano a rappresentare lo stato e le regole fondamentali delle entità coinvolte.

## Combattimento

Il package `combat` contiene la logica necessaria per eseguire le azioni e produrre gli eventi di combattimento.

- **`HeroAction`** è l’interfaccia comune alle richieste di azione degli eroi.
- **`AttackAction`** rappresenta la richiesta di attaccare un nemico con un’arma.
- **`PotionAction`** rappresenta la richiesta di usare una pozione.
- **`CombatEvent`** rappresenta un messaggio prodotto dalla logica di combattimento.
- **`CombatService`** calcola e applica i danni degli attacchi degli eroi.
- **`RoundManager`** interpreta una singola azione di un eroe o di un nemico e produce gli eventi corrispondenti.
- **`CombatController`** espone le operazioni di combattimento alla sessione.
- **`ActionAvailability`** individua bersagli, armi e pozioni disponibili per un eroe.

`RoundManager` non decide quale personaggio debba agire né quando inizi un nuovo round: questa responsabilità appartiene a `GameSession`. In questo modo la logica di combattimento resta separata dalla progressione della partita.

## Gestione della partita

Il package `game` coordina l’avvio, i turni, la progressione e la preparazione degli incontri.

- **`GameSession`** coordina la partita: avvio, turni, avanzamento, fine incontro e ripristino del turno.
- **`GameState`** conserva i livelli e la posizione corrente nella partita.
- **`GameFactory`** crea la struttura iniziale della partita: eroi, gruppi, livelli e incontri.
- **`GameSessionFactory`** crea sessioni e collega i servizi necessari.
- **`GameRunner`** esegue il ciclo sincrono della modalità console.
- **`GameView`** definisce il contratto di presentazione e input usato dalla modalità console.
- **`LevelPreparation`** prepara sblocchi, armi e pozioni.
- **`TurnState`** conserva la fase del round e gli indici necessari per riprendere la partita.

`GameSession` non dipende da JavaFX, dalla console o dai file JSON. Delega le azioni al controllore di combattimento e restituisce eventi alle viste.

## Persistenza

Il package `persistence` separa la logica di salvataggio dal resto del gioco.

- **`GamePersistence`** definisce il contratto per salvare e caricare una sessione.
- **`GameSaveService`** gestisce lettura, scrittura e sostituzione dei file JSON.
- **`GameSaveMapper`** converte una sessione in dati salvabili e ricostruisce una sessione dai dati salvati.
- **`GameSaveData`** rappresenta la struttura dei dati persistiti.

La persistenza non modifica direttamente lo stato della partita. Il servizio di salvataggio produce una fotografia dei dati e il servizio di caricamento ricostruisce una nuova sessione indipendente.

## Interfaccia utente

Il package `ui` contiene le interfacce grafica e testuale.

- **`GameApplication`** è l’applicazione JavaFX: gestisce schermate, dialoghi, timer dei nemici e collegamento con la sessione.
- **`MainMenuView`** costruisce il menu principale.
- **`CombatView`** costruisce e aggiorna la schermata di combattimento.
- **`ConsoleGameView`** implementa l’interfaccia testuale prevista da `GameView`.

Le viste non contengono le regole del gioco. Mostrano lo stato, raccolgono le scelte dell’utente e inviano richieste alla sessione oppure al sistema di combattimento.

## Principio di separazione

La separazione delle responsabilità garantisce che:

- Le regole di combattimento non dipendano dall’interfaccia grafica.
- La sessione non dipenda dal formato dei salvataggi.
- La persistenza non contenga regole di combattimento.
- Le viste possano cambiare senza modificare la logica del gioco.
- I test possano verificare modello, combattimento, sessione e persistenza in modo indipendente.

Questa organizzazione rende il progetto più semplice da comprendere, testare ed estendere.