---
title: Trasformazioni proiettive al computer
source: content/G2-classical-geometry/09-projective-maps/07-pmap-compute.md
source_hash: "333c8b4e"
translator: agent
reviewed_by: ""
---

Il pacchetto `examples/G2/projective` del Capitolo 8 calcola congiungenti e intersezioni su $\mathbb{F}_p$. Questa sezione aggiunge tre cose: la trasformazione proiettiva che manda quattro punti in quattro punti, il birapporto e un test del teorema di Pascal. Ogni calcolo è esatto e nessuno richiede una divisione fino all'ultimo passo.

## L'applicazione di quattro punti

La dimostrazione del @thm:pmap-frame dà i passi seguenti. La matrice di una trasformazione proiettiva è determinata solo a meno di un fattore, quindi il programma può usare determinanti al posto di quozienti.

::: algorithm alg:pmap-four-points (La trasformazione proiettiva di quattro punti)
1. dato un riferimento $q_0, q_1, q_2, q_3$, calcola $d = |q_0\, q_1\, q_2|$ e $a$, $b$, $c$ come lo stesso determinante con $q_3$ al posto di $q_0$, $q_1$ o $q_2$
2. se uno tra $d$, $a$, $b$, $c$ è $0$, segnala che tre dei punti sono allineati
3. sia $Q$ la matrice con colonne $a q_0$, $b q_1$, $c q_2$
4. per mandare un riferimento $p_0, \dots, p_3$ in $q_0, \dots, q_3$, costruisci $P$ dai $p_i$ nello stesso modo e restituisci $Q \operatorname{adj}(P)$
:::

Per la regola di Cramer, $d q_3 = a q_0 + b q_1 + c q_2$. Quindi $Q$ manda $e_1$, $e_2$, $e_3$ in multipli di $q_0$, $q_1$, $q_2$ e $(1, 1, 1)$ in $d q_3$. L'aggiunta soddisfa $P \operatorname{adj}(P) = (\det P) I$, quindi $\operatorname{adj}(P)$ è un multiplo di $P^{-1}$ e non serve nessun inverso. Le sue colonne sono prodotti vettoriali di coppie di righe di $P$.

```go file=examples/G2/projective/maps.go region=four-points
// FromFrame returns a matrix that maps the standard frame [1:0:0], [0:1:0],
// [0:0:1], [1:1:1] to the points q[0], q[1], q[2], q[3]. It returns false
// when three of the four points are collinear.
func (pl Plane) FromFrame(q [4]Vec) (Mat, bool) {
    // Write q[3] = (a q[0] + b q[1] + c q[2]) / d by Cramer's rule.
    d := pl.Det(Mat{q[0], q[1], q[2]})
    a := pl.Det(Mat{q[3], q[1], q[2]})
    b := pl.Det(Mat{q[0], q[3], q[2]})
    c := pl.Det(Mat{q[0], q[1], q[3]})
    if d == 0 || a == 0 || b == 0 || c == 0 {
        return Mat{}, false
    }
    // The columns are a q[0], b q[1] and c q[2].
    var m Mat
    for i := 0; i < 3; i++ {
        m[i] = [3]int{pl.mod(a * q[0][i]), pl.mod(b * q[1][i]), pl.mod(c * q[2][i])}
    }
    return m, true
}

// FourPoints returns the matrix of the projective map that sends p[i] to
// q[i] for i = 0, 1, 2, 3. It returns false unless both lists are frames.
func (pl Plane) FourPoints(p, q [4]Vec) (Mat, bool) {
    a, okA := pl.FromFrame(p)
    b, okB := pl.FromFrame(q)
    if !okA || !okB {
        return Mat{}, false
    }
    return pl.Mul(b, pl.Adj(a)), true
}
```

Gli stessi passi con `float64` raddrizzano una fotografia. Il programma della @fig:pmap-opening manda i quattro angoli del pavimento nei quattro angoli che si vedono nella fotografia. L'inversa di questa applicazione riporta ogni punto della fotografia al pavimento, e così trasforma la fotografia in una pianta con piastrelle quadrate. Prova a farlo nell'@exr:pmap-rectify.

## Il birapporto

Per quattro punti di una retta, il programma ha bisogno dei determinanti $|x\, y|$ della @def:pmap-cross-ratio in una qualche base della retta. Non sceglie una base.

