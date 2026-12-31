---
title: Curve speciali
source: content/G3-curves-and-surfaces/01-space-curves/06-scv-special.md
source_hash: "f508098f"
translator: agent
reviewed_by: ""
---

Con le equazioni naturali si possono descrivere intere classi di curve con condizioni su $\kappa$ e $\tau$. Questa sezione lo fa per quattro classi. Sono le curve su una sfera, le curve con la tangente che forma un angolo fisso con una direzione, le curve che hanno le rette normali principali in comune con una seconda curva, e le evolventi e le evolute. In tutta la sezione $\boldsymbol{\beta}$ è una curva di velocità unitaria con $\kappa > 0$, di classe $C^4$ dove deriviamo $\kappa$ e $\tau$.

## Curve su una sfera

::: definition def:scv-spherical-curve (Curva sferica)
Una curva è una **curva sferica** se la sua immagine sta su una sfera $\lVert \mathbf{x} - \mathbf{c} \rVert = r$ con $r > 0$.
:::

::: lean def:scv-spherical-curve
:::

Una circonferenza sulla sfera ha curvatura costante, almeno $1/r$, e una circonferenza massima ha curvatura $1/r$. Per le altre curve sferiche la curvatura varia, e la torsione deve adattarsi. Scriviamo $\rho = 1/\kappa$ per il raggio di curvatura e $\sigma = 1/\tau$ dove $\tau \ne 0$.

