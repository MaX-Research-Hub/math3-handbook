---
title: Integrali di superficie di funzioni
source: content/N2-multivariable-calculus/14-surfaces/04-surf-integral.md
source_hash: "69e72110"
translator: agent
reviewed_by: ""
---

Un sottile guscio metallico ha la forma di una superficie $S$ e la sua densità nel punto $\mathbf{x}$ è $f(\mathbf{x})$, in grammi per centimetro quadrato. Un piccolo pezzo del guscio attorno a $\mathbf{r}(u, v)$ ha area vicina a $\lVert \mathbf{N}(u, v) \rVert \, \Delta u \, \Delta v$ e massa vicina a $f(\mathbf{r}(u, v)) \, \lVert \mathbf{N}(u, v) \rVert \, \Delta u \, \Delta v$. La somma su tutti i pezzi è una somma di Riemann e il suo limite è la massa del guscio.

::: definition def:surface-integral-scalar (Integrale di superficie di una funzione)
Sia $\mathbf{r}$ una parametrizzazione regolare con dominio dei parametri $D$, sia $S = \mathbf{r}(D)$ e sia $f$ una funzione continua su $S$. L'**integrale di superficie** di $f$ su $S$ è
$$ \iint_S f \, dS = \iint_D f\big( \mathbf{r}(u, v) \big) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$ {#eq:surf-integral}
Per una superficie composta da un numero finito di parametrizzazioni le cui immagini si incontrano solo lungo i bordi, è la somma degli integrali sulle parametrizzazioni.
:::

::: lean def:surface-integral-scalar
:::

L'integrando a destra è continuo su $D$, quindi l'integrale esiste. Per $f = 1$ si ottiene l'area della @def:surface-area. L'integrale di superficie soddisfa le regole degli integrali del Capitolo 10. È lineare in $f$, non è negativo quando $f \ge 0$, ed è compreso tra $\min f \cdot \operatorname{area}(S)$ e $\max f \cdot \operatorname{area}(S)$. Nella @sec:surf-reparametrization dimostriamo che non dipende dalla parametrizzazione.

Con l'integrale di superficie definiamo le stesse quantità che per una regione del piano. Il [valore medio]{.idx} di $f$ su $S$ è $\iint_S f \, dS / \operatorname{area}(S)$. Un guscio con densità $\rho$ ha massa $M = \iint_S \rho \, dS$ e il suo centro di massa ha coordinate
$$ \bar{x} = \frac{1}{M} \iint_S x \, \rho \, dS , \qquad \bar{y} = \frac{1}{M} \iint_S y \, \rho \, dS , \qquad \bar{z} = \frac{1}{M} \iint_S z \, \rho \, dS . $$

## Esempi

::: example ex:surf-sphere-z2 (Un integrale sulla sfera)
Sia $S$ la sfera di raggio $a$ centrata nell'origine. Calcoliamo $\iint_S z^2 \, dS$ in due modi. Con la parametrizzazione dell'@ex:surf-sphere, $z = a\cos\varphi$ e $dS = a^2 \sin\varphi \, d\varphi \, d\theta$, quindi
$$ \iint_S z^2 \, dS = \int_0^{2\pi} \int_0^\pi a^2 \cos^2\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^4 \Big[ -\frac{\cos^3\varphi}{3} \Big]_0^\pi = \frac{4\pi a^4}{3} . $$
Il secondo modo usa la simmetria. Una rotazione dello spazio che scambia gli assi manda la sfera in se stessa, quindi $\iint_S x^2 \, dS = \iint_S y^2 \, dS = \iint_S z^2 \, dS$. La somma dei tre integrali è $\iint_S a^2 \, dS = a^2 \cdot 4\pi a^2$, quindi ciascuno vale $4\pi a^4 / 3$.
:::

Il secondo modo richiede il fatto che l'integrale non cambia quando si sposta la superficie con una rotazione. Questo segue dalla @sec:surf-reparametrization, oppure direttamente: se $Q$ è una matrice ortogonale, la parametrizzazione $Q\mathbf{r}$ ha normale di lunghezza $\lVert Q\mathbf{r}_u \times Q\mathbf{r}_v \rVert = \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$, per la @prop:cross-orthogonal, poiché $Q$ conserva lunghezze e prodotti scalari.

::: example ex:surf-hemisphere-centroid (Il centro di massa di un emisfero)
Sia $H$ l'emisfero superiore della sfera di raggio $a$, con densità costante 1. È la parametrizzazione dell'@ex:surf-sphere su $[0, \pi/2] \times [0, 2\pi]$ e la sua area è $2\pi a^2$. Per simmetria $\bar{x} = \bar{y} = 0$. Per l'altezza,
$$ \iint_H z \, dS = \int_0^{2\pi} \int_0^{\pi/2} a \cos\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^3 \cdot \frac{1}{2} = \pi a^3 , $$
quindi $\bar{z} = \pi a^3 / (2\pi a^2) = a/2$. Il centro di massa del guscio si trova a metà strada tra il centro e il polo. L'emisfero pieno ha il centro di massa più in basso, all'altezza $3a/8$.
:::

::: example ex:surf-plane-integral (Un integrale su un pezzo di piano)
Sia $S$ il triangolo ritagliato sul piano $x + y + z = 1$ dai tre piani coordinati. È il grafico di $f(x, y) = 1 - x - y$ sopra il triangolo $T$ con vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$. Qui $\sqrt{1 + f_x^2 + f_y^2} = \sqrt{3}$, quindi
$$ \iint_S x \, dS = \sqrt{3} \iint_T x \, dA = \sqrt{3} \int_0^1 x (1 - x) \, dx = \frac{\sqrt{3}}{6} . $$
L'area di $S$ è $\sqrt{3} \cdot \tfrac{1}{2}$, quindi il valore medio di $x$ su $S$ è $1/3$, la coordinata $x$ del centro del triangolo.
:::

Per un grafico $z = g(x, y)$ sopra $D$, la regola della @prop:graph-surface-area dà in generale
$$ \iint_S f \, dS = \iint_D f\big( x, y, g(x, y) \big) \sqrt{1 + g_x^2 + g_y^2} \, dA . $$ {#eq:surf-graph-integral}

::: check chk:surf-integral
1. Usa il ragionamento di simmetria dell'@ex:surf-sphere-z2 per calcolare $\iint_S (x^2 + y^2) \, dS$ sulla sfera di raggio $a$.
2. Una lattina chiusa è il cilindro $x^2 + y^2 = 1$, $0 \le z \le 2$, insieme ai due dischi della base e del coperchio. Calcola $\iint z \, dS$ sull'intera lattina.
:::
