---
title: Calcolo della curvatura
source: content/G8-riemannian-geometry/04-curvature/07-rcur-computing.md
source_hash: "215ad5e8"
translator: agent
reviewed_by: ""
---

## La seconda equazione di struttura

::: theorem thm:rcur-cartan-second (Seconda equazione di struttura)
Sia $(e_i)$ un riferimento ortonormale con le forme duali $\theta^i$ e le forme di connessione $\omega^i_j$. Le forme
$$ \Omega^i_j = d\omega^i_j + \omega^i_k \wedge \omega^k_j $$ {#eq:rcur-cartan-second}
soddisfano $\Omega^i_j(X, Y) = \langle R(X, Y) e_j, e_i \rangle$, $\Omega^i_j = -\Omega^j_i$ e $\Omega^i_j \wedge \theta^j = 0$. In particolare, $K(e_i, e_j) = \Omega^i_j(e_i, e_j)$ per $i \ne j$.
:::

::: proof
La prima affermazione è il @thm:lcc-structure per $\nabla$ su $TM$, e la seconda è la parte 1 della @prop:rcur-symmetries. La derivata di $d\theta = -\omega \wedge \theta$ è
$$ 0 = -d\omega \wedge \theta + \omega \wedge d\theta = -d\omega \wedge \theta - \omega \wedge \omega \wedge \theta = -\Omega \wedge \theta . $$
Poni $X = e_i$ e $Y = e_j$ nella prima affermazione per ottenere $K(e_i, e_j)$.
:::

L'equazione $\Omega \wedge \theta = 0$ è la prima identità di Bianchi. Il metodo è questo: scegli un riferimento, trova $\omega$ dalla prima equazione di struttura (@thm:lcc-cartan-first) e deriva.

## Prodotti distorti

::: proposition prop:rcur-warped (Curvatura di un prodotto distorto)
Sia $g = dr^2 + f(r)^2 g_N$ su $I \times N$, dove $f > 0$ e $N$ ha dimensione $n - 1$. Per vettori ortonormali $X, Y$ tangenti a $N$
$$ K(\partial_r, X) = -\frac{f''}{f} , \qquad K(X, Y) = \frac{K_N - f'^2}{f^2} , $$ {#eq:rcur-warped}
dove $K_N$ è la curvatura del piano di $X, Y$ in $(N, g_N)$. Inoltre $\operatorname{Ric}(\partial_r, X) = 0$ e
$$ \operatorname{Ric}(\partial_r, \partial_r) = -(n-1) \frac{f''}{f} , \qquad \operatorname{Ric} = \operatorname{Ric}_N - \big( f f'' + (n-2) f'^2 \big) g_N \quad \text{su } TN . $$ {#eq:rcur-warped-ricci}
:::

::: proof
Sia $\hat{\theta}^i$ un riferimento ortonormale di $1$-forme di $N$, con le forme di connessione $\hat{\omega}^i_j$ e le forme di curvatura $\hat{\Omega}^i_j$. Poni $\theta^0 = dr$ e $\theta^i = f \, \hat{\theta}^i$. Allora $d\theta^i = f' \, dr \wedge \hat{\theta}^i - \hat{\omega}^i_j \wedge \theta^j$. Così la prima equazione di struttura vale con
$$ \omega^i_0 = f' \, \hat{\theta}^i = -\omega^0_i , \qquad \omega^i_j = \hat{\omega}^i_j . $$
Ora l'@eq:rcur-cartan-second dà
$$ \Omega^i_0 = f'' \, dr \wedge \hat{\theta}^i + f' \big( d\hat{\theta}^i + \hat{\omega}^i_j \wedge \hat{\theta}^j \big) = -\frac{f''}{f} \, \theta^i \wedge \theta^0 , \qquad \Omega^i_j = \hat{\Omega}^i_j - f'^2 \, \hat{\theta}^i \wedge \hat{\theta}^j . $$
Valuta queste forme sul riferimento. Un vettore di lunghezza $1$ per $g$ è $\frac{1}{f}$ volte un vettore di lunghezza $1$ per $g_N$, quindi $\hat{\Omega}^i_j(e_i, e_j) = K_N / f^2$. Per $\operatorname{Ric}$ prendiamo le somme dall'@eq:rcur-averages. Le forme $\Omega^i_j$ non hanno termini con $\theta^0$, quindi $\operatorname{Ric}(\partial_r, e_j) = \sum_i \Omega^i_j(e_i, \partial_r) = 0$.
:::

Per $N = S^{n-1}$ le funzioni $f = \sin r$, $r$ e $\sinh r$ danno $K = 1$, $0$ e $-1$ per tutti e due i tipi di piani, come nell'@ex:rcur-models.

::: example ex:rcur-tanh (Uno spazio che finisce come un cilindro)
Sia $f = \tanh r$ e $N = S^2$. Allora $g$ è una metrica liscia su $\mathbb{R}^3$, poiché $f$ è dispari con $f'(0) = 1$ (Sezione 1.3). Con $s = 1/\cosh r$ si ha $f' = s^2$ e $f'' = -2 s^2 \tanh r$. Quindi $K(\partial_r, X) = 2 s^2$ e $K(X, Y) = (1 - s^4)/\tanh^2 r = 1 + s^2$. Per $r = 0$ tutte e due valgono $2$. Per $r \to \infty$ tendono a $0$ e $1$, i valori di $S^2 \times \mathbb{R}$ (@fig:rcur-warped).
:::

::: figure fig:rcur-warped {fig=g8-rcur-warped width=1.0}
La metrica $dr^2 + \tanh^2 r \, ds^2$ dell'@ex:rcur-tanh. (a) Il profilo $f = \tanh r$, con i profili $r$ e $\sin r$ di $\mathbb{R}^3$ e $S^3$ (linee tratteggiate). (b) La curvatura $-f''/f$ dei piani che contengono $\partial_r$, e la curvatura $(1 - f'^2)/f^2$ dei piani tangenti alle sfere.
:::

## Metriche conformi

::: proposition prop:rcur-conformal (Cambio conforme della metrica)
Sia $g' = e^{2u} g$, e sia $B = -\operatorname{Hess} u + du \otimes du - \frac{1}{2} |du|^2 g$. Allora, come forme $4$-lineari,
$$ R' = e^{2u} ( R + B \odot g ) . $$ {#eq:rcur-conformal}
Quindi se $X, Y$ sono ortonormali per $g$, allora il loro piano ha $K' = e^{-2u} \big( K + B(X, X) + B(Y, Y) \big)$. Per $n = 2$ si ha $K' = e^{-2u} (K - \Delta u)$. Per $n \ge 3$ le forme di Weyl soddisfano $W' = e^{2u} W$.
:::

::: proof
Sia $G = \operatorname{grad} u$ e $A(Y, Z) = (Yu) Z + (Zu) Y - \langle Y, Z \rangle G$. Allora $\nabla' = \nabla + A$ dall'@eq:lcc-conformal. Prendi campi con $[X, Y] = 0$ e con $\nabla X = \nabla Y = \nabla Z = 0$ in $p$. In $p$
$$ R'(X, Y)Z - R(X, Y) Z = (\nabla_X A)(Y, Z) - (\nabla_Y A)(X, Z) + A(X, A(Y, Z)) - A(Y, A(X, Z)) . $$
Fai il prodotto scalare con $W$. Sia $h = \operatorname{Hess} u$. Nei primi due termini $h(X, Y) Z$ si cancella, e ciò che resta è
$$ h(X, Z) \langle Y, W \rangle - h(Y, Z) \langle X, W \rangle - \langle Y, Z \rangle h(X, W) + \langle X, Z \rangle h(Y, W) = -(h \odot g)(X, Y, Z, W) . $$
Negli ultimi due termini $A(Y, Z) u = 2 (Yu)(Zu) - \langle Y, Z \rangle |G|^2$. I termini simmetrici in $X, Y$ si cancellano. Ciò che resta, moltiplicato scalarmente per $W$, è $\big( du \otimes du - \frac{1}{2} |du|^2 g \big) \odot g$, perché è
$$ (Yu)(Zu) X - (Xu)(Zu) Y + \big( (Xu) \langle Y, Z \rangle - (Yu) \langle X, Z \rangle \big) G - |G|^2 \big( \langle Y, Z \rangle X - \langle X, Z \rangle Y \big) . $$
Il fattore $e^{2u}$ nell'@eq:rcur-conformal deriva da $\langle \cdot, W \rangle' = e^{2u} \langle \cdot, W \rangle$.

Per $K'$, dividiamo $R'(X, Y, Y, X)$ per $e^{4u}$. Per $n = 2$ la somma $B(X, X) + B(Y, Y)$ è $-\Delta u + |du|^2 - |du|^2$. Per $n \ge 3$ scriviamo $R = P \odot g + W$. Allora $R' = (P + B) \odot g' + e^{2u} W$, e l'ultima forma ha forma di Ricci $0$. Per l'unicità nella @prop:rcur-decomposition è $W'$.
:::

Quindi una metrica di dimensione $n \ge 4$ con $W \ne 0$ non ha una carta in cui $g_{ij} = e^{2u} \delta_{ij}$.

::: example ex:rcur-half-space (Il semispazio)
Su $x_n > 0$ sia $g$ la metrica piatta e $u = -\log x_n$. Allora $\operatorname{Hess} u = du \otimes du = x_n^{-2} dx_n^2$ e $|du|^2 = x_n^{-2}$. Quindi $B = -\frac{1}{2} x_n^{-2} g = -\frac{1}{2} g'$ e $R' = -\frac{1}{2} \, g' \odot g'$. Questa è la curvatura costante $-1$.
:::

## Un programma

Un getto di ordine $2$ contiene il valore, la derivata prima e la derivata seconda di una funzione in un punto. La regola del prodotto stabilisce come moltiplicare i getti. Se si valuta la formula di $g_{ij}$ sui getti delle coordinate, si ottengono tutte le derivate nell'@eq:rcur-chart, senza altri errori che quelli di arrotondamento.

::: algorithm alg:rcur-riemann (Il tensore di curvatura di una metrica)
In ingresso: una metrica $g$ su getti di ordine $2$ e un punto $x$.

1. Valuta $g$ sui getti delle coordinate $x^1, \dots, x^n$.
2. Calcola l'inversa $(g^{mp})$ della matrice dei valori.
3. Restituisci i numeri dall'@eq:rcur-chart, con le derivate lette dai getti.
:::

```go file=examples/G8/curvature/curvature.go region=riemann

// Riemann returns the metric h at the point x, its inverse, and the tensor R[i][j][k][l] = <R(d_i, d_j)d_k, d_l>.
func Riemann(g Metric, x []float64) (h, inv [][]float64, R [][][][]float64) {
    n, a := len(x), g(Vars(x))
    h = values(a)
    inv = inverse(h)
    // low is <nabla_{d_i} d_j, d_l>, the Christoffel symbol with the upper index lowered
    low := func(l, i, j int) float64 { return (a[j][l].D[i] + a[i][l].D[j] - a[i][j].D[l]) / 2 }
    R = tensor(n)
    each(n, func(i, j, k, l int) {
        s := (a[j][l].H[i][k] + a[i][k].H[j][l] - a[j][k].H[i][l] - a[i][l].H[j][k]) / 2
        for m := range n {
            for p := range n {
                s += inv[m][p] * (low(m, i, k)*low(p, j, l) - low(m, j, k)*low(p, i, l))
            }
        }
        R[i][j][k][l] = s
    })
    return h, inv, R
}
```

Nei test, per $20$ metriche casuali in dimensione $4$ le simmetrie della @prop:rcur-symmetries valgono entro $2 \cdot 10^{-16}$. I tre modelli danno $1$, $0$ e $-1$ entro $10^{-10}$, e la @prop:rcur-warped e la @prop:rcur-conformal coincidono con il calcolo diretto.

::: check chk:rcur-computing
1. Per quali $f > 0$ la metrica $dr^2 + f(r)^2 ds^2$ su $I \times S^{n-1}$ ha $K(\partial_r, X) = 0$ per ogni $X$?
2. Calcola la curvatura di $e^{2u}(dx^2 + dy^2)$ con $u = x^2 + y^2$.
3. Perché $S^2 \times S^2$ non ha una carta con $g_{ij} = e^{2u} \delta_{ij}$?
:::
