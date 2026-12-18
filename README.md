# CppUnibgLearningForExam

Raccolta personale di esercizi e tentativi in C++ per preparare l'esame di
**Informatica – Modulo Programmazione** dell'Università degli Studi di
Bergamo. Il materiale ruota soprattutto intorno alle tracce d'esame su liste
concatenate di verbali universitari: leggere i requisiti, elaborare i dati,
selezionare un corso o una data in base a conteggi o medie e costruire una
nuova lista senza alterare quelle ricevute.

Non è un'applicazione completa né una libreria pronta all'uso: è un quaderno di
lavoro in codice, con soluzioni scritte autonomamente, revisioni, tentativi di
refactoring e almeno un modello lasciato intenzionalmente generico/incompleto.
Le differenze tra i file sono parte del percorso di studio, non versioni tutte
equivalenti o ugualmente rifinite.

> **Contesto dell'esame:** l'autore riferisce di aver sostenuto la prova di
> programmazione a luglio 2026 e di aver ottenuto **30 e lode**. Il repository
> documenta gli esercizi e la preparazione; non contiene scansioni dei compiti
> né dati personali riportati sui fogli d'esame.

## Obiettivi di studio

Gli esercizi permettono di allenare in particolare:

- la definizione di record (`VERBALE`) e nodi (`NODO`) per una lista
  semplicemente concatenata;
- la scansione di una o più liste collegate e il rispetto dei vincoli sul
  numero di scansioni richiesto dalla traccia;
- il confronto di stringhe C e l'estrazione di anno/mese da date nel formato
  `aaaa-mm-gg`;
- l'uso di vettori paralleli per conteggi, somme, quantità e medie;
- la selezione del massimo o minimo e la gestione dei pareggi;
- la copia selettiva dei record in una nuova lista, lasciando inalterate le
  liste di ingresso;
- la scomposizione del problema in funzioni helper per evitare codice
  duplicato.

Le tracce fanno riferimento a registrazioni di esami: un verbale ha campi
come codice, date, codice dell'insegnamento, docente, matricola e voto. Nei
tipi usati negli esercizi le stringhe sono rappresentate con array `char` a
dimensione fissa e i nodi contengono una copia del record.

## Struttura del repository

| Percorso | Esercizio / ruolo | Cosa fa il codice |
| --- | --- | --- |
| `esercitazioneDaSolo/250115/150125_01.cpp` | Gennaio 2025 – `VerbaliMeseDiverso` | Conta, per ciascun insegnamento indicato, i verbali con anno e mese di verbalizzazione uguali a quelli dell'appello; seleziona l'insegnamento con il conteggio minimo non nullo e copia i suoi verbali verbalizzati in un mese successivo all'appello nello stesso anno. |
| `esercitazioneDaSolo/250115/150125_02.cpp` | Gennaio 2025 – variante/abbozzo | Seconda stesura dello stesso tema. È conservata come traccia del lavoro, ma contiene incongruenze e non va considerata una soluzione di riferimento pronta da compilare. |
| `esercitazioneDaSolo/250219/250219.cpp` | Febbraio 2025 – `VerbaliVotiAlti` | Calcola, per ogni insegnamento, la media dei voti dei verbali il cui appello e la cui verbalizzazione ricadono nello stesso anno e mese; individua la media massima e copia i verbali di quell'insegnamento con voto superiore alla media. |
| `esercitazioneDaSolo/250920/250920.cpp` | Settembre 2025 – `copiaAlcuniVerbali` | Somma i conteggi delle date candidate trovate in due liste, sceglie la data più frequente e copia nella lista di uscita i verbali di entrambe le liste con quella data d'appello. |
| `esercitazioneDaSolo/260121/210126.cpp` | Gennaio 2026 – `copiaAlcuniVerbali` | Conta, sulle due liste, i verbali relativi ad appelli del 2025 per ciascun codice d'insegnamento candidato; seleziona il codice più frequente e copia in uscita i verbali corrispondenti del 2025 presenti in `lista1`. |
| `esercitazioneLuglioDaSolo/250115/250115.cpp` | Nuova prova autonoma, salvata il 12 luglio 2026 | Una nuova stesura del problema di selezione dell'insegnamento più rappresentato nei verbali del 2025: il conteggio considera entrambe le liste, mentre la lista risultante viene copiata da `lista1`. |
| `refactoringProfCodeEvenIfIdontknow/0925_01.cpp` | Refactoring del tema di settembre 2025 | Tentativo di riorganizzare l'esercizio su conteggi e mesi in funzioni più piccole. È materiale esplorativo e non una versione verificata o definitiva. |
| `refactoringProfCodeEvenIfIdontknow/0925_01_piu_generale.cpp` | Modello di refactoring generalizzato | Schema per isolare la logica variabile di selezione e copia. Contiene segnaposto come `CONDIZIONE` e `LOGICA`: è un modello da completare, non un programma compilabile. |

