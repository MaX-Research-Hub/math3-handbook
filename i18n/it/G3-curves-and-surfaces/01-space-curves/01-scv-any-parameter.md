---
title: Curvatura e torsione con un parametro qualsiasi
source: content/G3-curves-and-surfaces/01-space-curves/01-scv-any-parameter.md
source_hash: "16739c05"
translator: agent
reviewed_by: ""
---

N2 ha definito il triedro di Frenet, la curvatura e la torsione di una curva parametrizzata per lunghezza d'arco (@def:frenet-frame e @def:torsion). Quasi nessuna curva è data per lunghezza d'arco. L'elica è un'eccezione, e perfino per la cubica sghemba $(t, t^2, t^3)$ la lunghezza d'arco è un integrale senza forma chiusa. Ci servono quindi formule nel parametro con cui la curva è data. N2 ha trovato la curvatura con un parametro qualsiasi (@prop:curvature-plane-formula) e ha lasciato la torsione come esercizio. Questa sezione dimostra tutte e due le formule insieme al triedro.

## Il contesto

In questo libro una curva è un'applicazione $\boldsymbol{\gamma} : I \to \mathbb{R}^3$ su un intervallo aperto $I$, di classe $C^3$ se non diciamo altro, e [[regular-curve|regolare]]: $\boldsymbol{\gamma}'(t) \ne \mathbf{0}$ per ogni $t$. Indichiamo con $v = \lVert \boldsymbol{\gamma}' \rVert$ la sua velocità. Per il @thm:arc-length-parametrization la lunghezza d'arco $s(t) = \int_{t_0}^t v(u)\,du$ ha derivata $v > 0$, quindi è invertibile, e $\boldsymbol{\beta}(s) = \boldsymbol{\gamma}(t(s))$ è una curva di velocità unitaria con la stessa immagine. Il triedro, la curvatura e la torsione di $\boldsymbol{\gamma}$ in $t$ sono quelli di $\boldsymbol{\beta}$ in $s(t)$. Gli apici su $\boldsymbol{\gamma}$ e sulle funzioni di $t$ indicano derivate rispetto a $t$.

La regola della catena dà $d/dt = v\,d/ds$. Quindi le equazioni di Frenet dell'@eq:cur-frenet, scritte in $t$, hanno in più un fattore $v$:
$$ \mathbf{T}' = v\kappa\mathbf{N} , \qquad \mathbf{N}' = -v\kappa\mathbf{T} + v\tau\mathbf{B} , \qquad \mathbf{B}' = -v\tau\mathbf{N} . $$ {#eq:scv-frenet-t}

## Le formule

::: theorem thm:scv-any-parameter (Triedro, curvatura e torsione con un parametro qualsiasi)
Sia $\boldsymbol{\gamma}$ una curva regolare di classe $C^3$ con velocità $v$. La sua curvatura è positiva in $t$ se e solo se $\boldsymbol{\gamma}'(t) \times \boldsymbol{\gamma}''(t) \ne \mathbf{0}$. In un punto di questo tipo
$$ \mathbf{T} = \frac{\boldsymbol{\gamma}'}{v} , \qquad \mathbf{B} = \frac{\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert} , \qquad \mathbf{N} = \mathbf{B} \times \mathbf{T} , $$ {#eq:scv-frame-any}
$$ \kappa = \frac{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert}{v^3} , \qquad \tau = \frac{\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''')}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2} . $$ {#eq:scv-kappa-tau-any}
:::

::: proof
Poiché $\boldsymbol{\gamma}' = v\mathbf{T}$, la regola del prodotto e l'@eq:scv-frenet-t danno
$$ \boldsymbol{\gamma}'' = v'\mathbf{T} + v\mathbf{T}' = v'\mathbf{T} + v^2\kappa\mathbf{N} . $$
Quindi $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = vv'\,\mathbf{T} \times \mathbf{T} + v^3\kappa\,\mathbf{T} \times \mathbf{N} = v^3\kappa\mathbf{B}$, perché $\mathbf{T} \times \mathbf{T} = \mathbf{0}$. Questo vettore è $\mathbf{0}$ esattamente quando $\kappa = 0$, e altrimenti la sua lunghezza è $v^3\kappa$ e la sua direzione è $\mathbf{B}$. Da qui si ricavano $\kappa$, $\mathbf{B}$ e $\mathbf{N} = \mathbf{B} \times \mathbf{T}$, poiché $\mathbf{T}, \mathbf{N}, \mathbf{B}$ è una base ortonormale positiva. Deriviamo ancora una volta e usiamo di nuovo @eq:scv-frenet-t:
$$ \boldsymbol{\gamma}''' = (v'' - v^3\kappa^2)\mathbf{T} + \big(v v'\kappa + (v^2\kappa)'\big)\mathbf{N} + v^3\kappa\tau\,\mathbf{B} . $$
Il determinante con colonne $\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}'''$ è il prodotto misto $(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}'''$ (@prop:triple-product). Conta solo la componente lungo $\mathbf{B}$ di $\boldsymbol{\gamma}'''$, e il prodotto è $v^3\kappa \cdot v^3\kappa\tau = v^6\kappa^2\tau$. Dividendo per $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = v^6\kappa^2$ si ottiene $\tau$.
:::

::: lean thm:scv-any-parameter
:::

La dimostrazione spiega anche la forma delle formule. La velocità è diretta come $\mathbf{T}$. L'accelerazione $\boldsymbol{\gamma}''$ ha una parte tangenziale $v'\mathbf{T}$, che cambia solo il modulo della velocità, e una parte normale $v^2\kappa\mathbf{N}$, l'accelerazione centripeta di un'auto che percorre una curva di raggio $1/\kappa$ alla velocità $v$. Il piano generato da $\boldsymbol{\gamma}'$ e $\boldsymbol{\gamma}''$ è il piano in cui la curva si piega, e solo la derivata terza può uscirne.

## Esempi

::: example ex:scv-twisted-cubic (La cubica sghemba)
Per $\boldsymbol{\gamma}(t) = (t, t^2, t^3)$,
$$ \boldsymbol{\gamma}' = (1, 2t, 3t^2) , \qquad \boldsymbol{\gamma}'' = (0, 2, 6t) , \qquad \boldsymbol{\gamma}''' = (0, 0, 6) , \qquad \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6t^2, -6t, 2) . $$
Quindi $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = 4(9t^4 + 9t^2 + 1)$ e $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = 12$. Per il @thm:scv-any-parameter,
$$ \kappa(t) = \frac{2\sqrt{9t^4 + 9t^2 + 1}}{(1 + 4t^2 + 9t^4)^{3/2}} , \qquad \tau(t) = \frac{3}{9t^4 + 9t^2 + 1} . $$
In $t = 0$ il triedro è la base standard, $\kappa = 2$ e $\tau = 3$. La torsione è positiva ovunque, massima in $t = 0$, e tende a $0$ al crescere di $|t|$, dove la curva diventa quasi piana. La @fig:scv-twisted-cubic mostra la curva con le sue ombre sui piani coordinati.
:::

