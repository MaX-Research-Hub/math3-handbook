---
title: Riflessioni al computer
source: content/G2-classical-geometry/12-erlangen/07-erl-compute.md
source_hash: "194feef7"
translator: agent
reviewed_by: ""
---

Il pacchetto `examples/G2/erlangen` trasforma le dimostrazioni di questo capitolo in programmi. Usa i vettori e le matrici del pacchetto `hyper` del Capitolo 10. Una forma diagonale è una lista di numeri, una riflessione è una matrice e un'isometria di ciascuno dei tre piani è una matrice $3 \times 3$.

## Riflessioni di una forma diagonale

Per una forma diagonale $B = \operatorname{diag}(d_1, \ldots, d_n)$ il passo 3 dell'@alg:erl-form-reflection ha gli elementi $\delta_{ij} - 2 v_i d_j v_j / q$. La funzione `Decompose` segue la dimostrazione più breve della @sec:erl-beyond: per $i = n, \ldots, 1$ riporta con una riflessione l'immagine di $e_i$ in $e_i$. Ha bisogno di una forma di segnatura $(n, 0)$ oppure $(n - 1, 1)$, con l'elemento negativo in ultima posizione, così che ogni vettore $v$ lungo cui riflette sia anisotropo.

```go file=examples/G2/erlangen/erlangen.go region=form
// A Form is the diagonal form B(x, y) = d1 x1 y1 + ... + dn xn yn.
type Form []float64

// Apply returns B(x, y).
func (b Form) Apply(x, y []float64) float64 {
    s := 0.0
    for i, d := range b {
        s += d * x[i] * y[i]
    }
    return s
}

// Reflection returns the matrix of r_v(x) = x - 2 B(x, v)/B(v, v) v, the
// reflection of B in a vector v with B(v, v) != 0.
func (b Form) Reflection(v []float64) [][]float64 {
    n, q := len(b), b.Apply(v, v)
    r := make([][]float64, n)
    for i := range n {
        r[i] = make([]float64, n)
        for j := range n {
            r[i][j] = -2 * v[i] * b[j] * v[j] / q
        }
        r[i][i]++
    }
    return r
}
```

```go file=examples/G2/erlangen/erlangen.go region=cartan
// Decompose returns vectors v1, ..., vk with k <= n and A = r_v1 ... r_vk,
// for A in O(B). At most one entry of B may be negative, and it must be the
// last. Step i makes the product fix e_i, for i = n, ..., 1.
func (b Form) Decompose(a [][]float64, tol float64) [][]float64 {
    n := len(b)
    var vs [][]float64
    for i := n - 1; i >= 0; i-- {
        v := make([]float64, n) // v = A e_i - e_i
        for k := range n {
            v[k] = a[k][i]
        }
        v[i]--
        if norm(v) <= tol {
            continue // A fixes e_i already
        }
        vs = append(vs, v)
        a = mul(b.Reflection(v), a) // r_v maps A e_i to e_i
    }
    return vs
}
```

Il test per sapere se $A$ fissa $e_i$ confronta $v$ con una tolleranza. Per $\mathrm{O}(B)$ con $B$ indefinita il gruppo non è compatto, e una matrice con elementi vicini a $1000$ perde sei cifre per arrotondamento. I test usano matrici con elementi al massimo $30$.

## Un algoritmo per tre piani