Le sigle delle cartelle sono date compatte legate alle tracce (per esempio,
`250219` indica il 19 febbraio 2025). I nomi dei file non sono stati
ridenominati sistematicamente: in alcuni casi la cartella identifica la data
dell'appello e il nome del sorgente quella usata durante la preparazione.

## Come sono impostate le soluzioni

### Rappresentazione dei dati

La maggior parte dei file definisce un record `VERBALE` con campi a larghezza
fissa e un nodo `NODO` con un puntatore `next`. Le funzioni che producono un
risultato costruiscono una nuova lista, di solito inserendo ogni elemento in
testa tramite una funzione come `insTesta`. Questa scelta è semplice per
l'esercizio, ma fa sì che l'ordine dei nodi nella lista risultante possa essere
inverso rispetto all'ordine di visita della lista sorgente.

### Funzioni helper

Ricorrono helper con responsabilità circoscritte:

- `insTesta` alloca e collega un nodo alla testa della lista;
- `initArray` / `initIntArray` azzera o inizializza vettori di conteggi;
- `estraiValore` copia una porzione della data in un buffer terminato da `'\0'`
  e la converte con `atoi`;
- funzioni di conteggio attraversano la lista e aggiornano il vettore associato
  ai codici d'insegnamento o alle date candidate;
- funzioni di selezione restituiscono l'indice del massimo o minimo;
- funzioni di copia filtrano i nodi e creano la lista di output.

La separazione fra conteggio, selezione e copia riflette il modo in cui sono
formulate le tracce. Nelle prove con due liste, il conteggio può essere
riutilizzato per entrambe, così da sommare i risultati senza concatenarle o
modificarle.

### Differenze importanti tra le tracce

Le funzioni con nomi simili non svolgono tutte lo stesso compito:

- **Selezione per data** (`250920.cpp`): il criterio è il numero di verbali per
  ciascuna data candidata; il risultato può contenere record provenienti da
  entrambe le liste.
- **Selezione per insegnamento nell'anno 2025**
  (`260121/210126.cpp` e `esercitazioneLuglioDaSolo/250115/250115.cpp`): si
  conteggiano i record di entrambe le liste, ma si copiano solo quelli di
  `lista1`, come richiesto dalla traccia associata a questa versione.
- **Selezione per media** (`250219.cpp`): la media usa i verbali con anno e
  mese dell'appello uguali a quelli della verbalizzazione; il filtro finale
  seleziona i voti sopra la media per l'insegnamento scelto.
- **Selezione per mese** (`150125_01.cpp`): prima si sceglie l'insegnamento con
  il minor conteggio positivo di verbali nello stesso mese/anno; poi si
  copiano i verbali dello stesso insegnamento con verbalizzazione successiva
  all'appello, nello stesso anno.

Nei cicli di selezione i confronti stretti (`>` o `<`) tendono a mantenere il
primo candidato incontrato in caso di parità. Il comportamento per conteggi
tutti nulli o per liste vuote dipende dalla specifica implementazione: non va
generalizzato da un file all'altro.

