---
title: Geometria iperbolica al computer
source: content/G2-classical-geometry/10-hyperboloid/07-hyb-compute.md
source_hash: "fabf8e73"
translator: agent
reviewed_by: ""
---

Nel modello dell'iperboloide un punto è un vettore di tre numeri, una retta è la sua normale unitaria e un'isometria è una matrice $3 \times 3$. Il pacchetto `examples/G2/hyper` calcola con questi oggetti in virgola mobile, e i Capitoli 11 e 12 lo usano di nuovo.

## Distanza con piena precisione

La formula $d = \operatorname{arcosh}(-\langle x, y \rangle)$ perde metà delle cifre per punti vicini: vicino a $1$, $\operatorname{arcosh} t \approx \sqrt{2(t - 1)}$, quindi un errore di arrotondamento di $10^{-16}$ in $t$ provoca un errore di $10^{-8}$ in $d$. Il programma usa l'identità della dimostrazione del @lem:hyb-swap:
$$\langle x - y, x - y \rangle = 2 (\cosh d - 1) = 4 \sinh^2 \frac{d}{2}, \qquad d = 2 \operatorname{arsinh} \frac{\sqrt{\langle x - y, x - y \rangle}}{2}.$$
La differenza $x - y$ conserva la piena precisione relativa, e così pure $d$. Il codice contiene anche la riflessione della @def:hyb-reflection e la normale del @lem:hyb-swap.

```go file=examples/G2/hyper/hyper.go region=reflection
// Form returns the Lorentz form <x, y> = x1 y1 + x2 y2 - x3 y3.
func Form(x, y Vec) float64 {
    return x[0]*y[0] + x[1]*y[1] - x[2]*y[2]
}

// Dist returns the distance of two points of the hyperboloid. It is
// arcosh(-<x, y>), computed as 2 arsinh(|x - y|/2) with |v|^2 = <v, v>,
// which keeps full accuracy when x and y are close.
func Dist(x, y Vec) float64 {
    d := Add(x, Scale(-1, y))
    return 2 * math.Asinh(math.Sqrt(math.Max(0, Form(d, d)))/2)
}

// Reflection returns the matrix of x -> x - 2 <x, n> n, the reflection in
// the line with the spacelike unit normal n.
func Reflection(n Vec) Mat {
    var r Mat
    jn := Vec{n[0], n[1], -n[2]} // <x, n> = jn . x
    for i := range 3 {
        for j := range 3 {
            r[i][j] = -2 * n[i] * jn[j]
        }
        r[i][i]++
    }
    return r
}

// Bisector returns the unit normal of the reflection that swaps the
// distinct points x and y: the vector x - y scaled to <n, n> = 1.
func Bisector(x, y Vec) Vec {
    d := Add(x, Scale(-1, y))
    return Scale(1/math.Sqrt(Form(d, d)), d)
}
```

## Tre riflessioni

La dimostrazione del @thm:hyb-three-reflections diventa la seguente procedura.

::: algorithm alg:hyb-decompose (Un'isometria come riflessioni)
1. dato $A$ in $\mathrm{O}^+(2,1)$, calcola $p = A e_3$
2. se $p \ne e_3$, poni $n_1 = (p - e_3) / \sqrt{\langle p - e_3, p - e_3 \rangle}$ e sostituisci $A$ con $r_{n_1} A$, che fissa $e_3$
3. leggi il blocco $Q$, $2 \times 2$, nell'angolo in alto a sinistra di $A$
4. se $\det Q < 0$, $Q$ è la riflessione rispetto alla retta di angolo $t$, dove $2t$ è l'angolo della prima colonna di $Q$; aggiungi la normale $(-\sin t, \cos t, 0)$
5. altrimenti $Q$ è una rotazione di angolo $t$; se $t \ne 0$, aggiungi le normali $(-\sin(t/2), \cos(t/2), 0)$ e $(0, 1, 0)$
:::

Le normali del passo 5 appartengono alle rette di angolo $t / 2$ e $0$, le cui riflessioni compongono una rotazione di angolo $t$ (@prop:hyb-two-reflections).

```go file=examples/G2/hyper/hyper.go region=decompose
// Decompose returns at most three unit normals n1, ..., nk such that
// A = R(n1) ... R(nk), for A in O+(2,1) and R = Reflection.
func Decompose(a Mat, tol float64) []Vec {
    var ns []Vec
    p := a.Apply(Origin)
    if Dist(p, Origin) > tol {
        n := Bisector(p, Origin) // R(n) swaps p and the origin
        ns = append(ns, n)
        a = Mul(Reflection(n), a) // now a fixes the origin
    }
    // a acts on the plane x3 = 0 by the 2 by 2 block q.
    q00, q01, q10 := a[0][0], a[0][1], a[1][0]
    if q00*a[1][1]-q01*q10 < 0 { // one reflection
        t := math.Atan2(q10, q00) / 2 // the mirror is at the angle t
        return append(ns, Vec{-math.Sin(t), math.Cos(t), 0})
    }
    t := math.Atan2(q10, q00) // a rotation by t
    if math.Abs(t) > tol {
        ns = append(ns, Vec{-math.Sin(t / 2), math.Cos(t / 2), 0}, Vec{0, 1, 0})
    }
    return ns
}
```

## Classificare e risolvere

::: algorithm alg:hyb-classify (Il tipo di un'isometria)
1. dato $A$ in $\mathrm{O}^+(2,1)$ e una tolleranza $\varepsilon$, calcola $\det A$ e $\operatorname{tr} A$
2. se $\det A < 0$, segnala che $A$ inverte l'orientamento
3. se $\operatorname{tr} A < 3 - \varepsilon$, segnala ellittica; se $\operatorname{tr} A > 3 + \varepsilon$, segnala una traslazione
4. altrimenti segnala l'identità se $A$ è entro $\varepsilon$ da $I$, e parabolica in caso contrario
:::

Questo è il @thm:hyb-classification. L'arrotondamento allontana la traccia di una matrice parabolica da $3$, quindi il test ha bisogno di una tolleranza.

::: algorithm alg:hyb-solve (Risolvere un triangolo dai suoi lati)
1. dati i lati $a$, $b$, $c$ di un triangolo, calcola $\cos \alpha = (\cosh b \cosh c - \cosh a) / (\sinh b \sinh c)$
2. limita il valore a $[-1, 1]$ e calcola $\arccos$
3. fai lo stesso per $\beta$ e $\gamma$ con i lati permutati
:::

La funzione `Solve` segue il @thm:hyb-law-cosines. Per i lati $1$, $1.5$ e $2$ restituisce gli angoli $0.3295$, $0.6264$ e $1.6237$, con difetto $0.5620$.

I test verificano le funzioni con una precisione di $10^{-12}$. Verificano che ogni riflessione appartenga al gruppo, abbia determinante $-1$ e scambi i punti da cui è stata costruita. Per $1000$ isometrie casuali moltiplicano le riflessioni di `Decompose` e confrontano con la matrice. Per triangoli casuali sistemano i vertici, misurano gli angoli e confrontano con `Solve`, il teorema dei seni e il @thm:hyb-angle-sum.

::: check chk:hyb-compute
1. Trova la normale che il passo 2 dell'@alg:hyb-decompose dà per $A = B_2$.
2. Che cosa segnala l'@alg:hyb-classify per la matrice $-J$, cioè $\operatorname{diag}(-1, -1, 1)$?
3. Perché il programma non calcola la distanza come $\operatorname{arcosh}(-\langle x, y \rangle)$?
:::
