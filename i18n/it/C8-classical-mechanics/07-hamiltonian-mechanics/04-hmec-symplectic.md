---
title: Spazio delle fasi e sua forma canonica
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/04-hmec-symplectic.md
source_hash: "8710821e"
translator: agent
reviewed_by: ""
---

Le equazioni di Hamilton hanno la stessa forma in ogni carta naturale. Dietro c'è un unico oggetto geometrico su $T^*Q$, la forma canonica $2$ di G4.

## La forma canonica

Richiamiamo tre fatti. La [[tautological-one-form|forma tautologica]] $\lambda$ su $T^*Q$ è $\sum p_i\,dq^i$ in ogni carta naturale (@def:dfm-tautological-form). La forma canonica è $\omega = -d\lambda$. In ogni carta naturale, per il @thm:dfm-symplectic-canonical,
$$ \omega = \sum_{i=1}^n dq^i \wedge dp_i . $$ {#eq:hmec-omega}
È una [[symplectic-form|forma simplettica]] (@def:dfm-symplectic-form): è chiusa, e $i_X\omega = 0$ vale solo per $X = 0$. Così una funzione liscia $H$ ha esattamente un [[hamiltonian-vector-field|campo vettoriale hamiltoniano]] $X_H$, con $i_{X_H}\omega = dH$ (@def:dfm-hamiltonian-field).

::: definition def:hmec-phase-space (Spazio delle fasi)
Lo **spazio delle fasi** di un sistema con spazio delle configurazioni $Q$ è il fibrato cotangente $T^*Q$ con la forma $\omega = -d\lambda$. Più in generale, uno spazio delle fasi è una varietà $P$ con una forma simplettica $\omega$. Una funzione hamiltoniana su di esso è una funzione liscia $H$ su $P$, che può dipendere anche da $t$. I suoi moti sono le soluzioni di $z' = X_H(z)$, dove $X_H$ è preso a ogni istante.
:::

Per il pendolo $Q = S^1$, e $T^*S^1$ è un cilindro, come nella @fig:hmec-cotangent. L'angolo gira intorno, e la momento è l'altezza. I due estremi della @fig:hmec-opening in $q = \pm\pi$ sono una sola retta sul cilindro, e i due punti di sella sono un solo punto.

::: figure fig:hmec-cotangent {fig=c8-hmec-cotangent width=0.62}
Lo spazio delle fasi $T^*S^1$ del pendolo con i livelli di $H = \frac12p^2 - \cos q$. Ogni retta verticale è uno spazio cotangente $T_q^*S^1$. La separatrice $H = 1$ passa due volte per lo stato di quiete in cima. Le oscillazioni colorate all'interno hanno area $16$, e le rotazioni girano intorno al cilindro.
:::

::: proposition prop:hmec-coordinates (Equazioni di Hamilton senza coordinate)
1. In ogni carta naturale di $T^*Q$, le soluzioni di $z' = X_H(z)$ sono le soluzioni delle equazioni di Hamilton @eq:hmec-hamilton. Quindi queste equazioni hanno la stessa forma in tutte le carte naturali.
2. Sia $F \colon P \to P'$ un diffeomorfismo tra spazi delle fasi con $F^*\omega' = \omega$, e sia $H'$ una funzione su $P'$. Allora $F$ porta i moti di $H' \circ F$ nei moti di $H'$.
:::

::: proof
1. Sia $X$ con componenti $a^i$ lungo $q^i$ e $b_i$ lungo $p_i$. Per l'@eq:hmec-omega, $i_X\omega = \sum(a^i\,dp_i - b_i\,dq^i)$. Questo è $dH$ esattamente quando $a^i = \partial H/\partial p_i$ e $b_i = -\partial H/\partial q^i$. La definizione di $X_H$ non usa carte.
2. Sia $X$ il campo hamiltoniano di $H' \circ F$, e sia $Y = F_*X$ il campo su $P'$ in cui $F$ lo porta. Allora $F^*(i_Y\omega') = i_X(F^*\omega') = i_X\omega = d(H' \circ F) = F^*dH'$. Poiché $F$ è un diffeomorfismo, $i_Y\omega' = dH'$, quindi $Y = X_{H'}$.
:::

::: pitfall pit:hmec-conventions (Segni, e carte di q)
Alcuni libri definiscono $\omega = d\lambda = \sum dp_i \wedge dq^i$, o definiscono $X_H$ con $i_{X_H}\omega = -dH$. Con tutte e due le modifiche le equazioni di Hamilton restano le stesse. Con una sola modifica ogni freccia si inverte. Questo libro usa $\omega = -d\lambda$ e $i_{X_H}\omega = dH$. Inoltre, una nuova carta di $Q$ cambia $p$ insieme a $q$. Se usi coordinate polari per $q$ e mantieni $p_x$ e $p_y$, allora l'@eq:hmec-hamilton è falso.
:::

::: example ex:hmec-polar-chart (Coordinate polari nel piano)
Su $T^*\mathbb{R}^2$ senza i punti sopra $0$, il covettore $p_x\,dx + p_y\,dy$ è uguale a $p_r\,dr + p_\theta\,d\theta$. Da $x = r\cos\theta$ e $y = r\sin\theta$ ottieni $p_r = (xp_x + yp_y)/r$ e $p_\theta = xp_y - yp_x$. Poiché $\lambda$ è un'unica forma su $T^*Q$, $dx \wedge dp_x + dy \wedge dp_y = dr \wedge dp_r + d\theta \wedge dp_\theta$ senza ulteriori calcoli.
:::

## Uno spazio delle fasi che non è un fibrato cotangente

Sia $S^2$ la sfera unitaria in $\mathbb{R}^3$ con l'orientazione esterna e la sua forma d'area
$$ \omega_u(a, b) = \det(u, a, b) , \qquad a, b \in T_uS^2 . $$ {#eq:hmec-sphere-form}
È chiusa, poiché è una $2$-forma su una superficie. È simplettica, poiché $\omega_u(a, u \times a) = \lvert a\rvert^2$.

::: proposition prop:hmec-sphere (L'altezza sulla sfera)
Sia $n$ un versore e $H(u) = n \cdot u$. Su $S^2$ con la forma @eq:hmec-sphere-form, $X_H(u) = n \times u$. Il suo flusso al tempo $t$ è la rotazione attorno a $n$ dell'angolo $t$, in senso antiorario visto dalla punta di $n$. Più in generale, se $F$ è una funzione liscia vicino a $S^2$, il campo della sua restrizione è $X_F(u) = \nabla F(u) \times u$. La forma $\omega$ non è $d\alpha$ per alcuna $1$-forma $\alpha$ su $S^2$.
:::

::: proof
Il vettore $\nabla F(u) \times u$ è normale a $u$, quindi sta in $T_uS^2$. Per $b \in T_uS^2$,
$$ \det(u, \nabla F \times u, b) = b \cdot \bigl( u \times (\nabla F \times u) \bigr) = b \cdot \bigl( \nabla F - (u \cdot \nabla F)u \bigr) = b \cdot \nabla F = dF(b) . $$
Quindi $i_{X_F}\omega = dF$. Per $F(u) = n \cdot u$ il gradiente è $n$. L'equazione $u' = n \times u$ conserva $n \cdot u$, e ruota la parte di $u$ normale a $n$ con velocità angolare $1$ in senso positivo attorno a $n$. Se $\omega = d\alpha$, allora $\int_{S^2}\omega = 0$ per il @thm:stk-stokes, poiché $S^2$ non ha bordo. Ma l'integrale è l'area $4\pi$.
:::

::: lean prop:hmec-sphere
:::

Su $T^*Q$ la forma canonica è $-d\lambda$. Quindi la sfera con la sua forma d'area non è un fibrato cotangente con la sua forma canonica. È comunque uno spazio delle fasi: ogni funzione su di esso dà un flusso, e i teoremi delle due sezioni successive valgono per esso. Per $n = e_3$ la proposizione coincide con l'@eq:dfm-rotation-interior, e la @fig:hmec-sphere mostra il flusso.

::: figure fig:hmec-sphere {fig=c8-hmec-sphere width=0.55}
Il flusso dell'altezza $H(u) = u_3$ sulla sfera unitaria. I livelli di $H$ sono i paralleli. Tutti i punti ruotano con la stessa velocità angolare attorno all'asse. La regione colorata si sposta in quella più scura, e la sua area resta la stessa.
:::

I poli sono gli stati di quiete, poiché il gradiente di $H$ lungo la sfera si annulla solo lì.

::: check chk:hmec-symplectic
1. Trova $X_H$ su $T^*\mathbb{R}$ per $H = qp$, e trova il suo flusso. Quali curve portano i moti?
2. Dimostra che $F(q, p) = (-p, q)$ conserva $dq \wedge dp$. A quale funzione porta i moti di $\frac12(p^2 + \nu^2q^2)$?
3. Trova il campo di $H(u) = \frac12u_3^2$ sulla sfera unitaria. Quali punti sono fermi?
:::
