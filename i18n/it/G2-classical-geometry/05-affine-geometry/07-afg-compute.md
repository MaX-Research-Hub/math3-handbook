---
title: Trasformazioni affini al computer
source: content/G2-classical-geometry/05-affine-geometry/07-afg-compute.md
source_hash: "c0725837"
translator: agent
reviewed_by: ""
---

Il pacchetto `examples/G2/affine` calcola con punti del piano a coordinate razionali, usando le frazioni esatte di `math/big` di Go, così una verifica se un punto appartiene a una retta non ha errori di arrotondamento. I programmi si basano sul prodotto vettoriale
$$ (B - A) \times (C - A) = (b_1 - a_1)(c_2 - a_2) - (b_2 - a_2)(c_1 - a_1) . $$
È il doppio dell'area orientata del triangolo $ABC$. È positivo quando $A$, $B$, $C$ girano in senso antiorario, e nullo quando sono allineati.

## Coordinate baricentriche

Sia $X - A = \lambda_1 (B - A) + \lambda_2 (C - A)$. Il prodotto vettoriale di entrambi i membri con $C - A$, e di $B - A$ con entrambi i membri, dà $\lambda_1$ e $\lambda_2$, poiché $v \times v = 0$. Questa è la regola di Cramer.

::: algorithm alg:afg-barycentric (Coordinate baricentriche)
1. $d \gets (B - A) \times (C - A)$; se $d = 0$, fermati: i punti sono allineati
2. $\lambda_1 \gets (X - A) \times (C - A) / d$
3. $\lambda_2 \gets (B - A) \times (X - A) / d$
4. restituisci $(1 - \lambda_1 - \lambda_2, \ \lambda_1, \ \lambda_2)$
:::

```go file=examples/G2/affine/affine.go region=barycentric
// Barycentric returns the barycentric coordinates of x with respect to the
// triangle abc. It fails when a, b and c are collinear.
func Barycentric(x, a, b, c Point) ([3]*big.Rat, error) {
    d := cross(a, b, c)
    if d.Sign() == 0 {
        return [3]*big.Rat{}, errors.New("the three points are collinear")
    }
    l1 := new(big.Rat).Quo(cross(a, x, c), d)
    l2 := new(big.Rat).Quo(cross(a, b, x), d)
    l0 := sub(sub(big.NewRat(1, 1), l1), l2)
    return [3]*big.Rat{l0, l1, l2}, nil
}
```

Qui `cross(a, b, c)` è $(B - A) \times (C - A)$. Per il @thm:afg-maps-basis, la funzione `AffineMap` del pacchetto combina tre punti immagine con le coordinate baricentriche di $X$, e i test la provano sull'@ex:afg-map-triangle.

## L'inviluppo convesso nel piano

L'inviluppo convesso di un numero finito di punti del piano è un poligono convesso. La catena monotona di Andrew [@andrew1979] ordina i punti da sinistra a destra e costruisce il bordo inferiore e quello superiore in una passata ciascuno. Un bordo antiorario gira a sinistra in ogni vertice, quindi il programma elimina l'ultimo punto del cammino finché il cammino gira a destra o va dritto.

::: algorithm alg:afg-hull (Inviluppo convesso con la catena monotona)
1. ordina i punti per $x$, e i punti con $x$ uguale per $y$
2. per ogni punto $Q$ in questo ordine: finché il cammino ha due punti $U$, $V$ in coda con $(V - U) \times (Q - U) \le 0$, elimina $V$; poi aggiungi $Q$ al cammino. Il cammino è il bordo inferiore
3. ripeti il passo 2 con i punti in ordine inverso, per ottenere il bordo superiore
4. restituisci il bordo inferiore senza il suo ultimo punto, seguito dal bordo superiore senza il suo ultimo punto
:::

```go file=examples/G2/affine/affine.go region=hull
// Hull returns the vertices of the convex hull of the points, counterclockwise
// from the point with the least x (and then the least y). A point inside an
// edge of the hull is not a vertex.
func Hull(pts []Point) []Point {
    p := slices.Clone(pts)
    slices.SortFunc(p, func(a, b Point) int {
        if c := a.X.Cmp(b.X); c != 0 {
            return c
        }
        return a.Y.Cmp(b.Y)
    })
    if len(p) < 3 {
        return p
    }
    lower := chain(p)
    slices.Reverse(p)
    upper := chain(p)
    return append(lower[:len(lower)-1], upper[:len(upper)-1]...)
}

// chain walks through the points in order and keeps a path that turns left
// at each of its inner vertices.
func chain(p []Point) []Point {
    var h []Point
    for _, q := range p {
        for len(h) >= 2 && cross(h[len(h)-2], h[len(h)-1], q).Sign() <= 0 {
            h = h[:len(h)-1]
        }
        h = append(h, q)
    }
    return h
}
```

Ogni punto entra in ogni cammino una volta sola e lo lascia al massimo una volta, quindi i passi richiedono un tempo proporzionale al numero $N$ di punti, e l'ordinamento un tempo proporzionale a $N \log N$. Una trasformazione affine conserva gli inviluppi convessi, e un test verifica che l'inviluppo convesso dell'immagine con l'applicazione dell'@ex:afg-map-triangle sia l'immagine dell'inviluppo convesso. L'@exr:afg-helly-discs verifica il teorema di Helly su dischi casuali.

::: check chk:afg-compute
1. Calcola $(B - A) \times (C - A)$ per $A = (0, 0)$, $B = (2, 1)$, $C = (1, 3)$. I punti girano in senso antiorario?
2. Esegui a mano l'@alg:afg-barycentric per $X = (1, 1)$ e il triangolo della domanda 1.
3. Quali punti tra $(0, 0)$, $(1, 0)$, $(2, 0)$, $(1, 1)$ restituisce l'@alg:afg-hull, e in quale ordine?
:::
