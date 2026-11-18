# Integrazione di nuove funzionalità

Il progetto è organizzato per facilitare l’aggiunta di nuovi contenuti e meccaniche. Le modifiche più comuni riguardano eroi, nemici, armi, livelli, azioni e formato dei salvataggi.

## Aggiungere un nuovo eroe

Per aggiungere un nuovo eroe è necessario:

1. Creare una nuova classe nel package `model.hero`.
2. Estendere la classe astratta `Hero`.
3. Definire nome, salute, attacco, difesa e stato iniziale di sblocco.
4. Aggiungere l’eroe a `GameFactory`, associandolo al gruppo del livello desiderato.

Esempio di struttura:

```java
public class NuovoEroe extends Hero {
    public NuovoEroe() {
        super("Nuovo Eroe", 120, 25, 12, false);
    }
}
```

Se l’eroe deve essere disponibile fin dall’inizio, impostare lo stato di sblocco iniziale su `true`. Se invece deve essere sbloccato in un livello successivo, impostarlo su `false` e inserirlo nel gruppo del livello corrispondente.

## Aggiungere un nuovo nemico

Per aggiungere un nuovo nemico è necessario:

1. Creare una nuova classe nel package `model.enemy`.
2. Estendere la classe astratta `Enemy`.
3. Definire nome, salute, attacco, difesa, categoria e livello di appartenenza.
4. Aggiungere il nemico a un incontro in `GameFactory`.

Esempio di struttura:

```java
public class NuovoNemico extends Enemy {
    public NuovoNemico() {
        super("Nuovo Nemico", 200, 35, 10,
              EnemyType.NUOVO_TIPO, LevelNumber.ONE);
    }
}
```

Se il nemico appartiene a una nuova categoria, è necessario aggiungere un nuovo valore all’enumerazione `EnemyType`. Le armi possono quindi definire la propria efficacia contro quella categoria.

## Aggiungere una nuova arma

Per aggiungere una nuova arma è necessario:

1. Creare una nuova classe nel package `model.item`.
2. Estendere la classe `Weapon`.
3. Definire nome, moltiplicatore base ed efficacia contro le categorie di nemici.
4. Aggiungere l’arma alla preparazione del livello desiderato in `LevelPreparation`.
5. Aggiungere l’identificatore dell’arma al metodo di ricostruzione degli oggetti in `GameSaveMapper`.

Le armi sono assegnate all’inizio di ogni livello. Per esempio, il primo livello assegna coltello, fucile, paletto, sale e arma infuocata.

## Aggiungere un nuovo livello o incontro

Per modificare la campagna è necessario intervenire su `GameFactory`.

Per aggiungere un incontro:

1. Creare un nuovo oggetto `Encounter`.
2. Associargli il gruppo di eroi desiderato.
3. Aggiungere uno o più nemici.
4. Inserire l’incontro nella lista del livello corrispondente.

Per aggiungere un nuovo livello:

1. Creare un nuovo valore nell’enumerazione `LevelNumber`, se necessario.
2. Creare un nuovo oggetto `Level`.
3. Aggiungere gli incontri del livello.
4. Inserire il livello nella lista restituita da `GameFactory`.

## Aggiungere una nuova azione

Le azioni degli eroi sono rappresentate da classi che implementano l’interfaccia `HeroAction`.

Attualmente il sistema supporta:

- `AttackAction`, per attaccare un nemico con un’arma.
- `PotionAction`, per usare una pozione.

Per aggiungere una nuova azione:

1. Creare un record che implementi `HeroAction`.
2. Definire i dati necessari all’azione.
3. Aggiornare `RoundManager` per riconoscere ed eseguire il nuovo tipo di azione.
4. Aggiornare le viste, se l’azione deve essere selezionabile dall’utente.

`RoundManager` riconosce attualmente i tipi di azione tramite `instanceof`. Per questo motivo, l’aggiunta di una nuova azione richiede un aggiornamento esplicito del gestore dei round.

## Aggiungere un nuovo oggetto

Per aggiungere un nuovo oggetto è necessario:

1. Creare una nuova classe nel package `model.item`.
2. Estendere `Item`, oppure `Weapon` o `Potion` se l’oggetto ha uno di questi ruoli.
3. Aggiungere l’identificatore dell’oggetto al metodo di ricostruzione in `GameSaveMapper`.
4. Aggiungere l’oggetto alla preparazione dei livelli o degli incontri, se deve essere assegnato automaticamente.

Gli identificatori degli oggetti coincidono con i nomi semplici delle classi. Per questo motivo, una rinomina di una classe può rendere non compatibili i salvataggi esistenti.

## Aggiornare il formato dei salvataggi

Se una nuova funzionalità modifica i dati che devono essere conservati, è necessario aggiornare anche la persistenza.

In particolare:

- Aggiornare `GameSaveData` e i suoi record interni.
- Aggiornare `GameSaveMapper` per salvare e ripristinare i nuovi dati.
- Aggiornare `GameSaveService`, se cambiano le regole di lettura o validazione del JSON.
- Incrementare `CURRENT_VERSION` in `GameSaveData` quando il formato del salvataggio cambia.

La versione del formato consente di rifiutare in modo esplicito i salvataggi non compatibili, invece di interpretarli in modo errato.

## Aggiungere una nuova interfaccia

L’interfaccia grafica JavaFX è implementata da `GameApplication`, `MainMenuView` e `CombatView`. La modalità console è implementata da `ConsoleGameView` tramite l’interfaccia `GameView`.

Per aggiungere una nuova interfaccia:

1. Creare una nuova vista.
2. Collegarla a `GameSession` oppure a `GameRunner`.
3. Mostrare gli eventi restituiti dalla logica di gioco.
4. Inviare richieste di azione alla sessione, senza implementare direttamente le regole di combattimento.

Le viste non devono contenere la logica dei turni, del danno o della persistenza: queste responsabilità restano nei rispettivi package.

## Test delle nuove funzionalità

Dopo ogni estensione è consigliabile:

- Eseguire `.\gradlew.bat build` per compilare il progetto ed eseguire i test.
- Aggiungere test per le nuove regole di gioco.
- Verificare il salvataggio e il caricamento se la nuova funzionalità modifica lo stato della partita.
- Verificare che i salvataggi esistenti vengano rifiutati correttamente se il formato è cambiato.

I test esistenti coprono la logica di combattimento, la sessione, la preparazione dei livelli, la persistenza e il comportamento delle interfacce.