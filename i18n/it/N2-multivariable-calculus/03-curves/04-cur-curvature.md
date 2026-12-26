---
title: Curvatura
source: content/N2-multivariable-calculus/03-curves/04-cur-curvature.md
source_hash: "a9aaac17"
translator: agent
reviewed_by: ""
---

Una retta non si curva, una circonferenza piccola si curva bruscamente, una circonferenza grande si curva dolcemente. La curvatura assegna un numero a questa proprietà. Per una curva a velocità unitaria la velocità è il versore tangente, e la curvatura è il tasso di rotazione del versore tangente quando ci si muove lungo la curva.

## Curvatura di una curva a velocità unitaria

Sia $\boldsymbol{\beta}$ una curva a velocità unitaria e di classe $C^2$, e sia $\mathbf{T}(s) = \boldsymbol{\beta}'(s)$ il suo versore tangente. Poiché $\mathbf{T} \cdot \mathbf{T} = 1$, la regola del prodotto dell'@eq:cur-product-rules dà $2\mathbf{T} \cdot \mathbf{T}' = 0$. Dunque l'accelerazione $\mathbf{T}' = \boldsymbol{\beta}''$ di una curva a velocità unitaria è ortogonale alla curva: modifica la direzione del moto, non la velocità scalare.

::: definition def:curvature (Curvatura)
La **curvatura** di una curva a velocità unitaria $\boldsymbol{\beta}$ di classe $C^2$ è $\kappa(s) = \lVert \boldsymbol{\beta}''(s) \rVert = \lVert \mathbf{T}'(s) \rVert$. La curvatura di una curva regolare $\boldsymbol{\gamma}$ di classe $C^2$ in $t$ è la curvatura della sua parametrizzazione per lunghezza d'arco (@thm:arc-length-parametrization) nel punto $s(t)$.
:::

::: lean def:curvature
:::

Due parametrizzazioni a velocità unitaria differiscono per $s \mapsto \pm s + c$, quindi hanno lo stesso $\boldsymbol{\beta}''$ in ogni punto, e la curvatura non dipende dalla scelta. Se si inverte la direzione, $\mathbf{T}$ cambia segno ma $\lVert \mathbf{T}' \rVert$ no.

::: example ex:cur-line-circle (Rette e circonferenze)
1. La retta $\boldsymbol{\beta}(s) = \mathbf{a} + s\mathbf{u}$ con $\lVert \mathbf{u} \rVert = 1$ ha $\boldsymbol{\beta}'' = \mathbf{0}$, quindi la sua curvatura è 0. Viceversa, se $\kappa = 0$ su un intervallo, allora $\mathbf{T}' = \mathbf{0}$, quindi $\mathbf{T}$ è costante per la @prop:zero-derivative-constant, e la curva è un pezzo di retta.
2. La circonferenza di raggio $r$ parametrizzata per lunghezza d'arco è $\boldsymbol{\beta}(s) = (r\cos(s/r), r\sin(s/r))$. Allora $\boldsymbol{\beta}''(s) = -\tfrac{1}{r}(\cos(s/r), \sin(s/r))$, e la curvatura è $1/r$ in ogni punto. Una circonferenza piccola ha curvatura grande.
:::

## Formule per qualsiasi parametro

Il parametro di lunghezza d'arco è raramente esplicito (@pit:cur-arc-length-explicit), quindi abbiamo bisogno della curvatura in termini del parametro dato. In $\mathbb{R}^3$ il prodotto vettoriale fornisce una formula, e una curva piana è una curva dello spazio con terza coordinata nulla.

