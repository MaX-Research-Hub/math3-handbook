---
title: Palle e circonferenze piccole
source: content/G8-riemannian-geometry/04-curvature/05-rcur-small.md
source_hash: "dc711291"
translator: agent
reviewed_by: ""
---

## La metrica in coordinate normali

Sia $x$ un sistema di coordinate normali in $p$ (@prop:rgeo-normal-coordinates). Sono le coordinate in cui ogni retta $t \mapsto tx$ è una geodetica e $g_{ij}(0) = \delta_{ij}$.

::: theorem thm:rcur-normal-expansion (Sviluppo della metrica)
In coordinate normali in $p$, con $R_{ijkl}$ e $\operatorname{Ric}_{kl}$ calcolati in $p$,
$$ g_{ij}(x) = \delta_{ij} - \tfrac{1}{3} R_{iklj} \, x^k x^l + O(|x|^3) , \qquad \sqrt{\det g(x)} = 1 - \tfrac{1}{6} \operatorname{Ric}_{kl} \, x^k x^l + O(|x|^3) . $$ {#eq:rcur-normal}
:::

::: proof
*Una prima identità.* La retta $t \mapsto tx$ è una geodetica, quindi $\Gamma^k_{ij}(tx) \, x^i x^j = 0$. Abbassando l'indice questa diventa
$$ \big( \partial_j g_{ik} - \tfrac{1}{2} \, \partial_i g_{jk} \big)(tx) \, x^j x^k = 0 . $$ {#eq:rcur-line}
Moltiplicandola per $x^i$ ottieni $\frac{1}{2} \frac{d}{dt} \big( g_{jk}(tx) x^j x^k \big) = 0$. Quindi $g_{jk}(y) y^j y^k = |y|^2$ per ogni $y$. Derivando rispetto a $y^i$ e ponendo $y = tx$ si ha $t \, \partial_i g_{jk}(tx) \, x^j x^k = 2 \big( x^i - g_{ik}(tx) x^k \big)$. Sia $h_i(t) = g_{ik}(tx) x^k - x^i$. Per l'@eq:rcur-line la derivata $h_i'(t) = \partial_j g_{ik}(tx) \, x^j x^k$ è la metà di $\partial_i g_{jk}(tx) x^j x^k$. Quindi $t h_i' = -h_i$ e $t h_i(t)$ è costante. Vale $0$ per $t = 0$. Quindi $h_i = 0$ e
$$ g_{ik}(x) \, x^k = x^i \qquad \text{per ogni piccolo } x. $$ {#eq:rcur-radial}

*Coefficienti di Taylor.* Scrivi $g_{ij,k}$ e $g_{ij,kl}$ per la derivata prima e seconda in $0$. La parte di ordine $2$ dell'@eq:rcur-radial è $g_{ik,l} \, x^k x^l = 0$ per ogni $x$. Quindi $g_{ik,l}$ è antisimmetrico in $k, l$ e simmetrico in $i, k$. Allora è $0$: tre scambi di ogni tipo riportano alla stessa espressione con segno $-1$. La parte di ordine $3$ è $g_{ij,kl} \, x^j x^k x^l = 0$ per ogni $x$. La somma sulle permutazioni di $j, k, l$ è $0$, quindi
$$ g_{ij,kl} + g_{ik,lj} + g_{il,jk} = 0 . $$ {#eq:rcur-cyclic}

*La parte quadratica.* Fissa $x$ e $i, j$, e indica con un indice $x$ una somma con $x^k$, per esempio $g_{ij,xx} = g_{ij,kl} x^k x^l$. Sia $a = g_{ij,xx}$. Per l'@eq:rcur-cyclic con due degli ultimi tre indici uguali a $x$ si ha $a = -2 g_{ix,jx}$. Scambiando $i$ e $j$ ottieni $a = -2 g_{jx,ix}$. Per l'@eq:rcur-cyclic con primo indice $x$ si ha $g_{xi,jx} + g_{xj,xi} + g_{xx,ij} = 0$, quindi $g_{xx,ij} = a$. Le derivate prime si annullano in $0$, quindi l'@eq:rcur-chart dà
$$ R_{ixxj} = \tfrac{1}{2} \big( g_{xj,ix} + g_{ix,xj} - g_{xx,ij} - g_{ij,xx} \big) = \tfrac{1}{2} \big( {-\tfrac{a}{2}} - \tfrac{a}{2} - a - a \big) = -\tfrac{3}{2} \, a . $$
Quindi la parte quadratica di $g_{ij}$ è $\frac{1}{2} a = -\frac{1}{3} R_{iklj} x^k x^l$. Il resto nella formula di Taylor è $O(|x|^3)$, perché $g$ è liscia.

*Il determinante.* Per una matrice piccola $A$ si ha $\sqrt{\det(1 + A)} = 1 + \frac{1}{2} \operatorname{tr} A + O(|A|^2)$. Qui $\operatorname{tr} A = -\frac{1}{3} \sum_i R_{ikli} x^k x^l + O(|x|^3)$ e $\sum_i R_{ikli} = \operatorname{Ric}_{kl}$.
:::

Quindi $R$ in $p$ determina tutte le derivate seconde della metrica in coordinate normali, e non restano altri numeri. Nella direzione di un versore $v$ la densità di volume alla distanza $t$ è $1 - \frac{1}{6} \operatorname{Ric}(v, v) t^2 + O(t^3)$.

## Volume e lunghezza

Sia $\omega_n$ il volume della palla unitaria di $\mathbb{R}^n$ e sia $B_r(p)$ la palla di raggio $r$ centrata in $p$. Per $r$ piccolo è l'immagine di $\{ |x| < r \}$ in coordinate normali (@thm:rgeo-locally-shortest).

::: corollary cor:rcur-small-balls (Palle e circonferenze piccole)
1. Per $r \to 0$
$$ \frac{\mathrm{vol}(B_r(p))}{\omega_n r^n} = 1 - \frac{\operatorname{scal}(p)}{6(n+2)} \, r^2 + O(r^4) . $$ {#eq:rcur-ball}
2. Siano $u, v$ ortonormali in $T_pM$. La curva $c_r(\theta) = \exp_p(r \cos\theta \, u + r \sin\theta \, v)$, $0 \le \theta \le 2\pi$, ha lunghezza
$$ L(c_r) = 2\pi r \Big( 1 - \frac{K(u, v)}{6} \, r^2 + O(r^3) \Big) . $$ {#eq:rcur-circle}
:::

::: proof
Per la parte 1, integra $\sqrt{\det g}$ su $\{ |x| < r \}$. L'integrale di $x^k x^l$ è $0$ per $k \ne l$. Per $k = l$ è $\frac{1}{n} \int |x|^2 dx = \frac{\omega_n}{n+2} r^{n+2}$. Quindi il termine quadratico dà $-\frac{1}{6} \operatorname{scal}(p) \frac{\omega_n}{n+2} r^{n+2}$. I termini di Taylor di ordine $3$ sono dispari e il loro integrale è $0$. Il resto è $O(|x|^4)$.

Per la parte 2, prendi coordinate con $\partial_1 = u$ e $\partial_2 = v$ in $p$. In $x = c_r(\theta)$ la velocità è $r\tau$ con $\tau = -\sin\theta \, u + \cos\theta \, v$, e $x = r\xi$ con $\xi = \cos\theta \, u + \sin\theta \, v$. Per l'@eq:rcur-normal il quadrato della sua lunghezza è $r^2 \big( 1 - \frac{1}{3} R(\tau, \xi, \xi, \tau) r^2 + O(r^3) \big)$. La coppia $\tau, \xi$ è ortonormale nel piano generato da $u, v$, quindi $R(\tau, \xi, \xi, \tau) = K(u, v)$. Prendi la radice quadrata e integra.
:::

::: example ex:rcur-balls (Palle nei tre modelli)
In $S^3$ la palla di raggio $r$ ha volume $4\pi \int_0^r \sin^2 s \, ds = 2\pi (r - \sin r \cos r)$, per l'@eq:rmet-warped-volume. Il rapporto con $\frac{4\pi}{3} r^3$ è $\frac{3(r - \sin r \cos r)}{2r^3}$. Con $\operatorname{scal} = 6$ e $n = 3$ la formula prevede $1 - \frac{r^2}{5}$. Per $r = \frac{1}{2}$ il rapporto è $0.951174$ e la previsione è $0.95$. Per $r = 1$ sono $0.818027$ e $0.8$. In $\mathbb{H}^3$ i rapporti sono $1.051207$ e $1.220145$, contro $1.05$ e $1.2$ (@fig:rcur-small-balls).
:::

::: figure fig:rcur-small-balls {fig=g8-rcur-small-balls width=1.0}
(a) Il rapporto tra il volume di una palla di raggio $r$ e il volume in $\mathbb{R}^3$, per $\mathbb{H}^3$, $\mathbb{R}^3$ e $S^3$. Le parabole tratteggiate sono $1 + \frac{r^2}{5}$ e $1 - \frac{r^2}{5}$. (b) La differenza tra il rapporto e la parabola, divisa per $r^4$. In tutti e due gli spazi ha limite $\frac{2}{105}$, quindi l'errore è di ordine $4$.
:::

Viceversa, le lunghezze delle circonferenze piccole determinano tutte le curvature sezionali e, per la @prop:rcur-sectional-determines, l'intero tensore $R$.

::: check chk:rcur-small
1. Un piccolo disco su una superficie con $K = -1$ ha raggio $0.1$. Il suo bordo è più lungo o più corto di $0.2\pi$ e di quanto, approssimativamente?
2. La varietà $S^2 \times \mathbb{H}^2$ ha $\operatorname{scal} = 0$. Che cosa dice il @cor:rcur-small-balls sulle sue palle piccole?
3. Scrivi l'@eq:rcur-normal per una metrica a curvatura costante $k$.
:::