## Linguaggio e strumenti

Il codice usa C++ in stile procedurale, in linea con gli esercizi:

- array di caratteri (`char[]`) e funzioni della libreria standard C come
  `strcmp` e `atoi`;
- puntatori, riferimenti a puntatore (`NODO*&`) e allocazione dinamica con
  `new`;
- array di appoggio per conteggi, somme e medie;
- cicli espliciti e funzioni globali, senza framework o dipendenze esterne.

Non è un progetto organizzato con CMake, Make, test automatici o un eseguibile
unico. I sorgenti sono esercizi autonomi e definiscono spesso gli stessi tipi,
costanti e funzioni: **non vanno compilati tutti insieme**. Molti non hanno
`main`, quindi sono frammenti da includere in un harness di prova oppure da
compilare come singola unità.

### Compilazione di un singolo esercizio

Per verificare la compilazione di una singola unità con GNU C++:

```bash
g++ -std=gnu++17 -Wall -Wextra -c \
  esercitazioneDaSolo/250219/250219.cpp \
  -o /tmp/250219.o
```

Il dialetto GNU è indicato perché alcuni esercizi dichiarano array locali con
dimensione determinata a runtime (`int conteggi[size]`), una caratteristica
supportata come estensione dal compilatore GNU ma non prevista dallo standard
C++ portabile. Per eseguire un esercizio serve inoltre un `main` o un harness
che crei le liste, invochi la funzione e verifichi il risultato.

Il comando sopra illustra il flusso per un sorgente singolo; **non certifica
che ogni file del repository sia compilabile**. In particolare, gli abbozzi
e il modello generalizzato sono conservati per documentare il percorso di
studio e possono richiedere correzioni o completamento.

## Limiti e lettura corretta del materiale

Questi sorgenti rispondono a vincoli didattici specifici e non sono pensati
come codice di produzione. Tra le assunzioni e i limiti visibili:

- le date sono trattate come stringhe nel formato `aaaa-mm-gg`; l'estrazione
  di anno e mese presuppone che la stringa sia valida e sufficientemente
  lunga;
- `atoi` non segnala in modo affidabile dati malformati;
- gli array a dimensione variabile dipendono da estensioni del compilatore;
- l'allocazione con `new` in C++ moderno segnala normalmente il fallimento
  lanciando un'eccezione, quindi il controllo `puntatore == NULL` presente in
  alcuni esercizi non è una gestione generale delle eccezioni;
- i nodi allocati per le liste di output richiederebbero una funzione di
  deallocazione quando il chiamante ha finito di usarli;
- un ritorno `NULL` può rappresentare un errore oppure un risultato vuoto,
  secondo il contratto della traccia e la soluzione specifica.

Per questo motivo il repository va letto soprattutto come documentazione di
esercitazione: le versioni e i commenti della cronologia aiutano a distinguere
il codice riscritto da solo, le correzioni successive e i tentativi non
terminati. Non tutte le implementazioni sono state corredate da test
automatizzati o verificate con un compilatore.

## Cronologia del lavoro

La storia Git mostra un percorso concentrato tra fine giugno e luglio 2026:

1. **28 giugno 2026 – avvio:** viene creato il repository e comincia il lavoro
   sul tema di settembre 2025, anche attraverso tentativi di refactoring.
2. **29 giugno – organizzazione e revisione:** vengono aggiunti esercizi
   precedenti, tra cui la traccia di gennaio 2025; i commit documentano
   correzioni e riorganizzazione del codice.
3. **30 giugno – nuove prove autonome:** viene scritto un tentativo senza
   consultare la soluzione e viene affrontata la traccia di gennaio 2026.
   Le cartelle vengono rinominate per ordinarle cronologicamente.
4. **1 luglio – simulazioni e correzioni:** viene aggiunta la prova di
   settembre 2025 e si interviene sugli errori individuati negli esercizi
   precedenti.
5. **12 luglio – ripresa e nuova stesura:** dopo alcune settimane senza
   programmare in C++, viene salvata una nuova prova autonoma e poi rivista.

