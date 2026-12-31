---
title: Sottovarietà
source: content/G8-riemannian-geometry/04-curvature/06-rcur-submanifolds.md
source_hash: "923d3e66"
translator: agent
reviewed_by: ""
---

La curvatura di una sottovarietà ha due fonti: la curvatura dello spazio circostante e il modo in cui la sottovarietà si piega in quello spazio.

## La seconda forma fondamentale

Sia $N$ una varietà riemanniana con connessione $\bar{\nabla}$, e sia $M \subseteq N$ una sottovarietà con la metrica indotta. In $p \in M$ scomponi $T_pN = T_pM \oplus T_pM^\perp$, e scrivi $v = v^\top + v^\perp$. Un campo normale $\nu$ ha $\nu(p) \in T_pM^\perp$.

::: definition def:rcur-second-form (Seconda forma fondamentale)
La **seconda forma fondamentale di una sottovarietà** è $\mathrm{II}(X, Y) = (\bar{\nabla}_X Y)^\perp$ per campi tangenti $X, Y$ di $M$. Quindi
$$ \bar{\nabla}_X Y = \nabla_X Y + \mathrm{II}(X, Y) . $$ {#eq:rcur-second-form}
Il **vettore curvatura media** è la sua traccia $\vec{H} = \sum_i \mathrm{II}(e_i, e_i)$ in una base ortonormale di $T_pM$. Per un campo normale $\nu$ poni $S_\nu X = -(\bar{\nabla}_X \nu)^\top$.
:::

Per la @prop:lcc-submanifold la parte tangenziale nell'@eq:rcur-second-form è la connessione di Levi-Civita $\nabla$ di $M$. La forma $\mathrm{II}$ è un tensore simmetrico. Infatti $\mathrm{II}(X, Y) - \mathrm{II}(Y, X)$ è la parte normale di $\bar{\nabla}_X Y - \bar{\nabla}_Y X = [X, Y]$, e questo campo è tangente a $M$. Il valore in $p$ dipende solo da $X_p$, e per simmetria solo da $Y_p$. Da $X \langle Y, \nu \rangle = 0$ si ottiene
$$ \langle S_\nu X, Y \rangle = \langle \mathrm{II}(X, Y), \nu \rangle . $$ {#eq:rcur-shape}
Quindi $S_\nu$ è un'applicazione lineare simmetrica di $T_pM$, e dipende solo da $\nu(p)$. La @fig:rcur-second-form mostra tutte e due le parti di una derivata.

::: figure fig:rcur-second-form {fig=g8-rcur-second-form width=1.0}
Il paraboloide $z = \frac{1}{2}(x^2 + y^2)$ in $\mathbb{R}^3$ e il campo $\partial_x + x \partial_z$ lungo la curva $y = 0$. (a) La derivata $\bar{\nabla}_X X$ (in colore) in un punto, con la sua parte tangenziale $\nabla_X X$ e la sua parte normale $\mathrm{II}(X, X)$. (b) La normale unitaria $\nu$ lungo la stessa curva. La normale ruota, e il vettore tangente $S_\nu X = -\bar{\nabla}_X \nu$ misura la rotazione. Le frecce in (b) sono disegnate più corte.
:::

Per una superficie in $\mathbb{R}^3$ con normale unitaria $\nu$, il numero $\langle \mathrm{II}(X, Y), \nu \rangle$ è la [[second-fundamental-form|seconda forma fondamentale]] di G3. La curvatura media della @def:gcv-mean-curvature è $\frac{1}{2} \langle \vec{H}, \nu \rangle$, poiché è una media, e $\vec{H}$ è una somma.

Una curva $\gamma$ in $M$ ha $\bar{D}_t \gamma' = D_t \gamma' + \mathrm{II}(\gamma', \gamma')$. Se $\mathrm{II} = 0$, allora le geodetiche di $M$ sono geodetiche di $N$, quindi $M$ è [[totally-geodesic-submanifold|totalmente geodetica]]. Viceversa, sia $M$ totalmente geodetica e $v \in T_pM$. La geodetica $\gamma$ di $N$ con $\gamma'(0) = v$ resta in $M$ per un breve intervallo di tempo, e $\bar{D}_t \gamma' = 0$. Quindi tutte e due le parti sono $0$, e $\mathrm{II}(v, v) = 0$ per ogni $v$. Per simmetria $\mathrm{II} = 0$.

## Le equazioni di Gauss e Codazzi

Per un campo normale $\nu$ sia $\nabla^\perp_X \nu = (\bar{\nabla}_X \nu)^\perp$. Sia $(\nabla_X \mathrm{II})(Y, Z)$ definito come $\nabla^\perp_X (\mathrm{II}(Y, Z)) - \mathrm{II}(\nabla_X Y, Z) - \mathrm{II}(Y, \nabla_X Z)$.

::: theorem thm:rcur-gauss-codazzi (Equazioni di Gauss e di Codazzi)
Sia $\bar{R}$ il tensore di curvatura di $N$. Per vettori $X, Y, Z, W$ tangenti a $M$ in un punto
$$ R(X, Y, Z, W) = \bar{R}(X, Y, Z, W) + \langle \mathrm{II}(X, W), \mathrm{II}(Y, Z) \rangle - \langle \mathrm{II}(X, Z), \mathrm{II}(Y, W) \rangle , $$ {#eq:rcur-gauss}
$$ \big( \bar{R}(X, Y) Z \big)^\perp = (\nabla_X \mathrm{II})(Y, Z) - (\nabla_Y \mathrm{II})(X, Z) . $$ {#eq:rcur-codazzi}
In particolare, per $u, v \in T_pM$ ortonormali
$$ K_M(u, v) = K_N(u, v) + \langle \mathrm{II}(u, u), \mathrm{II}(v, v) \rangle - |\mathrm{II}(u, v)|^2 . $$ {#eq:rcur-gauss-sectional}
:::

::: proof
Applica due volte l'@eq:rcur-second-form a campi tangenti, e scomponi la derivata del campo normale $\mathrm{II}(Y, Z)$:
$$ \bar{\nabla}_X \bar{\nabla}_Y Z = \nabla_X \nabla_Y Z + \mathrm{II}(X, \nabla_Y Z) + \nabla^\perp_X \big( \mathrm{II}(Y, Z) \big) - S_{\mathrm{II}(Y, Z)} X . $$
Sottrai la stessa formula con $X$ e $Y$ scambiati, e sottrai $\bar{\nabla}_{[X, Y]} Z = \nabla_{[X, Y]} Z + \mathrm{II}([X, Y], Z)$. La parte tangenziale di $\bar{R}(X, Y) Z$ è $R(X, Y) Z - S_{\mathrm{II}(Y, Z)} X + S_{\mathrm{II}(X, Z)} Y$. Il prodotto con $W$ e l'@eq:rcur-shape danno l'@eq:rcur-gauss. Con $[X, Y] = \nabla_X Y - \nabla_Y X$ la parte normale è il secondo membro dell'@eq:rcur-codazzi. Per l'ultima formula poni $X = W = u$ e $Y = Z = v$ nell'@eq:rcur-gauss.
:::

Per una superficie in $\mathbb{R}^3$ queste sono le equazioni di G3 (@thm:egr-gauss-equation, @thm:egr-codazzi), e l'@eq:rcur-gauss-sectional dice che $K$ è il determinante della seconda forma fondamentale in una base ortonormale del piano tangente.

::: example ex:rcur-hypersurface (Ipersuperfici di $\mathbb{R}^{n+1}$)
Sia $M$ di dimensione $n$ con un campo normale unitario $\nu$, e siano $e_1, \dots, e_n$ una base ortonormale di autovettori di $S_\nu$ con autovalori $\kappa_1, \dots, \kappa_n$. Allora $\mathrm{II}(e_i, e_j) = \kappa_i \delta_{ij} \nu$, e
$$ K(e_i, e_j) = \kappa_i \kappa_j \quad (i \ne j) , \qquad \operatorname{scal} = \Big( \sum_i \kappa_i \Big)^2 - \sum_i \kappa_i^2 . $$ {#eq:rcur-hypersurface}
La sfera di raggio $r$ con $\nu = x/r$ ha $\bar{\nabla}_X \nu = X/r$. Quindi $\mathrm{II}(X, Y) = -\frac{1}{r} \langle X, Y \rangle \nu$, tutti $\kappa_i = -\frac{1}{r}$, e di nuovo $K = \frac{1}{r^2}$. Il suo vettore curvatura media è $\vec{H} = -\frac{n}{r} \nu$, che punta verso il centro.
:::

I prodotti $\kappa_1 \kappa_2$, $\kappa_2 \kappa_3$ e $\kappa_1 \kappa_3$ non possono essere tutti negativi. Quindi nessuna ipersuperficie di $\mathbb{R}^4$ ha $K < 0$ per tutti i piani in un punto.

## Il significato di un piano

Riemann descrisse la curvatura con superfici formate da geodetiche [@riemann1868]. Prendi un piano $\sigma \subseteq T_pM$, e sia $S = \exp_p(D)$ per un disco piccolo $D$ intorno a $0$ in $\sigma$. Questa superficie immersa è formata dalle geodetiche brevi con direzioni in $\sigma$.

::: corollary cor:rcur-riemann-meaning (Definizione di Riemann)
La curvatura sezionale $K(\sigma)$ è la curvatura gaussiana in $p$ della superficie $S = \exp_p(D)$ con la metrica indotta.
:::

::: proof
Si ha $T_pS = \sigma$, perché $d(\exp_p)_0$ è l'identità (@prop:rgeo-exp-local). Per $v \in \sigma$ la curva $\gamma(t) = \exp_p(tv)$ è una geodetica di $M$ e sta in $S$. Come sopra, $\mathrm{II}(v, v) = 0$. Quindi $\mathrm{II} = 0$ in $p$, e l'@eq:rcur-gauss-sectional dà $K_S(p) = K(\sigma)$.
:::

::: example ex:rcur-heisenberg-discs (Due dischi nel gruppo di Heisenberg)
Su $\mathbb{R}^3$ considera la metrica $dx^2 + dy^2 + \big( dz - \frac{1}{2}(x \, dy - y \, dx) \big)^2$. Le rette per $0$ nel piano $z = 0$ sono geodetiche (@exr:rcur-heisenberg). Quindi il piano $\sigma$ generato da $\partial_x$ e $\partial_y$ in $0$ dà un disco nel piano $z = 0$. In coordinate polari $x \, dy - y \, dx = r^2 d\theta$, e la metrica indotta è $dr^2 + \big( r^2 + \frac{1}{4} r^4 \big) d\theta^2$. Con $f = r \sqrt{1 + \frac{1}{4} r^2} = r + \frac{1}{8} r^3 + \dots$ il limite di $-f''/f$ per $r = 0$ è $-\frac{3}{4}$. Quindi $K(\sigma) = -\frac{3}{4}$. Il piano di $\partial_x$ e $\partial_z$ ha $K = +\frac{1}{4}$. Le lunghezze delle circonferenze mostrano i due segni (@fig:rcur-exp-surface).
:::

::: figure fig:rcur-exp-surface {fig=g8-rcur-exp-surface width=1.0}
Dischi di geodetiche nel gruppo di Heisenberg. (a) La superficie $\exp_0(D)$ per il piano di $\partial_x$ e $\partial_z$, con le sue geodetiche da $0$ e le sue circonferenze. Si attorciglia fuori dal piano della circonferenza tratteggiata. (b) La lunghezza della circonferenza di raggio $r$, divisa per $2\pi r$, per questo piano e per il piano di $\partial_x$ e $\partial_y$. Le parabole tratteggiate sono $1 - \frac{1}{6} K r^2$.
:::

::: check chk:rcur-submanifolds
1. Calcola $\mathrm{II}$ del cilindro $x^2 + y^2 = 1$ in $\mathbb{R}^3$, e ricavane $K$.
2. Una superficie in $S^3$ è totalmente geodetica. Qual è la sua curvatura gaussiana?
3. Sia $M \subseteq \mathbb{R}^m$ una superficie con $\vec{H} = 0$. Dimostra che $K \le 0$.
:::
