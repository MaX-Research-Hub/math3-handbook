---
title: Calcolo di confronti
source: content/G8-riemannian-geometry/09-comparison-theorems/09-rtop-computing.md
source_hash: "ca9e125a"
translator: agent
reviewed_by: ""
---

Verifichiamo i teoremi su un ellissoide, dove la curvatura non è costante. Per una cerniera servono due geodetiche da un punto, che è un problema ai valori iniziali, e la distanza dei loro estremi, che è un problema ai valori al contorno. Risolviamo il secondo con il metodo di tiro.

::: algorithm alg:rtop-hinge (Una cerniera su una superficie)
In ingresso: una superficie $F = 0$ in $\mathbb{R}^3$, un punto $p$, una direzione $u$, i lati $a$, $b$, l'angolo $\alpha$ e un passo $h$.

1. Segui le geodetiche da $p$ con le direzioni $u$ e $\cos\alpha \, u + \sin\alpha \, Ju$ per i tempi $a$ e $b$, con un metodo di ordine $4$ con passi al massimo $h$. Qui $Ju$ è $u$ dopo un quarto di giro. Gli estremi sono $x$ e $y$.
2. Parti dalla direzione $v$ e dalla lunghezza $t$ della corda da $x$ a $y$.
3. Segui la geodetica da $x$ con la direzione $v$ per il tempo $t$, con la soluzione $j$ di $j'' + Kj = 0$, $j(0) = 0$, $j'(0) = 1$. Per la @prop:jac-dexp una rotazione di $v$ di $\beta$ sposta l'estremo di $\beta j(t)$ di lato, a meno di $O(\beta^2)$. Correggi $t$ e $v$ con il metodo di Newton e ripeti questo passo finché l'estremo è $y$.
:::

```go file=examples/G8/comparison/hinge.go region=hinge

// Shoot looks for a geodesic from x to y by Newton's method, from the unit vector v at x and the length t.
func (s Surface) Shoot(x, y, v [3]float64, t, h float64) (float64, [3]float64, bool) {
    for range 30 {
        q := s.flow(x, v, t, h)
        d := add(y, -1, q.x)
        along, across := dot(d, q.v), dot(d, s.turn(q.x, q.v))/q.j
        if math.Abs(along)+math.Abs(across) < 1e-11 {
            return t, v, dot(d, d) < 1e-10
        }
        a := max(-0.5, min(0.5, across))
        v = s.tangent(x, add(add([3]float64{}, math.Cos(a), v), math.Sin(a), s.turn(x, v)))
        t = max(t/2, t+max(-0.5, min(0.5, along)))
    }
    return 0, v, false
}

// Hinge returns the ends x and y of the hinge at p with the sides a, b and the angle g, and the length d of a geodesic
// from x to y. The first side has the direction u.
func (s Surface) Hinge(p, u [3]float64, a, b, g, h float64) (x, y [3]float64, d float64, ok bool) {
    u = s.tangent(p, u)
    w := add(add([3]float64{}, math.Cos(g), u), math.Sin(g), s.turn(p, u))
    x, y = s.flow(p, u, a, h).x, s.flow(p, w, b, h).x
    c := add(y, -1, x)
    d, _, ok = s.Shoot(x, y, s.tangent(x, c), math.Sqrt(dot(c, c)), h)
    return x, y, d, ok
}
```

Il tiro trova una geodetica da $x$ a $y$, ma è minima? Sull'ellissoide con i semiassi $1$, $1.2$, $1.5$ la curvatura massima è $1.5625$, quindi il raggio d'iniettività è almeno $\frac{\pi}{1.25} = 2.5133$ per il @thm:rtop-klingenberg. Se $a + b < 2.5133$, allora $d(x, y) < 2.5133$. E una geodetica da $x$ più corta di $2.5133$ è l'unica geodetica minima verso il suo estremo.

::: example ex:rtop-ellipsoid (Una cerniera su un ellissoide)
Prendi il punto $p = (0.7821, 0.5127, 0.6804)$ con $K(p) = 0.44812$, e la cerniera con i lati $1$, $1$ e l'angolo $60°$ il cui primo lato parte nella direzione di $\operatorname{grad} z$. Il secondo lato è alla sua sinistra, visto dall'esterno. Con $h = 0.01$ il programma trova il triangolo della @fig:rtop-toponogov. La tabella lo confronta con i modelli per la curvatura minima e quella massima. In ogni riga il valore vero sta tra i due modelli. Per la curvatura minima questo è il teorema di Toponogov. Per quella massima è il @cor:rtop-ball, e gli angoli seguono dal @lem:rtop-equivalent.

| | $k = 0.30864$ | ellissoide | $k = 1.5625$ |
| --- | --- | --- | --- |
| distanza tra gli estremi della cerniera | $0.96071$ | $0.92143$ | $0.79102$ |
| angolo in $p$ del triangolo | $57.37°$ | $60°$ | $70.04°$ |
| angolo in $x$ | $65.07°$ | $69.60°$ | $77.54°$ |
| angolo in $y$ | $65.07°$ | $68.15°$ | $77.54°$ |
:::

::: check chk:rtop-computing
1. Nel passo 3, perché vale $j(t) \ne 0$ per $a + b < 2.5133$?
2. I triangoli modello nella tabella hanno gli stessi lati di quello vero. Perché due dei loro angoli sono uguali?
3. Prendi una cerniera con lati lunghi sull'ellissoide. Che cosa può non funzionare nel passo 3?
:::
