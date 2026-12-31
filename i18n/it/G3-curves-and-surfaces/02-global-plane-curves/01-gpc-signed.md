---
title: Curvatura orientata e funzione angolo
source: content/G3-curves-and-surfaces/02-global-plane-curves/01-gpc-signed.md
source_hash: "2b5a9eac"
translator: agent
reviewed_by: ""
---

Nel piano una curva può piegarsi a sinistra o a destra, e la curvatura del Capitolo 1 non vede la differenza. Questa sezione dà un segno alla curvatura. Scrive poi il versore tangente come $(\cos\theta, \sin\theta)$ con un angolo continuo $\theta$ e mostra che la curvatura orientata è il tasso di variazione di questo angolo. Con l'angolo, una curva piana si può ricostruire dalla sua curvatura con due integrali.

In tutto il capitolo, $J(x, y) = (-y, x)$ è la rotazione del piano di $\pi/2$, come in N2. Per un angolo $\alpha$ scriviamo $\mathbf{e}(\alpha) = (\cos\alpha, \sin\alpha)$, così che $J\mathbf{e}(\alpha) = \mathbf{e}(\alpha + \pi/2)$. Come nel Capitolo 1, $\boldsymbol{\beta}$ è una curva parametrizzata per lunghezza d'arco con $\mathbf{T} = \boldsymbol{\beta}'$, e $\boldsymbol{\gamma}$ è una curva regolare con un parametro qualsiasi.

## Curvatura orientata

Sia $\boldsymbol{\beta}$ una curva piana di classe $C^2$ con velocità unitaria. Poiché $\mathbf{T} \cdot \mathbf{T} = 1$, la derivata $\mathbf{T}'$ è ortogonale a $\mathbf{T}$, quindi è un multiplo di $J\mathbf{T}$.

