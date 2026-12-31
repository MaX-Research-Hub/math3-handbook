---
title: Curve piane al calcolatore
source: content/G3-curves-and-surfaces/02-global-plane-curves/07-gpc-numeric.md
source_hash: "29ac3dda"
translator: agent
reviewed_by: ""
---

Un computer memorizza una curva chiusa come un poligono chiuso, cioè i punti $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ di un campione, con $\mathbf{p}_n = \mathbf{p}_0$. Questa sezione calcola la funzione angolo, la curvatura orientata, l'indice di rotazione, l'area e il rapporto isoperimetrico di un poligono così. Per un poligono i teoremi di questo capitolo diventano enunciati esatti su somme finite, e i test dei programmi li verificano sugli esempi del capitolo.

## Angoli di rotazione

Al vertice $\mathbf{p}_i$ il poligono arriva lungo il lato $\mathbf{a} = \mathbf{p}_i - \mathbf{p}_{i-1}$ e parte lungo $\mathbf{b} = \mathbf{p}_{i+1} - \mathbf{p}_i$. Il suo [angolo di rotazione]{.idx} in quel punto è l'angolo orientato $\varepsilon_i \in (-\pi, \pi]$ da $\mathbf{a}$ a $\mathbf{b}$, l'angolo esterno della @sec:gpc-turning-tangents. I due numeri $\mathbf{a} \cdot \mathbf{b} = \lVert\mathbf{a}\rVert\lVert\mathbf{b}\rVert\cos\varepsilon_i$ e $\det(\mathbf{a}, \mathbf{b}) = \lVert\mathbf{a}\rVert\lVert\mathbf{b}\rVert\sin\varepsilon_i$ lo determinano, e l'arcotangente a due argomenti $\operatorname{atan2}(\det, \cdot)$ lo restituisce.

::: algorithm alg:gpc-angle (Funzione angolo e curvatura orientata di un poligono chiuso)
Input: i vertici $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ di un poligono chiuso, senza due vertici consecutivi coincidenti.

1. Per ogni $i$, con indici presi modulo $n$, calcola l'angolo di rotazione $\varepsilon_i = \operatorname{atan2}(\det(\mathbf{a}, \mathbf{b}), \mathbf{a} \cdot \mathbf{b})$ con $\mathbf{a} = \mathbf{p}_i - \mathbf{p}_{i-1}$ e $\mathbf{b} = \mathbf{p}_{i+1} - \mathbf{p}_i$.
2. Poni $\theta_0$ uguale all'angolo del primo lato, in $(-\pi, \pi]$, e $\theta_i = \theta_{i-1} + \varepsilon_i$ per $i = 1, \dots, n - 1$. Allora $\theta_i$ è un angolo del lato da $\mathbf{p}_i$ a $\mathbf{p}_{i+1}$.
3. Stima la curvatura orientata in $\mathbf{p}_i$ con $k_i = \varepsilon_i / \big( \tfrac12(\lVert \mathbf{a} \rVert + \lVert \mathbf{b} \rVert) \big)$, la rotazione per unità di lunghezza.
4. Restituisci $\theta_0, \dots, \theta_{n-1}$ e $k_0, \dots, k_{n-1}$.
:::

::: lean alg:gpc-angle
:::

