# Dichiarazione dettagliata dell’AI

Durante lo sviluppo di SUPERNATURAL RPG sono stati utilizzati strumenti di intelligenza artificiale come supporto allo studio, al debugging e alla documentazione del codice. L’AI non è stata utilizzata per sostituire la comprensione del progetto, la progettazione complessiva, le decisioni di sviluppo o la verifica finale del funzionamento.

Le attività svolte personalmente includono la progettazione delle funzionalità, la scrittura e la modifica del codice, l’esecuzione dell’applicazione, l’esecuzione dei test, la verifica del comportamento del gioco, la gestione dei commit e il caricamento del progetto su GitHub.

## Comprensione di concetti tecnici

L’AI è stata utilizzata per chiarire concetti relativi a:

- Java, in particolare classi, interfacce, record, ereditarietà, eccezioni e collezioni.
- Gradle, inclusi build, dipendenze, Gradle Wrapper e task di esecuzione.
- Git e GitHub, inclusi repository, commit, push, `.gitignore` e gestione delle modifiche.
- JavaFX, in particolare applicazioni, scene, viste, controlli grafici e gestione degli eventi.
- JUnit Jupiter e test automatici, inclusi annotazioni, asserzioni e organizzazione dei test.

Questi chiarimenti sono stati utilizzati per comprendere meglio gli strumenti e i concetti necessari allo sviluppo. Le decisioni progettuali e l’implementazione concreta delle funzionalità sono state valutate e adattate personalmente.

## Risoluzione di errori di compilazione

L’AI è stata utilizzata per interpretare errori di compilazione e messaggi restituiti dagli strumenti di sviluppo.

In particolare, è stata utile per:

- Comprendere messaggi relativi a classi non trovate, import mancanti o simboli non riconosciuti.
- Interpretare errori di sintassi Java e identificare la riga o il costrutto responsabile.
- Comprendere messaggi di Gradle relativi a configurazione, dipendenze, compilazione ed esecuzione.
- Interpretare avvisi e messaggi prodotti dall’IDE durante lo sviluppo.
- Comprendere la differenza fra errori di compilazione, eccezioni a runtime e test falliti.

Dopo l’analisi del messaggio, la correzione è stata applicata e verificata personalmente nel progetto.

## Debugging guidato

L’AI è stata utilizzata come supporto nelle attività di debugging, con spiegazioni passo per passo degli errori individuati.

Questo supporto ha riguardato, ad esempio:

- L’analisi di un errore o di un comportamento inatteso del programma.
- L’individuazione della parte del codice probabilmente responsabile del problema.
- La spiegazione del motivo per cui una condizione, un’eccezione o un risultato non corrispondeva alle aspettative.
- La proposta di passaggi verificabili per isolare l’origine del problema.
- La spiegazione del funzionamento atteso di una classe, di un metodo o di un flusso di esecuzione.

Le correzioni effettive sono state applicate dopo aver compreso il problema e sono state verificate tramite build, esecuzione dell’applicazione o esecuzione dei test.

## Generazione e revisione dei test

L’AI è stata utilizzata per generare una prima versione delle classi di test JUnit.

Questi test sono stati successivamente:

- Letti e compresi.
- Rivisti e adattati al comportamento effettivo del progetto.
- Corretti quando non rispecchiavano le regole o la struttura del gioco.
- Eseguiti manualmente tramite Gradle.
- Verificati attraverso l’esito della build e dei test.

I test riguardano diverse aree del progetto, tra cui la logica di combattimento, la gestione della sessione, la preparazione dei livelli, il bilanciamento delle statistiche, la persistenza dei salvataggi e il ripristino dei turni.

La presenza dei test non è stata considerata una prova automatica della correttezza del progetto: il funzionamento del gioco è stato verificato anche attraverso l’esecuzione manuale dell’applicazione.

## Generazione e revisione dei commenti

L’AI è stata utilizzata per generare commenti e documentazione interna all’interno del codice già scritto.

Questi commenti sono stati successivamente:

- Rivisti e adattati al funzionamento reale delle classi.
- Corretti quando descrivevano in modo impreciso un metodo, una responsabilità o una regola del gioco.
- Verificati rispetto al codice effettivamente implementato.
- Mantenuti solo quando risultavano chiari, coerenti e utili alla comprensione del progetto.

I commenti descrivono principalmente la responsabilità delle classi, il significato dei parametri, le condizioni di validità e il comportamento atteso dei metodi.

## Documentazione del progetto

Il file `README.md` e le pagine della wiki sono stati redatti con il supporto dell’intelligenza artificiale, utilizzando prompt forniti dallo sviluppatore.

L’AI è stata impiegata per:

- Organizzare le informazioni del progetto in sezioni chiare.
- Redigere testi descrittivi relativi a installazione, esecuzione, architettura, funzionalità, test e persistenza.
- Trasformare le informazioni tecniche del progetto in una documentazione leggibile.
- Proporre una struttura coerente per il README e per le pagine della wiki.

Il contenuto prodotto dall’AI è stato successivamente:

- Rivisto dallo sviluppatore.
- Adattato alle scelte effettive del progetto.
- Verificato rispetto al codice, alla configurazione di Gradle e al funzionamento dell’applicazione.
- Corretto o integrato quando necessario.

La documentazione non è stata quindi generata in modo autonomo: riflette indicazioni, revisioni e verifiche effettuate dallo sviluppatore.

## Limiti dell’utilizzo dell’AI

L’AI non è stata utilizzata per:

- Sostituire la comprensione personale del progetto.
- Decidere autonomamente l’architettura complessiva del gioco.
- Sostituire la verifica manuale del funzionamento dell’applicazione.
- Eseguire automaticamente commit o push senza controllo personale.
- Garantire da sola la correttezza del codice o la qualità dei test.

Ogni suggerimento prodotto dall’AI è stato valutato, adattato e verificato prima di essere incluso nel progetto finale.

## Conclusione

L’AI è stata utilizzata come strumento di supporto per comprendere errori, approfondire concetti tecnici, analizzare problemi di debugging, generare una prima versione di test e produrre commenti di documentazione.

Il progetto è stato sviluppato, verificato e completato con un intervento personale costante. Le scelte di progetto, le modifiche al codice, l’esecuzione dei test e la validazione del comportamento del gioco sono state effettuate direttamente dallo sviluppatore.