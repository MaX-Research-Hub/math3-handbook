---
title: Soluzioni
source: content/G3-curves-and-surfaces/01-space-curves/solutions.md
source_hash: "e247601a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:scv-any-parameter
1. $\boldsymbol{\gamma}' = (-2\sin t, 2\cos t, 1)$, $\boldsymbol{\gamma}'' = (-2\cos t, -2\sin t, 0)$ e $\boldsymbol{\gamma}''' = (2\sin t, -2\cos t, 0)$. Quindi $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (2\sin t, -2\cos t, 4)$, con $\lVert \cdot \rVert^2 = 20$, e il determinante è $4$. Allora $\kappa = \sqrt{20}/5^{3/2} = 2/5$ e $\tau = 4/20 = 1/5$. L'@ex:cur-helix-frenet con $r = 2$ e $c = 1$ dà $r/(r^2 + c^2) = 2/5$ e $c/(r^2 + c^2) = 1/5$.
2. Per $\boldsymbol{\delta}(t) = \boldsymbol{\gamma}(2t)$, vale $\boldsymbol{\delta}' = 2\boldsymbol{\gamma}'$ e $\boldsymbol{\delta}'' = 4\boldsymbol{\gamma}''$, quindi $\boldsymbol{\delta}' \times \boldsymbol{\delta}'' = 8\,\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$. La binormale è la stessa, e il fattore $8$ si semplifica con $\lVert \boldsymbol{\delta}' \rVert^3 = 8\lVert \boldsymbol{\gamma}' \rVert^3$ in $\kappa$.
3. Per $t = \pi/4$: $\boldsymbol{\gamma}' = (-\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}, -2)$, $\boldsymbol{\gamma}'' = (-\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}, 0)$, $\boldsymbol{\gamma}''' = (\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}, 8)$. Il prodotto vettoriale è $(-\sqrt{2}, \sqrt{2}, 1)$, con quadrato della norma $5$, e il suo prodotto scalare con $\boldsymbol{\gamma}'''$ è $-1 - 1 + 8 = 6$. Quindi $\tau = 6/5$.
:::

::: answer chk:scv-canonical
1. In $t = 0$ il punto è $(1, 0, 0)$, $\boldsymbol{\gamma}' = (0, 1, 1)$ e $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, -1, 1)$. Il piano normale è $y + z = 0$ e il piano osculatore è $z = y$.
2. Per l'@eq:scv-canonical la coordinata $\mathbf{B}$ di $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$ è $\kappa\tau s^3/6 + O(s^4)$. È negativa per $s > 0$ piccolo, quindi il punto sta dal lato verso cui punta $-\mathbf{B}$.
3. La distanza dalla retta tangente è la lunghezza della parte ortogonale a $\mathbf{T}$, cioè di $(\kappa s^2/2 + O(s^3))\mathbf{N} + O(s^3)\mathbf{B}$. Questa lunghezza è $\kappa s^2/2 + O(s^3)$.
:::

::: answer chk:scv-rigid-motions
1. La prima applicazione ha matrice con righe $(0, 1, 0)$, $(1, 0, 0)$, $(0, 0, 1)$, di determinante $-1$, quindi è impropria. La seconda è una rotazione di $\pi$ attorno all'asse $z$, di determinante $1$, seguita da una traslazione, quindi è propria.
2. No. L'applicazione $M(\mathbf{x}) = \lVert \mathbf{x} \rVert\,\mathbf{e}_1$ conserva le norme, ma $M(\mathbf{e}_1) = M(\mathbf{e}_2)$ mentre $\lVert \mathbf{e}_1 - \mathbf{e}_2 \rVert = \sqrt{2}$.
3. La curva è l'immagine della cubica sghemba con la riflessione $(x, y, z) \mapsto (-x, y, z)$, che è impropria. Per la @prop:scv-invariance la sua torsione in $t = 0$ è $-3$, il negativo del valore nell'@ex:scv-twisted-cubic.
:::

::: answer chk:scv-linear-ode
1. $y_0 = 1$, $y_1 = 1 + s^2$, $y_2 = 1 + s^2 + s^4/2$, $y_3 = 1 + s^2 + s^4/2 + s^6/6$. Queste sono le somme parziali di $e^{s^2}$ e $(e^{s^2})' = 2se^{s^2}$.
2. La funzione $\mathbf{0}$ è una soluzione e per il @thm:scv-linear-ode è l'unica.
3. $Z = X - Y$ risolve $Z' = A(s)Z$ con $Z(s_1) = \mathbf{0}$. Applica la parte 2 con $s_0 = s_1$.
:::

::: answer chk:scv-fundamental
1. Per il @cor:scv-helix-unique, le curve con $\kappa = 2$ e $\tau = 0$ sono le circonferenze di raggio $1/2$, percorse a velocità unitaria. Le curve con $\kappa = 1$ e $\tau = -1$ sono le eliche con $r = 1/2$ e $c = -1/2$, che girano verso sinistra, a meno di un moto proprio.
2. Si ottiene $F(F')^{\mathsf T} = FF^{\mathsf T}K^{\mathsf T} = -PK$. Senza di esso il sistema è $P' = KP + PK^{\mathsf T}$, e $I$ lo risolve solo se $K + K^{\mathsf T} = 0$.
3. La torsione salta in $0$, quindi il teorema non si applica su $\mathbb{R}$. Applicalo su $(-\infty, 0]$ e su $[0, \infty)$, con lo stesso punto e il stesso triedro in $0$. Per $s \le 0$ la curva percorre una circonferenza unitaria. Per $s \ge 0$ lascia il piano della circonferenza seguendo un'elica con $r = c = 1/2$, tangente alla circonferenza nel punto di giunzione. La curva è di classe $C^2$ ma non $C^3$ in $0$.
:::

::: answer chk:scv-special
1. Allora $\rho' = 0$. Dove $\tau \ne 0$, l'@eq:scv-spherical dà $\rho\tau = 0$, il che è falso. Quindi $\tau = 0$ ovunque, la curva è piana ed è una circonferenza. Il suo raggio $1/\kappa$ è al più $r$.
2. No. Per l'@ex:scv-twisted-cubic, $\tau/\kappa$ vale $3/2$ in $t = 0$ e $3 \cdot 14^{3/2}/(38\sqrt{19}) \approx 0.95$ in $t = 1$, quindi non è costante (@thm:scv-lancret).
3. Tutti i centri di curvatura coincidono col centro della circonferenza, quindi l'evoluta è un punto solo. Questo non contraddice la @prop:scv-evolute-centres, la cui condizione $\kappa' \ne 0$ qui non vale.
:::

::: answer chk:scv-numeric
1. Il $\mathbf{B}$ calcolato, normalizzato, non è necessariamente ortogonale a $\mathbf{T}$ e $\mathbf{N}$. Il vettore $\mathbf{T} \times \mathbf{N}$ è un versore ortogonale a tutti e due e rende il triedro corretta.
2. Qui $\omega = 1$ e $L = 10^6 \cdot 0.01 = 10^4$, quindi la deriva è circa $10^4 \cdot 10^{-10}/72 \approx 1.4 \times 10^{-8}$.
:::

## Soluzioni

::: solution exr:scv-three-curves
1. $\boldsymbol{\gamma}' = 3(1 - t^2, 2t, 1 + t^2)$ ha lunghezza $3\sqrt{2}(1 + t^2)$ e $\kappa = \tau = 1/(3(1 + t^2)^2)$.
2. $\boldsymbol{\gamma}' = (e^t, -e^{-t}, \sqrt{2})$ ha lunghezza $e^t + e^{-t} = 2\cosh t$ e $\kappa = \sqrt{2}/(4\cosh^2 t)$, $\tau = -\kappa$.
3. $\boldsymbol{\gamma}' = (\sinh t, \cosh t, 1)$ ha lunghezza $\sqrt{2}\cosh t$ e $\kappa = \tau = 1/(2\cosh^2 t)$.

In ogni caso $\tau/\kappa = \pm 1$ è costante, quindi tutte e tre sono eliche generalizzate, con $\theta = \pi/4$ oppure $3\pi/4$. Gli assi sono $(0, 0, 1)$, $(1, -1, 0)/\sqrt{2}$ e $(0, 1, 0)$: per esempio, nel terzo caso $\mathbf{T} \cdot (0, 1, 0) = 1/\sqrt{2}$.
:::

::: solution exr:scv-twisted-cubic-planes
Per $t = 1$ il punto è $(1, 1, 1)$, $\boldsymbol{\gamma}' = (1, 2, 3)$ e $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6, -6, 2)$. Quindi $\mathbf{T} \parallel (1, 2, 3)$, $\mathbf{B} \parallel (3, -3, 1)$ e $\mathbf{N} \parallel \mathbf{B} \times \mathbf{T} \parallel (-11, -8, 9)$. Il piano osculatore è $3x - 3y + z = 1$, il piano normale è $x + 2y + 3z = 6$ e il piano rettificatore è $11x + 8y - 9z = 10$.
:::

::: solution exr:scv-rigid-matrix
1. La matrice $Q$ con colonne $\mathbf{T}$, $\mathbf{N}$, $\mathbf{B}$ manda in questi vettori $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$. Quindi $M(x, y, z) = (z + 1, \, x + 2, \, y + 3)$. La matrice $Q$ permuta ciclicamente le coordinate e $\det Q = 1$.
2. Sia $Q = F_2^{\mathsf T}F_1$. È un prodotto di matrici ortogonali, quindi è ortogonale, e $\det Q = \det F_2 \det F_1 = 1$ poiché tutti e due i triedri sono propri. Il vettore $F_1\mathbf{T}_1$ ha componenti $\mathbf{T}_1 \cdot \mathbf{T}_1$, $\mathbf{N}_1 \cdot \mathbf{T}_1$, $\mathbf{B}_1 \cdot \mathbf{T}_1$, quindi è $\mathbf{e}_1$, e $Q\mathbf{T}_1 = F_2^{\mathsf T}\mathbf{e}_1 = \mathbf{T}_2$. Nello stesso modo $Q\mathbf{N}_1 = \mathbf{N}_2$ e $Q\mathbf{B}_1 = \mathbf{B}_2$, e $M(\mathbf{p}_1) = \mathbf{p}_2$. Per la @prop:scv-rigid-form ogni moto rigido è $\mathbf{x} \mapsto Q'\mathbf{x} + \mathbf{b}$. Le immagini di una base determinano $Q'$, e poi l'immagine di $\mathbf{p}_1$ determina $\mathbf{b}$, quindi $M$ è unico.
:::

::: solution exr:scv-evolute-parabola
Per $\boldsymbol{\gamma}(t) = (t, t^2/2)$, vale $\boldsymbol{\gamma}' = (1, t)$ e $\boldsymbol{\gamma}'' = (0, 1)$, quindi $\kappa = (1 + t^2)^{-3/2}$ e $\mathbf{N} = (-t, 1)/\sqrt{1 + t^2}$. Allora
$$ \mathbf{e} = (t, t^2/2) + (1 + t^2)(-t, 1) = (-t^3, \, 1 + 3t^2/2) . $$
Da $x = -t^3$, vale $t^2 = \lvert x \rvert^{2/3}$, quindi $y = 1 + \tfrac32\lvert x \rvert^{2/3}$. Poiché $\mathbf{e}' = (-3t^2, 3t)$, l'evoluta non è regolare solo in $t = 0$, dove ha una cuspide in $(0, 1)$. Questo è il centro di curvatura del vertice, dove $\kappa' = 0$.
:::

::: solution exr:scv-planar-det
1. Per il @thm:scv-any-parameter la torsione è $0$ ovunque e il triedro è definita ovunque. Dalle equazioni di Frenet nel parametro $t$, $\mathbf{B}' = -\tau v\mathbf{N} = \mathbf{0}$, quindi $\mathbf{B}$ è un vettore costante $\mathbf{B}_0$. Allora $(\boldsymbol{\gamma} \cdot \mathbf{B}_0)' = \boldsymbol{\gamma}' \cdot \mathbf{B}_0 = 0$ e $\boldsymbol{\gamma}$ sta in un piano ortogonale a $\mathbf{B}_0$.
2. Tutte le derivate di $e^{-1/t^2}$ tendono a $0$ per $t \to 0$, quindi $\boldsymbol{\gamma}$ è di classe $C^\infty$ con $\boldsymbol{\gamma}^{(k)}(0) = \mathbf{0}$ per $k \ge 2$. La sua prima coordinata è $t$, quindi è regolare. Per $t > 0$ le tre derivate stanno nel piano $z = 0$ e per $t < 0$ nel piano $y = 0$, quindi il determinante è $0$ lì. In $t = 0$ la derivata seconda è $\mathbf{0}$. I punti $(1, e^{-1}, 0)$, $(2, e^{-1/4}, 0)$ e $\mathbf{0}$ generano il piano $z = 0$, poiché $e^{-1/4} \ne 2e^{-1}$, e $(-1, 0, e^{-1})$ non vi appartiene. L'ipotesi della parte 1 non vale in $t = 0$, dove $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = \mathbf{0}$.
:::

::: solution exr:scv-cone-helix
Qui $\boldsymbol{\gamma}' = (\cos t - t\sin t, \, \sin t + t\cos t, \, 1)$ e $\lVert \boldsymbol{\gamma}' \rVert^2 = 2 + t^2$. Le formule del @thm:scv-any-parameter danno
$$ \kappa = \frac{\sqrt{t^4 + 5t^2 + 8}}{(t^2 + 2)^{3/2}} , \qquad \tau = \frac{t^2 + 6}{t^4 + 5t^2 + 8} . $$
Per $t = 0$, $\tau/\kappa = 3/4$, e per $t = 1$ vale $\tfrac12 \cdot 3^{3/2}/\sqrt{14} \approx 0.69$. Per il @thm:scv-lancret la curva non è un'elica generalizzata.
:::

::: solution exr:scv-log-spiral
Scrivi $\mathbf{T} = (\cos\theta, \sin\theta)$. Allora $\mathbf{T}' = \theta'(-\sin\theta, \cos\theta)$, quindi una curva che gira a sinistra ha $\kappa = \theta'$. Con $\theta(1) = 0$ si ottiene $\theta = \ln s$. Integrando si ha
$$ \boldsymbol{\beta}(s) = \frac{s}{2}\big(\cos\ln s + \sin\ln s, \, \sin\ln s - \cos\ln s\big) = \frac{s}{\sqrt2}\big(\cos(\ln s - \tfrac{\pi}{4}), \, \sin(\ln s - \tfrac{\pi}{4})\big) , $$
e la derivata è $(\cos\ln s, \sin\ln s)$, con $\boldsymbol{\beta}(1) = \tfrac12(1, -1)$. In coordinate polari $r = s/\sqrt{2}$ e $\varphi = \ln s - \pi/4$, quindi $r = (e^{\pi/4}/\sqrt{2})\,e^{\varphi}$. Per il @thm:scv-fundamental con $\tau = 0$, questa è l'unica curva di questo tipo nel piano.
:::

::: solution exr:scv-sphere-curvature
Sia $\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$. Come nella dimostrazione del @thm:scv-spherical, $\mathbf{T} \cdot \mathbf{y} = 0$ e $\mathbf{N} \cdot \mathbf{y} = -\rho$. Quindi $r^2 = \rho^2 + (\mathbf{B} \cdot \mathbf{y})^2 \ge \rho^2$, e $\kappa \ge 1/r$. Se $\kappa = 1/r$ ovunque, allora $\mathbf{B} \cdot \mathbf{y} = 0$ e $\mathbf{c} = \boldsymbol{\beta} + r\mathbf{N}$. Derivando, $\mathbf{0} = \mathbf{T} + r(-\kappa\mathbf{T} + \tau\mathbf{B}) = r\tau\mathbf{B}$, quindi $\tau = 0$. La curva è una circonferenza di raggio $r$ in un piano per $\mathbf{c}$, cioè una circonferenza massima. Una circonferenza massima ha $\kappa = 1/r$.
:::

::: solution exr:scv-exp-skew
La trasposta della serie è la serie di $K^{\mathsf T} = -K$, quindi $\exp(K)^{\mathsf T} = \exp(-K)$. Poiché $K$ e $-K$ commutano, $\exp(K)\exp(-K) = \exp(0) = I$ (@exr:dyn-exp-sum). Quindi $\exp(K)$ è ortogonale. La funzione $t \mapsto \det\exp(tK)$ è continua su $[0, 1]$, assume i valori $\pm 1$ e vale $1$ in $t = 0$, quindi vale $1$ in $t = 1$. La serie è derivabile termine a termine, e si ottiene $F' = K\exp((s - s_0)K)F_0 = KF$.

Per $\kappa$ e $\tau$ costanti, sia $\omega = \sqrt{\kappa^2 + \tau^2}$. Allora $K^3 = -\omega^2 K$ e la somma della serie è
$$ \exp(uK) = I + \frac{\sin\omega u}{\omega}K + \frac{1 - \cos\omega u}{\omega^2}K^2 . $$
La prima riga di $K^2$ è $(-\kappa^2, 0, \kappa\tau)$. Quindi la tangente dell'elica è
$$ \mathbf{T}(s) = \mathbf{T}_0 + \frac{\kappa\sin\omega u}{\omega}\mathbf{N}_0 + \frac{1 - \cos\omega u}{\omega^2}(-\kappa^2\mathbf{T}_0 + \kappa\tau\mathbf{B}_0) , \qquad u = s - s_0 , $$
e il vettore $\tau\mathbf{T} + \kappa\mathbf{B}$, nucleo di $K$, è costante: è la direzione dell'asse.
:::

::: solution exr:scv-cylinder
Poiché $(\boldsymbol{\beta} \cdot \mathbf{u})' = \cos\theta$, vale $\boldsymbol{\beta} \cdot \mathbf{u} = s\cos\theta + c_0$. Allora $\boldsymbol{\beta}_\perp' = \mathbf{T} - \cos\theta\,\mathbf{u}$, di lunghezza $\sqrt{1 - \cos^2\theta} = \sin\theta$, e $\boldsymbol{\beta}_\perp'' = \kappa\mathbf{N}$, poiché $\mathbf{N} \cdot \mathbf{u} = 0$. Questi due vettori sono ortogonali, quindi la curvatura di $\boldsymbol{\beta}_\perp$ è $\kappa\sin\theta/\sin^3\theta = \kappa/\sin^2\theta$. Ora $\boldsymbol{\beta} = \boldsymbol{\beta}_\perp + (s\cos\theta + c_0)\mathbf{u}$ sta sul cilindro generato dalla curva piana $\boldsymbol{\beta}_\perp$ nella direzione $\mathbf{u}$. Se $\kappa$ è costante, $\boldsymbol{\beta}_\perp$ ha curvatura costante, quindi è una circonferenza, e $\boldsymbol{\beta}$ è un'elica circolare.
:::

::: solution exr:scv-osculating-sphere
Sia $\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$. Allora $f' = 2\mathbf{T} \cdot \mathbf{y}$, $f'' = 2(\kappa\mathbf{N} \cdot \mathbf{y} + 1)$ e $f''' = 2(\kappa'\mathbf{N} \cdot \mathbf{y} - \kappa^2\mathbf{T} \cdot \mathbf{y} + \kappa\tau\mathbf{B} \cdot \mathbf{y})$. In $s_0$ queste tre quantità sono $0$ esattamente quando $\mathbf{T} \cdot \mathbf{y} = 0$, $\mathbf{N} \cdot \mathbf{y} = -\rho$ e $\mathbf{B} \cdot \mathbf{y} = \kappa'\rho/(\kappa\tau)$. Con $\kappa' = -\rho'\kappa^2$, l'ultimo valore è $-\rho'\sigma$. Quindi $\mathbf{y} = -\rho\mathbf{N} - \rho'\sigma\mathbf{B}$, che è la tesi.
:::

::: solution exr:scv-bertrand
1. Sia $\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$ una sua compagna. Come nel testo, $a$ è costante e $\bar{\boldsymbol{\beta}}' = (1 - a\kappa)\mathbf{T} + a\tau\mathbf{B}$. Quindi $\bar{\mathbf{T}}$ sta nel piano generato da $\mathbf{T}$ e $\mathbf{B}$, e $\bar{\mathbf{T}}'$ è parallelo a $\bar{\mathbf{N}} = \pm\mathbf{N}$. Allora $(\mathbf{T} \cdot \bar{\mathbf{T}})' = \kappa\mathbf{N} \cdot \bar{\mathbf{T}} + \mathbf{T} \cdot \bar{\mathbf{T}}' = 0$. Quindi $\bar{\mathbf{T}} = \cos\varphi\,\mathbf{T} + \sin\varphi\,\mathbf{B}$ con $\varphi$ costante, e $(1 - a\kappa)\sin\varphi = a\tau\cos\varphi$. Se $\sin\varphi = 0$, allora $a\tau = 0$, il che è falso. Quindi $a\kappa + b\tau = 1$ con $b = a\cot\varphi$. Viceversa, sia $a\kappa + b\tau = 1$ e $\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$. Allora $\bar{\boldsymbol{\beta}}' = \tau(b\mathbf{T} + a\mathbf{B})$, quindi $\bar{\mathbf{T}} = \pm(b\mathbf{T} + a\mathbf{B})/\sqrt{a^2 + b^2}$, e $\bar{\mathbf{T}}'$ è un multiplo di $(b\kappa - a\tau)\mathbf{N}$. Dove $b\kappa \ne a\tau$, vale $\bar\kappa > 0$ e $\bar{\mathbf{N}} = \pm\mathbf{N}$.
2. Per un'elica $\kappa$ e $\tau$ sono costanti. Ogni $a \ne 0$ dà $b = (1 - a\kappa)/\tau$, e $b\kappa \ne a\tau$ a meno che $a = \kappa/(\kappa^2 + \tau^2) = r$. Per $a = r$ la curva $\boldsymbol{\beta} + r\mathbf{N}$ è l'asse dell'elica, una retta. Ogni altro $a \ne 0$ dà una compagna, un'elica con lo stesso asse.
:::

::: solution exr:scv-unique-direct
Dalle equazioni di Frenet per tutte e due le curve,
$$ f' = \kappa\mathbf{N}_1 \cdot \mathbf{T}_2 + \kappa\mathbf{T}_1 \cdot \mathbf{N}_2 + (-\kappa\mathbf{T}_1 + \tau\mathbf{B}_1) \cdot \mathbf{N}_2 + \mathbf{N}_1 \cdot (-\kappa\mathbf{T}_2 + \tau\mathbf{B}_2) - \tau\mathbf{N}_1 \cdot \mathbf{B}_2 - \tau\mathbf{B}_1 \cdot \mathbf{N}_2 , $$
i termini si cancellano a coppie. Quindi $f = f(s_0) = 3$. Ognuno dei tre prodotti scalari tra versori è al più $1$, quindi ognuno vale $1$, e $\mathbf{T}_1 = \mathbf{T}_2$, $\mathbf{N}_1 = \mathbf{N}_2$, $\mathbf{B}_1 = \mathbf{B}_2$. Allora $\boldsymbol{\beta}_1' = \boldsymbol{\beta}_2'$, e le curve coincidono in $s_0$, quindi sono uguali.
:::

::: solution exr:scv-rebuild-compute
In $t = 0$ il punto è $(1, 0, 0)$ e il triedro è $\mathbf{T} = (0, 1, 1)/\sqrt2$, $\mathbf{N} = (1, 0, 0)$, $\mathbf{B} = (0, 1, -1)/\sqrt2$. L'estremo $s = 5$ corrisponde a $t = \operatorname{arsinh}(5/\sqrt2)$, il punto $(3.674235, 3.535534, 1.975437)$. Il test `TestRebuildCatenaryHelix` dà questi errori alla fine.

| $n$ | $h$ | errore |
| --- | --- | --- |
| $25$ | $0.2$ | $4.84 \times 10^{-6}$ |
| $50$ | $0.1$ | $3.16 \times 10^{-7}$ |
| $100$ | $0.05$ | $2.02 \times 10^{-8}$ |

I rapporti sono $15.3$ e $15.7$, vicini a $2^4$, quindi il metodo ha ordine $4$.
:::

::: solution exr:scv-lean
Le prime due parti sono l'ortogonalità della @prop:cross-orthogonal, che Mathlib enuncia come `dot_self_cross` e `dot_cross_self`. La terza parte usa `cross_dot_cross`, l'identità $(\mathbf{a} \times \mathbf{b}) \cdot (\mathbf{c} \times \mathbf{d}) = (\mathbf{a} \cdot \mathbf{c})(\mathbf{b} \cdot \mathbf{d}) - (\mathbf{a} \cdot \mathbf{d})(\mathbf{b} \cdot \mathbf{c})$:

```lean
open Matrix

example (T N : Fin 3 → ℝ) (hT : T ⬝ᵥ T = 1) (hN : N ⬝ᵥ N = 1) (hTN : T ⬝ᵥ N = 0) :
    (T ⨯₃ N) ⬝ᵥ T = 0 ∧ (T ⨯₃ N) ⬝ᵥ N = 0 ∧ (T ⨯₃ N) ⬝ᵥ (T ⨯₃ N) = 1 := by
  refine ⟨?_, ?_, ?_⟩
  · rw [dotProduct_comm]
    exact dot_self_cross T N
  · rw [dotProduct_comm]
    exact dot_cross_self T N
  · rw [cross_dot_cross, hT, hN, dotProduct_comm N T, hTN]
    ring
```

Con $\mathbf{a} = \mathbf{c} = \mathbf{T}$ e $\mathbf{b} = \mathbf{d} = \mathbf{N}$ si ottiene la parte 2 della @prop:cross-orthogonal: $\lVert \mathbf{T} \times \mathbf{N} \rVert^2 = 1 \cdot 1 - 0^2 = 1$.
:::

::: solution exr:scv-frenet-paper
Frenet indica con $a, b, c$ i coseni della tangente, con $\lambda, \mu, \nu$ quelli della normale principale e con $\alpha, \beta, \gamma$ quelli dell'asse del piano osculatore, cioè la nostra binormale. I suoi $\omega$ e $u$ sono gli angoli tra tangenti vicine e tra piani osculatori vicini. Trova $d\lambda = \alpha u - a\omega$, e lo stesso per $\mu, b, \beta$ e $\nu, c, \gamma$. Ponendo $\omega = ds/\rho$ e $u = ds/r$, dove $\rho$ e $r$ sono i raggi della prima e della seconda curvatura, questo diventa $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$. Aggiunge che $d\lambda^2 + d\mu^2 + d\nu^2 = \omega^2 + u^2$, un fatto che Lancret aveva trovato in un altro modo. Nella nostra notazione questo dice $\lVert \mathbf{N}' \rVert^2 = \kappa^2 + \tau^2$. L'articolo trova anche il centro e il raggio della sfera osculatrice, come nell'@exr:scv-osculating-sphere.
:::

::: solution exr:scv-serret-paper
Serret scrive $d\varepsilon$ e $d\eta$ per gli angoli di contingenza e di torsione, e $\rho = ds/d\varepsilon$, $r = ds/d\eta$ per i raggi di curvatura e di torsione. Trova $d\cos\alpha = \cos\xi\,ds/\rho$, $d\cos\lambda = \cos\xi\,ds/r$ e $d\cos\xi = -(\cos\alpha\,d\varepsilon + \cos\lambda\,d\eta)$, con formule analoghe per gli altri due assi. Quindi $\mathbf{T}' = \mathbf{N}/\rho$, $\mathbf{B}' = \mathbf{N}/r$ e $\mathbf{N}' = -\mathbf{T}/\rho - \mathbf{B}/r$. Queste sono le equazioni di Frenet con $\tau = -1/r$: la sua torsione ha segno opposto alla nostra. Dimostra anche che $d\cos\lambda/d\cos\alpha = \rho/r$ per ogni retta fissa, il rapporto tra la prima e la seconda curvatura. Afferma che alcuni di questi risultati erano contenuti in una lettera a Liouville, scritta circa due anni prima. Liouville la pubblicò nelle sue note alla quinta edizione dell'*Application de l'Analyse à la Géométrie* di Monge.
:::

::: solution exr:scv-bertrand-paper
Le superfici le cui generatrici sono le normali principali di infinite curve sono gli elicoidi con un piano direttore. Una superficie così è descritta da una retta che incontra un asse ad angolo retto mentre ruota e sale in modo uniforme. Le curve sono le eliche con quell'asse e quel passo, come nella parte 2 dell'@exr:scv-bertrand. Bertrand trova che una curva ha una compagna esattamente quando una relazione lineare a coefficienti costanti vale tra $1/\rho$ e $1/R$, le sue due curvature, e $a$ è la distanza costante tra le compagne. Questa è $a\kappa + b\tau = 1$. Quando la sua costante è $0$ la relazione diventa $\rho = a$: le curve a curvatura costante hanno compagne, e la compagna è la curva dei loro centri di curvatura. Bertrand attribuisce questo caso a Bouquet. Mostra anche che le normali principali di una curva non formano mai una superficie di secondo grado.
:::