::: theorem thm:scv-spherical (Curve su una sfera)
Sia $\tau \ne 0$ sull'intervallo di $\boldsymbol{\beta}$. Allora $\boldsymbol{\beta}$ è una curva sferica se e solo se
$$ \rho\tau + (\rho'\sigma)' = 0 . $$ {#eq:scv-spherical}
In tal caso il centro della sfera è $\mathbf{c} = \boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$, e il suo raggio è $r$ con $r^2 = \rho^2 + (\rho'\sigma)^2$.
:::

::: proof
Sia $\boldsymbol{\beta}$ sulla sfera di centro $\mathbf{c}$ e raggio $r$, e sia $\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$. Deriviamo $\mathbf{y} \cdot \mathbf{y} = r^2$ tre volte con le equazioni di Frenet:
$$ \mathbf{T} \cdot \mathbf{y} = 0 , \qquad \kappa\,\mathbf{N} \cdot \mathbf{y} + 1 = 0 , \qquad \tau\,\mathbf{B} \cdot \mathbf{y} = -\rho' . $$
Nella terza equazione abbiamo usato $(\mathbf{N} \cdot \mathbf{y})' = (-\kappa\mathbf{T} + \tau\mathbf{B}) \cdot \mathbf{y} + \mathbf{N} \cdot \mathbf{T}$ e $\mathbf{N} \cdot \mathbf{y} = -\rho$. Quindi $\mathbf{y} = -\rho\mathbf{N} - \rho'\sigma\mathbf{B}$, da cui il centro e il raggio. Deriviamo ancora $\mathbf{B} \cdot \mathbf{y} = -\rho'\sigma$: $-\tau\,\mathbf{N} \cdot \mathbf{y} = -(\rho'\sigma)'$, cioè $\tau\rho = -(\rho'\sigma)'$.

Viceversa, valga l'@eq:scv-spherical e sia $\mathbf{c} = \boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$. Con le equazioni di Frenet,
$$ \mathbf{c}' = \mathbf{T} + \rho'\mathbf{N} + \rho(-\kappa\mathbf{T} + \tau\mathbf{B}) + (\rho'\sigma)'\mathbf{B} - \rho'\sigma\tau\mathbf{N} = \big(\rho\tau + (\rho'\sigma)'\big)\mathbf{B} = \mathbf{0} . $$
Quindi $\mathbf{c}$ è un punto fisso, e $\lVert \boldsymbol{\beta} - \mathbf{c} \rVert^2 = \rho^2 + (\rho'\sigma)^2$. La derivata del secondo membro è $2\rho\rho' + 2\rho'\sigma(\rho'\sigma)' = 2\rho\rho' - 2\rho'\sigma\rho\tau = 0$. Quindi la distanza da $\mathbf{c}$ è costante.
:::

La sfera per quattro punti vicini di una curva tende alla sfera di centro $\boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$, la [sfera osculatrice]{.idx} (@exr:scv-osculating-sphere). Il teorema dice che una curva sta su una sfera quando la sua sfera osculatrice non si muove. Il suo centro sta sulla retta per il centro di curvatura $\boldsymbol{\beta} + \rho\mathbf{N}$ nella direzione $\mathbf{B}$, l'[asse polare]{.idx}.

::: example ex:scv-viviani-sphere (La curva di Viviani sulla sua sfera)
La curva di Viviani dell'@ex:scv-viviani sta sulla sfera $x^2 + y^2 + z^2 = 4$, poiché $(1 + \cos t)^2 + \sin^2 t + 4\sin^2(t/2) = 2 + 2\cos t + 2 - 2\cos t = 4$. Per $t = 1.2$ la @fig:scv-spherical disegna $\rho\mathbf{N}$ e $\rho'\sigma\mathbf{B}$ dal punto. La loro somma arriva all'origine, il centro della sfera. La formula vale dove $\tau \ne 0$, cioè lontano da $t = \pi$. Per $t = \pi$ la torsione è $0$, e anche $\rho'$, poiché $\kappa$ ha lì un massimo.
:::

::: figure fig:scv-spherical {fig=g3-scv-spherical width=0.62}
La curva di Viviani sulla sfera di raggio $2$. Dal punto in $t = 1.2$ il vettore $\rho\mathbf{N}$ raggiunge il centro di curvatura, e il vettore $\rho'\sigma\mathbf{B}$ prosegue fino al centro della sfera.
:::

## Eliche generalizzate

::: definition def:scv-generalized-helix (Elica generalizzata)
Una curva è un'**elica generalizzata** se esistono un versore $\mathbf{u}$ e una costante $c$ tali che $\mathbf{T} \cdot \mathbf{u} = c$ in ogni punto: la tangente forma un angolo costante con una direzione fissa.
:::

::: lean def:scv-generalized-helix
:::

Un'elica circolare con asse $\mathbf{u}$ è un'elica generalizzata. Un altro esempio è una curva che si avvolge su un cilindro qualsiasi con asse $\mathbf{u}$ e sale con un angolo costante. Lancret enunciò nel 1802 il criterio per queste curve, pubblicato nel 1806 [@lancret1806].

::: theorem thm:scv-lancret (Teorema di Lancret)
Una curva di velocità unitaria con $\kappa > 0$ è un'elica generalizzata se e solo se $\tau/\kappa$ è costante.
:::

::: proof
Sia $\mathbf{T} \cdot \mathbf{u} = c$. Allora $0 = \mathbf{T}' \cdot \mathbf{u} = \kappa\,\mathbf{N} \cdot \mathbf{u}$, quindi $\mathbf{u}$ sta nel piano di $\mathbf{T}$ e $\mathbf{B}$: $\mathbf{u} = \cos\theta\,\mathbf{T} + \sin\theta\,\mathbf{B}$, con $\cos\theta = c$ costante. Se $\sin\theta = 0$, allora $\mathbf{T} = \pm\mathbf{u}$ è costante e $\kappa = 0$, un caso escluso. Deriviamo:
$$ \mathbf{0} = \mathbf{u}' = (\kappa\cos\theta - \tau\sin\theta)\,\mathbf{N} , $$
quindi $\tau/\kappa = \cot\theta$ è costante. Viceversa, sia $\tau/\kappa = \cot\theta$ con $0 < \theta < \pi$, e sia $\mathbf{u} = \cos\theta\,\mathbf{T} + \sin\theta\,\mathbf{B}$. Lo stesso calcolo dà $\mathbf{u}' = \mathbf{0}$. Quindi $\mathbf{u}$ è un versore fisso, e $\mathbf{T} \cdot \mathbf{u} = \cos\theta$.
:::

La curva $(3t - t^3, 3t^2, 3t + t^3)$ ha $\kappa = \tau$ in ogni punto (@exr:scv-three-curves). È un'elica generalizzata con $\theta = \pi/4$, ma non è un'elica circolare, poiché la sua curvatura varia.

## Curve di Bertrand

::: definition def:scv-bertrand-curve (Curva di Bertrand)
Una curva $\boldsymbol{\beta}$ con $\kappa > 0$ è una **curva di Bertrand** se esistono una funzione $a \ne 0$ e una seconda curva regolare $\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$ con $\bar\kappa > 0$, la cui normale principale in $\bar{\boldsymbol{\beta}}(s)$ è $\pm\mathbf{N}(s)$. La curva $\bar{\boldsymbol{\beta}}$ è una [compagna di Bertrand]{.idx} di $\boldsymbol{\beta}$.
:::

::: lean def:scv-bertrand-curve
:::

Le due curve hanno in comune le rette normali principali. Bertrand trovò nel 1850 quali curve hanno una compagna [@bertrand1850]. La funzione $a$ è costante, poiché $\bar{\boldsymbol{\beta}}' = (1 - a\kappa)\mathbf{T} + a'\mathbf{N} + a\tau\mathbf{B}$ deve essere ortogonale a $\mathbf{N}$. Quindi la distanza tra le due compagne è costante. L'@exr:scv-bertrand mostra che una curva con $\tau \ne 0$ è una curva di Bertrand se e solo se $a\kappa + b\tau = 1$ per costanti $a \ne 0$ e $b$. Ogni elica circolare è una curva di Bertrand, e ha infinite compagne.

## Evolventi ed evolute

Avvolgi uno spago su una curva e svolgilo, tenendolo teso. L'estremità dello spago descrive un'evolvente.

::: definition def:scv-involute (Evolvente)
Sia $\boldsymbol{\beta}$ una curva di velocità unitaria e $c$ una costante. La curva $\boldsymbol{\iota}(s) = \boldsymbol{\beta}(s) + (c - s)\mathbf{T}(s)$ è un'**evolvente** di $\boldsymbol{\beta}$.
:::

::: lean def:scv-involute
:::

La parte svolta dello spago, dal punto di contatto $\boldsymbol{\beta}(s)$, è lunga $c - s$, quindi la sua estremità è in $\boldsymbol{\iota}(s)$. Poiché $\boldsymbol{\iota}' = \mathbf{T} + (c - s)\kappa\mathbf{N} - \mathbf{T} = (c - s)\kappa\mathbf{N}$, l'evolvente attraversa ogni retta tangente a $\boldsymbol{\beta}$ in angolo retto. L'evolvente della circonferenza unitaria $(\cos s, \sin s)$ con $c = 0$ è $(\cos s + s\sin s, \, \sin s - s\cos s)$, il riquadro sinistro della @fig:scv-involute.

::: definition def:scv-evolute (Evoluta)
Sia $\boldsymbol{\beta}$ una curva piana di velocità unitaria con $\kappa > 0$. La curva $\mathbf{e}(s) = \boldsymbol{\beta}(s) + \rho(s)\mathbf{N}(s)$ dei suoi centri di curvatura è la sua **evoluta**.
:::

::: lean def:scv-evolute
:::

::: proposition prop:scv-evolute-centres (L'evoluta)
Sia $\boldsymbol{\beta}$ una curva piana di velocità unitaria con $\kappa > 0$ e $\kappa' \ne 0$ su un intervallo. Allora $\mathbf{e}' = \rho'\mathbf{N}$. Quindi l'evoluta è regolare, la sua retta tangente in $\mathbf{e}(s)$ è la retta normale di $\boldsymbol{\beta}$ in $\boldsymbol{\beta}(s)$, e la sua lunghezza da $s_1$ a $s_2$ è $\lvert \rho(s_2) - \rho(s_1) \rvert$. La curva $\boldsymbol{\beta}$ è un'evolvente della sua evoluta.
:::

::: proof
Per una curva piana $\mathbf{N}' = -\kappa\mathbf{T}$, quindi $\mathbf{e}' = \mathbf{T} + \rho'\mathbf{N} - \rho\kappa\mathbf{T} = \rho'\mathbf{N}$. Poiché $\rho' = -\kappa'/\kappa^2 \ne 0$, $\rho'$ ha segno costante e $\mathbf{e}$ è regolare, di lunghezza $\int_{s_1}^{s_2} \lvert\rho'\rvert = \lvert \rho(s_2) - \rho(s_1) \rvert$. Sia $\rho' > 0$; l'altro caso è uguale, con i segni cambiati. La lunghezza d'arco di $\mathbf{e}$ da $s_1$ è $u = \rho - \rho(s_1)$, e il suo versore tangente è $\mathbf{N}$. L'evolvente di $\mathbf{e}$ con la costante $c = -\rho(s_1)$ è $\mathbf{e} + (c - u)\mathbf{N} = \mathbf{e} - \rho\mathbf{N} = \boldsymbol{\beta}$.
:::

::: lean prop:scv-evolute-centres
:::

Quindi l'evoluta è la curva che tutte le rette normali toccano, e la curva è descritta dall'estremità di uno spago che si svolge dalla sua evoluta. L'evoluta ha una cuspide dove $\kappa' = 0$, in un vertice della curva. Per la parabola $y = x^2/2$, parametrizzata con $x = t$, il centro di curvatura è $(-t^3, \, 1 + 3t^2/2)$ (@exr:scv-evolute-parabola). Questa è una parabola semicubica con la cuspide che corrisponde al vertice $t = 0$, il riquadro destro della @fig:scv-involute.

::: figure fig:scv-involute {fig=g3-scv-involute width=1.0}
A sinistra: l'evolvente della circonferenza unitaria, con cinque posizioni dello spago, tangente alla circonferenza. A destra: la parabola $y = x^2/2$, alcune sue rette normali, e la sua evoluta $(-t^3, 1 + 3t^2/2)$, che tutte le rette normali toccano.
:::

::: check chk:scv-special
1. Una curva sulla sfera di raggio $r$ ha curvatura costante $\kappa$. Dimostra che è una circonferenza, con $\kappa \ge 1/r$.
2. La cubica sghemba $(t, t^2, t^3)$ è un'elica generalizzata?
3. Trova l'evoluta della circonferenza di raggio $R$.
:::