::: proposition prop:curvature-plane-formula (Curvatura da un parametro qualsiasi) {lean="none: the proof needs the reparametrization by arc length, which this library has not stated yet"}
Sia $\boldsymbol{\gamma}$ una curva regolare di classe $C^2$ in $\mathbb{R}^3$. La sua curvatura è
$$ \kappa = \frac{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert}{\lVert \boldsymbol{\gamma}' \rVert^3} . $$ {#eq:cur-curvature-space}
Per una curva piana $\boldsymbol{\gamma}(t) = (x(t), y(t))$ ciò diventa
$$ \kappa = \frac{|x'y'' - y'x''|}{(x'^2 + y'^2)^{3/2}} . $$ {#eq:cur-curvature-plane}
:::

::: proof
Sia $v = \lVert \boldsymbol{\gamma}' \rVert$ la velocità scalare, derivata della funzione lunghezza d'arco $s(t)$. Abbiamo $\boldsymbol{\gamma}(t) = \boldsymbol{\beta}(s(t))$, dove $\boldsymbol{\beta}$ è la parametrizzazione a velocità unitaria. Per la regola della catena e la regola del prodotto,
$$ \boldsymbol{\gamma}' = v \, \mathbf{T} , \qquad \boldsymbol{\gamma}'' = v' \, \mathbf{T} + v^2 \, \mathbf{T}' , $$
dove $\mathbf{T}$ e $\mathbf{T}'$ sono valutati in $s(t)$, e $\mathbf{T}'$ è la derivata rispetto a $s$. Poiché $\mathbf{T} \times \mathbf{T} = \mathbf{0}$ (@prop:cross-rules),
$$ \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = v^3 \, \mathbf{T} \times \mathbf{T}' . $$
I vettori $\mathbf{T}$ e $\mathbf{T}'$ sono ortogonali e $\lVert \mathbf{T} \rVert = 1$, quindi l'identità di Lagrange della @prop:cross-orthogonal dà $\lVert \mathbf{T} \times \mathbf{T}' \rVert = \lVert \mathbf{T}' \rVert = \kappa$. Ciò dimostra l'@eq:cur-curvature-space. Per la curva piana prendiamo $\boldsymbol{\gamma} = (x, y, 0)$. Allora $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, 0, x'y'' - y'x'')$, e l'@eq:cur-curvature-space diventa l'@eq:cur-curvature-plane.
:::

Il grafico di una funzione $f$ di classe $C^2$ è la curva $(t, f(t))$, con $x' = 1$ e $x'' = 0$. Quindi la sua curvatura è
$$ \kappa = \frac{|f''|}{(1 + f'^2)^{3/2}} . $$ {#eq:cur-curvature-graph}
In un punto dove $f' = 0$ la curvatura è $|f''|$. La seconda derivata di N1 misura la curvatura di un grafico solo dove la sua tangente è orizzontale; altrove la pendenza entra attraverso il denominatore.

::: example ex:cur-curvature-examples (Curvatura di una parabola e di un'ellisse)
1. Per la parabola $y = x^2$, l'@eq:cur-curvature-graph dà $\kappa = 2/(1 + 4x^2)^{3/2}$. La curvatura è massima, 2, nel vertice, e tende a 0 man mano che la parabola diventa più piatta in lontananza.
2. Per l'ellisse $(a\cos t, b\sin t)$ con $a, b > 0$, $x'y'' - y'x'' = (-a\sin t)(-b\sin t) - (b\cos t)(-a\cos t) = ab$. Quindi
$$ \kappa(t) = \frac{ab}{(a^2\sin^2 t + b^2\cos^2 t)^{3/2}} . $$
Per $a > b$ la curvatura è massima, $a/b^2$, agli estremi $(\pm a, 0)$ dell'asse maggiore, e minima, $b/a^2$, agli estremi dell'asse minore. Per $a = b = r$ si ritrova la circonferenza, con $\kappa = 1/r$.
:::

## Curvatura orientata e circonferenza osculatrice

Per una curva piana possiamo anche stabilire da quale lato si curva. Sia $J(x, y) = (-y, x)$ la rotazione di un angolo retto. Per una curva piana a velocità unitaria, $\mathbf{T}'$ è ortogonale a $\mathbf{T}$, quindi è un multiplo di $J\mathbf{T}$:
$$ \mathbf{T}'(s) = k(s) \, J\mathbf{T}(s) , \qquad k = x'y'' - y'x'' . $$ {#eq:cur-signed-curvature}
Il numero $k$ è la [curvatura orientata]{.idx}, e $\kappa = |k|$. È positiva dove la curva gira a sinistra, in senso antiorario, e negativa dove gira a destra. In un [punto di flesso]{.idx} cambia segno. Per una curva con parametro qualsiasi, la curvatura orientata è $(x'y'' - y'x'')/(x'^2 + y'^2)^{3/2}$, dalla dimostrazione della @prop:curvature-plane-formula.

I progettisti di curve per automobili e navi disegnano la curvatura come un pettine: in molti punti della curva un dente si estende lungo la normale, con lunghezza proporzionale a $|k|$, come nella @fig:cur-curvature-comb. Dove i denti cambiano lato, la curva ha un punto di flesso. Un salto nella lunghezza dei denti rivela un salto nella curvatura, che l'occhio percepisce come un difetto nei riflessi di una superficie lucidata.

::: figure fig:cur-curvature-comb {fig=n2-curvature-comb width=0.9}
Il pettine di curvatura della curva $y = x^3 - x$ per $-1.3 \le x \le 1.3$. Ogni dente parte dalla curva e termina nel punto $\boldsymbol{\gamma} - 0.1\,k\,J\mathbf{T}$, quindi ha lunghezza $0.1\,|k|$ e punta nella direzione opposta a quella verso cui la curva si piega. I denti cambiano lato nel punto di flesso $(0, 0)$, e sono più lunghi vicino alle due svolte in $x = \pm 1/\sqrt{3}$.
:::

La circonferenza che si adatta meglio a una curva in un punto ha lì la stessa tangente e la stessa curvatura, e sta dal lato verso cui la curva si piega.

::: definition def:osculating-circle (Circonferenza osculatrice)
Sia $\boldsymbol{\gamma}$ una curva regolare di classe $C^2$ nel piano con curvatura $\kappa(t) > 0$. Sia $\mathbf{N}(t) = \mathbf{T}'/\kappa$ il vettore unitario nella direzione di $\mathbf{T}'$, dove la derivata è presa rispetto alla lunghezza d'arco. La **circonferenza osculatrice** di $\boldsymbol{\gamma}$ in $t$ è la circonferenza di raggio $\rho = 1/\kappa(t)$ e centro $\boldsymbol{\gamma}(t) + \rho \, \mathbf{N}(t)$.
:::

::: lean def:osculating-circle
:::

Il numero $\rho = 1/\kappa$ è il [raggio di curvatura]{.idx}, e il centro della circonferenza osculatrice è il [centro di curvatura]{.idx}. Il nome viene dal latino osculari, baciare. La circonferenza passa per $\boldsymbol{\gamma}(t)$, la sua tangente in quel punto è la tangente della curva, e la sua curvatura $1/\rho$ è uguale alla curvatura della curva. L'@exr:cur-osculating-contact mostra che nessun'altra circonferenza segue la curva così da vicino. A una distanza $h$ lungo la curva, la distanza dalla curva alla circonferenza è al più dell'ordine di $h^3$. Per ogni altra circonferenza tangente alla curva è dell'ordine di $h^2$.

::: example ex:cur-osculating-parabola (Circonferenze osculatrici di una parabola)
Per $y = x^2$ nel vertice, $\kappa = 2$, quindi la circonferenza osculatrice ha raggio $1/2$ e centro $(0, 1/2)$. Nel punto $(1/2, 1/4)$ si ha $f' = 1$ e $f'' = 2$, quindi $\kappa = 2/2^{3/2} = 1/\sqrt{2}$ e $\rho = \sqrt{2}$. La curva gira a sinistra in quel punto, quindi $\mathbf{N} = J\mathbf{T} = (-1, 1)/\sqrt{2}$, e il centro è $(1/2, 1/4) + (-1, 1) = (-1/2, 5/4)$. La @fig:cur-osculating-circle mostra entrambe le circonferenze.
:::

::: figure fig:cur-osculating-circle {fig=n2-osculating-circle width=0.6}
La parabola $y = x^2$ con le sue circonferenze osculatrici nel vertice, di raggio $1/2$, e nel punto $(1/2, 1/4)$, di raggio $\sqrt{2}$. Ogni circonferenza ha la stessa tangente e la stessa curvatura della parabola nel punto di contatto, e il suo centro sta sulla normale dal lato verso cui la parabola si piega.
:::

::: check chk:cur-curvature
1. Calcola la curvatura della curva $y = \ln x$ in $x = 1$, e la sua circonferenza osculatrice in quel punto.
2. Calcola la curvatura dell'elica $(\cos t, \sin t, t)$ con l'@eq:cur-curvature-space.
:::