::: figure fig:scv-twisted-cubic {fig=g3-scv-twisted-cubic width=0.6}
La cubica sghemba $(t, t^2, t^3)$ per $|t| \le 1.1$ e le sue tre ombre: la parabola $y = x^2$ sul pavimento, la cubica $z = x^3$ sulla parete di fondo e la cuspide $z^2 = y^3$ sulla parete laterale. La @sec:scv-canonical mostra che ogni curva con $\kappa > 0$ e $\tau \ne 0$ ha queste tre ombre vicino a ogni punto.
:::

::: example ex:scv-viviani (Curva di Viviani)
La curva $\boldsymbol{\gamma}(t) = (1 + \cos t, \sin t, 2\sin(t/2))$, $0 \le t \le 4\pi$, della @fig:scv-opening sta sulla sfera $x^2 + y^2 + z^2 = 4$, poiché $(1 + \cos t)^2 + \sin^2 t = 2 + 2\cos t = 4 - 4\sin^2(t/2)$. Sta anche sul cilindro $(x - 1)^2 + y^2 = 1$, quindi è l'intersezione di una sfera e di un cilindro che la tocca dall'interno. Le sue derivate sono
$$ \boldsymbol{\gamma}' = (-\sin t, \cos t, \cos\tfrac{t}{2}) , \qquad \boldsymbol{\gamma}'' = (-\cos t, -\sin t, -\tfrac12\sin\tfrac{t}{2}) , \qquad \boldsymbol{\gamma}''' = (\sin t, -\cos t, -\tfrac14\cos\tfrac{t}{2}) . $$
Un calcolo dà $v^2 = 1 + \cos^2(t/2) = (3 + \cos t)/2$, $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = (13 + 3\cos t)/8$ e $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = \frac34\cos(t/2)$. Quindi
$$ \kappa(t) = \frac{\sqrt{13 + 3\cos t}}{(3 + \cos t)^{3/2}} , \qquad \tau(t) = \frac{6\cos(t/2)}{13 + 3\cos t} . $$
Per $t = 0$, $\kappa = 1/2$ e $\tau = 3/8$. La curvatura non è mai minore di $1/2$, la curvatura di una circonferenza massima della sfera. La @sec:scv-special mostra che è così per ogni curva su una sfera di raggio 2.
:::

I numeri di questi esempi sono i primi che il programma della @sec:scv-numeric controlla. L'@alg:scv-frame è il @thm:scv-any-parameter scritto come algoritmo.

::: algorithm alg:scv-frame (Il triedro di Frenet da tre derivate)
Input: le derivate $\mathbf{d}_1 = \boldsymbol{\gamma}'(t)$, $\mathbf{d}_2 = \boldsymbol{\gamma}''(t)$, $\mathbf{d}_3 = \boldsymbol{\gamma}'''(t)$ e una tolleranza $\varepsilon > 0$.

