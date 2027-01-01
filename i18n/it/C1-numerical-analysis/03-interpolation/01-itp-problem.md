---
title: Il problema di interpolazione
source: content/C1-numerical-analysis/03-interpolation/01-itp-problem.md
source_hash: "5bc4143d"
translator: agent
reviewed_by: ""
---

Una tabella dà $\sin x$ in $x = 0, 0.5, 1, 1.5$, e serve $\sin 0.7$. Il polinomio di terzo grado per i quattro punti dà $0.64329$ contro $\sin 0.7 = 0.64422$. Le tabelle di questo tipo furono il primo uso dell'interpolazione. Oggi l'interpolazione è alla base della quadratura (Capitolo 6), dei metodi per le equazioni differenziali (Capitolo 11) e della rappresentazione delle funzioni in un calcolatore.

## Il sistema di Vandermonde

Siano $x_0, \dots, x_n$ numeri reali distinti, i nodi, e siano $f_0, \dots, f_n$ dei valori. Cerchiamo un polinomio $p$ di grado al più $n$ tale che
$$ p(x_i) = f_i \qquad (i = 0, \dots, n) . $$ {#eq:itp-problem}
Per S17 questo polinomio interpolatore esiste ed è unico (@thm:rft-interpolation). Indichiamo con $\mathcal{P}_n$ i polinomi di grado al più $n$. Con $p(x) = a_0 + a_1 x + \dots + a_n x^n$ le condizioni dell'@eq:itp-problem formano un sistema lineare nei coefficienti.

::: definition def:itp-vandermonde (Matrice di Vandermonde)
La **matrice di Vandermonde** dei nodi $x_0, \dots, x_n$ è la matrice $V$, di dimensioni $(n + 1) \times (n + 1)$, con elementi $V_{ij} = x_i^{j}$, $i, j = 0, \dots, n$:
$$ V = \begin{pmatrix} 1 & x_0 & x_0^2 & \cdots & x_0^n \\ \vdots & \vdots & \vdots & & \vdots \\ 1 & x_n & x_n^2 & \cdots & x_n^n \end{pmatrix} , \qquad V \mathbf{a} = \mathbf{f} . $$ {#eq:itp-vandermonde}
:::

::: lean def:itp-vandermonde
:::

::: proposition prop:itp-vandermonde-det (Il determinante di Vandermonde)
$$ \det V = \prod_{0 \le i < j \le n} (x_j - x_i) . $$
Quindi $V$ è invertibile esattamente quando i nodi sono distinti, e allora l'@eq:itp-problem ha esattamente una soluzione in $\mathcal{P}_n$.
:::

::: proof
Per induzione su $n$; per $n = 0$ entrambi i membri valgono $1$. Sostituisci $x_n$ con una variabile $t$ nell'ultima riga. Lo sviluppo lungo questa riga mostra che $D(t) = \det V$ è un polinomio in $t$ di grado al più $n$, e il suo coefficiente di $t^n$ è il determinante di Vandermonde di $x_0, \dots, x_{n - 1}$. Per $t = x_i$, $i < n$, due righe sono uguali, quindi $D(x_i) = 0$. Quindi $D(t) = c \prod_{i < n} (t - x_i)$ con $c$ il coefficiente di $t^n$, e l'ipotesi induttiva dà $c = \prod_{0 \le i < j \le n - 1} (x_j - x_i)$. Poni $t = x_n$.
:::

::: lean prop:itp-vandermonde-det
:::

::: example ex:itp-four-points (Un cubico dal sistema di Vandermonde)
Per i nodi $-1, 0, 1, 2$ e i valori $2, 1, 2, 7$ il sistema è
$$ \begin{pmatrix} 1 & -1 & 1 & -1 \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 1 & 1 \\ 1 & 2 & 4 & 8 \end{pmatrix} \mathbf{a} = \begin{pmatrix} 2 \\ 1 \\ 2 \\ 7 \end{pmatrix} . $$
La seconda riga dà $a_0 = 1$. La prima e la terza danno $a_2 = 1$ e $a_1 + a_3 = 0$, e l'ultima dà $2 a_1 + 8 a_3 = 2$. Quindi $a_3 = 1/3$, $a_1 = -1/3$ e $p(x) = 1 - x/3 + x^2 + x^3/3$. Il determinante è $1 \cdot 2 \cdot 3 \cdot 1 \cdot 2 \cdot 1 = 12$.
:::

Un caso contrario: con cinque dati e un polinomio di terzo grado, il sistema dell'@eq:itp-vandermonde ha cinque righe e quattro colonne. In generale non ha soluzione, e l'approssimazione ai minimi quadrati (A1) non passa per i punti. L'interpolazione richiede tanti coefficienti quante condizioni.

## La base di Lagrange

La [[lagrange-basis|base di Lagrange]] di A2 risolve l'@eq:itp-problem senza sistema. Per i nodi $x_0, \dots, x_n$ poni
$$ \ell_j(x) = \prod_{k \ne j} \frac{x - x_k}{x_j - x_k} \qquad (j = 0, \dots, n) . $$ {#eq:itp-lagrange}
Allora $\ell_j(x_i) = 1$ se $i = j$ e $0$ altrimenti, quindi
$$ p(x) = \sum_{j = 0}^{n} f_j \, \ell_j(x) $$ {#eq:itp-lagrange-form}
risolve il problema. In questa base la matrice dell'@eq:itp-problem è l'identità. La @fig:itp-lagrange-basis mostra i sei polinomi di base dei nodi $0, 1, \dots, 5$.

::: figure fig:itp-lagrange-basis {fig=c1-itp-lagrange-basis width=0.9}
I polinomi di base di Lagrange $\ell_0, \dots, \ell_5$ dei nodi $0, 1, \dots, 5$, con $\ell_2$ in colore. Ciascuno vale $1$ nel proprio nodo e $0$ negli altri. Vicino agli estremi dell'intervallo oscillano tra $-0.86$ e $1.26$; la @sec:itp-runge misura questa oscillazione.
:::

Applicata a $f = 1$, l'@eq:itp-lagrange-form dà $\sum_j \ell_j(x) = 1$ per ogni $x$, poiché la costante $1$ è l'interpolante di se stessa. La @sec:itp-barycentric usa questa identità.

## La base monomiale è mal condizionata

L'unicità dice che i tre modi descrivono un solo polinomio. Su un calcolatore non sono uguali. Le colonne $x^{j}$ dell'@eq:itp-vandermonde sembrano sempre più simili su $[0, 1]$ al crescere di $j$, per cui la matrice è quasi singolare. La @fig:itp-vandermonde mostra il suo numero di condizionamento $\kappa_2(V)$, che cresce geometricamente con $n$.

::: figure fig:itp-vandermonde {fig=c1-itp-vandermonde width=0.9}
Il numero di condizionamento $\kappa_2(V)$ della matrice di Vandermonde in funzione di $n$, in scala logaritmica, per $n + 1$ nodi equispaziati di $[0, 1]$, di $[-1, 1]$ (linea tratteggiata) e per i punti di Chebyshev della @sec:itp-runge (in colore). Ogni curva cresce geometricamente. La curva di $[0, 1]$ supera $10^{14}$ a $n = 17$.
:::

Per A1, un metodo stabile all'indietro per risolvere $V \mathbf{a} = \mathbf{f}$ perde circa $\log_{10} \kappa_2(V)$ cifre in $\mathbf{a}$. Con $u = 2^{-53}$ (Capitolo 1) e 20 nodi equispaziati in $[0, 1]$, non resta nulla. L'interpolazione in sé non è mal condizionata: la @sec:itp-runge mostra che su buoni punti i valori di $p$ cambiano poco se i dati cambiano poco. La colpa è della base scelta.

::: pitfall pit:itp-monomial
Non calcolare un polinomio interpolatore risolvendo il sistema di Vandermonde e poi valutando $\sum a_j x^{j}$. Usa la formula baricentrica o la forma di Newton delle due sezioni successive.
:::

::: check chk:itp-problem
1. Calcola $\det V$ per i nodi $0, 1, 3$.
2. Scrivi $\ell_1$ per i nodi $0, 1, 3$, e verifica che $\ell_1(0) = \ell_1(3) = 0$.
3. Perché il polinomio interpolatore di grado al più $n$ per $n + 1$ punti del grafico di un polinomio $q \in \mathcal{P}_n$ è uguale a $q$?
:::