```go file=examples/G3/planecurve/planecurve.go region=angle
// Turns returns the turning angles of the closed polygon p[0], ..., p[n-1]: turn[i] is the signed angle in
// (-pi, pi] from the edge that ends at p[i] to the edge that starts at p[i].
func Turns(p []Pt) []float64 {
    n := len(p)
    turn := make([]float64, n)
    for i := range p {
        a := p[i].Sub(p[(i+n-1)%n])
        b := p[(i+1)%n].Sub(p[i])
        turn[i] = math.Atan2(a.X*b.Y-a.Y*b.X, a.X*b.X+a.Y*b.Y)
    }
    return turn
}

// Angles returns a continuous angle function along the edges: theta[i] is an angle of the edge from p[i] to
// p[i+1], with theta[0] in (-pi, pi] and theta[i] = theta[i-1] + turn[i].
func Angles(p []Pt) []float64 {
    n := len(p)
    turn := Turns(p)
    theta := make([]float64, n)
    e := p[1%n].Sub(p[0])
    theta[0] = math.Atan2(e.Y, e.X)
    for i := 1; i < n; i++ {
        theta[i] = theta[i-1] + turn[i]
    }
    return theta
}

// Curvature returns the signed curvature at each vertex: the turning angle divided by the mean length of the
// two edges at the vertex.
func Curvature(p []Pt) []float64 {
    n := len(p)
    turn := Turns(p)
    k := make([]float64, n)
    for i := range p {
        a := p[i].Sub(p[(i+n-1)%n]).Norm()
        b := p[(i+1)%n].Sub(p[i]).Norm()
        k[i] = turn[i] / ((a + b) / 2)
    }
    return k
}
```

Il passo 2 è il sollevamento del @thm:gpc-lifting in forma discreta. Un angolo di rotazione in $(-\pi, \pi)$ è la scelta naturale quando il campione è fitto, poiché allora la vera tangente ruota di poco tra due vertici. Il passo 3 è la @prop:gpc-angle-derivative con un rapporto incrementale. Per l'ellisse $(2\cos t, \sin t)$ con $n = 2000$ punti, si ottiene $k = 1.999988$ in $t = 0$ e $k = 0.250000$ in $t = \pi/2$, contro i valori esatti $2$ e $\frac14$ dell'@eq:gpc-ellipse-curvature. Gli estremi locali di $k_0, \dots, k_{n-1}$ in ordine ciclico stanno negli indici $0$, $n/4$, $n/2$ e $3n/4$, i quattro vertici dell'@ex:gpc-ellipse-vertices.

## L'indice di rotazione di un poligono

::: algorithm alg:gpc-rotation-index (Indice di rotazione di un poligono chiuso)
Input: i vertici di un poligono chiuso. Calcola gli angoli di rotazione $\varepsilon_i$ come nell'@alg:gpc-angle e restituisci $\frac{1}{2\pi}\sum_{i=0}^{n-1} \varepsilon_i$ e l'intero più vicino.
:::

::: lean alg:gpc-rotation-index
:::

```go file=examples/G3/planecurve/planecurve.go region=rotation
// RotationIndex returns the sum of the turning angles divided by 2 pi, and the nearest integer. For a closed
// polygon the sum is an integer multiple of 2 pi, so the two agree up to rounding.
func RotationIndex(p []Pt) (float64, int) {
    sum := 0.0
    for _, a := range Turns(p) {
        sum += a
    }
    r := sum / (2 * math.Pi)
    return r, int(math.Round(r))
}
```

Per un poligono chiuso la somma è un multiplo esatto di $2\pi$. L'angolo $\theta_0 + \varepsilon_1 + \dots + \varepsilon_{n-1}$ appartiene all'ultimo lato, e aggiungendo $\varepsilon_0$ lo si riporta al primo lato. Quindi $\theta_0 + \sum \varepsilon_i$ è un angolo del primo lato, come $\theta_0$. Questa è la forma discreta del @thm:gpc-rotation-integer, e non richiede un limite. Per un poligono semplice la somma è $\pm 2\pi$ per il @thm:gpc-hopf-piecewise. Il programma arrotonda solo per togliere gli errori dei calcoli in virgola mobile.

I test campionano curve con $1000$ o $2000$ punti. Una circonferenza percorsa una volta, in senso inverso e due volte dà $1$, $-1$ e $2$. La figura a otto dà $0$ e la limaçon $r = \frac12 + \cos t$ dà $2$, come nell'@ex:gpc-index-examples. La curva $e^{it} + a\,e^{3it}$ dà $1$ per $a = 0.2$ e $a = 0.3$, e $3$ per $a = 0.5$, dove il termine $a\,e^{3it}$ è quello più veloce (@exr:gpc-epicycle-proof). Per $a = 0.2$ la somma calcolata è $1.000000000000$ volte $2\pi$ a dodici cifre.