1. Poni $v = \lVert \mathbf{d}_1 \rVert$ e $\mathbf{c} = \mathbf{d}_1 \times \mathbf{d}_2$. Se $v \le \varepsilon$ oppure $\lVert \mathbf{c} \rVert \le \varepsilon v^2$, fermati: il triedro non è definito in $t$.
2. Poni $\mathbf{T} = \mathbf{d}_1/v$, $\mathbf{B} = \mathbf{c}/\lVert \mathbf{c} \rVert$ e $\mathbf{N} = \mathbf{B} \times \mathbf{T}$.
3. Poni $\kappa = \lVert \mathbf{c} \rVert/v^3$ e $\tau = (\mathbf{c} \cdot \mathbf{d}_3)/\lVert \mathbf{c} \rVert^2$, e restituisci $\mathbf{T}, \mathbf{N}, \mathbf{B}, \kappa, \tau$.
:::

::: lean alg:scv-frame
:::

```go file=examples/G3/frenet/frenet.go region=frame
// FrameOf returns the Frenet frame, the curvature and the torsion at a point where the curve has the derivatives
// d1, d2 and d3. The second result is false when d1 x d2 is 0 (to the tolerance eps), so that the frame is not
// defined there.
func FrameOf(d1, d2, d3 Vec, eps float64) (Frame, bool) {
    v := d1.Norm()
    c := d1.Cross(d2)
    cn := c.Norm()
    if v <= eps || cn <= eps*v*v {
        return Frame{}, false
    }
    t := d1.Scale(1 / v)
    b := c.Scale(1 / cn)
    n := b.Cross(t)
    kappa := cn / (v * v * v)
    tau := c.Dot(d3) / (cn * cn)
    return Frame{T: t, N: n, B: b, Kappa: kappa, Tau: tau}, true
}
```

Quando la curva è data solo come funzione, le derivate si possono ottenere con le differenze centrali: $\boldsymbol{\gamma}'(t) \approx (\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t - h))/(2h)$ e rapporti analoghi per la seconda e la terza derivata, ognuno con un errore dell'ordine di $h^2$. La funzione `Derivatives` del pacchetto fa questo. Con $h = 10^{-3}$ trova $\kappa$ e $\tau$ della cubica sghemba e della curva di Viviani con cinque decimali.

## Torsione nulla, e un avvertimento

Il numeratore di $\tau$ è $0$ quando $\boldsymbol{\gamma}'$, $\boldsymbol{\gamma}''$ e $\boldsymbol{\gamma}'''$ sono complanari. Per la @prop:cur-torsion-zero-planar, una curva con $\kappa > 0$ e $\tau = 0$ ovunque sta in un piano, e l'@exr:scv-planar-det chiede lo stesso con il determinante. La condizione $\kappa > 0$ non si può eliminare.

::: example ex:scv-flat-pieces (Torsione nulla, ma curva non piana)
Sia $\boldsymbol{\gamma}(t) = (t, e^{-1/t^2}, 0)$ per $t > 0$, $\boldsymbol{\gamma}(0) = \mathbf{0}$ e $\boldsymbol{\gamma}(t) = (t, 0, e^{-1/t^2})$ per $t < 0$. La funzione $e^{-1/t^2}$, prolungata con $0$ in $t = 0$, ha tutte le derivate nulle in $0$. Quindi $\boldsymbol{\gamma}$ è di classe $C^\infty$ e regolare, e $\boldsymbol{\gamma}''(0) = \mathbf{0}$. Per $t > 0$ la curva sta nel piano $z = 0$, e per $t < 0$ nel piano $y = 0$. Quindi la sua torsione è $0$ per ogni $t \ne 0$, ma la curva intera non sta in nessun piano. Il triedro salta in $t = 0$: $\mathbf{N}$ è $(0, 1, 0)$ da un lato e $(0, 0, 1)$ dall'altro.
:::

Quindi ogni teorema sul triedro in questo capitolo suppone $\kappa > 0$. Un punto con $\kappa = 0$ è un punto di flesso della curva, e lì il triedro potrebbe non estendersi in modo continuo.

::: check chk:scv-any-parameter
1. Calcola $\kappa$ e $\tau$ dell'elica $(2\cos t, 2\sin t, t)$ con il @thm:scv-any-parameter, e confronta con l'@ex:cur-helix-frenet.
2. Perché $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$ non cambia direzione, ma cambia lunghezza, quando la curva è percorsa al doppio della velocità, $t \mapsto \boldsymbol{\gamma}(2t)$?
3. La curva $(\cos t, \sin t, \cos 2t)$ sta sul cilindro $x^2 + y^2 = 1$. Calcola la sua torsione in $t = \pi/4$.
:::