::: algorithm alg:pmap-cross-ratio (Birapporto di quattro punti)
1. dati i punti $a$, $b$, $c$, $d$ di una retta, calcola $n = a \times b$ e scegli $k$ con $n_k \ne 0$
2. per punti $x$, $y$ della retta, usa $(x \times y)_k$ al posto di $|x\, y|$
3. restituisci $(c \times a)_k\, (d \times b)_k$ per l'inverso di $(c \times b)_k\, (d \times a)_k$ modulo $p$
:::

Per $x$ e $y$ nel piano $W$ della retta, $x \times y$ è ortogonale a $W$. Quindi $x \times y = |x\, y|\, m$ per un vettore fisso $m \ne 0$, che dipende dalla base. Il fattore $m_k$ compare due volte sopra e due volte sotto, quindi si semplifica.

```go file=examples/G2/projective/maps.go region=cross-ratio
// CrossRatio returns (A, B; C, D) for four points on one line, with A, B, C
// distinct and D different from A. For points x, y of the line, the cross
// product x × y is |x y| n for one fixed vector n, so the coordinate k of the
// cross product with n[k] != 0 gives the determinants up to one factor.
func (pl Plane) CrossRatio(a, b, c, d Vec) int {
    n := pl.Cross(a, b)
    k := 0
    for n[k] == 0 {
        k++
    }
    det := func(x, y Vec) int { return pl.Cross(x, y)[k] }
    num := det(c, a) * det(d, b)
    den := det(c, b) * det(d, a)
    return pl.mod(pl.mod(num) * pl.inv(den))
}
```

## Il teorema di Pascal

I punti $[s^2 : st : t^2]$ della @prop:pmap-conic-parametrization danno tutti i $p + 1$ punti della conica $xz = y^2$. Ogni lato di un esagono è un prodotto vettoriale, e ogni intersezione di lati opposti è un altro prodotto vettoriale.

```go file=examples/G2/projective/maps.go region=pascal
// Pascal checks Pascal's theorem for the hexagon a[0], ..., a[5]. The side
// i joins a[i] and a[i+1]. It returns true when the three points where
// opposite sides meet are collinear.
func (pl Plane) Pascal(a [6]Vec) bool {
    side := func(i int) Vec { return pl.Cross(a[i], a[(i+1)%6]) }
    x := pl.Cross(side(0), side(3))
    y := pl.Cross(side(1), side(4))
    z := pl.Cross(side(2), side(5))
    return pl.Collinear(x, y, z)
}
```

## I test

I test verificano il programma rispetto ai teoremi di questo capitolo.

- Per $p = 2$, $3$ e $5$, il test esamina tutte le liste di quattro punti. Il passo 2 dell'@alg:pmap-four-points rifiuta una lista esattamente quando non è un riferimento. I riferimenti sono $168$, $5616$ e $372000$, cioè $p^3(p^3 - 1)(p^2 - 1)$, l'ordine di $\mathrm{PGL}_3(\mathbb{F}_p)$. Ciascuno è l'immagine del riferimento standard.
- Per $p = 101$, manda $1000$ riferimenti casuali in riferimenti casuali e verifica le immagini.
- Per $p = 13$, prende $2000$ quartuple casuali su una retta. Verifica che una trasformazione proiettiva casuale conservi il birapporto, e le regole $x \mapsto 1/x$ e $x \mapsto 1 - x$ del @thm:pmap-six-values. Verifica che il quadrangolo completo di un riferimento casuale dia una quaterna armonica, come nella @prop:pmap-complete-quadrilateral.
- Per $p = 7$ e $11$, verifica il teorema di Pascal su ogni esagono ordinato di punti distinti della conica: $20160$ e $665280$ esagoni.

::: check chk:pmap-compute
1. Su $\mathbb{F}_5$, usa l'@alg:pmap-four-points per mandare il riferimento standard in $[1:1:0]$, $[0:1:1]$, $[1:0:1]$, $[1:1:1]$.
2. Su $\mathbb{F}_7$, calcola il birapporto di $[0:1]$, $[1:0]$, $[1:1]$, $[3:1]$ sulla retta $\mathbf{P}^1$.
3. Perché il test di Pascal non può usare $p = 3$? Quanti esagoni verificherebbe per $p = 5$?
:::
