---
title: Come usare questo libro
source: content/C5-data-analysis/00-front/01-c5-how-to-use.md
source_hash: "eb0edb89"
translator: agent
reviewed_by: ""
---

I 150 fiori di iris di Fisher e Anderson hanno ciascuno quattro misure, in centimetri [@fisher1936; @anderson1935]. La matrice di covarianza campionaria delle quattro misure ha autovalori $4.2282$, $0.2427$, $0.0782$ e $0.0238$. La varianza totale è la traccia $4.5730$ della matrice, e il primo autovalore ne contiene il $92.46$ per cento. Standardizza le quattro misure corporee dei 342 pinguini di Palmer che le hanno tutte [@gorman2014], e le quote degli autovalori sono $68.84$, $19.31$, $9.13$ e $2.71$ per cento. Una proiezione casuale di $n$ punti in $k$ dimensioni conserva il quadrato di ogni distanza tra due punti entro un fattore $1 \pm \varepsilon$, con probabilità positiva, quando $k \ge 4 \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$. Questa è la maggiorazione di Dasgupta e Gupta. Per le $1797$ cifre scritte a mano e $\varepsilon = 0.5$ il secondo membro vale $359.7$, quindi $k = 360$ dimensioni bastano. Le cifre di $8$ per $8$ pixel hanno già $64$ coordinate, quindi lì il risultato non dice niente. Per questo il Capitolo 10 usa le stesse cifre come bitmap di $32$ per $32$ pixel, dove $360$ coordinate sostituiscono $1024$.