::: algorithm alg:erl-three-reflections (Un'isometria di un piano come riflessioni)
1. dato $\varepsilon$ in $\{1, 0, -1\}$ e la matrice $A$ di un'isometria di $S^2$, $\mathrm{E}^2$ o $\mathbf{H}^2$, calcola $w = A e_3$
2. se $w \ne e_3$, sia $m = (w_1, w_2, \varepsilon (w_3 - 1))$; se $w_3 > 0$, sostituisci $m_3$ con $-(w_1^2 + w_2^2)/(1 + w_3)$; aggiungi $m$ e sostituisci $A$ con $r_m A$, che fissa $e_3$
3. leggi il blocco $Q$, $2 \times 2$, nell'angolo in alto a sinistra di $A$
4. se $\det Q < 0$, aggiungi il covettore $(-\sin t, \cos t, 0)$, dove $2t$ è l'angolo della prima colonna di $Q$
5. altrimenti $Q$ è una rotazione di angolo $t$; se $t \ne 0$, aggiungi $(-\sin(t/2), \cos(t/2), 0)$ e $(0, 1, 0)$
:::

Questa è la dimostrazione del @thm:erl-three-reflections, con la formula $(\ast)$ della @sec:erl-three-reflections nel passo 2. Per $w$ vicino a $e_3$ la differenza $w_3 - 1$ perde cifre, mentre $(\ast)$ no. Per $\varepsilon = 1$ e $w = -e_3$ la formula $(\ast)$ divide per zero, e il passo 2 tiene $m = (0, 0, -2)$. I passi da 3 a 5 sono i passi dell'@alg:hyb-decompose, poiché i tre piani hanno lo stesso stabilizzatore.

```go file=examples/G2/erlangen/erlangen.go region=chart
// Reflect returns the matrix I - 2 (J m) m^T / (m^T J m), J = diag(1, 1, e).
// For e = 1 or e = -1 it is the reflection of the form diag(1, 1, e) in the
// vector J m. For e = 0 it is the reflection of the chart x3 = 1 in the line
// m1 u1 + m2 u2 + m3 = 0. In each case it fixes the plane m . x = 0.
func Reflect(e float64, m Vec) Mat {
    jm := Vec{m[0], m[1], e * m[2]}
    q := m[0]*jm[0] + m[1]*jm[1] + m[2]*jm[2]
    var r Mat
    for i := range 3 {
        for j := range 3 {
            r[i][j] = -2 * jm[i] * m[j] / q
        }
        r[i][i]++
    }
    return r
}

// Decompose returns at most three covectors m1, ..., mk with
// A = Reflect(e, m1) ... Reflect(e, mk). A is in O(3) for e = 1, in
// O+(2,1) for e = -1, and the matrix [[Q, t], [0, 1]] of the motion
// u -> Q u + t of the plane for e = 0.
func Decompose(e float64, a Mat, tol float64) []Vec {
    var ms []Vec
    w := a.Apply(hyper.Origin) // the image of the base point e3
    if math.Hypot(w[0], w[1]) > tol || w[2] < 0 {
        m := Vec{w[0], w[1], e * (w[2] - 1)} // J(w - e3)
        // For w3 > 0 the same value, without cancellation:
        if w[2] > 0 {
            m[2] = -(w[0]*w[0] + w[1]*w[1]) / (1 + w[2])
        }
        ms = append(ms, m)
        a = hyper.Mul(Reflect(e, m), a) // now a fixes e3
    }
    // a is diag(Q, 1) with Q in O(2): one or two lines through e3.
    q00, q01, q10 := a[0][0], a[0][1], a[1][0]
    if q00*a[1][1]-q01*q10 < 0 { // Q is the reflection in the line at angle t
        t := math.Atan2(q10, q00) / 2
        return append(ms, Vec{-math.Sin(t), math.Cos(t), 0})
    }
    if t := math.Atan2(q10, q00); math.Abs(t) > tol { // Q is a rotation by t
        ms = append(ms, Vec{-math.Sin(t / 2), math.Cos(t / 2), 0}, Vec{0, 1, 0})
    }
    return ms
}
```

## La distanza di Klein

`KleinDist` segue la @def:erl-cayley-klein-distance. La retta per $p$ e $q$ è $p + s (q - p)$, quindi $P$, $Q$ hanno $s = 0, 1$, e gli estremi $A$, $B$ della corda sono le radici $a < 0 < 1 < b$ di un'equazione di secondo grado. Il programma calcola la radice di modulo maggiore con la formula solita e l'altra dal prodotto $a b$ delle radici, per evitare la cancellazione. Per il @lem:pmap-cross-ratio-coordinates il birapporto è un rapporto tra le differenze dei parametri.

```go file=examples/G2/erlangen/erlangen.go region=klein
// KleinDist returns the distance of the points p and q of the open unit
// disc in the Klein model: half of |log (A, B; P, Q)|, where A and B are the
// ends of the chord through p and q.
func KleinDist(p, q [2]float64) float64 {
    d := [2]float64{q[0] - p[0], q[1] - p[1]}
    dd := d[0]*d[0] + d[1]*d[1]
    if dd == 0 {
        return 0
    }
    // p + s d lies on the unit circle when dd s^2 + 2 pd s + pp - 1 = 0.
    pd, pp := p[0]*d[0]+p[1]*d[1], p[0]*p[0]+p[1]*p[1]
    root := math.Sqrt(pd*pd - dd*(pp-1))
    var a, b float64 // the roots, a < 0 < 1 < b, with a b = (pp - 1)/dd
    if pd >= 0 {
        a = (-pd - root) / dd
        b = (pp - 1) / (dd * a)
    } else {
        b = (-pd + root) / dd
        a = (pp - 1) / (dd * b)
    }
    // The cross ratio (A, B; P, Q) in the coordinate s, where P is 0, Q is 1.
    cr := (0 - a) * (1 - b) / ((0 - b) * (1 - a))
    return math.Abs(math.Log(cr)) / 2
}
```

I test verificano ogni affermazione del capitolo con precisione $10^{-9}$. Per le forme $\operatorname{diag}(1, 1, 1)$, $\operatorname{diag}(1, 1, -1)$ e tre forme di dimensione $4$ e $5$, ogni riflessione appartiene a $\mathrm{O}(B)$, ha quadrato $I$, manda $v$ in $-v$ e fissa $v^{\perp}$, e il @lem:erl-reflection-moves-vector vale. Per almeno $300$ elementi casuali di ciascun gruppo `Decompose` restituisce al massimo $n$ vettori le cui riflessioni hanno per prodotto l'elemento di partenza, e $-I$ richiede esattamente $n$. Per $1000$ isometrie casuali di ciascun piano il secondo `Decompose` restituisce al massimo tre covettori, e l'applicazione antipodale ne richiede tre. `KleinDist` è d'accordo con la distanza del pacchetto `hyper` sui lifting dei punti, e $d_K(0, \tfrac12) = \tfrac12 \log 3$.

::: check chk:erl-compute
1. Che cosa produce l'@alg:erl-three-reflections per $\varepsilon = 0$ e la traslazione di $(0, 2)$?
2. Perché l'elemento negativo della forma deve essere in ultima posizione per la funzione `Decompose` di una `Form`?
3. Per $p = (0, 0)$ e $q = (\tfrac12, 0)$, trova le radici $a$ e $b$ che `KleinDist` calcola.
:::
