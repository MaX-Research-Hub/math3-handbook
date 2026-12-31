---
title: Calcolo delle geodetiche
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/09-rgeo-computing.md
source_hash: "b75b187c"
translator: agent
reviewed_by: ""
---

Un programma per le geodetiche risolve due problemi. Nel primo, dato un punto e una velocità, si segue la geodetica. Nel secondo, dati due punti, si cerca la velocità che porta da uno all'altro. Il pacchetto è `examples/G8/geodesics`.

## Il flusso

::: algorithm alg:rgeo-flow (Flusso geodetico)
In ingresso: una metrica $g$, un punto $x$, un vettore $v$, un istante $t$ e un numero $n$ di passi.

1. Sia $a(x, v)^k = -\Gamma^k_{ij}(x) \, v^i v^j$, con i simboli di Christoffel dell'@alg:lcc-christoffel.
2. In ogni passo di lunghezza $h = t/n$, applica il metodo di Runge-Kutta a $\dot{x} = v$, $\dot{v} = a(x, v)$, il sistema @eq:rgeo-geodesic-field.
3. Restituisce $x$ e $v$ dopo $n$ passi. Per $t = 1$ il punto è $\exp_x(v)$.
:::

```go file=examples/G8/geodesics/geodesics.go region=flow
// acceleration returns the second derivative of the coordinates of a geodesic: a^k = -G^k_ij v^i v^j.
func acceleration(g Metric, x, v []float64) []float64 {
    a := make([]float64, len(x))
    for k, Gk := range connection.Christoffel(g, x) {
        for i := range Gk {
            for j := range Gk[i] {
                a[k] -= Gk[i][j] * v[i] * v[j]
            }
        }
    }
    return a
}

// Flow follows the geodesic with the point x and the velocity v at the time 0. It returns the point and the
// velocity at the time t, by n steps of order 4.
func Flow(g Metric, x, v []float64, t float64, n int) ([]float64, []float64) {
    h := t / float64(n)
    for range n {
        a1 := acceleration(g, x, v)
        v2 := plus(v, h/2, a1)
        a2 := acceleration(g, plus(x, h/2, v), v2)
        v3 := plus(v, h/2, a2)
        a3 := acceleration(g, plus(x, h/2, v2), v3)
        v4 := plus(v, h, a3)
        a4 := acceleration(g, plus(x, h, v3), v4)
        x = plus(x, h/6, plus(plus(v, 2, v2), 1, plus(v4, 2, v3)))
        v = plus(v, h/6, plus(plus(a1, 2, a2), 1, plus(a4, 2, a3)))
    }
    return x, v
}
```

Tre test usano fatti di questo capitolo.

- Sulla sfera la geodetica esatta è una circonferenza massima. All'istante $3$, la distanza da questa è $1.9 \cdot 10^{-8}$ con $100$ passi e $1.2 \cdot 10^{-9}$ con $200$ passi. Se dimezzi il passo, l'errore cala di un fattore vicino a $16$.
- Sull'ellissoide con tre semiassi diversi, la velocità è costante. Per una geodetica vale $0.747155051797$ all'istante $0$, e ha le stesse dodici cifre all'istante $10$.
- Sul toro della @fig:rgeo-clairaut, il numero $f(r)^2 \, \theta'$ della @prop:rgeo-killing-clairaut resta costante con un errore inferiore a $10^{-9}$. Per $c = 1.5$ e $c = 2.5$, la distanza minima dall'asse è $c$, entro $10^{-3}$.

## Metodo di tiro

Siano $p$ e $q$ punti di una stessa carta. L'equazione $\exp_p(v) = q$ è un sistema di $n$ equazioni nelle $n$ componenti di $v$. Il metodo di tiro lo risolve con i passi di Newton.

::: algorithm alg:rgeo-shooting (Metodo di tiro)
In ingresso: una metrica $g$, i punti $p$ e $q$, e un vettore iniziale $v$.

