---
title: Superfici al computer
source: content/G3-curves-and-surfaces/03-regular-surfaces/07-rsf-numeric.md
source_hash: "94a688b0"
translator: agent
reviewed_by: ""
---

Un programma vede una superficie attraverso una carta: una funzione che restituisce il punto $\mathbf{x}(u, v)$. Da una funzione di questo tipo può calcolare le derivate parziali, la normale unitaria e l'elemento di area, controllare se la carta è regolare e coprire un pezzo della superficie con triangoli. Questa sezione fa queste quattro cose. I Capitoli dal 4 all'8 e il Capitolo 11 ampliano il pacchetto Go `surface` che iniziamo qui.

## Normali e regolarità

Una differenza centrale con passo $h$ dà $\mathbf{x}_u$ e $\mathbf{x}_v$ con un errore dell'ordine di $h^2$, come per le curve nel Capitolo 1.

::: algorithm alg:rsf-surface (Normale, elemento di area e regolarità di una carta)
Input: una carta $\mathbf{x}$, un punto $(u, v)$, un passo $h$ e una tolleranza $\epsilon$.

1. Calcola $\mathbf{x}_u \approx (\mathbf{x}(u + h, v) - \mathbf{x}(u - h, v))/2h$ e $\mathbf{x}_v$ nello stesso modo.
2. Calcola $\mathbf{c} = \mathbf{x}_u \times \mathbf{x}_v$ e l'elemento di area $a = \lVert \mathbf{c} \rVert$.
3. Se $a \le \epsilon$, segnala che la carta non è regolare in $(u, v)$ rispetto a questa tolleranza. Altrimenti restituisci $\mathbf{c}/a$ e $a$.
4. Per verificare un rettangolo, esegui i passi 1 e 2 su una griglia di punti e restituisci il valore minimo di $a$ e il punto in cui si ottiene.
:::

::: lean alg:rsf-surface
:::

```go file=examples/G3/surface/surface.go region=normal
// Partials returns central difference approximations of x_u and x_v at (u, v) with the step h. The errors are
// of order h^2.
func Partials(x Patch, u, v, h float64) (xu, xv Vec) {
    xu = x(u+h, v).Sub(x(u-h, v)).Scale(1 / (2 * h))
    xv = x(u, v+h).Sub(x(u, v-h)).Scale(1 / (2 * h))
    return xu, xv
}

// Normal returns the unit normal x_u x x_v / |x_u x x_v| at (u, v) and the area element |x_u x x_v|. The third
// result is false when the area element is at most eps, so that x is not regular there to this tolerance.
func Normal(x Patch, u, v, h, eps float64) (Vec, float64, bool) {
    xu, xv := Partials(x, u, v, h)
    c := xu.Cross(xv)
    a := c.Norm()
    if a <= eps {
        return Vec{}, a, false
    }
    return c.Scale(1 / a), a, true
}
```

Una verifica su griglia non può dimostrare la regolarità, poiché $a$ potrebbe annullarsi tra i punti della griglia. Individua i punti in cui una carta è vicina alla singolarità e verifica le formule di questo capitolo. Per la carta della sfera in longitudine e latitudine, le verifiche danno $\mathbf{N} = \mathbf{p}$ e $a = \cos v$ con precisione $10^{-8}$, e il terzo risultato è falso ai poli. Per il toro con $A = 2$ e $R = 0.8$, l'elemento di area minimo su una griglia $60 \times 60$ è $R(A - R) = 0.96$, sulla circonferenza interna $v = \pi$, come afferma la @prop:rsf-revolution.