I messaggi di commit sono parte del diario di apprendimento: alternano
checkpoint (`save`) a note esplicite su prove svolte da solo, refactoring e
correzioni. In una versione intermedia della cronologia era presente anche un
piccolo esercizio C++ su array di soste e identificativi di veicoli; è stato
successivamente rimosso e **non fa parte dei file attuali**.

## Perché il repository è utile

Il valore del progetto non è soltanto nelle singole funzioni finali. La
raccolta mostra come un esercizio d'esame articolato venga tradotto in passi
concreti: modellare il record, attraversare le liste rispettando i vincoli,
accumulare statistiche, scegliere un candidato e costruire una lista
indipendente. Le revisioni e i tentativi lasciati nel repository rendono
visibile anche il processo di apprendimento: partire da una soluzione
funzionante, isolare gli errori e cercare una struttura più riutilizzabile.

## Licenza e riutilizzo

Nel repository non è presente un file di licenza. Di conseguenza, non è
definita una licenza aperta per il riutilizzo del codice: chiedere
all'autore prima di ripubblicare o riutilizzare i sorgenti al di fuori dello
studio personale.

# pdf dei esami precedenti con soluzioni

<img width="1131" height="1600" alt="31198" src="https://github.com/user-attachments/assets/f8fdf5c0-0e7b-42ac-9607-90cbfeb77c85" />
<img width="1132" height="1600" alt="31199" src="https://github.com/user-attachments/assets/57ce98eb-854d-4180-ad2c-a2ba644c0b7f" />
<img width="1132" height="1600" alt="31200" src="https://github.com/user-attachments/assets/cbbbbf06-6c54-479e-bb23-982e5a1574c9" />
<img width="1132" height="1600" alt="31201" src="https://github.com/user-attachments/assets/2e6da969-0ec3-4add-b42e-36fe959c9981" />
<img width="1131" height="1600" alt="31202" src="https://github.com/user-attachments/assets/c81300a2-e117-4390-916b-9b8a52818fdb" />
<img width="1132" height="1600" alt="31203" src="https://github.com/user-attachments/assets/64f54968-ef6d-4df4-86b6-6108fd378e61" />
<img width="1132" height="1600" alt="31204" src="https://github.com/user-attachments/assets/c64d409a-2c62-41fe-a796-e44c0be10ac8" />
<img width="1132" height="1600" alt="31204" src="https://github.com/user-attachments/assets/c1f1d784-6fe8-422c-92ca-03a6fedc1bb9" />
<img width="1132" height="1600" alt="31205" src="https://github.com/user-attachments/assets/8f93b2d6-ea66-4446-8a9a-c0671fb909eb" />
<img width="1131" height="1600" alt="31206" src="https://github.com/user-attachments/assets/c2044b76-f0d9-4bcf-9675-0b27962a3d14" />
<img width="1132" height="1600" alt="31207" src="https://github.com/user-attachments/assets/db740c9c-2ac1-43d9-8142-981ea00c8983" />
<img width="1132" height="1600" alt="31208" src="https://github.com/user-attachments/assets/cede11c9-1354-4d52-b1ee-7bac8a347a38" />
<img width="1132" height="1600" alt="31209" src="https://github.com/user-attachments/assets/9fadd2f6-415d-482d-883e-0c539962b6e2" />
<img width="1131" height="1600" alt="31210" src="https://github.com/user-attachments/assets/c99ae51f-3b36-4e0f-aa1c-c77954a491ba" />
<img width="1132" height="1600" alt="31211" src="https://github.com/user-attachments/assets/95727417-edb3-43f9-9aab-e4cfaf447a1e" />
<img width="1132" height="1600" alt="31212" src="https://github.com/user-attachments/assets/f8ff3981-358c-40e5-86d5-19461e92f207" />
<img width="1132" height="1600" alt="31213" src="https://github.com/user-attachments/assets/89cf6efd-ed86-456b-bf5a-4f25df133289" />

