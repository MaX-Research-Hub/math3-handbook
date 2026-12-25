---
title: L'equazione variazionale
source: content/N4-ordinary-differential-equations/04-dependence/03-dep-variational.md
source_hash: "42ca3ee2"
translator: agent
reviewed_by: ""
---

La continuità dice che una piccola variazione del dato iniziale produce una piccola variazione della soluzione. La domanda successiva è quanto è grande questa variazione, al primo ordine. Se la soluzione $\mathbf{x}(t; \boldsymbol{\xi})$ è derivabile rispetto a $\boldsymbol{\xi}$, allora $\mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h}) \approx \mathbf{x}(t; \boldsymbol{\xi}) + X(t) \mathbf{h}$ con la matrice jacobiana $X(t) = D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$. Questa sezione trova un'equazione per $X(t)$. La sezione successiva dimostra che la derivata esiste.

## Un calcolo formale

Sia $\mathbf{f}$ continua su $U$, e supponiamo che la sua matrice jacobiana $D_{\mathbf{x}} \mathbf{f}$ nella variabile $\mathbf{x}$ esista e sia continua su $U$. Supponiamo per un momento che la soluzione $\mathbf{x}(t; \boldsymbol{\xi})$ con $\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$ sia di classe $C^2$ in $(t, \boldsymbol{\xi})$. Deriviamo l'equazione
$$ \frac{\partial}{\partial t} \mathbf{x}(t; \boldsymbol{\xi}) = \mathbf{f}\big(t, \mathbf{x}(t; \boldsymbol{\xi})\big) $$
rispetto a $\boldsymbol{\xi}$. Per la regola della catena (@thm:chain-rule-rn) il membro di destra dà $D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi})) \, D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$. Nel membro di sinistra le due derivate commutano, come per ogni funzione di classe $C^2$. La condizione iniziale $\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$ dà $D_{\boldsymbol{\xi}} \mathbf{x}(t_0; \boldsymbol{\xi}) = I$. Quindi $X(t) = D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$ risolve un sistema lineare con matrice e valore iniziale assegnati.

