# SUPERNATURAL RPG

**SUPERNATURAL RPG** è un gioco a turni sviluppato in Java con interfaccia grafica JavaFX. Il giocatore guida un gruppo di cacciatori attraverso tre livelli, affronta nove incontri e utilizza armi e pozioni per sconfiggere i nemici.

Il progetto è organizzato per separare il modello di gioco, la logica di combattimento, la gestione della sessione, la persistenza dei salvataggi e l’interfaccia utente. Questa separazione consente di modificare o estendere una parte del gioco senza dover intervenire direttamente su tutte le altre.

## Indice

- [Funzionalità implementate](Funzionalità-implementate)
- [Responsabilità e architettura](Responsabilità-e-architettura)
- [Classi e interfacce](Classi-e-interfacce)
- [Organizzazione dei dati e persistenza](Organizzazione-dei-dati-e-persistenza)
- [Integrazione di nuove funzionalità](Integrazione-di-nuove-funzionalità)
- [Dichiarazione dettagliata dell’AI](Dichiarazione-dettagliata-dell’AI)

## Panoramica del gioco

La partita è strutturata in tre livelli:

1. **Livello 1**: fantasma, vampiro e wendigo.
2. **Livello 2**: due demoni, demone dagli occhi gialli e Lucifero.
3. **Livello 3**: due leviatani, due angeli e Dio, avversario finale.

Ogni incontro mette contro un gruppo di eroi e uno o più nemici. Durante il turno degli eroi, il giocatore sceglie un’azione per ciascun eroe vivo; durante il turno dei nemici, questi attaccano automaticamente un eroe vivo scelto casualmente.

Le armi hanno efficacia diversa in base alla categoria del nemico. Alcune armi sono particolarmente efficaci contro specifici avversari, mentre altre possono risultare inefficaci. Le pozioni permettono di recuperare salute e vengono riassegnate all’inizio di ogni incontro.

## Tecnologie utilizzate

- **Java 25**
- **Gradle** e Gradle Wrapper
- **JavaFX 25** per l’interfaccia grafica
- **JUnit Jupiter** per i test automatici
- **Gson** per la persistenza dei salvataggi in formato JSON

## Avvio del progetto

Dopo aver clonato il repository, esegui dalla cartella del progetto:

```bash
./gradlew build
./gradlew run
```

Il comando `build` compila il progetto ed esegue i test. Il comando `run` avvia l’interfaccia grafica JavaFX.

## Struttura della wiki

Le pagine successive descrivono nel dettaglio:

- Le funzionalità disponibili nel gioco.
- Le responsabilità assegnate alle diverse parti del sistema.
- Le classi e le interfacce principali, con le loro responsabilità.
- L’organizzazione dei dati e il funzionamento della persistenza.
- I meccanismi previsti per integrare nuove funzionalità.
