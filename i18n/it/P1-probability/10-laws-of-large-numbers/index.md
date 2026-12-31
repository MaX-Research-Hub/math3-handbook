---
title: Disuguaglianze e legge dei grandi numeri
source: content/P1-probability/10-laws-of-large-numbers/index.md
source_hash: "ee6a8dff"
translator: agent
reviewed_by: ""
---

Lancia una moneta equilibrata e registra la frazione di teste. Dopo 10 lanci la frazione può essere 0.3 oppure 0.7. Dopo 100 lanci è raramente fuori da $[0.4, 0.6]$, e dopo 10000 lanci è raramente fuori da $[0.49, 0.51]$. La @fig:lln-running-mean mostra quattro prove di questo tipo. All'inizio ogni frazione oscilla molto, e poi si stabilizza vicino a $\frac12$. Lo si sapeva per esperienza molto prima che esistesse una teoria della probabilità. I giocatori lo usavano per fissare le quote delle scommesse, e le compagnie di assicurazione lo usavano per fissare i premi delle polizze.

::: figure fig:lln-running-mean {fig=p1-running-mean width=1}
La frazione di teste nei primi $n$ lanci di una moneta equilibrata, per quattro serie di 10000 lanci. L'asse orizzontale è in scala logaritmica. La banda grigia è $\frac12 \pm 0.02$. All'inizio ogni serie oscilla molto e poi resta vicino a $\frac12$.
:::

Il modello del Capitolo 2 dà una forma precisa a questa esperienza. Sia $X_i$ uguale a 1 se il lancio $i$ è testa e 0 se è croce. La frazione di teste dopo $n$ lanci è la media $\overline{X}_n = \frac1n (X_1 + \cdots + X_n)$, una variabile aleatoria. L'enunciato «la media si stabilizza vicino a $\frac12$» può significare due cose. Può significare che per ogni $n$ grande la media è vicina a $\frac12$ con probabilità vicina a 1. Oppure può significare che tutta la sequenza $\overline{X}_1, \overline{X}_2, \ldots$ converge a $\frac12$ con probabilità 1. Il primo enunciato è la legge debole dei grandi numeri. Jakob Bernoulli la dimostrò per il lancio di monete nel suo libro del 1713, dopo vent'anni di lavoro [@bernoulli1713]. Il secondo enunciato è la legge forte. Per il lancio di monete, Émile Borel la dimostrò nel 1909 [@borel1909]. Andrej Kolmogorov la dimostrò nel 1930 per tutte le copie indipendenti di una variabile con valore atteso. La incluse nel suo libro del 1933 [@kolmogorov1933].

Questo capitolo rende precisi questi enunciati e li dimostra. Prima definisce tre tipi di convergenza per le variabili aleatorie e mostra le differenze tra loro. Poi dimostra la legge debole a partire dalla disuguaglianza di Chebyshev del Capitolo 4. La maggiorazione di Chebyshev decresce come $\frac1n$, ma la vera probabilità di una grande deviazione decresce esponenzialmente in $n$. Le maggiorazioni di Chernoff e Hoeffding lo mostrano, e danno buone barre d'errore per una media. Con un quarto momento e il lemma di Borel e Cantelli, il capitolo dimostra la legge forte. Alla fine ci sono tre applicazioni: la probabilità come frequenza, l'integrazione Monte Carlo, e una dimostrazione del teorema di approssimazione di Weierstrass con il lancio di monete.

## Obiettivi

Dopo questo capitolo potrai:

- definire la convergenza in probabilità, quasi certa e in distribuzione, dimostrare quali implicano le altre, e dare esempi che mostrano che le implicazioni inverse non valgono;
- dimostrare la legge debole dei grandi numeri dalla disuguaglianza di Chebyshev e usarla per calcolare la dimensione di un campione;
- dimostrare e usare le maggiorazioni di Chernoff e Hoeffding, e confrontarle con la maggiorazione di Chebyshev;
- dimostrare la legge forte per variabili con un quarto momento, e spiegare che cosa aggiunge «quasi certamente» rispetto alla legge debole;
- stimare un integrale con il metodo Monte Carlo e una barra d'errore, in Go;
- dimostrare il teorema di approssimazione di Weierstrass con i polinomi di Bernstein e la legge debole.

## Prerequisiti

Dal Capitolo 1 servono le σ-algebre, la continuità della probabilità e la disuguaglianza di Boole (@def:sigma-algebra, @thm:continuity-of-probability, @thm:union-bound). Dal Capitolo 4 servono il valore atteso, la varianza e le disuguaglianze di Markov e Chebyshev (@thm:markov-inequality, @thm:chebyshev-inequality). Dal Capitolo 2 servono l'indipendenza e il primo lemma di Borel e Cantelli (@thm:borel-cantelli-first). Dal Capitolo 7 servono le variabili aleatorie indipendenti (@def:independent-random-variables) e i fatti che la media di un prodotto di variabili indipendenti è il prodotto delle medie e che le varianze si sommano (@thm:expectation-product-independent, @thm:variance-of-sum). Gli esempi e gli esercizi usano le distribuzioni binomiale e di Poisson del Capitolo 5 (@def:binomial, @def:poisson). La @sec:lln-exponential-bounds usa la funzione generatrice dei momenti del Capitolo 9 (@def:mgf). Da N1 servono i limiti di successioni, il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange) e la continuità uniforme (@def:uniformly-continuous).
