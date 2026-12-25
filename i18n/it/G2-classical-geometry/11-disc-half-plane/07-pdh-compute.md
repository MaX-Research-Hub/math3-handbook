---
title: Figure al computer
source: content/G2-classical-geometry/11-disc-half-plane/07-pdh-compute.md
source_hash: "5ae69a35"
translator: agent
reviewed_by: ""
---

Le figure di questo capitolo sono disegnate a partire da poche formule: l'inversione rispetto a una terna, la retta per due punti e la distanza. Il pacchetto `examples/G2/disc` le contiene in Go, insieme al pacchetto `examples/G2/hyper` del Capitolo 10 per l'iperboloide. I suoi test verificano che l'iperboloide, il disco e il semipiano diano le stesse distanze.

## Inversione rispetto a una terna

Una circonferenza generalizzata è memorizzata come terna $(A, B, C)$, così circonferenze e rette non richiedono casi separati. La formula della @sec:pdh-inversion dà insieme l'inversione e la riflessione.

::: algorithm alg:pdh-inversion (Inversione rispetto a una circonferenza generalizzata)
1. data la terna $(A, B, C)$ e un punto $z$, sia $w = \overline{z}$
2. calcola il denominatore $A w + \overline{B}$; se è $0$, allora $z$ è il centro e l'immagine è $\infty$
3. restituisci $-(B w + C) / (A w + \overline{B})$
:::

```go file=examples/G2/disc/disc.go region=invert
// Invert returns the image of z under the inversion in g, or under the
// reflection in g when g is a line: z -> -(B conj(z) + C)/(A conj(z) + conj(B)).
// The centre of a circle goes to infinity, returned as cmplx.Inf().
func Invert(g GCircle, z complex128) complex128 {
    zc := cmplx.Conj(z)
    den := complex(g.A, 0)*zc + cmplx.Conj(g.B)
    if den == 0 {
        return cmplx.Inf()
    }
    return -(g.B*zc + complex(g.C, 0)) / den
}

// Value returns A|z|^2 + conj(B) z + B conj(z) + C, which is zero exactly on g.
func (g GCircle) Value(z complex128) float64 {
    return g.A*real(z*cmplx.Conj(z)) + 2*real(cmplx.Conj(g.B)*z) + g.C
}
```

I test usano `Value` per verificare che un punto appartenga a una circonferenza. Verificano inoltre che ogni inversione sia un'involuzione e che fissi ogni circonferenza ortogonale alla propria (@thm:pdh-orthogonal-fixed).

## La retta per due punti

Una retta di $\mathbb{D}$ ha terna $(A, B, A)$, e il punto $z$ le appartiene quando
$$A (1 + |z|^2) + 2 \operatorname{Re} B \operatorname{Re} z + 2 \operatorname{Im} B \operatorname{Im} z = 0.$$
Questo vuol dire che il vettore $(A, \operatorname{Re} B, \operatorname{Im} B)$ è ortogonale al vettore sollevato $\lambda(z) = (1 + |z|^2, 2 \operatorname{Re} z, 2 \operatorname{Im} z)$. Quindi la retta per $z$ e $w$ si ottiene da un prodotto vettoriale. A meno del fattore $1 - |z|^2$ e dell'ordine delle coordinate, il vettore sollevato è il punto $\sigma^{-1}(z)$ dell'iperboloide, e il prodotto vettoriale è la normale $n$ della @prop:hyb-unique-line.

::: algorithm alg:pdh-geodesic (La retta per due punti del disco)
1. dati due punti distinti $z$ e $w$ di $\mathbb{D}$, calcola $c = \lambda(z) \times \lambda(w)$
2. restituisci la terna $(c_1, c_2 + i c_3, c_1)$; è un diametro quando $c_1 = 0$
3. per disegnare l'arco, prendi il centro $-B/A$ e il raggio $\sqrt{|B|^2 - A^2}/|A|$ quando $A \ne 0$, e l'arco tra i due punti della circonferenza interni a $\mathbb{D}$
:::

```go file=examples/G2/disc/disc.go region=geodesic
// lift returns the vector (1 + |z|^2, 2 Re z, 2 Im z). A generalized circle
// with A = C passes through z when (A, Re B, Im B) is orthogonal to it.
func lift(z complex128) [3]float64 {
    return [3]float64{1 + real(z*cmplx.Conj(z)), 2 * real(z), 2 * imag(z)}
}

// Geodesic returns the line of the disc through the distinct points z and w:
// the generalized circle with A = C, orthogonal to the unit circle, whose
// vector (A, Re B, Im B) is the cross product of the lifts of z and w.
func Geodesic(z, w complex128) GCircle {
    u, v := lift(z), lift(w)
    c := hyper.Cross(hyper.Vec(u), hyper.Vec(v))
    return GCircle{c[0], complex(c[1], c[2]), c[0]}
}
```

