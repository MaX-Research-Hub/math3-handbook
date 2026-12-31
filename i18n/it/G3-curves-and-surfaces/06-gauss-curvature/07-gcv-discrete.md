---
title: Curvatura di una maglia
source: content/G3-curves-and-surfaces/06-gauss-curvature/07-gcv-discrete.md
source_hash: "969f40a6"
translator: agent
reviewed_by: ""
---

Un computer memorizza una superficie come una maglia di triangoli: un elenco di vertici $\mathbf{x}_i$ in $\mathbb{R}^3$ e un elenco di triangoli, ognuno dato da tre vertici. Una maglia non è liscia. La sua normale è costante su ogni triangolo e salta quando si passa uno spigolo, quindi il suo operatore di forma è $0$ all'interno dei triangoli e non è definito sugli spigoli. La sua curvatura sta tutta sugli spigoli e nei vertici, ed è lì che dobbiamo misurarla.

## Il difetto angolare

Attorno a un vertice interno $\mathbf{x}_i$ stanno triangoli con gli angoli $\theta_1, \ldots, \theta_m$ in $\mathbf{x}_i$. Se la maglia è piana vicino a $\mathbf{x}_i$, gli angoli hanno somma $2\pi$.

::: definition def:gcv-angle-defect (Difetto angolare)
Il **difetto angolare** di una maglia nel vertice $\mathbf{x}_i$ è $D_i = 2\pi - (\theta_1 + \cdots + \theta_m)$. Sia $A_i$ un terzo dell'area totale dei triangoli in $\mathbf{x}_i$. Il quoziente $D_i/A_i$ è la curvatura gaussiana discreta in $\mathbf{x}_i$.
:::

::: lean def:gcv-angle-defect
:::

Taglia i triangoli in $\mathbf{x}_i$ lungo uno spigolo e stendili sul piano, ognuno con le sue lunghezze dei lati, come nella @fig:gcv-angle-defect. Se $D_i > 0$ lasciano un vuoto, e il vertice è come quello di un cono. Se $D_i < 0$ si sovrappongono, e il vertice è una sella. Se $D_i = 0$ si chiudono, e i triangoli si stendono sul piano senza deformarsi.

::: figure fig:gcv-angle-defect {fig=g3-gcv-angle-defect width=0.85}
A sinistra: un vertice di una maglia con cinque triangoli attorno. A destra: i cinque triangoli tagliati lungo uno spigolo e stesi sul piano con le stesse lunghezze dei lati. Gli angoli nel vertice hanno somma $2\pi - D_i$, e il vuoto è il difetto angolare $D_i \approx 1.26$.
:::

In un vertice convesso il difetto angolare è una curvatura totale, come nel @thm:gcv-area-ratio. Le normali unitarie dei piani che toccano la maglia in $\mathbf{x}_i$ dall'esterno riempiono un poligono su $S^2$. I suoi vertici sono le normali dei triangoli, e il suo angolo nella normale di un triangolo è $\pi - \theta_j$. L'area di un poligono sferico con $m$ vertici è la somma dei suoi angoli meno $(m - 2)\pi$, una formula di Girard. Quindi l'area di questo poligono è $\sum (\pi - \theta_j) - (m - 2)\pi = D_i$.

Un vertice di un cubo ha tre angoli retti, quindi il suo difetto angolare è $\pi/2$. Gli otto vertici danno $4\pi$, la curvatura totale di una sfera. I test dell'@alg:gcv-discrete verificano questo, e trovano anche che i difetti di ogni maglia del toro hanno somma $0$, la curvatura totale del toro. Il Capitolo 10 spiega tutte e due le somme.

## La formula della cotangente

La curvatura media di una superficie dice come cambia la sua area quando si muove lungo le normali (@thm:gcv-steiner). Su una maglia spostiamo un vertice e osserviamo l'area dei triangoli che ha attorno.