## Area, lunghezza e rapporto isoperimetrico

L'area di un poligono è la formula dei lacci delle scarpe di N2 (@prop:shoelace), che è l'@eq:gpc-area per un poligono. È positiva quando il poligono è percorso in senso antiorario.

::: algorithm alg:gpc-isoperimetric (Rapporto isoperimetrico di un poligono chiuso)
Input: i vertici di un poligono chiuso semplice.

1. Calcola l'area orientata $A = \frac12 \sum_{i=0}^{n-1} (x_i y_{i+1} - x_{i+1} y_i)$.
2. Calcola la lunghezza $L = \sum_{i=0}^{n-1} \lVert \mathbf{p}_{i+1} - \mathbf{p}_i \rVert$.
3. Restituisci $Q = 4\pi\lvert A \rvert/L^2$.
:::

::: lean alg:gpc-isoperimetric
:::

```go file=examples/G3/planecurve/planecurve.go region=iso
// Area returns the signed area of the closed polygon by the shoelace formula; it is positive when the polygon
// runs counterclockwise.
func Area(p []Pt) float64 {
    n := len(p)
    s := 0.0
    for i := range p {
        q := p[(i+1)%n]
        s += p[i].X*q.Y - q.X*p[i].Y
    }
    return s / 2
}

// Length returns the length of the closed polygon.
func Length(p []Pt) float64 {
    n := len(p)
    s := 0.0
    for i := range p {
        s += p[(i+1)%n].Sub(p[i]).Norm()
    }
    return s
}

// IsoRatio returns 4 pi |A| / L^2, which is at most 1 for a simple closed polygon.
func IsoRatio(p []Pt) float64 {
    l := Length(p)
    return 4 * math.Pi * math.Abs(Area(p)) / (l * l)
}
```

I test confermano la @prop:gpc-polygons: i poligoni regolari danno $Q = 0.604600$, $0.785398$, $0.906900$ e $0.977049$ per $n = 3$, $4$, $6$ e $12$, uguali all'@eq:gpc-polygon-ratio a dodici cifre, e $Q$ cresce da $n = 3$ a $n = 12$. L'ellisse con semiassi $2$ e $1$, campionata con $2000$ punti, ha area $6.28317497$, contro $2\pi = 6.28318531$, e rapporto $Q = 0.841164$. La sua area è leggermente troppo piccola perché il poligono è contenuto nell'ellisse.

Un ultimo test estrae poligoni casuali. Per $n$ lati sceglie $n$ angoli casuali in $[0, 2\pi)$, li ordina e colloca un vertice a una distanza casuale tra $0.5$ e $1.5$ dall'origine in ogni direzione. Se nessuna differenza tra angoli vicini supera $\pi$, il poligono è a stella rispetto all'origine, quindi è semplice. Il test scarta gli altri casi. Su $1000$ estrazioni, i rapporti migliori sono $0.8543$ per $n = 5$, $0.8901$ per $n = 8$ e $0.6247$ per $n = 20$. I poligoni regolari danno $0.8648$, $0.9481$ e $0.9918$. Con più lati un poligono casuale è più frastagliato e il suo rapporto è ancora più lontano da quello della circonferenza.

::: check chk:gpc-numeric
1. Calcola a mano gli angoli di rotazione del quadrato con vertici $(0, 0)$, $(1, 0)$, $(1, 1)$, $(0, 1)$, e l'output dell'@alg:gpc-rotation-index.
2. Perché l'@alg:gpc-angle restituisce una funzione angolo sbagliata per la circonferenza unitaria campionata con soli $n = 2$ punti?
3. L'ellisse campionata con $2000$ punti ha un'area troppo piccola di circa $1.0 \times 10^{-5}$. Stima l'errore per $4000$ punti.
:::
