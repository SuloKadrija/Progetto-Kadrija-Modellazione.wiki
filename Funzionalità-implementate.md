# Funzionalità implementate

SUPERNATURAL RPG consente di affrontare una campagna a turni composta da tre livelli e nove incontri. Il giocatore controlla un gruppo di cacciatori e deve sconfiggere tutti i nemici di ogni incontro per avanzare.

## Menu principale

All’avvio dell’applicazione viene mostrato il menu principale, dal quale è possibile:

- Avviare una **nuova partita**.
- **Continuare** una partita già avviata e ancora presente in memoria.
- **Caricare** l’ultimo salvataggio disponibile.
- **Uscire** dall’applicazione.

Se è presente una partita attiva, l’uscita o l’avvio di una nuova partita richiedono una conferma, per evitare di perdere i progressi non salvati.

## Partita e livelli

La partita è organizzata in tre livelli:

| Livello | Incontri |
|---|---|
| 1 | Fantasma, vampiro e wendigo |
| 2 | Due demoni, demone dagli occhi gialli e Lucifero |
| 3 | Due leviatani, due angeli e Dio |

Il gruppo di eroi cambia durante la progressione:

- Nel primo livello combattono Sam e Dean.
- Nel secondo livello si aggiunge Bobby.
- Nel terzo livello si aggiungono Castiel e Jack.

Sam e Dean sono presenti in tutti e tre i livelli, mentre gli altri eroi vengono sbloccati nei livelli successivi.

## Combattimento a turni

Ogni incontro si svolge a turni:

1. Agiscono gli eroi vivi, uno alla volta, nell’ordine del gruppo.
2. Agiscono i nemici vivi, uno alla volta, nell’ordine dell’incontro.
3. Quando tutti i nemici vivi hanno agito, inizia un nuovo round.

Un eroe può effettuare una delle seguenti azioni:

- **Attaccare** un nemico vivo, scegliendo prima il bersaglio e poi l’arma.
- **Usare una pozione**, se è ferito e possiede almeno una pozione.
- **Passare il turno**, soltanto se non dispone di alcun attacco o cura possibile.

I nemici attaccano automaticamente un eroe vivo scelto casualmente. Se un eroe o un nemico viene sconfitto, non può più partecipare al combattimento.

## Armi e pozioni

Ogni eroe possiede un inventario personale. All’inizio di ogni livello, gli eroi ricevono le armi previste per quel livello; all’inizio di ogni incontro, ogni eroe riceve una pozione.

Le armi hanno un moltiplicatore base e un’efficacia specifica contro le categorie di nemici. Un’arma con efficacia zero non può essere usata per attaccare quel nemico.

Le pozioni consentono di recuperare salute. Una pozione viene consumata soltanto dopo una cura riuscita: se l’eroe è già a salute piena, la pozione non viene consumata.

## Avanzamento e vittoria

Un incontro è vinto quando tutti i suoi nemici sono sconfitti. Dopo la vittoria:

- Tutti gli eroi del gruppo recuperano la salute massima.
- La partita avanza al prossimo incontro.
- Se inizia un nuovo livello, gli eroi ricevono le nuove armi.
- Ogni eroe riceve una nuova pozione.

La partita termina con la vittoria dopo aver completato tutti gli incontri dell’ultimo livello. Termina invece con la sconfitta se tutti gli eroi del gruppo corrente vengono eliminati.

## Salvataggio e caricamento

Durante il combattimento è possibile salvare manualmente la partita tramite il pulsante **Salva partita**. Il salvataggio viene scritto nel file:

```text
saves/partita.json
```

Il salvataggio conserva:

- La posizione corrente nella partita.
- La fase e gli indici del turno.
- La salute degli eroi.
- Lo stato di sblocco degli eroi.
- Gli inventari degli eroi.
- La salute di tutti i nemici, compresi quelli già sconfitti.

La voce **Carica** consente di ripristinare una partita salvata. Il caricamento ricostruisce una nuova sessione indipendente e ripristina anche la fase del turno in cui la partita era stata salvata.

## Modalità console

Il progetto supporta anche una modalità testuale, avviabile con l’argomento `--console`:

```powershell
.\gradlew.bat run --args="--console"
```

La modalità console consente di giocare tramite terminale, ma non espone i comandi di salvataggio e caricamento disponibili nell’interfaccia grafica JavaFX.