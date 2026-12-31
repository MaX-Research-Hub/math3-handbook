---
title: Curvatura di una connessione
source: content/G8-riemannian-geometry/02-levi-civita-connection/05-lcc-curvature.md
source_hash: "6c001233"
translator: agent
reviewed_by: ""
---

In $\mathbb{R}^n$ le derivate lungo due direzioni coordinate commutano. Per una connessione, il mancato commutare è un tensore, e lo si può vedere portando un vettore lungo un piccolo laccio, come nella @fig:lcc-loop.

::: figure fig:lcc-loop {fig=g8-lcc-loop width=1.0}
Trasporto lungo piccoli quadrati sulla sfera unitaria. (a) Il quadrato con i lati $s = t = 0.4$ nelle coordinate $\varphi$ e $\theta$ vicino a $\varphi = 60^\circ$. Un vettore va prima lungo $\partial_\varphi$ e poi lungo $\partial_\theta$, e torna indietro ruotato. (b) L'angolo diviso per $st$, per quadrati sempre più piccoli. Tende a $\sin 60^\circ = 0.866$, l'area del parallelogramma di $\partial_\varphi$ e $\partial_\theta$.
:::

::: definition def:lcc-curvature (Curvatura)
Sia $\nabla$ una connessione su $E$. La **curvatura di una connessione** è l'applicazione che associa ai campi vettoriali $X$, $Y$ e a una sezione $s$
$$ R(X, Y) s = \nabla_X \nabla_Y s - \nabla_Y \nabla_X s - \nabla_{[X, Y]} s . $$ {#eq:lcc-curvature}
:::

L'applicazione $R$ è lineare rispetto alle funzioni in ogni argomento. In $R(X, Y)(fs)$ le derivate di $f$ si sommano dando $\big( X(Yf) - Y(Xf) - [X, Y]f \big) s = 0$, e i termini misti si cancellano. In $R(fX, Y) s$ il termine $(Yf) \nabla_X s$ compare una volta da $\nabla_Y$ e una volta dalla parentesi di Lie, con segni opposti. Quindi $R$ è un tensore, ed è antisimmetrico in $X$ e $Y$. È una $2$-forma su $M$ a valori in $\operatorname{End} E$. In $p$ l'applicazione $R(u, v) \colon E_p \to E_p$ dipende solo da $u, v \in T_pM$.

In un riferimento ci sono $2$-forme $\Omega^i_j$ con $R(X, Y) s_j = \Omega^i_j(X, Y) \, s_i$. Il prodotto $\omega \wedge \omega$ è il prodotto matriciale con $\wedge$ per gli elementi.

::: theorem thm:lcc-structure (Equazione di struttura)
In un riferimento con la matrice $\omega$ delle forme di connessione, la matrice $\Omega$ delle forme di curvatura è
$$ \Omega = d\omega + \omega \wedge \omega , \qquad \Omega^i_j = d\omega^i_j + \omega^i_k \wedge \omega^k_j . $$ {#eq:lcc-structure}
Nel riferimento $s'_j = a^i_j s_i$ si ha $\Omega' = a^{-1} \, \Omega \, a$.
:::

::: proof
Deriva $\nabla_Y s_j = \omega^k_j(Y) \, s_k$ lungo $X$, scambia $X$ e $Y$, e sottrai. Poi sottrai $\nabla_{[X, Y]} s_j = \omega^i_j([X, Y]) \, s_i$. Il coefficiente di $s_i$ ha due parti. La parte $X(\omega^i_j(Y)) - Y(\omega^i_j(X)) - \omega^i_j([X, Y])$ è $d\omega^i_j(X, Y)$ per l'@eq:dfm-invariant-formula. La parte $\omega^i_k(X) \, \omega^k_j(Y) - \omega^i_k(Y) \, \omega^k_j(X)$ è $(\omega^i_k \wedge \omega^k_j)(X, Y)$. L'ultima affermazione vale perché $R(X, Y)$ è un'applicazione lineare della fibra, e $\Omega(X, Y)$ è la sua matrice.
:::

Per un fibrato in rette $\omega \wedge \omega = 0$ e $a$ commuta con $\Omega$. Quindi $\Omega = d\omega$ è un'unica $2$-forma su tutta $M$.

::: example ex:lcc-sphere-curvature (La sfera)
Dall'@eq:lcc-sphere-forms, $\Omega^2_1 = d(\cos\varphi \, d\theta) = -\sin\varphi \, d\varphi \wedge d\theta$, poiché gli altri termini hanno un fattore $\omega^1_1$ o $\omega^2_2$, che è $0$. Sulla coppia ortonormale $e_1, e_2$ questo dà $-1$. Quindi
$$ R(e_1, e_2) e_1 = -e_2 , \qquad R(e_1, e_2) e_2 = e_1 , \qquad \langle R(e_1, e_2) e_2, e_1 \rangle = 1 . $$ {#eq:lcc-sphere-curvature}
L'ultimo numero è la curvatura gaussiana della sfera unitaria.
:::

::: example ex:lcc-tautological-curvature (Il fibrato in rette tautologico)
Dall'@eq:lcc-tautological-form, con $z = x + iy$ e $d\bar{z} \wedge dz = 2i \, dx \wedge dy$,
$$ \Omega = d\omega = \frac{d\bar{z} \wedge dz}{(1 + |z|^2)^2} = \frac{2i \, dx \wedge dy}{(1 + |z|^2)^2} , \qquad \int_{\mathbb{C}P^1} \Omega = 2i \int_0^\infty \frac{2\pi \rho \, d\rho}{(1 + \rho^2)^2} = 2\pi i . $$ {#eq:lcc-tautological-integral}
L'integrale usa l'orientamento $dx \wedge dy$ di $\mathbb{C}P^1$. La Sezione 2.6 mostra che ogni connessione su questo fibrato dà lo stesso numero.
:::

La figura suggerisce che $R$ misura il trasporto lungo lacci piccoli. Siano $X$ e $Y$ campi coordinati. Il trasporto lungo il quadrato con i lati $s$ e $t$, prima lungo $X$ e poi lungo $Y$, è $1 - st \, R(X, Y)$ a meno di termini del terzo ordine in $(s, t)$ (@exr:lcc-small-square). Per un fibrato in rette esiste un enunciato esatto. Se il disco $D$ sta nel dominio di un riferimento, il trasporto una volta lungo il suo bordo, in verso positivo, è la moltiplicazione per $e^{-\int_{\partial D} \omega} = e^{-\int_D \Omega}$, per l'@eq:lcc-parallel-equation e il teorema di Stokes.

## Quando esistono riferimenti paralleli

::: definition def:lcc-flat (Connessione piatta)
Una **connessione piatta** è una connessione con curvatura $0$.
:::

::: theorem thm:lcc-flat (Curvatura nulla e riferimenti paralleli)
Una connessione $\nabla$ su $E \to M$ è piatta se e solo se ogni punto di $M$ ha un intorno su cui $E$ ha un riferimento parallelo.
:::

In componenti, una sezione parallela $s = y^j s_j$ risolve $dy = -\omega y$. Usiamo il teorema di Frobenius sullo spazio totale.

::: proof
Se $s_1, \dots, s_r$ è un riferimento parallelo, allora $\omega = 0$ e $\Omega = 0$ lì.

Sia $R = 0$. Prendi un dominio di carta $U$ con un riferimento, in modo che $E|_U = U \times \mathbb{R}^r$ con le coordinate $y^1, \dots, y^r$ sulle fibre. Su $U \times \mathbb{R}^r$ considera le $1$-forme
$$ \eta^i = dy^i + \omega^i_j \, y^j . $$ {#eq:lcc-eta}
Il loro nucleo comune $H$ in ogni punto ha dimensione $n$ e incontra la direzione della fibra solo in $0$. Mostriamo che $H$ è involutiva. In forma matriciale $\eta = dy + \omega y$, quindi
$$ d\eta = d\omega \, y - \omega \wedge dy = d\omega \, y - \omega \wedge (\eta - \omega y) = \Omega \, y - \omega \wedge \eta . $$ {#eq:lcc-d-eta}
Siano $V$ e $W$ campi vettoriali in $H$. Per l'@eq:dfm-invariant-formula, $\eta([V, W]) = -d\eta(V, W)$, perché $\eta(V) = \eta(W) = 0$. Con $\Omega = 0$ e l'@eq:lcc-d-eta questo è $0$, quindi $[V, W]$ appartiene a $H$.

Per il @thm:frb-frobenius esiste una varietà integrale di $H$ di dimensione $n$ per ogni punto $(p, v)$. Il suo spazio tangente in $(p, v)$ incontra la direzione della fibra solo in $0$, quindi la sua proiezione su $U$ è un diffeomorfismo locale in $(p, v)$. Vicino a questo punto è il grafico di un'applicazione $y$ da un intorno di $p$ a $\mathbb{R}^r$ con $y(p) = v$. Le forme $\eta$ si annullano sul grafico, quindi $dy + \omega y = 0$, e $y$ è una sezione parallela. Per una base $v_1, \dots, v_r$ di $\mathbb{R}^r$ questo dà un riferimento parallelo vicino a $p$.
:::

Per fibrati complessi la stessa dimostrazione funziona con coordinate reali sulle fibre.

::: pitfall pit:lcc-local-only
Il teorema è locale. Prendi il fibrato complesso in retta banale sulla circonferenza con $\nabla = d + ia \, d\theta$, dove $a$ è reale. Una $2$-forma su una circonferenza è $0$, quindi $\nabla$ è piatta. Ma le sue sezioni parallele sono i multipli di $e^{-ia\theta}$, e una funzione di questo tipo si chiude lungo la circonferenza solo se $a$ è un intero.
:::

::: check chk:lcc-curvature
1. Calcola la curvatura di $\nabla = d + A$ su $\mathbb{R}^2 \times \mathbb{R}^2$, dove l'unico elemento non nullo di $A$ è $A^1_2 = x \, dy$.
2. Sia $\nabla$ una connessione metrica su un fibrato reale. Dimostra che $\Omega$ è antisimmetrica in ogni riferimento ortonormale.
3. Un fibrato in rette ha una metrica. Dimostra che ogni connessione metrica su di esso è piatta.
:::
