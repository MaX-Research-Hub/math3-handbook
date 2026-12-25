---
title: Il wronskiano e la formula di Abel
source: content/N4-ordinary-differential-equations/05-variable-coefficients/03-lvar-wronskian.md
source_hash: "720ebd0c"
translator: agent
reviewed_by: ""
---

Per il @thm:lvar-dimension, $n$ soluzioni formano un sistema fondamentale esattamente quando i loro valori in un punto sono indipendenti, e questo si controlla con un determinante. La formula di Abel dice come questo determinante varia nel tempo. Non serve conoscere le soluzioni, basta la traccia di $A$.

## Il wronskiano

::: definition def:lvar-wronskian (wronskiano)
Il **wronskiano** di $n$ funzioni $\mathbf{x}_1, \dots, \mathbf{x}_n \colon J \to \mathbb{R}^n$ è la funzione
$$ W(t) = \det \big[ \mathbf{x}_1(t) \; \cdots \; \mathbf{x}_n(t) \big] . $$
Il wronskiano di $n$ funzioni $y_1, \dots, y_n \colon J \to \mathbb{R}$ di classe $C^{n-1}$ è
$$ W(y_1, \dots, y_n)(t) = \det \begin{bmatrix} y_1(t) & \cdots & y_n(t) \\ y_1'(t) & \cdots & y_n'(t) \\ \vdots & & \vdots \\ y_1^{(n-1)}(t) & \cdots & y_n^{(n-1)}(t) \end{bmatrix} . $$ {#eq:lvar-wronskian-scalar}
:::

::: lean def:lvar-wronskian
:::

La seconda forma è la prima applicata ai vettori $(y_k, y_k', \dots, y_k^{(n-1)})$, che sono gli stati del sistema associato. Per due funzioni, $W(y_1, y_2) = y_1 y_2' - y_1' y_2$. Per $n$ vettori in $\mathbb{R}^n$ il determinante è il volume orientato del parallelepipedo che i vettori generano, quindi $W(t)$ è il volume orientato del parallelepipedo generato dai vettori soluzione al tempo $t$.

## La formula di Abel

::: theorem thm:lvar-abel (Formula di Abel)
Sia $X$ una soluzione di $X' = A(t) X$ su $J$, e sia $W = \det X$. Per $s, t \in J$,
$$ W(t) = W(s) \exp \int_s^t \operatorname{tr} A(r) \, dr . $$ {#eq:lvar-abel}
Per $n$ soluzioni $y_1, \dots, y_n$ dell'@eq:lvar-order-n con $g = 0$,
$$ W(y_1, \dots, y_n)(t) = W(y_1, \dots, y_n)(s) \exp \Big( -\int_s^t p_{n-1}(r) \, dr \Big) . $$ {#eq:lvar-abel-order-n}
:::

::: proof
La prima affermazione è il @lem:dep-det del Capitolo 4, che deriva il determinante riga per riga. Per la seconda, i vettori $(y_k, \dots, y_k^{(n-1)})$ risolvono il sistema associato. La matrice compagna ha elementi $1$ sopra la diagonale e ultima riga $(-p_0, \dots, -p_{n-1})$, quindi il suo unico elemento diagonale non nullo è $-p_{n-1}$ e la sua traccia è $-p_{n-1}$.
:::

::: lean thm:lvar-abel
:::

Per un'equazione del secondo ordine $y'' + p(t) y' + q(t) y = 0$ la formula diventa
$$ y_1 y_2' - y_1' y_2 = C \exp\Big( -\int p \Big) , $$ {#eq:lvar-abel-two}
ed è questa la forma in cui Abel la trovò (@exr:lvar-abel-direct). Il coefficiente $q$ non compare. In particolare, se $p = 0$, come per $y'' + q(t) y = 0$, allora il wronskiano di due soluzioni è costante.

::: proposition prop:lvar-wronskian-zero (Un wronskiano di soluzioni non ha zeri, oppure è identicamente nullo)
Siano $\mathbf{x}_1, \dots, \mathbf{x}_n$ soluzioni dell'@eq:lvar-homogeneous su $J$ con wronskiano $W$. Vale $W(t) = 0$ per ogni $t \in J$, oppure $W(t) \ne 0$ per ogni $t \in J$. Il secondo caso vale esattamente quando $\mathbf{x}_1, \dots, \mathbf{x}_n$ è un sistema fondamentale. Lo stesso vale per $n$ soluzioni di un'equazione omogenea di ordine $n$.
:::

::: proof
L'esponenziale nell'@eq:lvar-abel non ha zeri, quindi $W(t) = 0$ per un certo $t$ implica $W = 0$ ovunque. Per il @thm:lvar-dimension le soluzioni sono una base esattamente quando i loro valori in un punto formano una base di $\mathbb{R}^n$, cioè quando lì $W$ non si annulla. Per un'equazione di ordine $n$ applichiamo questo al sistema associato.
:::

::: lean prop:lvar-wronskian-zero
:::

::: example ex:lvar-airy-wronskian (Il wronskiano delle funzioni di Airy)
L'equazione di Airy $y'' - ty = 0$ ha $p_1 = 0$, quindi $W(\mathrm{Ai}, \mathrm{Bi})$ è costante. In $t = 0$ vale
$$ \mathrm{Ai}(0) \, \mathrm{Bi}'(0) - \mathrm{Ai}'(0) \, \mathrm{Bi}(0) = 0.35503 \cdot 0.44829 + 0.25882 \cdot 0.61493 = 0.31831 , $$
cioè $1/\pi$ con cinque cifre. Il Capitolo 6 dimostra che $W(\mathrm{Ai}, \mathrm{Bi}) = 1/\pi$ a partire dai valori esatti. Questo è il determinante del sistema per $c_1, c_2$ nella @sec:lvar-solution-space. Per $t > 0$ grande l'identità dice che $\mathrm{Bi}$ deve crescere alla stessa velocità con cui $\mathrm{Ai}$ decade, poiché $\mathrm{Ai}\,\mathrm{Bi}' - \mathrm{Ai}'\,\mathrm{Bi}$ resta uguale a $1/\pi$.
:::

La @fig:lvar-wronskian mostra il significato della formula per $y'' + \frac{t}{4} y' + y = 0$. Qui $p = t/4$, quindi $W(t) = W(0) e^{-t^2/8}$. Il parallelogramma generato dai due vettori soluzione ruota e cambia forma, e la sua area si riduce esattamente di questo fattore.

::: figure fig:lvar-wronskian {fig=n4-lvar-wronskian width=0.95}
Le soluzioni $y_1$, $y_2$ di $y'' + \frac{t}{4} y' + y = 0$ con $(y_1, y_1')(0) = (1, 0)$ e $(y_2, y_2')(0) = (0, 1)$. Ogni pannello mostra i vettori $(y_1, y_1')$ e $(y_2, y_2')$ nel piano $(y, y')$ e il parallelogramma che generano, per $t = 0$, $1.5$ e $3$. Le aree sono $1$, $0.755$ e $0.325$, i valori di $e^{-t^2/8}$, come prevede la formula di Abel.
:::

## Funzioni che non sono soluzioni

Per funzioni arbitrarie resta solo una direzione. Se $W(y_1, \dots, y_n)(t_0) \ne 0$ in un punto, allora le funzioni sono indipendenti. Una relazione $\sum c_k y_k = 0$ su $J$ può essere derivata $n - 1$ volte. Questo dà un sistema lineare nelle $c_k$ con la matrice dell'@eq:lvar-wronskian-scalar in $t_0$, quindi tutte le $c_k = 0$. Il viceversa non vale.

::: example ex:lvar-wronskian-counter (Funzioni indipendenti con wronskiano nullo)
Siano $y_1(t) = t^3$ e $y_2(t) = t^2 |t|$ su $\mathbb{R}$. Entrambe sono di classe $C^2$, con $y_2' = 3t|t|$ e $y_2'' = 6|t|$. Il loro wronskiano è
$$ t^3 \cdot 3t|t| - 3t^2 \cdot t^2 |t| = 0 \qquad \text{for all } t . $$
Tuttavia sono indipendenti su $\mathbb{R}$: $y_2 = y_1$ per $t > 0$ e $y_2 = -y_1$ per $t < 0$, quindi nessuna costante $c$ dà $y_2 = c y_1$. Per la @prop:lvar-wronskian-zero non possono essere due soluzioni di un'equazione $y'' + p y' + q y = 0$ con $p$ e $q$ continue su $\mathbb{R}$.
:::

::: check chk:lvar-wronskian
1. Calcola $W(1, t, t^2)$.
2. Due soluzioni di $y'' + \frac{1}{t} y' + q(t) y = 0$ su $(0, \infty)$ hanno $W(1) = 2$. Trova $W(t)$.
3. Possono $\sin t$ e $t \sin t$ essere soluzioni di un'unica equazione $y'' + p(t) y' + q(t) y = 0$ su $\mathbb{R}$ con $p$ e $q$ continue?
:::
