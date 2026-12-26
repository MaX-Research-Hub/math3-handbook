---
title: Medie sferiche
source: content/N9-partial-differential-equations/06-wave-equation/04-pwv-spherical-means.md
source_hash: "ad9fae18"
translator: agent
reviewed_by: ""
---

## Da uno spazio a una retta

Per $n \ge 2$ l'operatore $\partial_t^2 - \Delta$ non è un prodotto di due operatori di trasporto come nell'@eq:pwv-factors. L'idea di Poisson è guardare la soluzione da un punto $x$ e dimenticare le direzioni. Prendi la [[spherical-mean|media sferica]] di $u(\cdot, t)$ sulla sfera di raggio $r$ centrata in $x$,
$$ M_u(x, r, t) = \frac{1}{n\omega_n} \int_{S^{n-1}} u(x + rz, t) \, d\sigma(z) . $$ {#eq:pwv-mean}
Per $r > 0$ questa è la media sferica della @def:plp-spherical-mean della funzione $u(\cdot, t)$. L'integrale ha senso per ogni $r$ reale. È pari in $r$, poiché $\sigma$ non cambia con $z \mapsto -z$. Per $r = 0$ vale $u(x, t)$. Quindi se conosciamo la media per $r$ piccolo, conosciamo la soluzione in $x$ (@fig:pwv-spherical-means).

::: figure fig:pwv-spherical-means {fig=n9-pwv-spherical-means width=0.85}
(a) Le sfere $\partial B(x, r)$ attorno a un punto fisso $x$, qui con $r = \frac12, 1, \frac32$. (b) La media di $w(y) = \cos y_1$ in $\mathbb{R}^3$ sulla sfera di raggio $r$ centrata in $x = 0$. Vale $\frac{\sin r}{r}$, una funzione pari di $r$ con valore $w(0) = 1$ per $r = 0$.
:::

::: proposition prop:pwv-epd (Equazione di Eulero, Poisson e Darboux) {lean="none: Mathlib has no spherical means in R^n with their derivative in the radius"}
Sia $n \ge 2$ e $x \in \mathbb{R}^n$.

1. Sia $w \in C^k(\mathbb{R}^n)$ con $k \ge 2$. Allora $M(x, r) = \frac{1}{n\omega_n} \int_{S^{n-1}} w(x + rz) \, d\sigma(z)$ è di classe $C^k$ su $\mathbb{R}^n \times \mathbb{R}$. Vale $M(x, 0) = w(x)$, $M_r(x, 0) = 0$ e $M_{rr}(x, 0) = \frac1n \Delta w(x)$. Per $r \ne 0$
$$ \Delta_x M = M_{rr} + \frac{n - 1}{r} M_r . $$ {#eq:pwv-darboux}
Per $r \to 0$ il secondo membro tende a $\Delta w(x)$.
2. Sia $u$ di classe $C^2$ su $\mathbb{R}^n \times [0, T]$ con $u_{tt} = \Delta u$, $u(\cdot, 0) = g$ e $u_t(\cdot, 0) = h$. Allora $M(r, t) = M_u(x, r, t)$ è di classe $C^2$ su $\mathbb{R} \times [0, T]$ con $M(0, t) = u(x, t)$ e $M_r(0, t) = 0$. Per $r \ne 0$
$$ M_{tt} = M_{rr} + \frac{n - 1}{r} M_r , \qquad M(r, 0) = M_g(x, r) , \quad M_t(r, 0) = M_h(x, r) . $$ {#eq:pwv-epd}
Per $r = 0$ l'equazione vale con $\frac{n-1}{r} M_r$ sostituito dal suo limite $(n - 1) M_{rr}(0, t)$.
:::

::: proof
*Regolarità.* Le derivate di $w(x + rz)$ rispetto a $x$ e $r$ fino all'ordine $k$ sono continue in $(x, r, z)$. Per $(x, r)$ in un insieme limitato sono limitate, poiché $z$ percorre la sfera compatta. La misura $\sigma$ è finita. Quindi per il @thm:mct-parameter-derivative e il @thm:mct-parameter-continuity possiamo derivare $k$ volte sotto il segno di integrale, e le derivate di $M$ sono continue. Questo include $r = 0$. Nella parte 2 lo stesso ragionamento si applica a $u(x + rz, t)$ come funzione di $(r, t)$.

*Il punto $r = 0$.* Qui $M(x, 0) = w(x)$. La derivata $M_r(x, 0)$ è la media di $\nabla w(x) \cdot z$, che è $0$ perché $z \mapsto -z$ ne cambia il segno. La derivata $M_{rr}(x, 0)$ è la media di $\sum_{i,j} w_{x_i x_j}(x) z_i z_j$. Per $i \ne j$ la media di $z_i z_j$ è $0$, per la riflessione $z_i \mapsto -z_i$. Per simmetria le medie di $z_1^2, \dots, z_n^2$ sono uguali, e la loro somma è $1$. Quindi ciascuna vale $\frac1n$, e $M_{rr}(x, 0) = \frac1n \Delta w(x)$. Poiché $M_r(x, 0) = 0$, il rapporto $\frac1r M_r$ tende a $M_{rr}(x, 0)$ per $r \to 0$. Quindi il secondo membro dell'@eq:pwv-darboux tende a $\frac1n \Delta w + \frac{n-1}{n} \Delta w = \Delta w(x)$.

*L'equazione.* Entrambi i membri dell'@eq:pwv-darboux sono pari in $r$, quindi sia $r > 0$. Per il @lem:plp-mean-derivative e le coordinate polari (@thm:cvar-polar)
$$ r^{n-1} M_r(x, r) = \frac{1}{n\omega_n} \int_{B(x, r)} \Delta w \, dy = \int_0^r s^{n-1} M_{\Delta w}(x, s) \, ds . $$ {#eq:pwv-flux}
La funzione integranda è continua in $s$. Deriviamo rispetto a $r$ e otteniamo $(r^{n-1} M_r)_r = r^{n-1} M_{\Delta w}$, cioè $M_{rr} + \frac{n-1}{r} M_r = M_{\Delta w}$. Deriva rispetto a $x$ sotto il segno di integrale, e ottieni $\Delta_x M = M_{\Delta w}$. Questo dimostra la parte 1. Per la parte 2 usa l'@eq:pwv-flux con $w = u(\cdot, t)$ a un tempo fisso. Allora $M_{\Delta u} = M_{u_{tt}} = M_{tt}$, dove l'ultimo passaggio è la derivata rispetto a $t$ sotto il segno di integrale.
:::

## Tre dimensioni

Per $n = 3$ l'@eq:pwv-epd diventa l'equazione di una corda.

::: corollary cor:pwv-string (La funzione $rM$ in tre dimensioni) {lean="none: needs the Euler-Poisson-Darboux equation for spherical means, which Mathlib does not have"}
Sia $n = 3$, e siano $u$ e $M$ come nella parte 2 della @prop:pwv-epd. Allora $v(r, t) = rM(r, t)$ è di classe $C^2$ su $\mathbb{R} \times [0, T]$ e dispari in $r$. Soddisfa
$$ v_{tt} = v_{rr} , \qquad v(r, 0) = rM_g(x, r) , \quad v_t(r, 0) = rM_h(x, r) , \qquad v_r(0, t) = u(x, t) . $$ {#eq:pwv-radial-string}
:::

::: proof
Vale $v_r = M + rM_r$ e $v_{rr} = 2M_r + rM_{rr} = r\big( M_{rr} + \frac2r M_r \big) = rM_{tt} = v_{tt}$ per $r \ne 0$. Per $r = 0$ sia $v_{rr} = 2M_r$ sia $v_{tt}$ valgono $0$. Il valore $v_r(0, t)$ è $M(0, t) = u(x, t)$.
:::

::: example ex:pwv-plane-mean (Un'onda stazionaria nello spazio)
La funzione $u(y, t) = \cos y_1 \cos t$ risolve $u_{tt} = \Delta u$ in $\mathbb{R}^3$. La sua media su $\partial B(0, r)$ è $\frac{\sin r}{r} \cos t$, poiché la media di una funzione di $z_1$ sulla sfera unitaria di $\mathbb{R}^3$ è $\frac12 \int_{-1}^1 \dots \, dz_1$. Quindi $v = \sin r \cos t$. Questa è l'onda stazionaria dell'@ex:pwv-standing, e $v_r(0, t) = \cos t = u(0, t)$.
:::

Il trucco funziona perché $\frac{n-1}{r}$ è $\frac2r$ per $n = 3$. Per $n = 2$ nessuna potenza di $r$ trasforma l'@eq:pwv-epd nell'equazione di una corda. Per $n = 5$ una combinazione di $rM$ e $r^2 M_r$ lo fa (@exr:pwv-five).

::: check chk:pwv-spherical-means
1. Sia $w(y) = |y|^2$ in $\mathbb{R}^n$. Trova $M(x, r)$ e verifica l'@eq:pwv-darboux.
2. Perché $M_r(x, 0) = 0$, anche se $\nabla w(x)$ può non essere $0$?
3. La funzione $M = \frac{F(r - t)}{r}$ risolve l'equazione dell'@eq:pwv-epd per $n = 3$ e $r > 0$. Supponi che sia la media di una soluzione $u$ di classe $C^2$ su $\mathbb{R}^3 \times [0, T]$. Dimostra che $F = 0$ su $[-T, 0]$.
:::