I programmi del libro calcolano ciascuno di questi numeri dai file di dati, e questo libro li spiega. Tratta una tabella di dati come una matrice e le applica i teoremi dei minimi quadrati, delle componenti principali, della SVD, della dualità convessa e degli spettri di grafi di A1, di P2, di C3, di C4 e di D3. Il suo traguardo è il teorema di Eckart, Young e Mirsky: la decomposizione ai valori singolari troncata dà la migliore approssimazione di rango inferiore in ogni norma unitariamente invariante. La @fig:c5-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:c5-chapter-graph {fig=c5-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in quattro parti, con titoli brevi. Ogni parte usa la Parte I, per cui la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Tre usi definiscono i percorsi di lettura: il Capitolo 6 usa il Capitolo 5, la Sezione 8.6 usa il Capitolo 6 e la Sezione 11.7 usa il Capitolo 10. I percorsi verso il clustering e verso C30 omettono i Capitoli 2 e 4.
:::

## Perché leggerlo

Questo libro porta questi teoremi a tabelle reali di vini, tumori, cifre e automobili. Chiede quali colonne contano, quanti gruppi formano le righe e se un adattamento predice una nuova riga. Verifica ogni risposta su dati che il metodo non ha visto.

Alla fine del libro potrai:

- caricare una tabella di dati, codificare le sue variabili, centrarla e riscalarla, e scegliere una distanza;
- adattare un modello lineare con espansioni in una base, la perdita di Huber o una perdita quantilica, e leggerne le diagnostiche;
- calcolare le componenti principali, scegliere il loro numero, dimostrare il teorema di Eckart, Young e Mirsky in ogni norma unitariamente invariante e collocare punti da una tabella di distanze con lo scaling classico;
- adattare la regressione ridge e il lasso, seguire il percorso del lasso e dire quando il lasso trova il supporto vero;
- costruire un classificatore con l'analisi discriminante, la regressione logistica o i primi vicini, e valutarlo con una matrice di confusione e una curva ROC;
- scegliere un modello con la validazione incrociata, il $C_p$ di Mallows, l'AIC o il BIC, e spiegare la distorsione e la varianza di ogni scelta;
- raggruppare dati con k-means, k-means++, clustering gerarchico, una mistura gaussiana adattata con EM e gli autovettori di un laplaciano di grafo;
- ridurre la dimensione dei dati con una proiezione casuale con una maggiorazione dimostrata della distorsione, e risolvere i minimi quadrati su uno sketch;
- usare un kernel per adattare una regressione non lineare, una macchina a vettori di supporto e le componenti principali con kernel;
- completare una matrice di rango basso da pochi suoi elementi con la norma nucleare.

## A chi è destinato questo libro

Il libro è per studenti del terzo anno universitario che hanno finito P2 Statistica, C3 Algebra lineare numerica, C4 Ottimizzazione e D3 Teoria dei grafi. Attraverso di essi usa A1, A2, C1, D1, F1, N1, N2, N3 e P1, e i volumi scolastici tranne S22. Da C3 usa i Capitoli 1, 2, 4, 5, 6 e 10, con il Capitolo 6 per il teorema di Davis e Kahan nelle Sezioni 3.5 e 9.6. Da C4 usa la parte centrale, i Capitoli da 1 a 4 e il 6, poi i Capitoli 7, 10 e 11, e le Sezioni da 12.1 a 12.3 e la 12.6. È destinato anche a scienziati, analisti e programmatori che adattano modelli con una libreria e vogliono sapere che garanzia dà la sua risposta. Prima fai il test @sec:c5-are-you-ready. Richiede circa 45 minuti, e ogni risposta nella @sec:c5-answers indica la sezione di un libro precedente che insegna quell'abilità.

## Le quattro regole e come usarle

1. Ogni metodo incontra i dati reali prima di incontrare un teorema. La @sec:c5-data dà la fonte, la licenza e la dimensione dei nove insiemi di dati. Esegui il programma di una sezione sui suoi dati prima di leggere la dimostrazione.
2. Ogni teorema è seguito da una verifica sui dati: il programma stampa la quantità che il teorema stima e la stima. Di' cosa prevede il teorema prima di leggere la dimostrazione. Quando i due membri sono lontani, chiedi quale ipotesi è larga per questi dati.
3. Ogni affermazione sulla previsione è verificata su dati che l'adattamento non ha visto, con la partizione e il seme indicati. Cambia il seme ed esegui di nuovo il programma. Un risultato che si muove molto con il seme è più debole di quanto appaia.
4. Ogni figura è disegnata da un programma in `figs/C5/`, e ogni numero viene da un programma in `examples/C5/`. Chiedi come sarebbe fatta ogni figura se il metodo avesse fallito.

Lavora in gruppo se puoi. Due amici eseguono un programma con due semi e confrontano. Dopo una dimostrazione, chiudi il libro, riscrivi la dimostrazione e spiegala a un amico che chiede dove si usa ogni ipotesi.

## Come si sviluppa un capitolo

1. Una figura di un insieme di dati e una domanda a cui il capitolo risponde.
2. Gli obiettivi, e i capitoli di questo libro e dei libri precedenti che il capitolo usa.
3. Sette sezioni. La prima pone la domanda su un insieme di dati. Le successive danno definizioni, metodi, teoremi con dimostrazioni complete e verifiche sui dati. Una dimostrazione lunga inizia con il suo piano in passi numerati. L'ultima sezione dice che cosa il capitolo non ha trattato e dove lo tratta.
4. Ogni metodo in pseudocodice e come programma in Go.
5. Domande «Mettiti alla prova» alla fine di ogni sezione, con le risposte alla fine del capitolo.
6. Note, con la storia delle idee e altri libri, e un riepilogo.
7. Diciotto esercizi. Una stella (★) è un uso diretto di una sezione, due stelle (★★) richiedono due sezioni o una scelta di metodo, tre stelle (★★★) richiedono un'idea, e quattro stelle (★★★★) vengono da articoli di ricerca. Gli esercizi contrassegnati con (Calcolo) chiedono di eseguire e modificare un programma su un insieme di dati. Un esercizio è in Lean, che il Capitolo 12 di F1 ti insegna a leggere. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Le Sezioni 8.7 e 10.7 rimandano a P3 Teoria della probabilità, e la Sezione 11.3 a N6 Misura. Sono sezioni di collegamento a libri che non sono prerequisiti, e niente di ciò che segue dipende da esse.

## Notazione

La matrice dei dati $X$ è $n$ per $p$, con una riga per ogni caso e una colonna per ogni variabile. Le sue righe sono $x_i^{\mathsf T}$ per $i$ da $1$ a $n$. A1 scrive $N$ per $d$ per la stessa matrice. $X_c$ sono i dati centrati, $y \in \mathbb{R}^n$ la risposta e $\beta \in \mathbb{R}^p$ un vettore di coefficienti. Un cappello contrassegna una stima, come $\hat\beta$. $S = X_c^{\mathsf T} X_c / (n - 1)$ è la matrice di covarianza campionaria, come in A1. $H = X (X^{\mathsf T} X)^{-1} X^{\mathsf T}$ è la matrice cappello di P2. Per un adattamento lineare in $y$, $S_\lambda$ è la matrice di lisciamento con $\hat y = S_\lambda y$. $\lambda \ge 0$ è il peso di una penalizzazione, come nell'obiettivo del lasso $\lVert y - X\beta \rVert^2 / (2n) + \lambda \lVert \beta \rVert_1$. Con un indice, $\lambda_j$ è un autovalore, numerato dal più grande per una matrice di covarianza e dal più piccolo per un laplaciano.

$\sigma_j$ è il $j$-esimo valore singolare di una matrice, in ordine decrescente, e $\lVert A \rVert_* = \sum_j \sigma_j$ è la norma nucleare. $K$ è la matrice di Gram di un kernel $k$, con elementi $K_{ij} = k(x_i, x_j)$. Per un grafo con la matrice dei pesi $W$ e la matrice diagonale dei gradi $D$, $L = D - W$ è il laplaciano, $L_{\mathrm{sym}} = D^{-1/2} L D^{-1/2}$ il laplaciano normalizzato e $L_{\mathrm{rw}} = D^{-1} L$ il laplaciano della passeggiata aleatoria. $\varphi(G)$ è la conduttanza del grafo $G$. Un riferimento come «P2, Teorema 10.2» indica un teorema di P2. I programmi Go indicizzano gli array da 0.

## Le quattro parti

La Parte I, Capitoli da 1 a 4, trasforma una tabella in una matrice, adatta modelli lineari, dimostra il traguardo e riduce l'adattamento. La Parte II, Capitoli 5 e 6, costruisce classificatori e sceglie un modello. La Parte III, Capitoli da 7 a 9, trova gruppi nei dati senza etichette. La Parte IV, Capitoli da 10 a 12, tratta le proiezioni casuali, i kernel e il completamento di matrici.

## I programmi

I programmi Go sono in `examples/C5`, nel modulo `github.com/tamnd/math3-handbook/examples`, con un pacchetto per ogni capitolo e il pacchetto `dataset`, che legge i file in `examples/C5/data`. Usano solo la libreria standard di Go, e i loro test li confrontano con i teoremi e con risposte trovate a mano.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno è chiuso: ogni sezione di un percorso usa solo sezioni dello stesso percorso.

- Il percorso di base, per ogni lettore: Capitoli da 1 a 6.
- Verso il traguardo: Capitoli 1 e 3.
- Previsione: il percorso di base, poi le Sezioni da 11.1 a 11.6.
- Clustering: Capitoli 1, 3 e 7, Sezioni da 8.1 a 8.5 e la 8.7, e Capitolo 9. La Sezione 8.6 usa i criteri del Capitolo 6, quindi questo percorso la omette.
- Dimensioni alte: il percorso di base, poi i Capitoli 10, 11 e 12.
- Verso C12 Matematica dell'apprendimento automatico: tutti i capitoli. I Capitoli 5, 6, 10 e 11 sono i più importanti per C12.
- Verso C30 Analisi topologica dei dati: Capitoli 1, 3, 7 e 9.
- Un corso di un semestre: Capitoli da 1 a 7 e 9.