::: definition def:gpc-signed-curvature (Curvatura orientata)
La **curvatura orientata** di una curva piana $\boldsymbol{\beta}$ di classe $C^2$ con velocità unitaria è la funzione $\kappa_s$ data da
$$ \mathbf{T}'(s) = \kappa_s(s)\, J\mathbf{T}(s) , \qquad \text{cioè} \qquad \kappa_s = \mathbf{T}' \cdot J\mathbf{T} = \det(\mathbf{T}, \mathbf{T}') . $$ {#eq:gpc-signed}
:::

::: lean def:gpc-signed-curvature
:::

La curvatura è $\kappa = \lVert \mathbf{T}' \rVert = \lvert \kappa_s \rvert$. Il segno indica verso quale lato la curva si piega: $\kappa_s > 0$ dove si piega a sinistra, in senso antiorario, e $\kappa_s < 0$ dove si piega a destra. N2 ha indicato con $k$ questa funzione (@eq:cur-signed-curvature). Dove $\kappa_s \ne 0$, la normale principale è $\mathbf{N} = \pm J\mathbf{T}$ con il segno di $\kappa_s$. La normale $J\mathbf{T}$ è continua ovunque, anche nei flessi della curva, dove $\mathbf{N}$ salta.

::: proposition prop:gpc-signed-formula (Curvatura orientata con un parametro qualsiasi)
Sia $\boldsymbol{\gamma}(t) = (x(t), y(t))$ una curva piana regolare di classe $C^2$. La sua curvatura orientata, rispetto alla lunghezza d'arco, è
$$ \kappa_s = \frac{\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')}{\lVert \boldsymbol{\gamma}' \rVert^3} = \frac{x'y'' - y'x''}{(x'^2 + y'^2)^{3/2}} . $$ {#eq:gpc-signed-formula}
:::

::: proof
Sia $v = \lVert \boldsymbol{\gamma}' \rVert$, così che $\mathbf{T} = \boldsymbol{\gamma}'/v$ e $d/ds = (1/v)\,d/dt$. Allora
$$ \frac{d\mathbf{T}}{ds} = \frac{1}{v}\Big( \frac{\boldsymbol{\gamma}''}{v} - \frac{v'}{v^2}\boldsymbol{\gamma}' \Big) . $$
Il determinante è lineare in ogni colonna e $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}') = 0$. Quindi $\det(\mathbf{T}, d\mathbf{T}/ds) = \det(\boldsymbol{\gamma}'/v, \boldsymbol{\gamma}''/v^2) = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')/v^3$.
:::

::: example ex:gpc-signed-examples (Circonferenze, ellissi e grafici)
La circonferenza $(r\cos t, r\sin t)$ ha $\boldsymbol{\gamma}' = (-r\sin t, r\cos t)$ e $\boldsymbol{\gamma}'' = (-r\cos t, -r\sin t)$, quindi il determinante è $r^2$ e $\kappa_s = r^2/r^3 = 1/r$. Percorsa in senso orario, come $(r\cos t, -r\sin t)$, ha $\kappa_s = -1/r$.

L'ellisse $(a\cos t, b\sin t)$ con $a, b > 0$ ha $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = ab\sin^2 t + ab\cos^2 t = ab$, quindi
$$ \kappa_s(t) = \frac{ab}{(a^2\sin^2 t + b^2\cos^2 t)^{3/2}} . $$ {#eq:gpc-ellipse-curvature}
Per $a > b$ il valore massimo è $a/b^2$, agli estremi $t = 0, \pi$ dell'asse maggiore, e il minimo è $b/a^2$, agli estremi dell'asse minore.

Il grafico $(t, f(t))$ di una funzione di classe $C^2$ ha $\kappa_s = f''/(1 + f'^2)^{3/2}$. Il suo segno è quello di $f''$, quindi il grafico si piega a sinistra dove $f$ è convessa.
:::

La curvatura orientata dipende dal verso in cui la curva viene percorsa. Se $\tilde{\boldsymbol{\beta}}(s) = \boldsymbol{\beta}(-s)$, allora $\tilde{\mathbf{T}}(s) = -\mathbf{T}(-s)$ e $\tilde{\mathbf{T}}'(s) = \mathbf{T}'(-s)$, quindi $\tilde\kappa_s(s) = \det(-\mathbf{T}, \mathbf{T}')(-s) = -\kappa_s(-s)$. Un moto rigido proprio conserva $\kappa_s$, mentre una riflessione ne cambia il segno, come per la torsione nella @prop:scv-invariance (@exr:gpc-reflection-sign).

## Funzioni angolo

Il versore tangente di una curva piana è un punto della circonferenza unitaria $S^1$, quindi per ogni $s$ esiste un angolo $\alpha$ tale che $\mathbf{T}(s) = \mathbf{e}(\alpha)$. L'angolo è determinato solo a meno di un multiplo di $2\pi$. Vogliamo sceglierlo in modo che cambi con continuità al variare di $s$.

::: definition def:gpc-angle-function (Funzione angolo)
Sia $K \subseteq \mathbb{R}^m$ e sia $\boldsymbol{\varphi} : K \to S^1$ continua. Una **funzione angolo** di $\boldsymbol{\varphi}$ è una funzione continua $\theta : K \to \mathbb{R}$ tale che $\boldsymbol{\varphi}(\mathbf{p}) = \mathbf{e}(\theta(\mathbf{p}))$ per ogni $\mathbf{p} \in K$. Una funzione angolo di una curva piana regolare è una funzione angolo del suo versore tangente.
:::

::: lean def:gpc-angle-function
:::

Per dimostrare che le funzioni angolo esistono usiamo un piccolo fatto su due versori $\mathbf{u}$ e $\mathbf{w}$ con $\mathbf{u} \cdot \mathbf{w} > 0$. Poniamo
$$ \operatorname{ang}(\mathbf{u}, \mathbf{w}) = \arcsin \det(\mathbf{u}, \mathbf{w}) \in (-\pi/2, \pi/2) . $$ {#eq:gpc-ang}
I vettori $\mathbf{u}$ e $J\mathbf{u}$ formano una base ortonormale, e $\mathbf{w} = (\mathbf{u} \cdot \mathbf{w})\mathbf{u} + \det(\mathbf{u}, \mathbf{w})\,J\mathbf{u}$. Con $\delta = \operatorname{ang}(\mathbf{u}, \mathbf{w})$, il secondo coefficiente è $\sin\delta$ e il primo è la radice positiva $\cos\delta$ di $1 - \sin^2\delta$. Poiché $\mathbf{e}(\alpha + \delta) = \cos\delta\,\mathbf{e}(\alpha) + \sin\delta\,J\mathbf{e}(\alpha)$, otteniamo
$$ \mathbf{u} = \mathbf{e}(\alpha) \implies \mathbf{w} = \mathbf{e}\big(\alpha + \operatorname{ang}(\mathbf{u}, \mathbf{w})\big) . $$ {#eq:gpc-ang-step}
La funzione $\operatorname{ang}$ è continua sull'insieme delle coppie con $\mathbf{u} \cdot \mathbf{w} > 0$, e $\operatorname{ang}(\mathbf{u}, \mathbf{u}) = 0$.

::: theorem thm:gpc-lifting (Esistenza e unicità delle funzioni angolo)
Sia $K \subseteq \mathbb{R}^m$ compatto e convesso, sia $\boldsymbol{\varphi} : K \to S^1$ continua, sia $\mathbf{p}_0 \in K$ e sia $\theta_0$ un angolo tale che $\boldsymbol{\varphi}(\mathbf{p}_0) = \mathbf{e}(\theta_0)$. Allora $\boldsymbol{\varphi}$ ha esattamente una funzione angolo $\theta$ con $\theta(\mathbf{p}_0) = \theta_0$.
:::

::: proof
Unicità. Siano $\theta$ e $\tilde\theta$ due funzioni angolo di questo tipo. Per ogni $\mathbf{p}$, $\mathbf{e}(\theta(\mathbf{p})) = \mathbf{e}(\tilde\theta(\mathbf{p}))$, quindi $g = (\theta - \tilde\theta)/2\pi$ assume valori interi. Per $\mathbf{p} \in K$ il segmento da $\mathbf{p}_0$ a $\mathbf{p}$ sta in $K$, e $g$ è continua sul segmento. Per il teorema dei valori intermedi (@thm:intermediate-value), $g$ è costante sul segmento, quindi $g(\mathbf{p}) = g(\mathbf{p}_0) = 0$.

Esistenza. Per il @thm:uniform-continuity-rn, $\boldsymbol{\varphi}$ è uniformemente continua su $K$, quindi esiste $\delta > 0$ tale che $\lVert \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{q}) \rVert < \sqrt{2}$ ogni volta che $\lVert \mathbf{p} - \mathbf{q} \rVert < \delta$. Per i versori, $\lVert \mathbf{u} - \mathbf{w} \rVert^2 = 2 - 2\,\mathbf{u} \cdot \mathbf{w}$, quindi in questo caso $\boldsymbol{\varphi}(\mathbf{p}) \cdot \boldsymbol{\varphi}(\mathbf{q}) > 0$. L'insieme $K$ è limitato: sia $D$ il suo diametro. Scegliamo un intero $n$ con $D/n < \delta$. Per $\mathbf{p} \in K$ poniamo $\mathbf{p}_k = \mathbf{p}_0 + \frac{k}{n}(\mathbf{p} - \mathbf{p}_0)$ per $k = 0, \dots, n$. Questi punti stanno in $K$ perché $K$ è convesso, e $\lVert \mathbf{p}_k - \mathbf{p}_{k-1} \rVert \le D/n < \delta$. Definiamo
$$ \theta(\mathbf{p}) = \theta_0 + \sum_{k=1}^{n} \operatorname{ang}\big(\boldsymbol{\varphi}(\mathbf{p}_{k-1}), \boldsymbol{\varphi}(\mathbf{p}_k)\big) . $$
Per l'@eq:gpc-ang-step e per induzione su $k$, $\boldsymbol{\varphi}(\mathbf{p}_k) = \mathbf{e}(\theta_0 + \text{i primi } k \text{ termini})$, quindi $\boldsymbol{\varphi}(\mathbf{p}) = \mathbf{e}(\theta(\mathbf{p}))$. Ogni $\mathbf{p}_k$ dipende con continuità da $\mathbf{p}$, e ogni coppia di valori consecutivi ha prodotto scalare positivo, quindi ogni termine è continuo in $\mathbf{p}$. Per $\mathbf{p} = \mathbf{p}_0$ tutti i termini sono $\operatorname{ang}(\mathbf{u}, \mathbf{u}) = 0$, quindi $\theta(\mathbf{p}_0) = \theta_0$.
:::

::: lean thm:gpc-lifting
:::

Per una curva regolare su $[a, b]$ usiamo il teorema con $K = [a, b]$. Due funzioni angolo della stessa curva differiscono di una costante $2\pi k$, poiché per l'unicità ognuna è determinata dal suo valore in $a$. Su un intervallo aperto, le funzioni angolo esistono comunque: si costruiscono su una successione crescente di intervalli compatti e coincidono per l'unicità. La @sec:gpc-rotation-index usa il teorema su un rettangolo, e la @sec:gpc-turning-tangents su un triangolo.

::: proposition prop:gpc-angle-derivative (La derivata dell'angolo è la curvatura)
Sia $\boldsymbol{\beta}$ una curva piana di classe $C^2$ con velocità unitaria e sia $\theta$ una sua funzione angolo. Allora $\theta$ è di classe $C^1$ e $\theta' = \kappa_s$.
:::

::: proof
Fissiamo $s_1$. Per $s$ vicino a $s_1$, $\mathbf{T}(s_1) \cdot \mathbf{T}(s) > 0$, e $\theta(s_1) + \operatorname{ang}(\mathbf{T}(s_1), \mathbf{T}(s))$ è lì una funzione angolo per l'@eq:gpc-ang-step. Coincide con $\theta$ in $s_1$, quindi per l'unicità è uguale a $\theta$ vicino a $s_1$. L'arcoseno ha derivata $1/\sqrt{1 - y^2}$, e $\det(\mathbf{T}(s_1), \mathbf{T}(s)) = 0$ in $s = s_1$. Quindi $\theta'(s_1) = \det(\mathbf{T}(s_1), \mathbf{T}'(s_1)) = \kappa_s(s_1)$, e $\kappa_s$ è continua.
:::

::: lean prop:gpc-angle-derivative
:::

## Curve dalla loro curvatura

Nello spazio, il Capitolo 1 ha avuto bisogno di un teorema sui sistemi lineari per ricostruire una curva da $\kappa$ e $\tau$. Nel piano, l'angolo trasforma il problema in due integrazioni, e non serve alcuna condizione $\kappa > 0$.

::: theorem thm:gpc-plane-fundamental (Teorema fondamentale per le curve piane)
Sia $\kappa$ continua su un intervallo $I$, sia $s_0 \in I$, sia $\mathbf{p}_0 \in \mathbb{R}^2$ e $\theta_0 \in \mathbb{R}$. Poniamo
$$ \theta(s) = \theta_0 + \int_{s_0}^{s} \kappa(u)\,du , \qquad \boldsymbol{\beta}(s) = \mathbf{p}_0 + \int_{s_0}^{s} \mathbf{e}(\theta(u))\,du . $$ {#eq:gpc-rebuild}
Allora $\boldsymbol{\beta}$ è una curva di classe $C^2$ con velocità unitaria e curvatura orientata $\kappa$, con $\boldsymbol{\beta}(s_0) = \mathbf{p}_0$ e $\mathbf{T}(s_0) = \mathbf{e}(\theta_0)$. Ogni curva con velocità unitaria su $I$ e curvatura orientata $\kappa$ è l'immagine di $\boldsymbol{\beta}$ per un moto rigido proprio.
:::

::: proof
Per il teorema fondamentale del calcolo, $\boldsymbol{\beta}' = \mathbf{e}(\theta)$, che ha lunghezza $1$, e $\mathbf{T}' = \theta'\,J\mathbf{e}(\theta) = \kappa\,J\mathbf{T}$. Quindi $\boldsymbol{\beta}$ ha curvatura orientata $\kappa$, e i valori in $s_0$ sono quelli giusti.

Sia $\tilde{\boldsymbol{\beta}}$ un'altra curva con velocità unitaria e curvatura orientata $\kappa$, e sia $\tilde\theta$ una sua funzione angolo. Per la @prop:gpc-angle-derivative, $\tilde\theta' = \kappa = \theta'$, quindi $\tilde\theta = \theta + c$ per una costante $c$. Sia $R$ la rotazione di angolo $c$, in modo che $R\,\mathbf{e}(\alpha) = \mathbf{e}(\alpha + c)$. Allora $\tilde{\mathbf{T}} = \mathbf{e}(\theta + c) = R\mathbf{T}$, quindi $\tilde{\boldsymbol{\beta}} - R\boldsymbol{\beta}$ ha derivata $\mathbf{0}$ ed è una costante $\mathbf{b}$. L'applicazione $\mathbf{x} \mapsto R\mathbf{x} + \mathbf{b}$ è un moto rigido proprio (@def:scv-rigid-motion).
:::

::: lean thm:gpc-plane-fundamental
:::

::: example ex:gpc-clothoid (La spirale di Eulero)
Prendi $\kappa(s) = s$ con $s_0 = 0$, $\mathbf{p}_0 = \mathbf{0}$ e $\theta_0 = 0$. Allora $\theta(s) = s^2/2$ e
$$ \boldsymbol{\beta}(s) = \Big( \int_0^s \cos\frac{u^2}{2}\,du , \; \int_0^s \sin\frac{u^2}{2}\,du \Big) . $$
Questa curva, la [spirale di Eulero]{.idx} o clothoid, ha curvatura proporzionale alla lunghezza d'arco, quindi chi progetta strade e ferrovie la usa per collegare un tratto rettilineo a una curva. La sostituzione $w = u^2/2$ trasforma il primo integrale in $\int \cos w\,(2w)^{-1/2}\,dw$. Sugli intervalli tra gli zeri di $\cos w$ i pezzi di questo integrale hanno segni alterni e decrescono, quindi l'integrale converge per $s \to \infty$, e lo stesso vale per il secondo. I limiti sono gli integrali di Fresnel, tutti e due uguali a $\sqrt{\pi}/2$, un valore che diamo senza dimostrazione. La curva tende ai punti $\pm(\sqrt{\pi}/2, \sqrt{\pi}/2)$, poiché $\kappa$ è dispari e $\boldsymbol{\beta}(-s) = -\boldsymbol{\beta}(s)$. La @fig:gpc-angle mostra la curva e la sua funzione angolo.
:::

::: figure fig:gpc-angle {fig=g3-gpc-angle width=1.0}
A sinistra: la spirale di Eulero dell'@ex:gpc-clothoid per $-3.5 \le s \le 3.5$, con il suo versore tangente in $s = -2, -1, 0, 1, 2$. A destra: la sua funzione angolo $\theta(s) = s^2/2$. In $s = \pm\sqrt{2\pi} \approx \pm 2.51$ l'angolo è $\pi$, e il versore tangente è $(-1, 0)$.
:::

Per una $\kappa$ generica, gli integrali dell'@eq:gpc-rebuild non hanno una forma chiusa. Un computer li approssima con una formula di quadratura, che è più semplice del metodo di Runge-Kutta dell'@alg:scv-rebuild.

::: check chk:gpc-signed
1. Calcola la curvatura orientata della parabola $(t, t^2)$ e di $(t, -t^2)$ in $t = 0$.
2. Usa l'@eq:gpc-rebuild con $\kappa(s) = 1/(1 + s^2)$, $s_0 = 0$, $\mathbf{p}_0 = \mathbf{0}$ e $\theta_0 = 0$. Dimostra che $\boldsymbol{\beta}(s) = (\operatorname{arsinh} s, \sqrt{1 + s^2} - 1)$, un pezzo del grafico di $\cosh x - 1$.
3. Una funzione angolo di una curva su $[0, 1]$ ha $\theta(0) = 0.3$. Quali valori può assumere un'altra funzione angolo della stessa curva in $0$?
:::
