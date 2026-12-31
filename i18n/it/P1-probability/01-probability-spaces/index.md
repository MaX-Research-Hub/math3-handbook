---
title: Spazi di probabilità
source: content/P1-probability/01-probability-spaces/index.md
source_hash: "71f27b6a"
translator: agent
reviewed_by: ""
---

Lancia due dadi, uno rosso e uno blu. Qual è la probabilità che la somma dei due numeri sia 7? Conosci la risposta dalla scuola e dal corso di matematica discreta: ci sono 36 coppie equiprobabili, sei di queste hanno somma 7, quindi la probabilità è $\frac{6}{36} = \frac16$. La @fig:ps-sample-space mostra le 36 coppie come una griglia, e le sei coppie con somma 7 come una diagonale.

::: figure fig:ps-sample-space {fig=p1-sample-space width=0.75}
Lo spazio campionario di due dadi come griglia di 36 esiti. La diagonale in grigio è l'evento $A$ «la somma è 7», con 6 esiti. La colonna incorniciata è l'evento $B$ «il dado rosso mostra 6». I due eventi si incontrano in un solo esito, $(6, 1)$.
:::

In quel corso, la probabilità era un conteggio: la probabilità di un insieme di esiti era la sua cardinalità, divisa per la cardinalità di tutto l'insieme. Ora poniamo altre due domande. Lancia una moneta equilibrata più e più volte, senza fine. Qual è la probabilità di non vedere mai testa? Lancia un dardo su un bersaglio quadrato in modo che nessuna parte sia preferita. Qual è la probabilità che il dardo cada in un dato disco? Il conteggio non risponde a nessuna delle due domande. Nella prima ci sono infiniti esiti, e ogni successione infinita di lanci ha probabilità 0. Nella seconda la probabilità di una regione è la sua area, e l'area non è un conteggio.

Questo capitolo costruisce un solo schema per tutte e tre le domande. È lo schema di Andrej Kolmogorov, del 1933 [@kolmogorov1933], e tutta la probabilità moderna lo usa. Uno spazio di probabilità ha tre componenti. La prima è un insieme $\Omega$ di esiti, la seconda è una famiglia $\mathcal{F}$ di sottoinsiemi di $\Omega$ che chiamiamo eventi. La terza è una funzione $\mathbb{P}$ che assegna a ogni evento un numero tra 0 e 1. Tre assiomi legano queste componenti. Il più importante dice che la probabilità di un'unione di infiniti eventi disgiunti è la somma delle loro probabilità.

Dagli assiomi dimostriamo le regole che hai usato con i dadi: la regola dei complementari, la regola per l'unione di due eventi e una maggiorazione per l'unione di molti eventi. Poi dimostriamo una regola nuova, di cui il conteggio non aveva mai bisogno: la probabilità è continua lungo famiglie crescenti e decrescenti di eventi. Costruiamo due grandi famiglie di esempi, le probabilità su un insieme numerabile e la probabilità uniforme su un intervallo. Alla fine vediamo perché $\mathcal{F}$ non può sempre essere la famiglia di tutti i sottoinsiemi: su $[0, 1)$ esiste un insieme così strano che nessuna probabilità uniforme può misurarlo.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere un esperimento casuale con il suo spazio campionario, ed esprimere gli eventi nel linguaggio degli insiemi;
- spiegare perché la moneta infinita e il dardo chiedono più di un conteggio;
- enunciare le definizioni di σ-algebra e di spazio di probabilità, e verificarle in esempi semplici;
- dimostrare le regole per complementari, differenze e unioni, e usare la disuguaglianza di Boole;
- dimostrare che la probabilità è continua dal basso e dall'alto, e usare questo fatto per calcolare limiti di probabilità;
- costruire una probabilità su un insieme numerabile a partire da pesi, e calcolare con essa;
- calcolare con la probabilità uniforme su un intervallo, e modellare con essa l'ago di Buffon;
- spiegare perché la probabilità uniforme non può essere definita su tutti i sottoinsiemi di $[0, 1)$.

## Prerequisiti

Dal corso di matematica discreta ti serve lo spazio di probabilità finito: un insieme finito di esiti con pesi di somma 1. Dal corso sulle dimostrazioni ti servono insiemi, unioni, intersezioni e complementari, le leggi di De Morgan per le famiglie (@prop:sets-de-morgan-families), funzioni e relazioni di equivalenza. Dal corso di analisi ti servono le serie a termini non negativi (@prop:ser-nonneg-bounded), i riordinamenti delle serie assolutamente convergenti (@prop:ser-rearrange-absolute), i limiti di successioni, gli intervalli, gli estremi superiori, e il fatto che i numeri reali non sono numerabili (@thm:reals-uncountable). Un insieme è numerabile se è finito o se i suoi elementi possono essere elencati come una successione $x_1, x_2, x_3, \ldots$.
