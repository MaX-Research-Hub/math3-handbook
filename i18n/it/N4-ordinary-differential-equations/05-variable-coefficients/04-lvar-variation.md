---
title: Variazione delle costanti
source: content/N4-ordinary-differential-equations/05-variable-coefficients/04-lvar-variation.md
source_hash: "7bdf8284"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 abbiamo risolto $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ con matrice costante con la formula di variazione delle costanti (@thm:lsys-variation-constants). Quella dimostrazione usava $e^{tA}$, ma solo attraverso il fatto che è una matrice fondamentale. Con la matrice principale al posto dell'esponenziale, la stessa idea funziona anche per una matrice variabile.

## La formula generale

::: theorem thm:lvar-variation (Variazione delle costanti)
Sia $\Phi$ la matrice principale dell'@eq:lvar-homogeneous. La soluzione dell'@eq:lvar-system con $\mathbf{x}(t_0) = \boldsymbol{\xi}$ è
$$ \mathbf{x}(t) = \Phi(t, t_0) \boldsymbol{\xi} + \int_{t_0}^t \Phi(t, s) \mathbf{b}(s) \, ds , \qquad t \in J . $$ {#eq:lvar-variation}
:::

::: proof
Sia $X$ una matrice fondamentale e cerchiamo una soluzione della forma $\mathbf{x}(t) = X(t) \mathbf{c}(t)$ con $\mathbf{c}$ derivabile. La regola del prodotto dà
$$ \mathbf{x}' = X' \mathbf{c} + X \mathbf{c}' = A(t) \mathbf{x} + X(t) \mathbf{c}'(t) , $$
quindi $\mathbf{x}$ risolve l'@eq:lvar-system esattamente quando $X(t) \mathbf{c}'(t) = \mathbf{b}(t)$, cioè $\mathbf{c}' = X^{-1} \mathbf{b}$. La condizione $\mathbf{x}(t_0) = \boldsymbol{\xi}$ significa $\mathbf{c}(t_0) = X(t_0)^{-1} \boldsymbol{\xi}$. La funzione $X^{-1}\mathbf{b}$ è continua, poiché gli elementi di $X^{-1}$ sono quozienti di polinomi negli elementi di $X$ per $\det X \ne 0$. Dunque
$$ \mathbf{c}(t) = X(t_0)^{-1} \boldsymbol{\xi} + \int_{t_0}^t X(s)^{-1} \mathbf{b}(s) \, ds , $$
e $\mathbf{x}(t) = X(t) X(t_0)^{-1} \boldsymbol{\xi} + \int_{t_0}^t X(t) X(s)^{-1} \mathbf{b}(s) \, ds$ è una soluzione con $\mathbf{x}(t_0) = \boldsymbol{\xi}$. Per la @prop:lvar-principal si ha $X(t) X(s)^{-1} = \Phi(t, s)$, da cui l'@eq:lvar-variation. Per il @thm:lvar-global è l'unica soluzione.
:::

La formula ha due parti. La prima, $\Phi(t, t_0) \boldsymbol{\xi}$, è la soluzione del sistema omogeneo con la stessa condizione iniziale. La seconda è la soluzione con condizione iniziale $\mathbf{0}$, ed è lineare in $\mathbf{b}$. Quindi le soluzioni dell'@eq:lvar-system sono le soluzioni del sistema omogeneo più una soluzione particolare, come per le equazioni lineari di ogni tipo.

L'integrale ha una lettura fisica. Su un intervallo di tempo breve $[s, s + \Delta s]$ la forza $\mathbf{b}$ aggiunge circa $\mathbf{b}(s) \Delta s$ allo stato, come un impulso. Poi il sistema omogeneo trasporta questo incremento in $\Phi(t, s) \mathbf{b}(s) \Delta s$ al tempo $t$. La soluzione è la somma delle risposte a tutti questi impulsi. La @fig:lvar-variation mostra questa somma per $y'' + y = 1$.

::: figure fig:lvar-variation {fig=n4-lvar-variation width=0.75}
La forza $g = 1$ di $y'' + y = g$ su $[0, 3]$, spezzata in sei impulsi di intensità $0.5$ ai tempi $s = 0.25, 0.75, \dots, 2.75$. Ciascuna curva sottile è la risposta $0.5 \sin(t - s)$ per $t \ge s$, che è $G(t, s)$ volte l'impulso. La loro somma (tratteggiata) è vicina alla soluzione $1 - \cos t$ con $y(0) = y'(0) = 0$ (continua). In $t = 3$ la somma vale $2.011$ e la soluzione $1.990$.
:::

## Equazioni del secondo ordine

Per l'equazione
$$ y'' + p(t) y' + q(t) y = g(t) $$ {#eq:lvar-second-forced}
con $p$, $q$, $g$ continue su $J$, siano $y_1$, $y_2$ un sistema fondamentale dell'equazione omogenea, con wronskiano $W = y_1 y_2' - y_1' y_2$. La matrice fondamentale del sistema associato e la sua inversa sono
$$ X = \begin{bmatrix} y_1 & y_2 \\ y_1' & y_2' \end{bmatrix} , \qquad X^{-1} = \frac{1}{W} \begin{bmatrix} y_2' & -y_2 \\ -y_1' & y_1 \end{bmatrix} , $$
e con $\mathbf{b} = (0, g)$ l'equazione $\mathbf{c}' = X^{-1}\mathbf{b}$ diventa
$$ c_1' = -\frac{y_2 \, g}{W} , \qquad c_2' = \frac{y_1 \, g}{W} . $$ {#eq:lvar-c-prime}
La prima coordinata di $\mathbf{x} = X\mathbf{c}$ è $y = c_1 y_1 + c_2 y_2$: sostituiamo le costanti della soluzione generale $c_1 y_1 + c_2 y_2$ con funzioni, il che spiega il nome. Con $\mathbf{c}(t_0) = \mathbf{0}$ otteniamo la soluzione con $y(t_0) = y'(t_0) = 0$:
$$ y_p(t) = \int_{t_0}^t G(t, s) \, g(s) \, ds , \qquad G(t, s) = \frac{y_1(s) y_2(t) - y_1(t) y_2(s)}{W(s)} . $$ {#eq:lvar-green}
Per $s$ fisso, la funzione $t \mapsto G(t, s)$ risolve l'equazione omogenea, con $G(s, s) = 0$ e $\partial_t G(s, s) = 1$. È la risposta a un impulso unitario al tempo $s$. Non dipende dalla scelta di $y_1$, $y_2$, poiché è il primo elemento di $\Phi(t, s)\mathbf{e}_2$. Per $y'' + y = g$ con $y_1 = \cos$, $y_2 = \sin$ e $W = 1$ si ha $G(t, s) = \sin(t - s)$, il nucleo della @fig:lvar-variation.

::: example ex:lvar-variation-euler (Un'equazione forzata a coefficienti variabili)
Su $J = (0, \infty)$ consideriamo
$$ y'' - \frac{2}{t} y' + \frac{2}{t^2} y = t . $$
Le funzioni $y_1 = t$ e $y_2 = t^2$ risolvono l'equazione omogenea: per $t^2$ si ottiene $2 - 4 + 2 = 0$. Il loro wronskiano è $t \cdot 2t - 1 \cdot t^2 = t^2$, in accordo con la formula di Abel, poiché $\exp(-\int -2/t) = t^2$. Dunque
$$ G(t, s) = \frac{s t^2 - t s^2}{s^2} = \frac{t^2}{s} - t , $$
e la soluzione con $y(1) = y'(1) = 0$ è
$$ y(t) = \int_1^t \Big( \frac{t^2}{s} - t \Big) s \, ds = t^2 (t - 1) - \frac{t (t^2 - 1)}{2} = \frac{t^3}{2} - t^2 + \frac{t}{2} . $$
Una verifica: $y'' - \frac2t y' + \frac{2}{t^2} y = (3t - 2) - (3t - 4 + \frac1t) + (t - 2 + \frac1t) = t$.
:::

Per un'equazione di ordine $n$ lo stesso calcolo funziona con l'ultima colonna dell'inversa della matrice nell'@eq:lvar-wronskian-scalar. Per la regola di Cramer i suoi elementi sono quozienti: wronskiani di $n - 1$ delle funzioni divisi per $W$.

::: check chk:lvar-variation
1. Usa l'@eq:lvar-green per risolvere $y'' = g(t)$ con $y(0) = y'(0) = 0$ e confronta con una doppia integrazione.
2. Dimostra che $G(t, s)$ nell'@eq:lvar-green non cambia se si sostituiscono $y_1$, $y_2$ con $y_1 + y_2$, $y_2$.
3. Trova la soluzione di $y'' - y = g$ con $y(0) = y'(0) = 0$ come integrale.
:::