::: definition def:dep-variational (L'equazione variazionale)
Sia $D_{\mathbf{x}} \mathbf{f}$ continua su $U$, e sia $\mathbf{x}$ una soluzione di $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ su un intervallo aperto $J$ con $t_0 \in J$. Il sistema lineare
$$ X' = A(t) X , \qquad A(t) = D_{\mathbf{x}} \mathbf{f}\big(t, \mathbf{x}(t)\big) , \qquad X(t_0) = I , $$ {#eq:dep-variational}
per una matrice $n \times n$ $X(t)$, è l'**equazione variazionale** lungo $\mathbf{x}$.
:::

::: lean def:dep-variational
:::

La matrice $A(t)$ è continua su $J$, poiché lo sono $D_{\mathbf{x}} \mathbf{f}$ e $\mathbf{x}$. Il sistema @eq:dep-variational è un sistema lineare per le $n^2$ componenti di $X$, e soddisfa la condizione di crescita @eq:exu-linear-growth con $a = 0$ e $b = \lVert A(t) \rVert$. Quindi per la @prop:exu-linear-growth ha una e una sola soluzione su tutto $J$. La sua $j$-esima colonna $\mathbf{v}(t) = X(t) \mathbf{e}_j$ risolve il sistema $\mathbf{v}' = A(t) \mathbf{v}$ con $\mathbf{v}(t_0) = \mathbf{e}_j$, e $X(t) \mathbf{h}$ lo risolve con valore iniziale $\mathbf{h}$.

Il sistema $\mathbf{v}' = A(t) \mathbf{v}$ è la parte lineare dell'equazione lungo la soluzione. Se $\mathbf{y} = \mathbf{x} + \mathbf{v}$ è una seconda soluzione, allora
$$ \mathbf{v}' = \mathbf{f}(t, \mathbf{x} + \mathbf{v}) - \mathbf{f}(t, \mathbf{x}) = A(t) \mathbf{v} + \mathbf{r}(t) , $$
dove $\mathbf{r}$ è piccolo rispetto a $\mathbf{v}$ per la definizione di derivata. Trascurando $\mathbf{r}$ si ottiene l'equazione variazionale.

In un equilibrio $\mathbf{f}(\mathbf{x}^*) = \mathbf{0}$ di un sistema autonomo, la soluzione è costante, e lo è anche $A = D\mathbf{f}(\mathbf{x}^*)$. L'equazione variazionale è allora il sistema lineare $X' = AX$ del Capitolo 2, con soluzione $X(t) = e^{(t - t_0) A}$. Il Capitolo 9 confronta le soluzioni vicino a $\mathbf{x}^*$ con quelle di questo sistema lineare. Lungo una soluzione che si muove, $A(t)$ dipende da $t$, e serve la teoria del Capitolo 5 per dire qualcosa di più in generale. Negli esempi seguenti possiamo risolverla.

## Esempi

::: example ex:dep-variational-linear (Un sistema lineare)
Per $\mathbf{x}' = B \mathbf{x}$ con matrice costante $B$, si ha $A(t) = B$ lungo ogni soluzione, e $X(t) = e^{(t - t_0) B}$. Qui la soluzione è $\mathbf{x}(t; \boldsymbol{\xi}) = e^{(t - t_0) B} \boldsymbol{\xi}$, un'applicazione lineare di $\boldsymbol{\xi}$, e la sua derivata è la stessa matrice. L'approssimazione $\mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h}) \approx \mathbf{x}(t; \boldsymbol{\xi}) + X(t) \mathbf{h}$ è esatta per un sistema lineare.
:::

::: example ex:dep-variational-logistic (L'equazione logistica)
L'equazione $x' = x(1 - x)$ ha il flusso
$$ \varphi_t(\xi) = \frac{\xi e^t}{1 - \xi + \xi e^t} , $$
con derivata
$$ \frac{\partial \varphi_t}{\partial \xi}(\xi) = \frac{e^t (1 - \xi + \xi e^t) - \xi e^t (e^t - 1)}{(1 - \xi + \xi e^t)^2} = \frac{e^t}{(1 - \xi + \xi e^t)^2} . $$
L'equazione variazionale è $X' = (1 - 2x(t)) X$, $X(0) = 1$, con soluzione $X(t) = \exp \int_0^t (1 - 2x(s)) \, ds$. Per $\xi = \tfrac12$ la soluzione è $x(t) = e^t/(1 + e^t)$, e $\int_0^t (1 - 2x) = t - 2 \log(1 + e^t) + 2 \log 2$. Quindi $X(t) = 4 e^t / (1 + e^t)^2$, che è la formula precedente valutata in $\xi = \tfrac12$.

Per $t$ grande, $X(t) \approx 4 e^{-t}$. Due soluzioni che partono vicino a $\tfrac12$ si avvicinano alla velocità $e^{-t}$, poiché entrambe tendono all'equilibrio $1$, dove $f'(1) = -1$. All'equilibrio $0$ l'equazione variazionale è $X' = X$, e $X(t) = e^t$: le soluzioni vicine si allontanano.
:::

::: example ex:dep-variational-velocity (La velocità risolve l'equazione variazionale)
Sia $\mathbf{f}$ di classe $C^1$ su $W$ e autonoma, e sia $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$. Per la regola della catena
$$ \frac{d}{dt} \mathbf{f}(\mathbf{x}(t)) = D\mathbf{f}(\mathbf{x}(t)) \, \mathbf{x}'(t) = A(t) \, \mathbf{f}(\mathbf{x}(t)) . $$
Quindi $\mathbf{v}(t) = \mathbf{f}(\mathbf{x}(t))$ risolve il sistema lineare con valore iniziale $\mathbf{f}(\boldsymbol{\xi})$, e $X(t) \mathbf{f}(\boldsymbol{\xi}) = \mathbf{f}(\varphi_t(\boldsymbol{\xi}))$. Un motivo c'è. Uno spostamento del punto di partenza lungo l'orbita, da $\boldsymbol{\xi}$ a $\varphi_s(\boldsymbol{\xi})$, sposta la soluzione lungo l'orbita dello stesso intervallo di tempo: $\varphi_t(\varphi_s(\boldsymbol{\xi})) = \varphi_{t + s}(\boldsymbol{\xi})$. La derivata in $s$ in $s = 0$ è la velocità da entrambe le parti.

Se l'orbita è periodica di periodo $T$, allora $\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$, e $X(T) \mathbf{f}(\boldsymbol{\xi}) = \mathbf{f}(\boldsymbol{\xi})$. Quindi $X(T)$ ha autovalore $1$ quando $\mathbf{f}(\boldsymbol{\xi}) \ne \mathbf{0}$. Gli altri autovalori di $X(T)$ stabiliscono se le orbite vicine tendono all'orbita periodica, e il Capitolo 11 li utilizza.
:::

::: example ex:dep-variational-pendulum (Il pendolo)
Per il pendolo @eq:exu-pendulum l'equazione variazionale è
$$ X' = \begin{bmatrix} 0 & 1 \\ -\cos x_1(t) & 0 \end{bmatrix} X . $$
Lungo l'equilibrio $(0, 0)$ è $X' = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} X$, con la rotazione $X(t) = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}$. Lungo l'equilibrio $(\pi, 0)$ è $X' = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} X$, con $X(t) = \begin{bmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{bmatrix}$, che cresce come $e^t$. Vicino all'equilibrio inferiore gli errori piccoli restano piccoli, mentre vicino a quello superiore crescono.

Lungo la soluzione con $\mathbf{x}(0) = (1, 0)$ non esiste una formula, ma un calcolatore risolve l'equazione variazionale insieme al pendolo, come un sistema di $2 + 4 = 6$ equazioni. Il metodo di Runge-Kutta classico con $3000$ passi dà in $t = 1.5$
$$ \varphi_{1.5}(1, 0) \approx (0.167, -0.944) , \qquad X(1.5) \approx \begin{bmatrix} 0.362 & 1.122 \\ -0.828 & 0.197 \end{bmatrix} . $$
Il determinante di $X(1.5)$ è $1$ a tutte le cifre mostrate. La @sec:dep-liouville spiega il perché.
:::

La @fig:dep-variational mostra che cosa significa la matrice $X(1.5)$. Un quadrato di valori iniziali attorno a $(1, 0)$ viene trasportato dal flusso in una regione curva. L'applicazione $\mathbf{p} \mapsto \varphi_{1.5}(1, 0) + X(1.5)(\mathbf{p} - (1, 0))$ la trasforma in un parallelogramma che quasi copre la regione curva. Le due immagini differiscono al massimo di circa $0.11$ sul bordo, per un quadrato di lato $0.6$. Per un quadrato di metà dimensione la differenza cala di un fattore circa $4$, poiché l'errore di un'approssimazione lineare è del secondo ordine.

::: figure fig:dep-variational {fig=n4-dep-variational width=0.6}
Il flusso del pendolo al tempo $1.5$. Il quadrato grigio $Q$ di lato $0.6$ attorno a $(1, 0)$ viene trasportato nella regione blu $\varphi_{1.5}(Q)$, lungo l'orbita del centro (curva sottile). Il parallelogramma tratteggiato è l'immagine di $Q$ tramite l'approssimazione lineare data dall'equazione variazionale. Le due immagini differiscono al massimo di circa $0.11$, ed entrambe hanno area $0.36$, quella del quadrato.
:::

## Come calcolarla

L'equazione variazionale ha bisogno della soluzione $\mathbf{x}(t)$ nella sua matrice $A(t)$. Un programma risolve quindi le due insieme, come un unico sistema in $(\mathbf{x}, X)$ con $n + n^2$ incognite:
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) , \qquad X' = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) X , \qquad \mathbf{x}(t_0) = \boldsymbol{\xi} , \quad X(t_0) = I . $$
Il programma per la @fig:dep-variational fa questo e verifica il risultato con i rapporti incrementali $\big( \varphi_t(\boldsymbol{\xi} + \varepsilon \mathbf{e}_j) - \varphi_t(\boldsymbol{\xi} - \varepsilon \mathbf{e}_j) \big) / (2\varepsilon)$ con $\varepsilon = 10^{-6}$. I due valori concordano a meno di $10^{-5}$. L'equazione variazionale dà l'intera matrice con una sola esecuzione, senza l'errore di un rapporto incrementale.

Per una singola direzione $\mathbf{h}$, basta risolvere $\mathbf{v}' = A(t) \mathbf{v}$ con $\mathbf{v}(t_0) = \mathbf{h}$, un sistema con $2n$ incognite in tutto. Questo dà la derivata della soluzione nella direzione $\mathbf{h}$.

::: check chk:dep-variational
1. Scrivi l'equazione variazionale di $x' = x^2$ lungo la soluzione $x(t) = 1/(1 - t)$, e risolvala.
2. Sia $\mathbf{f}(\mathbf{x}^*) = \mathbf{0}$. Qual è la soluzione dell'equazione variazionale lungo la soluzione costante $\mathbf{x}^*$?
3. Perché l'equazione variazionale è lineare, anche quando il sistema non lo è?
:::