::: proposition prop:gcv-cotangent (Il gradiente dell'area)
Sia $\mathbf{x}_i$ un vertice interno di una maglia, e sia $A$ l'area totale dei triangoli in $\mathbf{x}_i$, come funzione di $\mathbf{x}_i$ con gli altri vertici fissi. Per ogni spigolo da $\mathbf{x}_i$ a $\mathbf{x}_j$, siano $\alpha_{ij}$ e $\beta_{ij}$ gli angoli opposti allo spigolo nei due triangoli che lo contengono. Allora
$$ \nabla_{\mathbf{x}_i} A = \frac{1}{2}\sum_j \big( \cot\alpha_{ij} + \cot\beta_{ij} \big) (\mathbf{x}_i - \mathbf{x}_j) . $$ {#eq:gcv-cotangent}
:::

::: proof
Prendiamo un triangolo $\mathbf{x}_i\mathbf{x}_j\mathbf{x}_k$, con gli angoli $\theta_j$ in $\mathbf{x}_j$ e $\theta_k$ in $\mathbf{x}_k$. La sua area è metà della base $b = \lVert \mathbf{x}_k - \mathbf{x}_j \rVert$ per l'altezza $h$, la distanza da $\mathbf{x}_i$ alla retta per $\mathbf{x}_j$ e $\mathbf{x}_k$. Un movimento di $\mathbf{x}_i$ lungo questa retta o fuori dal piano del triangolo non cambia $h$ al primo ordine. Quindi il gradiente è $\frac{b}{2h}(\mathbf{x}_i - \mathbf{f})$, dove $\mathbf{f}$ è il piede dell'altezza da $\mathbf{x}_i$.

Il piede divide la base in due lunghezze con segno, $h\cot\theta_j$ da $\mathbf{x}_j$ e $h\cot\theta_k$ da $\mathbf{x}_k$. Quindi $b = h(\cot\theta_j + \cot\theta_k)$ e
$$ \mathbf{f} = \frac{\cot\theta_k\,\mathbf{x}_j + \cot\theta_j\,\mathbf{x}_k}{\cot\theta_j + \cot\theta_k} . $$
Allora il gradiente è $\frac12(\cot\theta_j + \cot\theta_k)(\mathbf{x}_i - \mathbf{f}) = \frac12\big( \cot\theta_k(\mathbf{x}_i - \mathbf{x}_j) + \cot\theta_j(\mathbf{x}_i - \mathbf{x}_k) \big)$. L'angolo $\theta_k$ è opposto allo spigolo $\mathbf{x}_i\mathbf{x}_j$. Sommiamo sui triangoli: ogni spigolo da $\mathbf{x}_i$ sta in due di questi, con gli angoli opposti $\alpha_{ij}$ e $\beta_{ij}$.
:::

Sia $\mathbf{L}_i = -\nabla_{\mathbf{x}_i} A = \frac12\sum_j (\cot\alpha_{ij} + \cot\beta_{ij})(\mathbf{x}_j - \mathbf{x}_i)$. Su una superficie liscia, la dimostrazione del @thm:gcv-steiner mostra che l'area di un piccolo pezzo di area $A_i$ attorno a un punto, spostato di una distanza $t$ lungo le normali, cambia di circa $-2HA_i\,t$. Sulla maglia, uno spostamento di $\mathbf{x}_i$ di $t\,\mathbf{N}_i$, con una normale unitaria $\mathbf{N}_i$ nel vertice, cambia l'area di circa $-t\,\langle \mathbf{L}_i, \mathbf{N}_i \rangle$. Quindi $\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$ è la **curvatura media discreta**, e $\mathbf{L}_i/A_i$ è una forma discreta del vettore $2H\mathbf{N}$. Su una stella piana di triangoli $\mathbf{L}_i = \mathbf{0}$. Uno spostamento di $\mathbf{x}_i$ nel piano conserva l'area del poligono esterno, e uno spostamento fuori dal piano non cambia l'area al primo ordine.

## Le curvature al computer

::: algorithm alg:gcv-discrete (Curvature discrete di una maglia)
Input: una maglia chiusa, con i vertici $\mathbf{x}_i$ e i triangoli.

1. Poni $D_i = 2\pi$, $A_i = 0$ e $\mathbf{L}_i = \mathbf{0}$ per ogni vertice.
2. Per ogni triangolo e ognuno dei suoi tre vertici $\mathbf{x}_l$, con lo spigolo opposto $\mathbf{x}_i\mathbf{x}_j$: trova l'angolo $\theta$ in $\mathbf{x}_l$ e la sua cotangente. Sottrai $\theta$ da $D_l$, aggiungi un terzo dell'area del triangolo ad $A_l$, aggiungi $\frac12\cot\theta\,(\mathbf{x}_j - \mathbf{x}_i)$ a $\mathbf{L}_i$ e sottrailo da $\mathbf{L}_j$.
3. Restituisci $A_i$, $D_i$ e $\mathbf{L}_i$. Allora $D_i/A_i$ approssima $K$, e $\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$ approssima $H$.
:::

::: lean alg:gcv-discrete
:::

Ogni angolo si trova con `atan2` della norma di un prodotto vettoriale e un prodotto scalare, un metodo preciso sia per angoli piccoli sia per angoli grandi.

```go file=examples/G3/mesh/mesh.go region=mesh
// Mesh is a triangle mesh: the vertices V and the triangles T, each a triple of indices into V. On a closed
// mesh every edge lies in exactly two triangles.
type Mesh struct {
    V []Vec
    T [][3]int
}

// angle returns the angle at a of the triangle a, b, c, and its cotangent.
func angle(a, b, c Vec) (theta, cot float64) {
    p, q := b.Sub(a), c.Sub(a)
    cos, sin := p.Dot(q), p.Cross(q).Norm()
    return math.Atan2(sin, cos), cos / sin
}
```

```go file=examples/G3/mesh/mesh.go region=discrete
// Curvatures returns, at each vertex i, the barycentric area A_i (a third of the areas of the triangles at i),
// the angle defect D_i = 2 pi minus the sum of the angles at i, and the cotangent vector
// L_i = (1/2) sum_j (cot alpha_ij + cot beta_ij) (x_j - x_i), where alpha_ij and beta_ij are the angles opposite
// the edge ij. D_i / A_i approximates K, and L_i / A_i approximates 2 H N.
func (m Mesh) Curvatures() (area, defect []float64, lap []Vec) {
    n := len(m.V)
    area, defect, lap = make([]float64, n), make([]float64, n), make([]Vec, n)
    for i := range defect {
        defect[i] = 2 * math.Pi
    }
    for _, t := range m.T {
        x := [3]Vec{m.V[t[0]], m.V[t[1]], m.V[t[2]]}
        a := x[1].Sub(x[0]).Cross(x[2].Sub(x[0])).Norm() / 2
        for k := 0; k < 3; k++ {
            i, j, l := k, (k+1)%3, (k+2)%3
            theta, cot := angle(x[l], x[i], x[j]) // the angle at l, opposite the edge ij
            defect[t[l]] -= theta
            area[t[l]] += a / 3
            d := x[j].Sub(x[i]).Scale(cot / 2)
            lap[t[i]] = lap[t[i]].Add(d)
            lap[t[j]] = lap[t[j]].Sub(d)
        }
    }
    return area, defect, lap
}
```

I test del pacchetto costruiscono maglie del toro con $A = 2$ e $R = 0.8$ su griglie di $n \times n/2$ punti in $(u, v)$, e confrontano $D_i/A_i$ e $\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$ con l'@eq:gcv-torus. Quando tutte le diagonali delle celle della griglia vanno nella stessa direzione, ogni vertice ha sei triangoli, e gli errori massimi sono questi.

| $n$ | errore in $K$ | errore in $H$ |
|---:|---:|---:|
| 16 | 0.060 | 0.024 |
| 32 | 0.0171 | 0.00674 |
| 64 | 0.00441 | 0.00173 |
| 128 | 0.00111 | 0.000437 |

Ogni errore diminuisce di un fattore vicino a $4$ quando $n$ raddoppia, quindi è dell'ordine di $1/n^2$. Quando le diagonali si alternano come le celle di una scacchiera, i vertici hanno quattro o otto triangoli, e gli errori restano vicino a $0.52$ per $K$ e $0.4$ per $H$ per ogni $n$. La @fig:gcv-convergence mostra tutti e due i casi.

::: figure fig:gcv-convergence {fig=g3-gcv-convergence width=0.7}
Gli errori massimi delle curvature discrete su maglie del toro in funzione del numero $n$ di passi della griglia, su scale logaritmiche. Punti pieni: tutte le diagonali nella stessa direzione. Cerchietti vuoti: diagonali alternate. Linee continue: l'errore in $K$; linee tratteggiate: l'errore in $H$.
:::

Quindi le curvature discrete convergono solo su maglie con i triangoli disposti in modo regolare. Sulle maglie alternate l'errore viene dalla forma della stella di ogni vertice, e questa forma non cambia quando la maglia diventa più fine. La somma dei difetti angolari, però, è $0$ su ogni maglia del toro. Una maglia conserva esattamente la curvatura totale, anche dove perde la curvatura in ogni punto.

::: check chk:gcv-discrete
1. Trova il difetto angolare in un vertice di un ottaedro regolare, e la somma sui suoi sei vertici.
2. Sei triangoli equilateri si incontrano in un vertice su un piano. Dimostra che $D_i = 0$ e $\mathbf{L}_i = \mathbf{0}$.
:::
