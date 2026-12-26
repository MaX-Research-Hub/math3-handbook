---
title: Il teorema di Green per un rettangolo
source: content/N2-multivariable-calculus/13-green/01-green-rectangle.md
source_hash: "67d7a582"
translator: agent
reviewed_by: ""
---

In questo capitolo un campo vettoriale nel piano è un'applicazione $\mathbf{F} = (P, Q)$ da un insieme aperto $U \subseteq \mathbb{R}^2$ a $\mathbb{R}^2$. Se $\boldsymbol{\gamma}(t) = (x(t), y(t))$ per $a \le t \le b$ è una curva di classe $C^1$ a tratti in $U$ e $\mathbf{F}$ è continuo, allora
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} P \, dx + Q \, dy = \int_a^b \big( P(\boldsymbol{\gamma}(t)) \, x'(t) + Q(\boldsymbol{\gamma}(t)) \, y'(t) \big) \, dt . $$ {#eq:green-line-integral}
Per il @thm:line-integral-reparametrization questo numero non cambia con una riparametrizzazione che conserva il verso, e cambia segno quando percorriamo la curva all'indietro. Una curva formata da più pezzi ha come integrale la somma degli integrali sui singoli pezzi. Scriviamo anche $\int_{\boldsymbol{\gamma}} P \, dx$ per l'integrale con $Q = 0$, e $\int_{\boldsymbol{\gamma}} Q \, dy$ per l'integrale con $P = 0$.

## Orientazione del bordo

::: definition def:positively-oriented-boundary (Bordo orientato positivamente)
Sia $D \subseteq \mathbb{R}^2$ un insieme chiuso e limitato il cui bordo è l'unione di un numero finito di curve chiuse di classe $C^1$ a tratti che non si intersecano. Un verso su ciascuna di queste curve è un **bordo orientato positivamente** di $D$ se $D$ si trova alla sinistra di ogni curva. Cioè, in ogni punto $\mathbf{p}$ di una curva in cui la velocità $\mathbf{v}$ esiste e non è $\mathbf{0}$, i punti $\mathbf{p} + s(-v_2, v_1)$ appartengono a $D$ per ogni $s > 0$ sufficientemente piccolo. Scriviamo $\partial D$ per il bordo con questo verso, e $\int_{\partial D}$ per la somma degli integrali di linea sulle sue curve.
:::

::: lean def:positively-oriented-boundary
:::

Il vettore $(-v_2, v_1)$ è $\mathbf{v}$ ruotato di un quarto di giro in senso antiorario. Quindi, se cammini lungo un bordo orientato positivamente, la regione si trova alla tua sinistra. Per un disco questo significa che la circonferenza è percorsa in senso antiorario. Per una corona circolare la circonferenza esterna è percorsa in senso antiorario e quella interna in senso orario, come vediamo nella @sec:green-pieces.

Per il rettangolo $R = [a, b] \times [c, d]$ il bordo orientato positivamente ha quattro lati:

1. il lato inferiore da $(a, c)$ a $(b, c)$;
2. il lato destro da $(b, c)$ a $(b, d)$;
3. il lato superiore da $(b, d)$ a $(a, d)$;
4. il lato sinistro da $(a, d)$ a $(a, c)$.

## Il rotore scalare

::: definition def:scalar-curl (Rotore scalare)
Sia $\mathbf{F} = (P, Q)$ un campo vettoriale di classe $C^1$ su un insieme aperto $U \subseteq \mathbb{R}^2$. Il **rotore scalare** di $\mathbf{F}$ è la funzione
$$ \operatorname{curl} \mathbf{F} = \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \quad \text{su } U . $$
:::

::: lean def:scalar-curl
:::

Per $\mathbf{F} = (-y, x)$ si ottiene $\operatorname{curl} \mathbf{F} = 1 - (-1) = 2$. Per un campo gradiente $\mathbf{F} = \nabla f$ con $f$ di classe $C^2$ si ottiene $\operatorname{curl} \mathbf{F} = f_{yx} - f_{xy} = 0$ per la simmetria delle derivate seconde. Nella @sec:green-flux vediamo che il rotore scalare misura quanto il campo ruota attorno a ogni punto.

## Il teorema per un rettangolo

::: theorem thm:green-rectangle (Teorema di Green per un rettangolo)
Sia $R = [a, b] \times [c, d]$, sia $U$ un insieme aperto che contiene $R$, e sia $\mathbf{F} = (P, Q)$ un campo vettoriale di classe $C^1$ su $U$. Allora
$$ \int_{\partial R} P \, dx + Q \, dy = \iint_R \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$ {#eq:green-formula}
:::

::: lean thm:green-rectangle
:::

La formula dell'@eq:green-formula è il **teorema di Green**. La @fig:green-rectangle mostra i quattro lati e l'idea della dimostrazione.

::: proof
Dimostriamo le due formule
$$ \int_{\partial R} P \, dx = -\iint_R \frac{\partial P}{\partial y} \, dA , \qquad \int_{\partial R} Q \, dy = \iint_R \frac{\partial Q}{\partial x} \, dA , $$ {#eq:green-two-halves}
e le sommiamo.

Per la prima formula calcoliamo l'integrale di linea lato per lato. Sul lato destro e sul lato sinistro $x$ è costante, quindi $x'(t) = 0$ e l'integrale di $P \, dx$ è 0. Il lato inferiore è $t \mapsto (t, c)$ per $a \le t \le b$, quindi dà $\int_a^b P(t, c) \, dt$. Il lato superiore è percorso da $(b, d)$ ad $(a, d)$, cioè in senso opposto a $t \mapsto (t, d)$, quindi dà $-\int_a^b P(t, d) \, dt$. Dunque
$$ \int_{\partial R} P \, dx = -\int_a^b \big( P(x, d) - P(x, c) \big) \, dx . $$
Per ogni $x$ fissato, la funzione $y \mapsto P(x, y)$ ha derivata continua $\partial P / \partial y$ su $[c, d]$. Perciò per il teorema fondamentale del calcolo (@thm:ftc-second), $P(x, d) - P(x, c) = \int_c^d \partial P / \partial y \, (x, y) \, dy$. La funzione $\partial P / \partial y$ è continua su $R$, quindi il teorema di Fubini (@thm:fubini-box) trasforma l'integrale iterato nell'integrale doppio:
$$ \int_{\partial R} P \, dx = -\int_a^b \int_c^d \frac{\partial P}{\partial y}(x, y) \, dy \, dx = -\iint_R \frac{\partial P}{\partial y} \, dA . $$

Per la seconda formula i ruoli si invertono. Sul lato inferiore e sul lato superiore $y$ è costante, quindi $Q \, dy$ dà 0. Il lato destro dà $\int_c^d Q(b, y) \, dy$, e il lato sinistro viene percorso verso il basso e dà $-\int_c^d Q(a, y) \, dy$. Con il teorema fondamentale in $x$ e il teorema di Fubini nell'altro ordine,
$$ \int_{\partial R} Q \, dy = \int_c^d \big( Q(b, y) - Q(a, y) \big) \, dy = \int_c^d \int_a^b \frac{\partial Q}{\partial x}(x, y) \, dx \, dy = \iint_R \frac{\partial Q}{\partial x} \, dA . $$
I due segni sono diversi perché il lato inferiore, dove $y$ è piccolo, viene percorso nel verso di crescita di $x$, mentre il lato destro, dove $x$ è grande, viene percorso nel verso di crescita di $y$.
:::

::: figure fig:green-rectangle {fig=n2-green-rectangle width=0.75}
Il rettangolo $R = [a, b] \times [c, d]$ e il suo bordo orientato positivamente, con una freccia su ogni lato. Una striscia verticale in $x$ incontra il lato inferiore in $(x, c)$ e il lato superiore in $(x, d)$. Lungo la striscia il teorema fondamentale dà $P(x, d) - P(x, c) = \int_c^d P_y(x, y) \, dy$.
:::

::: example ex:green-rectangle-check (Entrambi i membri della formula)
Sia $R = [0, 2] \times [0, 1]$ e $\mathbf{F} = (y^2, 3xy)$. Allora $\operatorname{curl} \mathbf{F} = 3y - 2y = y$, e
$$ \iint_R y \, dA = \int_0^2 \int_0^1 y \, dy \, dx = 2 \cdot \tfrac{1}{2} = 1 . $$
Passiamo all'integrale di linea. Sul lato inferiore $y = 0$, quindi $P = 0$ e $dy = 0$, e il lato dà 0. Il lato destro è $(2, t)$ per $0 \le t \le 1$ e dà $\int_0^1 Q(2, t) \, dt = \int_0^1 6t \, dt = 3$. Il lato superiore viene percorso da $(2, 1)$ a $(0, 1)$ con $y = 1$, quindi dà $\int_2^0 1 \, dx = -2$. Sul lato sinistro $x = 0$, quindi $Q = 0$ e $dx = 0$. La somma è $0 + 3 - 2 + 0 = 1$, come afferma il teorema di Green.
:::

::: example ex:green-rotation-field (Il campo di rotazione)
Sia $\mathbf{F} = (-y, x)$, così che $\operatorname{curl} \mathbf{F} = 2$. Per ogni rettangolo $R$, il teorema di Green dà
$$ \int_{\partial R} -y \, dx + x \, dy = 2 \operatorname{area}(R) . $$
L'integrale di linea del campo di rotazione lungo un rettangolo è il doppio dell'area. Nella @sec:green-area usiamo questo fatto per calcolare aree.
:::

::: check chk:green-rectangle
1. Calcola $\int_{\partial R} x y \, dx + x^2 \, dy$ per $R = [0, 1] \times [0, 3]$ usando il teorema di Green.
2. Scrivi il bordo orientato positivamente di $[-1, 1] \times [0, 2]$ come quattro segmenti, indicando per ciascuno il punto iniziale e quello finale.
:::
