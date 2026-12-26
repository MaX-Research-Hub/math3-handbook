---
title: Perturbazione di sistemi lineari
source: content/A2-advanced-linear-algebra/13-matrix-analysis/03-man-perturbation.md
source_hash: "47744fff"
translator: agent
reviewed_by: ""
---

Un computer memorizza $A$ e $b$ con errori relativi vicini a $10^{-16}$ e arrotonda a ogni passo. Quindi la soluzione calcolata di $Ax = b$ è, nel migliore dei casi, la soluzione esatta di un sistema vicino. Questa sezione risponde a due domande. Quanto dista la soluzione di un sistema vicino da $x$? E quanto è vicino il sistema che un dato $y$ risolve esattamente? A1 ha limitato l'effetto di una variazione di $b$ soltanto, nell'@eq:condition-bound. Qui cambia anche $A$, e la norma può essere qualsiasi norma operatore.

Per una $A$ invertibile e una norma operatore, il numero di condizionamento è $\kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert$. Per la norma 2 è $\sigma_1 / \sigma_n$, il numero della @def:condition-number, e scriviamo $\kappa_1$, $\kappa_2$ e $\kappa_\infty$ quando la norma conta. Si ha sempre $\kappa(A) \ge 1$, poiché $1 = \lVert I \rVert \le \lVert A \rVert \, \lVert A^{-1} \rVert$.

::: lemma lem:man-near-invertible (Matrici vicine a una matrice invertibile)
Sia $A$ invertibile e $\lVert A^{-1} \rVert \, \lVert E \rVert < 1$ in una norma operatore. Allora $A + E$ è invertibile e
$$ \lVert (A + E)^{-1} \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} . $$
:::

::: proof
Scriviamo $A + E = A (I + A^{-1} E)$. Poiché $\lVert -A^{-1} E \rVert \le \lVert A^{-1} \rVert \, \lVert E \rVert < 1$, la @prop:man-neumann mostra che $I + A^{-1} E$ è invertibile, con inversa di norma al massimo $1 / (1 - \lVert A^{-1} \rVert \, \lVert E \rVert)$. Allora $(A + E)^{-1} = (I + A^{-1} E)^{-1} A^{-1}$.
:::

::: lean lem:man-near-invertible
:::

Quindi ogni matrice $A + E$ con $\lVert E \rVert / \lVert A \rVert < 1 / \kappa(A)$ è invertibile: $1 / \kappa(A)$ è un limite inferiore per la distanza relativa da $A$ alle matrici singolari. Per la norma 2 è esattamente la distanza, come ha trovato A1 con il teorema di Eckart e Young.

::: theorem thm:man-perturbation (Perturbazione di un sistema lineare) {lean="none: the proof needs the Neumann series bound for the inverse of A plus E in an operator norm, and it is long"}
Sia $A$ invertibile, $Ax = b$ con $b \ne 0$, e $(A + E) y = b + e$, in una norma operatore con $\kappa(A) \lVert E \rVert / \lVert A \rVert < 1$. Allora
$$ \frac{\lVert y - x \rVert}{\lVert x \rVert} \le \frac{\kappa(A)}{1 - \kappa(A) \lVert E \rVert / \lVert A \rVert} \left( \frac{\lVert E \rVert}{\lVert A \rVert} + \frac{\lVert e \rVert}{\lVert b \rVert} \right) . $$ {#eq:man-perturbation}
:::

::: proof
Sottraiamo $Ax = b$ da $(A + E) y = b + e$ per ottenere $(A + E)(y - x) = e - E x$. Per il @lem:man-near-invertible,
$$ \lVert y - x \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} \left( \lVert e \rVert + \lVert E \rVert \, \lVert x \rVert \right) . $$
Dividiamo per $\lVert x \rVert$ e usiamo $\lVert b \rVert \le \lVert A \rVert \, \lVert x \rVert$ nella forma $\lVert e \rVert / \lVert x \rVert \le \lVert A \rVert \, \lVert e \rVert / \lVert b \rVert$. Scriviamo poi $\lVert A^{-1} \rVert = \kappa(A) / \lVert A \rVert$.
:::

Quando le variazioni relative dei dati sono piccole, il fattore davanti è vicino a $\kappa(A)$. Quindi l'errore relativo della soluzione è al massimo circa $\kappa(A)$ volte l'errore relativo dei dati. La @fig:man-perturbed-solutions mostra questa maggiorazione all'opera. La direzione in cui si disperdono le soluzioni è quella in cui $A$ comprime di più.

::: figure fig:man-perturbed-solutions {fig=a2-man-perturbed-solutions width=0.95}
Le soluzioni $y$ di $(A + E) y = b$ per 400 matrici $E$ casuali con $\lVert E \rVert_2 = 0.01$, con $b = A(1, 1)$, così che $x = (1, 1)$. (a) $A = \begin{bmatrix} 1 & 0.2 \\ 0.2 & 1 \end{bmatrix}$ con $\kappa_2 = 1.5$: una piccola nuvola rotonda. (b) $A = \begin{bmatrix} 1 & 0.9 \\ 0.9 & 1 \end{bmatrix}$ con $\kappa_2 = 19$: una nuvola sottile lungo $(1, -1)$, circa otto volte più lunga. Ogni $y$ soddisfa l'@eq:man-perturbation.
:::