1. Calcola $y = \exp_p(v)$ con l'@alg:rgeo-flow. Fermati se $|q - y|$ è piccolo.
2. Calcola la derivata $D$ di $\exp_p$ in $v$ dai punti $\exp_p(v \pm \varepsilon e_j)$.
3. Risolvi $D w = q - y$. Dimezza $w$ finché $\exp_p(v + w)$ è più vicino a $q$ di $y$. Rinuncia se servono più di quattro dimezzamenti.
4. Sostituisci $v$ con $v + w$ e torna al passo 1.
:::

```go file=examples/G8/geodesics/geodesics.go region=shooting
// Shoot looks for a vector v at p with exp_p(v) = q, by Newton steps that start from the vector v. A step is halved
// until it brings the end point closer to q. Shoot stops when the distance |exp_p(v) - q| in the coordinates is at
// most tol. It returns the last vector and these distances, one for each step.
func Shoot(g Metric, p, q, v []float64, n, steps int, tol float64) ([]float64, []float64) {
    miss := func(v []float64) []float64 { y, _ := Flow(g, p, v, 1, n); return plus(q, -1, y) }
    m := miss(v)
    misses := []float64{norm(m)}
    for len(misses) <= steps && norm(m) > tol {
        w, s := solve(derivative(miss, v), m), 1.0
        next := miss(plus(v, s, w))
        for !(norm(next) < norm(m)) {
            if s /= 2; s < 0.05 {
                return v, misses
            }
            next = miss(plus(v, s, w))
        }
        v, m = plus(v, s, w), next
        misses = append(misses, norm(m))
    }
    return v, misses
}
```

La @fig:rgeo-shooting mostra un esempio sull'ellissoide. Il vettore iniziale è $q - p$ nelle coordinate. Le distanze degli estremi da $q$ sono

| Passo | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Errore | $4.4 \cdot 10^{-1}$ | $1.1 \cdot 10^{-1}$ | $1.5 \cdot 10^{-2}$ | $2.4 \cdot 10^{-4}$ | $5.2 \cdot 10^{-8}$ | $< 10^{-14}$ |

Dal passo 2 in poi, il numero di cifre esatte raddoppia circa a ogni passo.

::: figure fig:rgeo-shooting {fig=g8-rgeo-shooting width=1.0}
Metodo di tiro sull'ellissoide con semiassi $2$, $1.5$ e $1$, da $p = (1.2, 0.2)$ a $q = (1.9, 1.7)$ nelle coordinate $(\varphi, \theta)$. (a) Le geodetiche dei passi $0$, $1$ e $2$ (grigie) e dell'ultimo passo. L'ultima quasi copre la curva del passo $2$. (b) Le stesse curve nelle coordinate. L'ultimo vettore è $v = (-0.2002, 1.8988)$ e la geodetica ha lunghezza $2.7215$.
:::

Il semipiano è un test, perché l'@eq:rmet-half-space-distance dà la distanza. Da $(0, 1)$ a $(1, 1)$ il programma trova la lunghezza $0.9624236501$. Il valore esatto $\operatorname{arcosh} \frac32$ ha le stesse dieci cifre.

::: pitfall pit:rgeo-shooting
Il metodo di tiro trova una geodetica da $p$ a $q$, non sempre la più breve. Il vettore iniziale decide quale. Sull'ellissoide della @fig:rgeo-shooting, il programma cerca anche una geodetica verso le coordinate $(1.9, 1.7 - 2\pi)$ dello stesso punto. Quella che trova gira dall'altro lato della superficie e ha lunghezza $7.3499$. Se i punti sono più vicini di $\operatorname{inj}(p)$, allora il vettore con $|v| < \operatorname{inj}(p)$ dà la curva più breve (@thm:rgeo-locally-shortest). In un vettore dove la derivata di $\exp_p$ non è invertibile, il passo 3 può fallire. Il Capitolo 5 studia questi vettori.
:::

::: check chk:rgeo-computing
1. Perché il test sull'ellissoide usa $|\gamma'|$ e non la lunghezza euclidea di $(\dot{x}^1, \dot{x}^2)$?
2. Quante volte il programma segue una geodetica in un passo dell'@alg:rgeo-shooting in dimensione $n$, se il passo non viene dimezzato?
3. Che cosa fa il metodo di tiro in $\mathbb{R}^n$ con le coordinate $x^i$?
:::
