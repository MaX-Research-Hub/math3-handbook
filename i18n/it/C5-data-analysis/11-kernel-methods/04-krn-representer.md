---
title: Il teorema del rappresentante
source: content/C5-data-analysis/11-kernel-methods/04-krn-representer.md
source_hash: "2a493673"
translator: agent
reviewed_by: ""
---

L'RKHS del kernel gaussiano ha dimensione infinita. Un adattamento in questo spazio richiede comunque solo $n$ numeri per $n$ dati, perché la parte di una funzione ortogonale ai dati non può servire. Questo è il **teorema del rappresentante**.

## Il teorema

Sia $k$ un kernel definito positivo su $\mathcal{X}$ con RKHS $\mathcal{H} = \mathcal{H}_k$, e siano $x_1, \dots, x_n \in \mathcal{X}$ i dati. Un adattamento sceglie $f \in \mathcal{H}$ per minimizzare
$$ J(f) = L\big(f(x_1), \dots, f(x_n)\big) + \Omega\big(\lVert f \rVert_{\mathcal{H}}\big) , $$ {#eq:krn-penalized}
dove la perdita $L \colon \mathbb{R}^n \to \mathbb{R}$ misura l'adattamento ai dati, che possono includere etichette o risposte, e $\Omega$ è una funzione non decrescente su $[0, \infty)$.

::: theorem thm:krn-representer (Teorema del rappresentante)
Sia $S$ lo spazio generato da $k(\cdot, x_1), \dots, k(\cdot, x_n)$ in $\mathcal{H}$.

1. Per ogni $f \in \mathcal{H}$ esiste $f_S \in S$ tale che $f_S(x_i) = f(x_i)$ per ogni $i$ e $J(f_S) \le J(f)$. Quindi se $J$ ammette un punto di minimo, ne ammette uno della forma $f = \sum_{i = 1}^n \alpha_i k(\cdot, x_i)$.
2. Se $\Omega$ è strettamente crescente, allora ogni punto di minimo di $J$ appartiene a $S$.

Entrambe le parti valgono anche quando la perdita è $L(f(x_1) + \beta, \dots, f(x_n) + \beta)$ e il minimo è preso su $f$ e su un'intercetta $\beta \in \mathbb{R}$.
:::

::: proof
Il sottospazio $S$ ha dimensione finita, quindi ammette una base ortonormale, e ogni $f \in \mathcal{H}$ ha una proiezione ortogonale $f_S$ su $S$ (@def:orthogonal-projection, @prop:orth-projection-formula). La differenza $f - f_S$ è ortogonale a ogni $k(\cdot, x_i)$, quindi per la proprietà riproducente $f(x_i) - f_S(x_i) = \langle f - f_S, k(\cdot, x_i) \rangle_{\mathcal{H}} = 0$. Il termine di perdita è lo stesso per $f$ e $f_S$. Per il teorema di Pitagora (@prop:orth-pythagoras), $\lVert f \rVert^2 = \lVert f_S \rVert^2 + \lVert f - f_S \rVert^2 \ge \lVert f_S \rVert^2$, quindi $\Omega(\lVert f_S \rVert) \le \Omega(\lVert f \rVert)$. Questo dimostra la parte 1. Se $f \notin S$, allora $\lVert f - f_S \rVert > 0$ e $\lVert f_S \rVert < \lVert f \rVert$. Per un $\Omega$ strettamente crescente questo dà $J(f_S) < J(f)$, quindi $f$ non è un punto di minimo. L'intercetta $\beta$ compare solo nella perdita, e il ragionamento vale per ogni $\beta$ fissato.
:::

::: lean thm:krn-representer
:::

Su $S$ il problema ha $n$ incognite. Per $f = \sum_i \alpha_i k(\cdot, x_i)$ la proprietà riproducente dà
$$ f(x_j) = \sum_i \alpha_i k(x_j, x_i) = (K \alpha)_j , \qquad \lVert f \rVert_{\mathcal{H}}^2 = \sum_{i, l} \alpha_i \alpha_l \, k(x_i, x_l) = \alpha^{\mathsf T} K \alpha , $$ {#eq:krn-finite}
con la matrice di Gram $K$ dei dati. L'adattamento richiede $K$ e nient'altro.

## Regressione ridge kernel

Siano i dati coppie $(x_i, y_i)$ con $y_i \in \mathbb{R}$. La **regressione ridge kernel** con penalità $\lambda > 0$ minimizza
$$ J(f) = \sum_{i = 1}^n \big(y_i - f(x_i)\big)^2 + \lambda \lVert f \rVert_{\mathcal{H}}^2 $$ {#eq:krn-ridge}
su $f \in \mathcal{H}$. Qui $\Omega(t) = \lambda t^2$ è strettamente crescente.

::: proposition prop:krn-ridge (Regressione ridge kernel in forma chiusa)
Il problema dell'@eq:krn-ridge ha esattamente un punto di minimo, $\hat f = \sum_{i = 1}^n \alpha_i k(\cdot, x_i)$ con $\alpha = (K + \lambda I)^{-1} y$. I suoi valori adattati sono $K (K + \lambda I)^{-1} y$.
:::

::: proof
La matrice $K + \lambda I$ è definita positiva, poiché $K$ è semidefinita positiva, quindi è invertibile. Per la parte 2 del @thm:krn-representer ogni punto di minimo appartiene a $S$, e per l'@eq:krn-finite la funzione obiettivo su $S$ è $J(\alpha) = \lVert y - K \alpha \rVert^2 + \lambda \alpha^{\mathsf T} K \alpha$. Sia $\alpha^* = (K + \lambda I)^{-1} y$ e $r \in \mathbb{R}^n$. Sviluppando, e usando $K (y - K \alpha^*) = \lambda K \alpha^*$,
$$ J(\alpha^* + r) = J(\alpha^*) - 2 r^{\mathsf T} K \big(y - (K + \lambda I) \alpha^*\big) + r^{\mathsf T} (K^2 + \lambda K) r = J(\alpha^*) + r^{\mathsf T} (K^2 + \lambda K) r \ge J(\alpha^*) . $$
Quindi $\hat f$ è un punto di minimo. Se $r^{\mathsf T} (K^2 + \lambda K) r = 0$, allora $\lVert K r \rVert^2 = 0$ e $r^{\mathsf T} K r = 0$, quindi $\sum_i r_i k(\cdot, x_i)$ ha norma 0 per l'@eq:krn-finite, e la funzione non cambia. Quindi il punto di minimo in $\mathcal{H}$ è unico. I valori adattati sono $K \alpha^*$.
:::

::: lean prop:krn-ridge
:::

Con il kernel lineare su $\mathbb{R}^p$, $K = X X^{\mathsf T}$ e $\hat f(x) = x^{\mathsf T} X^{\mathsf T} (X X^{\mathsf T} + \lambda I)^{-1} y$. Per un'identità dell'@exr:krn-ridge-linear è uguale a $x^{\mathsf T} (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} y$, l'adattamento della [[ridge-regression|regressione ridge]], che C3 chiama regolarizzazione di Tikhonov. La prima forma risolve un sistema di dimensione $n$, la seconda di dimensione $p$.

In pratica adattiamo gli scarti $y_i - \bar y$ e riaggiungiamo $\bar y$, così che lontano dai dati l'adattamento gaussiano tenda alla media e non a 0.

::: algorithm alg:krn-ridge (Regressione ridge kernel)
Input: la matrice di Gram $K$, le risposte $y$, la penalità $\lambda > 0$.
1. $m \leftarrow \bar y$
2. $L \leftarrow$ il fattore di Cholesky di $K + \lambda I$, con $K + \lambda I = L L^{\mathsf T}$
3. risolvi $L z = y - m \mathbf{1}$, poi $L^{\mathsf T} \alpha = z$
4. restituisci $\alpha$ e $m$; l'adattamento in $x$ è $m + \sum_i \alpha_i k(x, x_i)$
:::

La funzione `Ridge` del pacchetto `kernel` segue l'algoritmo. La fattorizzazione costa circa $n^3 / 3$ operazioni e la matrice richiede $n^2$ numeri. Questo è il costo principale dei metodi kernel esatti, e la @sec:krn-random-features lo riduce.

## La percorrenza in funzione della potenza

Il Capitolo 2 adatta le miglia per gallone delle 392 automobili di Auto MPG di cui si conosce la potenza [@quinlan1993]. Una retta lascia una somma dei quadrati dei residui pari a 9385.9, mentre una spline cubica di regressione con nodi a 75, 93 e 125 cavalli lascia 7096.9 (@fig:linm-spline-fit). La @fig:krn-ridge adatta gli stessi dati con l'@alg:krn-ridge con il kernel gaussiano, la penalizzazione $\lambda = 1$ e tre ampiezze, in unità di cavalli. La media è $\bar y = 23.446$.

::: figure fig:krn-ridge {fig=c5-krn-ridge width=0.95}
Adattamenti della regressione ridge con kernel gaussiano per le miglia per gallone in funzione della potenza per le 392 auto, con $\lambda = 1$. Ampiezza 2: la curva segue da vicino le auto e oscilla. Ampiezza 20 (linea tratteggiata): la curva scende da 33.2 a 46 cavalli fino a 12.5 vicino a 206 e risale a 15.9 a 230. Ampiezza 100: una curva dolce da 35.3 a 12.9 vicino a 187, che finisce a 14.4.
:::

| ampiezza $\sigma$ | somma dei quadrati dei residui | errore quadratico medio di prova |
| --- | --- | --- |
| 2 | 6013.3 | 23.82 |
| 20 | 7057.8 | 20.67 |
| 100 | 7568.3 | 22.23 |

La somma dei quadrati dei residui diminuisce al diminuire dell'ampiezza. Per giudicare le ampiezze in modo equo, dividiamo le auto a caso (seme 20261101) in 294 per l'addestramento e 98 per la prova, e ripetiamo l'adattamento sulle 294. L'errore di prova è minimo per l'ampiezza 20, il cui adattamento somiglia alla spline del Capitolo 2. Il Capitolo 6 di questo volume sceglie parametri di questo tipo con validazione incrociata.

La spline stessa è un metodo kernel. Kimeldorf e Wahba hanno dimostrato che la funzione $f$ su $[a, b]$ che minimizza $\sum_i (y_i - f(x_i))^2 + \lambda \int_a^b f''(t)^2 \, dt$ è una spline cubica naturale con nodi nei dati [@kimeldorf1971]. La penalità è il quadrato della norma di un RKHS, a meno di una retta non penalizzata. Un adattamento di questo tipo è detto spline di lisciamento.

::: check chk:krn-representer
1. Sia $n = 1$, $k(x_1, x_1) = 1$ e $y_1 = 3$. Trova l'adattamento di regressione ridge kernel $\hat f(x_1)$ per $\lambda = 1$ e per $\lambda = 2$.
2. Perché il @thm:krn-representer non garantisce un punto di minimo unico quando $\Omega$ è costante?
3. Per il kernel gaussiano, a che cosa tende l'adattamento $m + \sum_i \alpha_i k(x, x_i)$ quando $x$ si allontana da tutti i dati?
:::