## Il residuo e l'errore all'indietro

Sia $y$ una soluzione calcolata. L'errore $y - x$ è sconosciuto, ma il residuo $r = b - Ay$ della @def:residual costa un solo prodotto. Poiché $A(x - y) = r$, si ottiene $\lVert x - y \rVert \le \lVert A^{-1} \rVert \, \lVert r \rVert$, e con $\lVert b \rVert \le \lVert A \rVert \, \lVert x \rVert$,
$$ \frac{\lVert y - x \rVert}{\lVert x \rVert} \le \kappa(A) \frac{\lVert r \rVert}{\lVert b \rVert} . $$ {#eq:man-residual-bound}
Un residuo piccolo non significa un errore piccolo quando $\kappa(A)$ è grande. Il residuo misura qualcos'altro, l'errore all'indietro.

::: proposition prop:man-backward-error (Errore all'indietro di una soluzione) {lean="none: this library has not stated it yet: the proof is a computation with the rank one matrix r times y star"}
Sia $y \ne 0$ e $r = b - Ay$. La matrice $E = r y^* / \lVert y \rVert_2^2$ soddisfa $(A + E) y = b$ e ha $\lVert E \rVert_2 = \lVert r \rVert_2 / \lVert y \rVert_2$, e ogni $E'$ con $(A + E') y = b$ ha $\lVert E' \rVert_2 \ge \lVert r \rVert_2 / \lVert y \rVert_2$.
:::

::: proof
$E y = r \, (y^* y) / \lVert y \rVert_2^2 = r$, quindi $(A + E) y = Ay + r = b$. Per un versore $z$, $\lVert E z \rVert_2 = |y^* z| \, \lVert r \rVert_2 / \lVert y \rVert_2^2$, che è massimo per $z = y / \lVert y \rVert_2$ per la disuguaglianza di Cauchy-Schwarz. Se $(A + E') y = b$, allora $E' y = r$ e $\lVert r \rVert_2 \le \lVert E' \rVert_2 \, \lVert y \rVert_2$.
:::

Quindi $y$ risolve esattamente un sistema la cui matrice differisce da $A$ della quantità relativa $\lVert r \rVert_2 / (\lVert A \rVert_2 \lVert y \rVert_2)$. Un metodo che rende sempre questa quantità dell'ordine dell'unità di arrotondamento $u = 2^{-53} \approx 1.1 \times 10^{-16}$ è buono quanto i dati permettono. Il Capitolo 14 chiama un metodo di questo tipo stabile all'indietro. Per il @thm:man-perturbation il suo errore è allora circa $\kappa(A) u$, e la @fig:man-error-bound lo mostra per l'eliminazione di Gauss con pivoting parziale.

::: figure fig:man-error-bound {fig=a2-man-error-bound width=0.95}
Eliminazione di Gauss con pivoting parziale in `float64` su 41 matrici di ordine 12 con $\kappa_2$ da 1 a $10^{12}$. Il residuo relativo (cerchi) resta vicino a $u$ per ogni matrice. L'errore relativo (punti) cresce con $\kappa_2$ lungo la retta $u \kappa_2$ (tratteggiata), e soddisfa l'@eq:man-residual-bound.
:::

## Stima del numero di condizionamento

Le maggiorazioni richiedono $\kappa(A)$, e $\lVert A^{-1} \rVert$ sembra richiedere $A^{-1}$, il che costa più della soluzione stessa. W. Hager ha trovato un modo per aggirare il problema per la norma 1 [@hager1984]. La funzione $x \mapsto \lVert A^{-1} x \rVert_1$ è convessa, e il suo valore massimo sulla palla $\lVert x \rVert_1 \le 1$ è $\lVert A^{-1} \rVert_1$, raggiunto in un vertice $e_j$ per l'@eq:man-norm-formulas. Il metodo di Hager sale da un vertice all'altro risolvendo sistemi con $A$ e $A^{\mathsf T}$. Una volta noti i fattori LU di A1, ogni passo costa circa $n^2$ operazioni, e pochi passi bastano. La funzione `Cond1Estimate` di `examples/A2/cond` fa questo. Sulle matrici di Hilbert $H_2, \dots, H_{10}$ di A1 trova il $\kappa_1$ esatto, da 27 fino a $3.5 \times 10^{13}$. Su 200 matrici casuali è stato esatto 177 volte e mai sotto $0.58$ volte il valore vero. Questo basta per contare le cifre perse.

::: check chk:man-perturbation
1. Trova $\kappa_\infty(A)$ per $A = \begin{bmatrix} 1 & 1 \\ 1 & 1.01 \end{bmatrix}$.
2. Un sistema con $\kappa(A) = 10^8$ ha una soluzione calcolata con $\lVert r \rVert / \lVert b \rVert = 10^{-15}$. Limita l'errore relativo.
3. Sia $A = I$ e $b = (1, 1)$. Trova la $E$ di norma 2 minima con $(A + E) y = b$ per $y = (1, 0)$.
:::
