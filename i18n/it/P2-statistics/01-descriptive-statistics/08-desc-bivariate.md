---
title: Due variabili
source: content/P2-statistics/01-descriptive-statistics/08-desc-bivariate.md
source_hash: "c4dc7803"
translator: agent
reviewed_by: ""
---

Spesso ogni unità di uno studio dà due numeri: l'altezza e il peso di una persona, oppure il sonno di un paziente con ognuno di due farmaci. I dati sono coppie $(x_1, y_1), \ldots, (x_n, y_n)$ e il modello è un campione i.i.d. di coppie aleatorie $(X_i, Y_i)$ da un'unica legge congiunta. I due numeri di una coppia possono dipendere l'uno dall'altro; coppie diverse sono indipendenti. La prima immagine è il diagramma di dispersione, un punto per ogni coppia.

## Covarianza e correlazione campionarie

Le sintesi di una variabile si estendono a ogni coordinata. Una nuova sintesi misura come le due variano insieme.

La covarianza campionaria e la correlazione campionaria sono
$$ s_{xy} = \frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y}) , \qquad r = \frac{s_{xy}}{s_x s_y} , $$
dove $s_x$ e $s_y$ sono le deviazioni standard campionarie delle due coordinate. Il numero $r$ è il coefficiente di correlazione di S22. È anche la [[correlation|correlazione]] di P1 per la legge congiunta empirica, che assegna la massa $\frac1n$ a ogni punto dati, poiché i fattori $\frac{1}{n-1}$ si cancellano nel rapporto. Quindi valgono per $r$ le regole di P1: $-1 \le r \le 1$, e $r = \pm 1$ esattamente quando tutti i punti stanno su una retta non orizzontale e non verticale (per la @prop:correlation-bounds).

Anche i fatti sulla varianza campionaria si estendono. La dimostrazione della @prop:desc-variance-identity, con prodotti al posto di quadrati, dà
$$ \sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^n x_i y_i - n \bar{x} \bar{y} , \qquad \mathbb{E}[S_{XY}] = \operatorname{Cov}(X, Y) , $$
dove $S_{XY}$ è la versione casuale di $s_{xy}$. Se $X$ e $Y$ hanno varianze finite, la legge forte applicata a $X_i$, $Y_i$, $X_i^2$, $Y_i^2$ e $X_i Y_i$ mostra che $r$ converge quasi certamente alla correlazione $\rho$ della legge congiunta.

::: example ex:desc-sleep-pairs (Le due colonne dei dati sul sonno)
La tabella di Student dà, per ogni paziente, il sonno in più con il primo farmaco,
$$ 0.7, \; -1.6, \; -0.2, \; -1.2, \; -0.1, \; 3.4, \; 3.7, \; 0.8, \; 0.0, \; 2.0 , $$
e con il secondo farmaco,
$$ 1.9, \; 0.8, \; 1.1, \; 0.1, \; -0.1, \; 4.4, \; 5.5, \; 1.6, \; 4.6, \; 3.4 . $$
Le medie sono 0.75 e 2.33, e le varianze campionarie sono 3.201 e 4.009. La covarianza campionaria è 2.848, quindi $r = \frac{2.848}{1.789 \cdot 2.002} = 0.795$. Un paziente che dorme di più con un farmaco tende a dormire di più con l'altro.

Le differenze della Sezione 1 hanno varianza campionaria $3.201 + 4.009 - 2 \cdot 2.848 = 1.513$, per la regola della varianza di una differenza. Senza la covarianza positiva sarebbe 7.21. Ecco perché lo studio somministrò tutti e due i farmaci a ogni paziente: il confronto all'interno di un paziente elimina le grandi differenze tra pazienti.
:::

## La matrice di covarianza campionaria

Con $d$ variabili, i dati formano la [[data-matrix|matrice dei dati]] $X$ di A1, con $n$ righe e $d$ colonne. Sia $X_c$ la matrice dei dati [[centred-data|centrati]], a cui è stata tolta la media di ogni colonna. La [[sample-covariance|matrice di covarianza campionaria]]
$$ S = \frac{1}{n - 1} X_c^\top X_c $$
ha $s_{jj}$, la varianza campionaria della colonna $j$, sulla diagonale e le covarianze campionarie fuori dalla diagonale. È simmetrica e semidefinita positiva, perché $v^\top S v = \frac{1}{n-1} \lVert X_c v \rVert^2 \ge 0$. Il numero $v^\top S v$ è la varianza campionaria della variabile combinata $\sum_j v_j x_{ij}$. A1 ha trovato le direzioni di varianza massima come autovettori di $S$, le componenti principali. Il Capitolo 12 usa $S$ per il modello lineare normale.

## La correlazione non è tutto

Una correlazione è un solo numero, e nuvole di forme diverse possono dare lo stesso numero. Frank Anscombe costruì quattro gruppi di 11 coppie con le stesse medie, le stesse varianze e la stessa correlazione 0.816 [@anscombe1973]. Le sintesi non li distinguono, i diagrammi di dispersione sì.

::: pitfall pit:desc-zero-correlation (Correlazione nulla, dipendenza forte)
$x$ assuma i valori $-2, -1, 0, 1, 2$ e sia $y = x^2$. Allora $\bar{x} = 0$ e $\sum x_i y_i = \sum x_i^3 = 0$, quindi $r = 0$. Ma $y$ è una funzione di $x$. La correlazione misura quanto i punti sono vicini a una retta, e una parabola non è una retta. Guarda il diagramma di dispersione prima di fidarti di $r$.
:::

::: check chk:desc-bivariate
1. Calcola $s_{xy}$ e $r$ per le coppie $(1, 2)$, $(2, 1)$, $(3, 4)$, $(4, 3)$.
2. Se ogni $y_i$ viene sostituito con $a + b y_i$ con $b < 0$, che cosa succede a $s_{xy}$ e a $r$?
3. Dimostra che $\frac{1}{n-1} \sum_i \bigl( (x_i - \bar{x}) - (y_i - \bar{y}) \bigr)^2 = s_x^2 + s_y^2 - 2 s_{xy}$.
:::
