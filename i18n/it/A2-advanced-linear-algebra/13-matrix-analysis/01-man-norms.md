---
title: Norme di matrici
source: content/A2-advanced-linear-algebra/13-matrix-analysis/01-man-norms.md
source_hash: "65b62864"
translator: agent
reviewed_by: ""
---

A1 ha misurato una matrice con la sua norma spettrale e la sua norma di Frobenius. Questa sezione colloca entrambe in un unico contesto, quello delle norme operatore, e aggiunge due norme più economiche da calcolare. N2, Capitolo 1 tratta le norme su $\mathbb{R}^n$ più in dettaglio. Qui $F$ è $\mathbb{R}$ o $\mathbb{C}$, e i vettori di $F^n$ sono colonne.

::: definition def:man-norm (Norma)
Una norma su uno spazio vettoriale $V$ su $F$ è una funzione $x \mapsto \lVert x \rVert$ da $V$ a $[0, \infty)$ tale che per ogni $x, y \in V$ e $c \in F$:

1. $\lVert x \rVert = 0$ solo per $x = 0$;
2. $\lVert c x \rVert = |c| \, \lVert x \rVert$;
3. $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$.
:::

::: lean def:man-norm
:::

Su $F^n$ usiamo tre norme:
$$ \lVert x \rVert_1 = \sum_{i=1}^n |x_i| , \qquad \lVert x \rVert_2 = \Big( \sum_{i=1}^n |x_i|^2 \Big)^{1/2} , \qquad \lVert x \rVert_\infty = \max_i |x_i| . $$ {#eq:man-p-norms}
La norma 2 è la lunghezza di A1 e del Capitolo 8. Le regole valgono subito anche per la norma 1 e per la norma del massimo, e per la norma 2 la regola 3 è la disuguaglianza triangolare del Capitolo 8. La @fig:man-unit-balls mostra le palle unitarie in $\mathbb{R}^2$.

::: figure fig:man-unit-balls {fig=a2-man-unit-balls width=0.5}
Le palle unitarie $\lVert x \rVert \le 1$ delle tre norme in $\mathbb{R}^2$: il rombo della norma 1, il disco della norma 2 e il quadrato della norma del massimo. Sono annidate perché $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1$.
:::

Le tre norme sono vicine tra loro:
$$ \lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty . $$ {#eq:man-norm-compare}
La prima disuguaglianza vale perché un termine di una somma di quadrati è al massimo la somma. La seconda vale perché $(\sum |x_i|)^2$ contiene tutti i $|x_i|^2$, e la terza perché ogni $|x_i|$ non supera il massimo. Vale anche di più: due norme qualsiasi su uno spazio di dimensione finita sono equivalenti: esistono costanti $c, C > 0$ con $c \lVert x \rVert \le \lVert x \rVert' \le C \lVert x \rVert$ per ogni $x$. N2, Capitolo 1 lo dimostra per compattezza, e noi lo usiamo senza dimostrazione. La sua conseguenza principale è che una successione di vettori converge in una norma se e solo se converge in ogni norma, cioè elemento per elemento. Lo stesso vale per le matrici, poiché le matrici $m \times n$ formano uno spazio di dimensione $mn$.

## Norme operatore

::: definition def:man-operator-norm (Norma operatore)
Sia $\lVert \cdot \rVert$ una norma su $F^n$. La norma operatore di una matrice $A$ di dimensione $n \times n$ è
$$ \lVert A \rVert = \max_{x \ne 0} \frac{\lVert A x \rVert}{\lVert x \rVert} = \max_{\lVert x \rVert = 1} \lVert A x \rVert . $$ {#eq:man-operator-norm}
Scriviamo $\lVert A \rVert_1$, $\lVert A \rVert_2$ e $\lVert A \rVert_\infty$ per le norme operatore delle tre norme dell'@eq:man-p-norms.
:::

::: lean def:man-operator-norm
:::

Il massimo esiste perché $x \mapsto \lVert Ax \rVert$ è continua e la sfera unitaria è chiusa e limitata. La norma operatore è il più grande fattore con cui $A$ dilata un vettore, e la @fig:man-operator-norm la mostra per la norma 2 e per la norma del massimo. Per la norma 2 è la norma spettrale di A1.

::: figure fig:man-operator-norm {fig=a2-man-operator-norm width=0.95}
La dilatazione di $A = \begin{bmatrix} 1.5 & 0.5 \\ 0.3 & 1 \end{bmatrix}$. (a) $A$ trasforma la circonferenza unitaria in un'ellisse, il cui raggio maggiore è $\lVert A \rVert_2 = \sigma_1 = 1.73$. (b) $A$ trasforma il quadrato unitario della norma del massimo in un parallelogramma, che arriva fino al quadrato di semilato $\lVert A \rVert_\infty = 2$ nell'angolo $A(1, 1) = (2, 1.3)$.
:::

::: proposition prop:man-operator-norm-rules (Regole della norma operatore)
Una norma operatore è una norma sulle matrici $n \times n$, e per ogni $A$, $B$ e $x$
$$ \lVert A x \rVert \le \lVert A \rVert \, \lVert x \rVert , \qquad \lVert A B \rVert \le \lVert A \rVert \, \lVert B \rVert , \qquad \lVert I \rVert = 1 . $$
:::

::: proof
Le tre regole di una norma per $\lVert A \rVert$ seguono da quelle per $\lVert A x \rVert$ prendendo il massimo. La prima disuguaglianza è la definizione. Per la seconda, $\lVert ABx \rVert \le \lVert A \rVert \, \lVert Bx \rVert \le \lVert A \rVert \, \lVert B \rVert \, \lVert x \rVert$. L'ultima regola vale perché $Ix = x$.
:::

::: lean prop:man-operator-norm-rules
:::

Una norma su matrici con $\lVert AB \rVert \le \lVert A \rVert \, \lVert B \rVert$ si dice submoltiplicativa. La norma di Frobenius lo è, ma non è una norma operatore, poiché $\lVert I \rVert_F = \sqrt n$. Le tre norme operatore dell'@eq:man-p-norms si calcolano con una formula.

::: proposition prop:man-norm-formulas (Tre norme operatore)
Per una matrice $A$ di dimensione $n \times n$,
$$ \lVert A \rVert_1 = \max_j \sum_{i=1}^n |a_{ij}| , \qquad \lVert A \rVert_\infty = \max_i \sum_{j=1}^n |a_{ij}| , \qquad \lVert A \rVert_2 = \sigma_1(A) . $$ {#eq:man-norm-formulas}
Quindi $\lVert A \rVert_1$ è la massima somma di colonna degli $|a_{ij}|$, e $\lVert A \rVert_\infty$ è la massima somma di riga.
:::

::: proof
Sia $\lVert x \rVert_\infty = 1$. Allora $|(Ax)_i| \le \sum_j |a_{ij}| \, |x_j| \le \sum_j |a_{ij}|$, quindi $\lVert A \rVert_\infty$ è al massimo la massima somma di riga. Sia la riga $i$ quella con la somma massima, e poniamo $x_j = \overline{a_{ij}} / |a_{ij}|$, oppure $x_j = 1$ quando $a_{ij} = 0$. Allora $\lVert x \rVert_\infty = 1$ e $(Ax)_i = \sum_j |a_{ij}|$, quindi il limite è raggiunto. La formula per $\lVert A \rVert_1$ è nell'@exr:man-one-norm. Per la norma 2, scriviamo $A = U \Sigma V^*$ per il @cor:spec-svd. Poiché $U$ e $V$ sono unitarie, $\lVert A x \rVert_2 = \lVert \Sigma V^* x \rVert_2$ e $\lVert V^* x \rVert_2 = \lVert x \rVert_2$, e la massima dilatazione di $\Sigma$ è $\sigma_1$, come nel @thm:norm-sigma.
:::

::: lean prop:man-norm-formulas
:::

Per la matrice della @fig:man-operator-norm le somme di colonna sono $1.8$ e $1.5$, e le somme di riga sono $2$ e $1.3$. Quindi $\lVert A \rVert_1 = 1.8$ e $\lVert A \rVert_\infty = 2$, mentre $\lVert A \rVert_2 = 1.73$ richiede il valore singolare massimo. La norma 1 e la norma del massimo richiedono una sola passata sugli elementi, e il pacchetto `examples/A2/cond` le calcola in questo modo.

::: check chk:man-norms
1. Trova $\lVert x \rVert_1$, $\lVert x \rVert_2$ e $\lVert x \rVert_\infty$ per $x = (3, -4, 0)$.
2. Trova $\lVert A \rVert_1$, $\lVert A \rVert_\infty$ e $\lVert A \rVert_F$ per $A = \begin{bmatrix} 1 & -2 \\ 3 & 4 \end{bmatrix}$.
3. Sia $A^2 = A \ne 0$. Dimostra che $\lVert A \rVert \ge 1$ in ogni norma operatore.
:::