La stessa formula funziona quando $z$ o $w$ appartiene alla circonferenza unitaria, poiché il vettore sollevato di un punto ideale è definito. Le figure la usano per disegnare la retta intera da un estremo all'altro.

## La tassellazione

La tassellazione $\{p, q\}$ si costruisce da una sola piastrella con riflessioni rispetto ai lati, come fa la dimostrazione del @thm:pdh-tilings. Il programma non conosce il teorema di Poincaré. Toglie soltanto le piastrelle ripetute, che riconosce dal centro.

::: algorithm alg:pdh-tiling (La tassellazione per riflessioni)
1. dati $p$ e $q$ con $1/p + 1/q < 1/2$, calcola $R$ con $\cosh R = \cot(\pi/p) \cot(\pi/q)$ e poni la prima piastrella in $0$ con i vertici $\tanh(R/2) e^{2\pi i k/p}$
2. sia la coda la lista delle piastrelle di profondità $k$, a partire dalla prima piastrella
3. per ogni piastrella della coda e per ogni suo lato, calcola la retta del lato con l'@alg:pdh-geodesic e inverti rispetto a questa retta il centro della piastrella
4. se nessuna piastrella ha il centro entro $10^{-6}$ dall'immagine, aggiungi la piastrella invertita alla lista e alla coda successiva
5. ripeti dal passo 3 con la coda successiva, $k + 1$ volte per la profondità $k + 1$
:::

```go file=examples/G2/disc/disc.go region=tiling
// A Tile is a regular polygon of the tiling: its vertices and its centre.
type Tile struct {
    V      []complex128
    Centre complex128
}

// Tiling builds the tiling {p, q} of the disc, with 1/p + 1/q < 1/2, to the
// given depth. The first tile has its centre at 0. A tile of depth k + 1 is
// the reflection of a tile of depth k in one of its sides. Counts[k] is the
// number of tiles of depth at most k.
func Tiling(p, q, depth int) (tiles []Tile, counts []int) {
    coshR := 1 / (math.Tan(math.Pi/float64(p)) * math.Tan(math.Pi/float64(q)))
    rho := math.Tanh(math.Acosh(coshR) / 2) // the vertices in the disc
    first := Tile{Centre: 0}
    for k := range p {
        first.V = append(first.V, cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(p)))
    }
    tiles = []Tile{first}
    counts = []int{1}
    front := tiles
    for range depth {
        var next []Tile
        for _, t := range front {
            for k := range p {
                side := Geodesic(t.V[k], t.V[(k+1)%p])
                c := Invert(side, t.Centre)
                if seen(tiles, c) {
                    continue
                }
                n := Tile{Centre: c}
                for _, v := range t.V {
                    n.V = append(n.V, Invert(side, v))
                }
                tiles = append(tiles, n)
                next = append(next, n)
            }
        }
        front = next
        counts = append(counts, len(tiles))
    }
    return tiles, counts
}

// seen reports whether a tile of the list has its centre at c.
func seen(tiles []Tile, c complex128) bool {
    for _, t := range tiles {
        if DistDisc(t.Centre, c) < 1e-6 {
            return true
        }
    }
    return false
}
```

Per $\{7, 3\}$ il programma trova $1$, $8$, $29$, $85$, $232$ e $617$ piastrelle nelle profondità da $0$ a $5$. Gli strati hanno $7$, $21$, $56$, $147$ e $385$ piastrelle, cioè $7$ volte i numeri di Fibonacci $1$, $3$, $8$, $21$, $55$. Ogni strato è circa $2.6$ volte quello precedente, il che corrisponde alla crescita esponenziale della @prop:pdh-circumference osservata nelle piastrelle. Il test controlla questi conteggi e verifica che tutti i lati di tutte le piastrelle abbiano la stessa lunghezza iperbolica.

I centri vicini alla circonferenza unitaria richiedono attenzione. Due punti con $|z| = 1 - \varepsilon$ hanno distanza iperbolica che la formula della @prop:pdh-distance-disc calcola a partire da $1 - |z|^2 \approx 2\varepsilon$, e un errore di arrotondamento di $10^{-16}$ in $|z|^2$ è lì un errore relativo di $10^{-16}/\varepsilon$. Alla profondità $5$ i centri hanno $\varepsilon$ superiore a $10^{-3}$, quindi il test sulle ripetizioni è sicuro. Per tassellazioni di profondità grande un programma dovrebbe memorizzare le piastrelle come matrici di $\mathrm{O}^+(2,1)$, come nel Capitolo 10, e proiettare solo per il disegno.

::: check chk:pdh-compute
1. Trova la retta di $\mathbb{D}$ per $0$ e $1/2$ con l'@alg:pdh-geodesic.
2. Trova la retta di $\mathbb{D}$ per $1/2$ e $i/2$ con l'@alg:pdh-geodesic, e scrivi il suo centro e il suo raggio.
:::
