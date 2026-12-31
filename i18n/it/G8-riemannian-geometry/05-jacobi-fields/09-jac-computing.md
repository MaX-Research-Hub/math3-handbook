---
title: Calcolo dei punti coniugati
source: content/G8-riemannian-geometry/05-jacobi-fields/09-jac-computing.md
source_hash: "bc5847a7"
translator: agent
reviewed_by: ""
---

## L'equazione di Jacobi lungo una geodetica calcolata

In una carta, l'equazione delle geodetiche, i campi paralleli $E_1, \dots, E_{n-1}$ e la matrice $A$ dell'@eq:jac-matrix formano un sistema di primo ordine. Lo risolviamo con passi di ordine $4$, come nell'@alg:rgeo-flow.

::: algorithm alg:jac-integrate (Campi di Jacobi in un riferimento parallelo)
In ingresso: una metrica $g$, un punto $x$, un versore $v$, un istante $t$ e il numero $N$ di passi.

1. Scegli i vettori $E_1, \dots, E_{n-1}$ in $x$ che formano una base ortonormale di $v^\perp$. Poni $A = 0$ e $B = 1$.
2. Calcola il tensore $R$ nel punto corrente con l'@alg:rcur-riemann, e la matrice simmetrica $r_{ab} = R(E_b, v, v, E_a)$.
3. Applica il metodo di Runge-Kutta al sistema
$$ \dot{x}^k = v^k , \quad \dot{v}^k = -\Gamma^k_{ij} v^i v^j , \quad \dot{E}_a^k = -\Gamma^k_{ij} v^i E_a^j , \quad \dot{A} = B , \quad \dot{B} = -rA . $$ {#eq:jac-program}
4. Restituisci $x, v, E_a, A, B$ all'istante $t$.
:::

```go file=examples/G8/jacobi/jacobi.go region=integrate

// State is a geodesic at one time: the point X, the velocity V, parallel fields E[a] that form an orthonormal basis
// of the complement of V, and n - 1 fields J_c = sum_a A[a][c] E[a] with the derivatives sum_a B[a][c] E[a].
type State struct {
    X, V    []float64
    E, A, B [][]float64
}

// rate returns the time derivative of s: x' = v, the equations of a parallel field for v and the E[a], A' = B, and
// B' = -R_v A with the matrix R_v = (<R(E_a, v)v, E_b>).
func rate(g Metric, s State) State {
    _, inv, R := curvature.Riemann(g, s.X)
    G := christoffel(g, s.X, inv)
    d := State{X: s.V, V: turn(G, s.V, s.V), A: s.B, B: zero(len(s.A), len(s.A[0]))}
    for a := range s.E {
        d.E = append(d.E, turn(G, s.V, s.E[a]))
        for b := range s.E {
            r := value(R, s.E[a], s.V, s.V, s.E[b])
            for c := range s.B[a] {
                d.B[a][c] -= r * s.A[b][c]
            }
        }
    }
    return d
}

// Integrate follows the state s for the time t, by n steps of order 4.
func Integrate(g Metric, s State, t float64, n int) State {
    h := t / float64(n)
    for range n {
        k1 := rate(g, s)
        k2 := rate(g, s.plus(h/2, k1))
        k3 := rate(g, s.plus(h/2, k2))
        k4 := rate(g, s.plus(h, k3))
        s = s.plus(h/6, k1).plus(h/3, k2).plus(h/3, k3).plus(h/6, k4)
    }
    return s
}
```

La matrice $B$ è $A'$. L'identità $B^{\mathsf{T}} A = A^{\mathsf{T}} B$ dell'@eq:jac-lagrange è un controllo del risultato, poiché il programma non la usa.

::: algorithm alg:jac-conjugate (Primo punto coniugato)
In ingresso: $g$, $x$, $v$ come prima, un istante $b$ e un numero $N$ di passi.

1. Sia $h = b/N$ e calcola $A(h)$. Lì $\det A > 0$ se $h$ è piccolo.
2. Per $i = 1, 2, \dots$ fai un passo da $ih$ a $(i+1)h$, finché $\det A$ non cambia segno.
3. Usa la bisezione in questo passo. Per ogni istante di prova $m \in [0, h]$ fai un passo di lunghezza $m$ dallo stato in $ih$. Fermati quando l'intervallo è più corto di $10^{-12}$.
4. Restituisci l'istante. Se non c'è cambio di segno fino a $b$, dillo.
:::

```go file=examples/G8/jacobi/jacobi.go region=conjugate

// Conjugate looks for the first t in (0, end] at which det A changes its sign, along the geodesic with the point x
// and the unit velocity v. It takes n steps, and halves the step with the change until its length is below 1e-12.
func Conjugate(g Metric, x, v []float64, end float64, n int) (float64, bool) {
    h := end / float64(n)
    s := Integrate(g, Start(g, x, v), h, 4)
    for i := 1; i < n; i++ {
        next := Integrate(g, s, h, 1)
        if det(next.A)*det(s.A) <= 0 {
            a, b := 0.0, h
            for b-a > 1e-12 {
                m := (a + b) / 2
                if det(Integrate(g, s, m, 1).A)*det(s.A) > 0 {
                    a = m
                } else {
                    b = m
                }
            }
            return float64(i)*h + b, true
        }
        s = next
    }
    return 0, false
}
```

::: pitfall pit:jac-even (Moltiplicità pari)
Per l'@eq:jac-order il determinante cambia segno in $t_0$ solo se la molteplicità è dispari. Su $S^3$ si ha $\det A = \sin^2 t$. L'algoritmo supera il punto coniugato in $\pi$ e non segnala nulla, benché il programma trovi $|\det A(\pi)| < 10^{-18}$. Quindi «nessun cambio di segno» non è una dimostrazione che non esista un punto coniugato. In dimensione $2$ la molteplicità è sempre $1$, e il test è affidabile se i passi sono corti.
:::

## Test

In curvatura costante la matrice $A$ coincide con $\mathrm{sn}_k(t) \cdot 1$ fino a $t = 2$ con un errore inferiore a $6 \cdot 10^{-10}$, nelle dimensioni $2$ e $3$. Per lo sferoide dell'@ex:jac-spheroid con $c = 2$ il primo punto coniugato sull'equatore è trovato in $6.28318531$, che è $2\pi$. In $\mathbb{C}P^2$ il determinante coincide con $\sin^3 t \cos t$ (@eq:jac-cpn) fino a $4 \cdot 10^{-9}$, e il primo punto coniugato è in $1.570796$. Le costanti del @lem:jac-wronskian variano meno di $10^{-9}$ fino a $t = 2$, su uno sferoide, su una sfera di Berger e su $\mathbb{C}P^2$.

## Il luogo coniugato di un punto di un ellissoide

Le coordinate $\varphi, \theta$ non funzionano ai poli. Quindi per l'ellissoide $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1$ il programma segue la geodetica $\gamma = (x, y, z)$ in $\mathbb{R}^3$. L'accelerazione è il multiplo di $m = (\frac{x}{a^2}, \frac{y}{b^2}, \frac{z}{c^2})$ che mantiene la curva sulla superficie:
$$ \gamma'' = -\frac{\frac{x'^2}{a^2} + \frac{y'^2}{b^2} + \frac{z'^2}{c^2}}{|m|^2} \, m , \qquad K = \frac{1}{a^2 b^2 c^2 |m|^4} , \qquad f'' + Kf = 0 . $$ {#eq:jac-ellipsoid}
L'ellissoide è compatto, quindi ogni geodetica esiste per tutti i tempi (@thm:rgeo-geodesic-flow). Poiché $K$ ha un minimo positivo, $f$ ha uno zero lungo la geodetica (vedi l'@exr:jac-hundred). Il primo zero $\rho(\alpha)$ nella direzione $\alpha$ dà il punto $c(\alpha)$ del luogo coniugato. Per l'@eq:jac-envelope le cuspidi sono i cambi di segno di $\rho'$.

```go file=examples/G8/jacobi/ellipsoid.go region=locus

// Lengths returns the lengths to the first conjugate points of x in n directions with equal angles between them.
func (e Ellipsoid) Lengths(x [3]float64, n int, h float64) []float64 {
    var rho []float64
    for i := range n {
        t, _ := e.First(x, e.Direction(x, 2*math.Pi*float64(i)/float64(n)), h)
        rho = append(rho, t)
    }
    return rho
}

// Cusps counts the cusps of the conjugate locus: the changes of sign of the differences of the lengths.
func Cusps(rho []float64) int {
    n, last, count := len(rho), 0.0, 0
    for i := range 2 * n { // the first round only finds the last difference that is not 0
        if d := rho[(i+1)%n] - rho[i%n]; d != 0 {
            if i >= n && d*last < 0 {
                count++
            }
            last = d
        }
    }
    return count
}
```

Per i semiassi $1, 1.2, 1.5$ e il punto $(0.7821, 0.5127, 0.6804)$ le lunghezze vanno da $2.92683$ a $4.69344$, e il programma conta quattro cuspidi (@fig:jac-conjugate). Trova anche quattro per i semiassi $2, 1.5, 1$ e $1, 1.1, 3$ in punti che non sono ombelicali. Per il punto ombelicale $(0.59330, 0, 1.20748)$ tutte le lunghezze coincidono con $3.96635990$ entro l'arrotondamento, e tutte le geodetiche calcolate si incontrano nel punto antipodale, entro $10^{-9}$. Lì il luogo coniugato è un solo punto, come su una sfera.

::: check chk:jac-computing
1. Per quali $n$ l'@alg:jac-conjugate trova il primo punto coniugato su $S^n$?
2. Il primo punto coniugato in $\mathbb{C}P^n$ ha molteplicità $1$. Anche $\det A$ cambia segno in $\pi$?
3. Come modificheresti l'algoritmo per trovare i punti focali di un'ipersuperficie?
:::
