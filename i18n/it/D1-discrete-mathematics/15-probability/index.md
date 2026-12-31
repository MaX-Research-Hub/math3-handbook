---
title: Probabilità discreta
source: content/D1-discrete-mathematics/15-probability/index.md
source_hash: "a3f3fdac"
translator: agent
reviewed_by: ""
---

Nel 1654 un giocatore chiese a B. Pascal come dividere la posta di un gioco di dadi che doveva interrompersi prima della fine. Pascal e P. Fermat risolsero il problema in poche lettere, contando i modi in cui il gioco poteva proseguire. La probabilità su un insieme finito di esiti è un conteggio con pesi. Questo capitolo la costruisce da questo punto di vista, con ogni probabilità come una somma finita. La @fig:sample-space-dice mostra i 36 modi in cui possono cadere un dado rosso e un dado blu, il tipo di elenco che Pascal e Fermat contarono.

::: figure fig:sample-space-dice {fig=d1-sample-space-dice width=0.9}
I 36 esiti del lancio di un dado rosso e di un dado blu. Ogni esito ha probabilità $1/36$. Le sei celle evidenziate sulla diagonale formano l'evento «la somma è 7», con probabilità $6/36 = 1/6$. Le celle nel riquadro formano l'evento «il dado rosso mostra 6».
:::

Le prime tre sezioni fissano il linguaggio. Uno spazio di probabilità finito è un insieme finito con pesi la cui somma è 1, e un evento è un sottoinsieme. Un'informazione cambia i pesi: è il condizionamento, e la formula di Bayes inverte una probabilità condizionata. Le probabilità di eventi indipendenti si moltiplicano, e prove indipendenti formano uno spazio prodotto. Le due sezioni successive trattano le variabili aleatorie, i numeri che produce un esperimento. Il loro valore atteso è lineare, e questo fatto semplice insieme alle variabili indicatrici dà medie che sarebbero difficili da ottenere dalle distribuzioni. La varianza misura la dispersione, e la disuguaglianza di Chebyshev stima dall'alto la probabilità di uno scarto grande.

Le ultime due sezioni applicano questi strumenti. Il problema del compleanno mostra che le collisioni arrivano dopo circa $\sqrt{N}$ estrazioni casuali da $N$ valori, e il collezionista di figurine ha bisogno di circa $n \ln n$ estrazioni per vedere tutti gli $n$ valori. Il capitolo si conclude con il metodo probabilistico, che dimostra l'esistenza di un oggetto scegliendolo a caso. Dà un taglio grande in ogni grafo, e grafi senza clique grande e senza insieme indipendente grande, come aveva annunciato il Capitolo 14.

## Obiettivi

Dopo questo capitolo potrai:

- costruire uno spazio di probabilità finito per un esperimento, e calcolare probabilità contando in uno spazio uniforme;
- calcolare probabilità condizionate, e usare la formula della probabilità totale e la formula di Bayes, con un albero di probabilità o una tabella di conteggi;
- decidere se certi eventi sono indipendenti, e usare spazi prodotto per prove indipendenti;
- calcolare valori attesi con la linearità e le variabili indicatrici, e varianze di somme di variabili aleatorie indipendenti;
- stimare probabilità con le disuguaglianze di Markov e di Chebyshev, e valutare l'errore di una simulazione;
- risolvere il problema del compleanno e il problema del collezionista di figurine;
- dimostrare l'esistenza di un oggetto con il metodo probabilistico.

## Prerequisiti

Ti servono i metodi per contare dei Capitoli da 1 a 3: [[product-rule|la regola del prodotto]] (@thm:product-rule), sottoinsiemi e parole (@thm:count-subsets, @thm:count-functions), [[permutation|permutazioni]] e [[falling-factorial|fattoriali decrescenti]] (@thm:count-injections), [[multinomial-coefficient|coefficienti multinomiali]] (@thm:multinomial-count) e il teorema binomiale (@prop:bin-expansion). La Sezione 1 usa il principio di inclusione-esclusione del Capitolo 5 (@thm:inclusion-exclusion). La Sezione 7 usa [[simple-graph|grafi]] del Capitolo 9 (@def:simple-graph) e i numeri di Ramsey del Capitolo 14 (@def:ramsey-number). Da F1 ti servono [[function|funzioni]], [[indicator-function|funzioni indicatrici]] e somme con la notazione $\sum$. La Sezione 6 usa la disuguaglianza $1 - x \le e^{-x}$ per $x$ reale e il logaritmo, entrambi dell'analisi.
