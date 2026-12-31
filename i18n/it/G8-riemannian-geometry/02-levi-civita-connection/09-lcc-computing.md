---
title: Calcolo del trasporto
source: content/G8-riemannian-geometry/02-levi-civita-connection/09-lcc-computing.md
source_hash: "b79c6cc8"
translator: agent
reviewed_by: ""
---

Un programma per il trasporto ha bisogno di due parti: i simboli di Christoffel di una metrica data da una formula e un metodo per l'equazione lineare @eq:lcc-parallel-equation. Il pacchetto è `examples/G8/connection`.

## Simboli di Christoffel

Per i simboli servono le derivate prime di $g_{ij}$. Un numero duale $a + \sum_i a_i \varepsilon_i$ con $\varepsilon_i \varepsilon_j = 0$ contiene un valore e tutte le sue derivate parziali. La moltiplicazione tra numeri duali è la regola del prodotto e una funzione $h$ agisce come $h(a) + h'(a) \sum_i a_i \varepsilon_i$. Se valuti la formula di $g_{ij}$ in $x^i + \varepsilon_i$, il risultato contiene $g_{ij}(x)$ e tutte le $\partial_l g_{ij}(x)$, senza errori tranne l'arrotondamento.

::: algorithm alg:lcc-christoffel (Simboli di Christoffel di una metrica)
In ingresso: una metrica $g$ su numeri duali e un punto $x$.

1. Valuta $h = g(x^1 + \varepsilon_1, \dots, x^n + \varepsilon_n)$.
2. Calcola l'inversa $(g^{kl})$ della matrice dei valori di $h$.
3. Restituisci le somme nell'@eq:lcc-christoffel, con $\partial_l g_{ij}$ lette da $h$.
:::

```go file=examples/G8/connection/connection.go region=christoffel
// Christoffel returns the symbols G[k][i][j] of the Levi-Civita connection of the metric g at the point x.
func Christoffel(g Metric, x []float64) [][][]float64 {
    n := len(x)
    at := make([]Dual, n)
    for i, v := range x {
        at[i] = Var(v, i)
    }
    h := g(at) // h[i][j].D[l] is the derivative of g_ij in the direction l
    inv := inverse(h)
    G := make([][][]float64, n)
    for k := range G {
        G[k] = make([][]float64, n)
        for i := range G[k] {
            G[k][i] = make([]float64, n)
            for j := range G[k][i] {
                for l := range n {
                    G[k][i][j] += inv[k][l] * (h[j][l].D[i] + h[i][l].D[j] - h[i][j].D[l]) / 2
                }
            }
        }
    }
    return G
}
```

## Passi di Runge-Kutta

::: algorithm alg:lcc-transport (Trasporto lungo una curva)
In ingresso: una metrica $g$, una curva $c$, un vettore $v$ in $c(a)$ e un numero $n$ di passi.

1. Sia $F(t, v)^k = -\Gamma^k_{ij}(c(t)) \, \dot{c}^i(t) \, v^j$, come nell'@eq:lcc-along-chart.
2. In ogni passo di lunghezza $h = (b - a)/n$, valuta $F$ quattro volte secondo la regola di Runge-Kutta e aggiungi la media pesata per $h$ a $v$.
3. Restituisci $v$ dopo $n$ passi.
:::

La funzione `Transport` del pacchetto fa questo. L'errore dopo tutta la curva riguarda una costante moltiplicata per $h^4$. La circonferenza a $60^\circ$ è un test, perché il risultato esatto è $-v$. La @fig:lcc-error mostra l'errore per $4$ fino a $256$ passi. Quando si dimezza il passo, l'errore diminuisce del fattore $16.0$.

::: figure fig:lcc-error {fig=g8-lcc-error width=0.8}
L'errore del programma per un giro della circonferenza unitaria a $60^\circ$ sulla sfera, in funzione del numero $n$ di passi, su due scale logaritmiche. L'errore è $9.9 \cdot 10^{-3}$ per $n = 4$ e $5.9 \cdot 10^{-10}$ per $n = 256$. La retta ha pendenza $-4$.
:::

## Due test

Su una superficie orientata, il trasporto lungo il bordo orientato positivamente di una regione semplice ruota ogni vettore di $\int K \, dA$, a meno di multipli di $2\pi$ (@thm:lgb-holonomy). Sulla sfera questo è l'@eq:lcc-latitude-angle. Sull'ellissoide della @fig:lcc-transport prendi le curve $(\varphi, \theta) = (1.2 + r \cos t, \, 0.5 + r \sin t)$. Il programma calcola l'angolo per trasporto con $300$ passi, e l'integrale di $K$ sul disco con una somma separata.

| $r$ | Angolo per trasporto | Integrale di $K$ |
| --- | --- | --- |
| 0.1 | 0.040584 | 0.040584 |
| 0.4 | 0.656210 | 0.656210 |
| 0.5 | 1.016184 | 1.016184 |

Le componenti di un vettore parallelo cambiano anche quando il vettore mantiene la sua lunghezza. Quindi verifica la lunghezza con $g_{ij} v^i v^j$, non con $\sum_i (v^i)^2$.

::: check chk:lcc-computing
1. Calcola $\sin(x + \varepsilon)$ e $1/(x + \varepsilon)$ con $\varepsilon^2 = 0$.
2. L'errore è $3.9 \cdot 10^{-5}$ con $16$ passi. Di circa quanto è grande con $160$ passi?
:::