Una carta regolare può non essere iniettiva. La [superficie di Enneper]{.idx}
$$ \mathbf{x}(u, v) = \Big( u - \frac{u^3}{3} + uv^2, \ v - \frac{v^3}{3} + vu^2, \ u^2 - v^2 \Big) $$ {#eq:rsf-enneper}
ha elemento d'area $(1 + u^2 + v^2)^2 \ge 1$, e il test trova il valore minimo $1$ nell'origine. Ma su quadrati grandi la superficie incontra se stessa. La funzione `MinSeparation` del pacchetto trova la distanza minima tra le immagini di due punti della griglia i cui parametri distano almeno $0.5$. Vale $0.49$ su $[-1, 1]^2$ e $0.005$ su $[-2.5, 2.5]^2$. L'@exr:rsf-enneper trova dove comincia l'autointersezione.

## Maglie e area

Una [maglia triangolare]{.idx} di una carta si ottiene campionando la carta su una griglia e tagliando ogni cella in due triangoli lungo una diagonale. La sua area approssima l'area del pezzo di superficie.

::: algorithm alg:rsf-mesh (Maglia triangolare e la sua area)
Input: una carta $\mathbf{x}$, un rettangolo $[u_0, u_1] \times [v_0, v_1]$ e numeri $n_u$, $n_v$.

1. Poni $\mathbf{p}_{ij} = \mathbf{x}(u_i, v_j)$ sulla griglia di $(n_u + 1)(n_v + 1)$ punti equidistanti.
2. Taglia ogni cella nei triangoli $\mathbf{p}_{ij}\mathbf{p}_{i+1,j}\mathbf{p}_{i+1,j+1}$ e $\mathbf{p}_{ij}\mathbf{p}_{i+1,j+1}\mathbf{p}_{i,j+1}$.
3. Restituisci la somma delle aree dei triangoli $\tfrac12 \lVert (\mathbf{b} - \mathbf{a}) \times (\mathbf{c} - \mathbf{a}) \rVert$.
:::

::: lean alg:rsf-mesh
:::

```go file=examples/G3/surface/surface.go region=mesh
// Mesh is a grid of points of a patch: P[i][j] = x(u_i, v_j) with u_i and v_j equally spaced.
type Mesh struct {
    P [][]Vec
}

// Grid samples x on the grid of (nu+1)(nv+1) points of the rectangle [u0, u1] x [v0, v1].
func Grid(x Patch, u0, u1, v0, v1 float64, nu, nv int) Mesh {
    p := make([][]Vec, nu+1)
    for i := range p {
        u := u0 + (u1-u0)*float64(i)/float64(nu)
        p[i] = make([]Vec, nv+1)
        for j := range p[i] {
            p[i][j] = x(u, v0+(v1-v0)*float64(j)/float64(nv))
        }
    }
    return Mesh{P: p}
}

// triangle returns the area of the triangle a, b, c.
func triangle(a, b, c Vec) float64 {
    return b.Sub(a).Cross(c.Sub(a)).Norm() / 2
}

// Area returns the area of the mesh: each cell of the grid is cut along a diagonal into two triangles, and the
// areas of the triangles are added.
func (m Mesh) Area() float64 {
    s := 0.0
    for i := 0; i+1 < len(m.P); i++ {
        for j := 0; j+1 < len(m.P[i]); j++ {
            a, b, c, d := m.P[i][j], m.P[i+1][j], m.P[i+1][j+1], m.P[i][j+1]
            s += triangle(a, b, c) + triangle(a, c, d)
        }
    }
    return s
}
```

La @fig:rsf-mesh mostra una maglia così sulla sfera. Con $2n \times n$ celle in longitudine e latitudine, l'errore sull'area della sfera $4\pi$ è $4.13 \cdot 10^{-2}$, $1.03 \cdot 10^{-2}$, $2.58 \cdot 10^{-3}$ e $6.46 \cdot 10^{-4}$ per $n = 25, 50, 100, 200$. Ogni raddoppio lo divide per $4$, quindi l'errore è dell'ordine di $1/n^2$. Il toro con $A = 2$, $R = 0.8$ su una griglia $200 \times 100$ dà $63.1486$, contro il valore esatto $4\pi^2AR = 63.1655$.

::: figure fig:rsf-mesh {fig=g3-rsf-mesh width=1.0}
A sinistra: una maglia della sfera con $16 \times 8$ celle tagliate in triangoli. A destra: l'errore dell'area della maglia in funzione di $n$, con assi logaritmici, con una linea tratteggiata di pendenza $-2$.
:::

La griglia deve restare una buona griglia. La lanterna di Schwarz (@prop:schwarz-lantern) ha i vertici su un cilindro. Quando le circonferenze si avvicinano molto più in fretta dei punti su ogni circonferenza, come per $L(m, m^3)$, i triangoli si piegano e l'area tende a infinito. Nell'@alg:rsf-mesh ogni triangolo ha due lati lungo curve coordinate, di lunghezza dell'ordine di $1/n$, e l'angolo tra i due tende all'angolo tra $\mathbf{x}_u$ e $\mathbf{x}_v$. Quindi i triangoli restano vicini ai piani tangenti.

::: check chk:rsf-numeric
1. Perché una verifica su griglia con $a > 0$ in ogni punto della griglia non dimostra che una carta è regolare?
2. L'errore sull'area della sfera è dell'ordine di $1/n^2$. Quante celle servono per un errore minore di $10^{-6}$?
:::
