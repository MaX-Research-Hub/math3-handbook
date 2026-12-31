---
title: Soluzioni
source: content/G4-manifolds/08-forms-on-manifolds/solutions.md
source_hash: "51575453"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dfm-alternating
1. $(dx \wedge dy)(u, v) = 1 \cdot 1 - 2 \cdot 3 = -5$, e $(dy \wedge dx)(u, v) = 5$. Il segno è negativo, quindi la rotazione da $u$ a $v$ è in senso orario.
2. $\alpha(u, v) = \mathbf{n} \cdot (u \times v)$ con $\mathbf{n} = (2, 0, 1)$. Allora $(i_u \alpha)(w) = \mathbf{n} \cdot (u \times w) = (\mathbf{n} \times u) \cdot w$, che è $0$ per ogni $w$ esattamente quando $u$ è un multiplo di $(2, 0, 1)$.
3. $\binom{4}{2} = 6$, e $\Lambda^5(V^*) = 0$ poiché $5 > 4$.
:::

::: answer chk:dfm-forms
1. La matrice jacobiana di $(r, t) \mapsto (r\cos t, r\sin t)$ ha determinante $r$, quindi $dx \wedge dy = r \, dr \wedge dt$.
2. $\omega_p(e_1, e_2) = \det(e_3, e_1, e_2) = 1$, e $\omega_p(e_2, e_1) = -1$.
3. Sì. L'applicazione antipodale $a(p) = -p$ dà $a^*(z \, dz) = (-z) \, d(-z) = z \, dz$, quindi la forma assume lo stesso valore in $p$ e in $-p$ sui vettori che $da$ mette in corrispondenza, e passa al quoziente.
:::

::: answer chk:dfm-pullback
1. $c^*(x \, dx + y \, dy) = \cos t \, (-\sin t) \, dt + \sin t \cos t \, dt = 0$. Per la regola 4, $x \, dx + y \, dy = d\big( \frac12 (x^2 + y^2) \big)$ ha come pullback $d$ della costante $\frac12$, che è $0$.
2. $\det \begin{pmatrix} 1 & 1 \\ v & u \end{pmatrix} = u - v$, quindi $F^*(dx \wedge dy) = (u - v) \, du \wedge dv$. È $0$ sulla retta $u = v$, dove $F$ piega il piano.
3. $da_p(v) = -v$, quindi $(a^*\omega)_p(v, w) = \omega_{-p}(-v, -w) = \det(-p, -v, -w) = -\det(p, v, w) = -\omega_p(v, w)$.
:::

::: answer chk:dfm-exterior-derivative
1. $d(xy \, dz) = y \, dx \wedge dz + x \, dy \wedge dz$. Allora $d$ di questa è $dy \wedge dx \wedge dz + dx \wedge dy \wedge dz = 0$.
2. $d\omega = dx \wedge dy$, quindi $d\omega(X, Y) = 1 \cdot x - 0 \cdot 0 = x$. A destra, $X(\omega(Y)) = \partial_x(x^2) = 2x$ e $Y(\omega(X)) = 0$. Inoltre $[X, Y] = \partial_y$, quindi $\omega([X, Y]) = x$. Il secondo membro è $2x - 0 - x = x$.
3. Intanto $\eta$ è una $1$-forma su una varietà di dimensione $1$, quindi $d\eta$ è una $2$-forma su questa varietà, e quindi è $0$. Inoltre $d\eta = \iota^* d(x \, dy) = \iota^*(dx \wedge dy)$, che è $0$ poiché $\Lambda^2$ di una retta è $0$.
:::

::: answer chk:dfm-cartan
1. $i_X(dx \wedge dy) = x \, dy$, quindi $\mathcal{L}_X(dx \wedge dy) = d(x \, dy) + i_X(0) = dx \wedge dy$. Il flusso dà $\theta_t^*(dx \wedge dy) = d(e^t x) \wedge dy = e^t \, dx \wedge dy$, con derivata $dx \wedge dy$ in $t = 0$.
2. Il campo $(x, -y, 0)$ ha divergenza $1 - 1 + 0 = 0$, quindi il suo flusso conserva il volume per la @prop:dfm-divergence-free. Il campo $(x, y, z)$ ha divergenza $3$, e il suo flusso $e^t p$ moltiplica i volumi per $e^{3t}$.
3. Se $d\omega = 0$, allora la formula di Cartan dà $\mathcal{L}_X \omega = d(i_X \omega)$.
:::

::: answer chk:dfm-closed-exact
1. $d\eta = 2 \, dx \wedge dy \ne 0$, quindi $\eta$ non è chiusa. Il suo pullback su $S^1$ è $d\theta$, che è chiusa ma non esatta per la @prop:dfm-angle-form.
2. Con $\gamma(t) = (\cos t, \sin t)$, il pullback di $(1 + x) \, d\theta$ è $dt + \cos t \, dt$. La funzione $f = y$ ha $\gamma^* df = \cos t \, dt$. Quindi $f = y$, e $c = 1$.
3. No. $d(x \, dy \wedge dz) = dx \wedge dy \wedge dz \ne 0$, quindi la forma non è nemmeno chiusa.
:::

::: answer chk:dfm-maxwell
1. $F = 2 \, dx \wedge dy + dz \wedge dt$. I suoi coefficienti sono costanti, quindi $dF = 0$.
2. $A = x \, dy - y \, dx$ ha $dA = 2 \, dx \wedge dy$. Lo stesso vale per $A = 2x \, dy$. Differiscono di $d(xy)$, una trasformazione di gauge.
3. ${\star}(dx \wedge dt) = dy \wedge dz$, e ${\star}(dy \wedge dz) = -dx \wedge dt$. Quindi ${\star}{\star}(dx \wedge dt) = -dx \wedge dt$.
:::

::: answer chk:dfm-symplectic
1. $X_H = p \, \partial_q - q \, \partial_p$. Le sue curve integrali sono $q = r\cos(t - t_0)$, $p = -r\sin(t - t_0)$, circonferenze attorno a $0$ percorse in senso orario con velocità angolare $1$.
2. $\omega$ è chiusa, poiché i suoi coefficienti sono costanti. Per $v = (a, b, c, e)$, $i_v \omega = a \, dy - b \, dx + c \, dw - e \, dz$, che è $0$ solo per $v = 0$. I due termini misti sono uguali, poiché le $2$-forme commutano, e $\omega \wedge \omega = 2 \, dx \wedge dy \wedge dz \wedge dw$.
3. La rotazione attorno all'asse $x$, $X = -z \, \partial_y + y \, \partial_z$. Il cambio ciclico $(x, y, z) \mapsto (y, z, x)$ è una rotazione, quindi conserva $\omega$, e porta il caso $H = z$ della @sec:dfm-symplectic in questo caso.
:::

## Esercizi

::: solution exr:dfm-wedge-compute
1. $(dx + dy) \wedge (dx - dy) = -dx \wedge dy + dy \wedge dx = -2 \, dx \wedge dy$. Il pacchetto stampa `(-2) dx1^dx2` per questo prodotto.
2. I termini $dy \wedge dy$ e $dz \wedge dz$ sono $0$, e $dz \wedge dy = -dy \wedge dz$. Quindi il prodotto è $dx \wedge dy - dx \wedge dz - 3 \, dy \wedge dz$.
3. I quadrati $(dx \wedge dy)^2$ e $(dz \wedge dw)^2$ sono $0$. I due termini misti sono uguali, poiché le $2$-forme commutano. Quindi il prodotto è $2 \, dx \wedge dy \wedge dz \wedge dw$.
:::

::: solution exr:dfm-wedge-eval
1. $(dx \wedge dy)(u, v) = 1 \cdot 1 - 0 \cdot 0 = 1$ e $(dy \wedge dz)(u, v) = 0 \cdot 1 - 2 \cdot 1 = -2$. Quindi $\alpha(u, v) = 1 - 6 = -5$.
2. I coefficienti di $dy \wedge dz$, $dz \wedge dx$ e $dx \wedge dy$ danno $n = (3, 0, 1)$. Allora $u \times v = (-2, -1, 1)$ e $n \cdot (u \times v) = -6 + 0 + 1 = -5$.
3. $\alpha(u, v) = 0$ esattamente quando $u \times v$ è ortogonale a $n$, cioè quando il piano generato da $u$ e $v$ contiene $n$. Per esempio $u = (3, 0, 1)$ e $v = (0, 1, 0)$: $\alpha(u, v) = 3 + 3 \cdot (-1) = 0$. Tutti questi piani contengono la retta per $n$.
:::

::: solution exr:dfm-interior
1. $i_{\partial_x}(dx \wedge dy) = dy$, come conferma il pacchetto. Per il campo di rotazione, $i_X(dx \wedge dy) = X^x \, dy - X^y \, dx = -y \, dy - x \, dx$.
2. $i_{\partial_x}(dx \wedge dy \wedge dz) = dy \wedge dz$. Per il campo radiale, $x \, dy \wedge dz - y \, dx \wedge dz + z \, dx \wedge dy$, che è $\Phi$.
3. $i_X(dy \wedge dz) = y \, dz - z \, dy$, $i_X(dz \wedge dx) = z \, dx - x \, dz$ e $i_X(dx \wedge dy) = x \, dy - y \, dx$. Quindi $i_X \Phi = x(y \, dz - z \, dy) + y(z \, dx - x \, dz) + z(x \, dy - y \, dx) = 0$.
:::

::: solution exr:dfm-polar-pullback
Con $P^*dx = \cos t \, dr - r \sin t \, dt$ e $P^*dy = \sin t \, dr + r \cos t \, dt$:
$$ P^*(x \, dy - y \, dx) = r^2 \, dt , \qquad P^*(x \, dx + y \, dy) = r \, dr , \qquad P^*(dx \wedge dy) = r \, dr \wedge dt . $$
La matrice jacobiana di $P$ ha determinante $r \cos^2 t + r \sin^2 t = r$, come prevede la @prop:dfm-top-pullback.
:::

::: solution exr:dfm-curl-grad
Per l'@eq:dfm-grad-curl-div, $df = \omega_{\operatorname{grad} f}$ e $d\omega_F = \Phi_{\operatorname{curl} F}$. Quindi $d(df) = \Phi_{\operatorname{curl} \operatorname{grad} f}$, e una forma di flusso è $0$ solo per il campo $0$. Allo stesso modo, $d(\Phi_G) = (\operatorname{div} G) \, \mathrm{vol}$ con $G = \operatorname{curl} F$ dà $\operatorname{div} \operatorname{curl} F = 0$.

Per $f = x^2 y z$, $\operatorname{grad} f = (2xyz, x^2 z, x^2 y)$, e il suo rotore è $(x^2 - x^2, 2xy - 2xy, 2xz - 2xz) = 0$. Per $F = (yz, xz^2, x^3)$, $\operatorname{curl} F = (-2xz, y - 3x^2, z^2 - z)$, con divergenza $-2z + 1 + 2z - 1 = 0$.
:::

::: solution exr:dfm-angle-not-exact
1. Con $r^2 = x^2 + y^2$, $\partial_x(x/r^2) = (y^2 - x^2)/r^4$ e $\partial_y(-y/r^2) = (y^2 - x^2)/r^4$. Il coefficiente di $dx \wedge dy$ in $d(d\theta)$ è la loro differenza, $0$.
2. $c^* df = d(f \circ c)$, quindi $\int_0^{2\pi} c^* df = f(c(2\pi)) - f(c(0)) = 0$. Il riquadro (b) della @fig:dfm-angle mostra che l'angolo continuo lungo $A$ cresce di $2\pi$, quindi l'integrale di $d\theta$ su $A$ è $2\pi$.
3. Per $x > 0$, $f = \arctan(y/x)$ ha $df = (x \, dy - y \, dx)/(x^2 + y^2)$. Quindi lì $d\theta$ è esatta, e il suo integrale lungo il laccio $B$ è $0$ per la parte 2.
:::

::: solution exr:dfm-sphere-stereo
1. Al polo nord, $\omega = dx \wedge dy$ sul piano $(x, y)$, e $d\psi_S$ in $0$ è $2$ volte l'identità su quel piano. Quindi $\psi_S^*\omega = 4 \, dw_1 \wedge dw_2$ in $0$.
2. La transizione $\tau(u) = u/\lvert u \rvert^2$ è l'inversa di se stessa, e $\psi_S = \psi_N \circ \tau$ fuori da $0$. La sua matrice jacobiana $(I - 2\hat{u}\hat{u}^T)/\lvert u \rvert^2$ ha autovalori $-\lvert u \rvert^{-2}$ e $\lvert u \rvert^{-2}$, quindi $\det D\tau(u) = -\lvert u \rvert^{-4}$. Per la @prop:dfm-top-pullback e l'@eq:dfm-area-stereo,
$$ \psi_S^*\omega = \tau^*\psi_N^*\omega = \frac{-4}{(1 + \lvert w \rvert^{-2})^2} \cdot \big( -\lvert w \rvert^{-4} \big) \, dw_1 \wedge dw_2 = \frac{4}{(1 + \lvert w \rvert^2)^2} \, dw_1 \wedge dw_2 . $$
In $w = 0$ la parte 1 dà lo stesso valore.
3. La transizione $\tau$ ha determinante jacobiano negativo, quindi le due carte orientano il piano in versi opposti rispetto a $\omega$. Il Capitolo 9 dice che le due carte danno orientamenti opposti.
:::

::: solution exr:dfm-cartan-functions
1. $i_X f = 0$, quindi il secondo membro è $i_X(df) = Xf = \mathcal{L}_X f$. Per $df$, il secondo membro è $d(i_X df) + i_X(d \, df) = d(Xf)$, che è $\mathcal{L}_X df$ per la regola 3.
2. $i_X(x \, dy) = x^2$ e $d(x \, dy) = dx \wedge dy$, con $i_X(dx \wedge dy) = -y \, dy - x \, dx$. Quindi $\mathcal{L}_X(x \, dy) = 2x \, dx - x \, dx - y \, dy = x \, dx - y \, dy$. L'@eq:dfm-lie-coordinates dà $(Xx) \, dy + x \, dX^y = -y \, dy + x \, dx$, lo stesso risultato.
3. $\mathcal{L}_X(dx \wedge dy) = d(-x \, dx - y \, dy) = 0$. Le rotazioni del piano conservano l'area.
:::

::: solution exr:dfm-pendulum
1. $dH = \sin q \, dq + p \, dp$, e l'@eq:dfm-hamilton-equations dà $X_H = p \, \partial_q - \sin q \, \partial_p$. Quindi $X_H H = p \sin q - \sin q \, p = 0$.
2. Sulla curva, $\sin(q/2) = k \sin s$, quindi $\cos q = 1 - 2k^2 \sin^2 s$ e $\frac12 p^2 = 2k^2 \cos^2 s$. Allora $H = 2k^2 - 1$. Su $p = \pm 2\cos(q/2)$, $\frac12 p^2 = 2\cos^2(q/2) = 1 + \cos q$, quindi $H = 1$.
3. $X_H = 0$ dove $p = 0$ e $\sin q = 0$: il fondo $q = 0$ con $H = -1$, il minimo di $H$, e il vertice $q = \pi$ con $H = 1$, che si trova sulla separatrice.
4. $X_H = -z \, \partial_y + y \, \partial_z$, la rotazione attorno all'asse $x$, come nel @chk:dfm-symplectic.
:::

::: solution exr:dfm-torus-forms
1. $F^*d\theta = 2 \, d\theta + d\varphi$ e $F^*d\varphi = d\theta + d\varphi$. Quindi $F^*(d\theta \wedge d\varphi) = (2 \, d\theta + d\varphi) \wedge (d\theta + d\varphi) = 2 \, d\theta \wedge d\varphi + d\varphi \wedge d\theta = d\theta \wedge d\varphi$.
2. L'integrale di $a \, d\theta + b \, d\varphi$ sulla circonferenza $\varphi = 0$ è $2\pi a$, e su $\theta = 0$ è $2\pi b$. Una forma esatta ha integrale $0$ lungo ogni curva chiusa, quindi $a = b = 0$.
3. $F^*d\theta = 2 \, d\theta + d\varphi$ non è esatta per la parte 2. La matrice $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ ha determinante $1$, e la sua inversa $\begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$ ha elementi interi. Quindi $F$ è un diffeomorfismo, e la parte 1 mostra che conserva $d\theta \wedge d\varphi$.
:::

::: solution exr:dfm-prove-d
1. Sia $\tau = \tilde\varphi \circ \varphi^{-1}$ su $\varphi(U \cap \tilde U)$. Allora $(\varphi^{-1})^*\omega = \tau^*(\tilde\varphi^{-1})^*\omega$, e il @thm:pullback-commutes-d dà $d\big( (\varphi^{-1})^*\omega \big) = \tau^* d\big( (\tilde\varphi^{-1})^*\omega \big)$. Applica $\varphi^*$, e usa $\varphi^* \tau^* = (\tau \circ \varphi)^* = \tilde\varphi^*$. Questo dà $d_\varphi \omega = d_{\tilde\varphi} \omega$. Quindi gli operatori locali coincidono sulle intersezioni e definiscono $d$ su $M$.
2. Sostituisci $Y$ con $fY$. Allora $X(\omega(fY)) = (Xf) \, \omega(Y) + f \, X(\omega(Y))$ e $fY(\omega(X)) = f \, Y(\omega(X))$. Inoltre $[X, fY] = (Xf) \, Y + f \, [X, Y]$. I termini con $Xf$ si cancellano, e il resto è $f$ volte il secondo membro.
3. Per l'antisimmetria il secondo membro è anche $C^\infty(M)$-lineare in $X$. Se $Y_p = 0$, scrivi $Y = \sum_i Y^i \partial_i$ vicino a $p$ con $Y^i(p) = 0$, e moltiplica per una funzione a gobba che vale $1$ vicino a $p$. La linearità rispetto alle funzioni mostra allora che il valore in $p$ è $0$. Quindi il valore in $p$ dipende solo da $X_p$ e $Y_p$, ed è un'applicazione bilineare alternata in essi, una $2$-forma.
:::

::: solution exr:dfm-prove-cartan
1. $\mathcal{L}_X(f \, dg) = (Xf) \, dg + f \, d(Xg)$. Dall'altra parte, $d(i_X(f \, dg)) = d(f \, Xg) = (Xg) \, df + f \, d(Xg)$, e $i_X(df \wedge dg) = (Xf) \, dg - (Xg) \, df$. La somma è $(Xf) \, dg + f \, d(Xg)$.
2. Sia $D = \mathcal{L}_X i_Y - i_Y \mathcal{L}_X$. Poiché $\mathcal{L}_X$ è una derivazione e $i_Y$ un'antiderivazione di grado $-1$, $D$ è un'antiderivazione di grado $-1$. Su una funzione, $D f = 0 - i_Y(Xf) = 0$. Su $df$, $D(df) = X(Yf) - i_Y d(Xf) = X(Yf) - Y(Xf) = [X, Y] f = i_{[X, Y]} df$. Un'antiderivazione di grado $-1$ che è $0$ sulle funzioni è lineare rispetto alle funzioni, quindi in una carta è determinata dai suoi valori sui $dx^i$. Lì i due membri coincidono.
3. $\mathcal{L}_X \mathcal{L}_Y - \mathcal{L}_Y \mathcal{L}_X$ è una derivazione locale di grado $0$ che commuta con $d$. Sulle funzioni è $X(Yf) - Y(Xf) = [X, Y] f$. Per il ragionamento della dimostrazione del @thm:dfm-cartan, coincide con $\mathcal{L}_{[X, Y]}$.
:::

::: solution exr:dfm-gauge
1. $d(\vec{A} \cdot dx)$ ha parte spaziale $\Phi_{\operatorname{curl} \vec{A}}$ e parte temporale $\sum_i \partial_t A_i \, dt \wedge dx^i = -(\partial_t \vec{A} \cdot dx) \wedge dt$. Inoltre $d(-\phi \, dt) = -(\nabla\phi \cdot dx) \wedge dt$. Confronta con l'@eq:dfm-maxwell-form: $B = \operatorname{curl} \vec{A}$ ed $E = -\nabla\phi - \partial_t \vec{A}$.
2. $dF = d(dA) = 0$, quindi per la @prop:dfm-maxwell $\operatorname{div} B = 0$ e $\operatorname{curl} E + \partial_t B = 0$. Direttamente, queste sono $\operatorname{div} \operatorname{curl} \vec{A} = 0$ e $-\operatorname{curl} \operatorname{grad} \phi - \partial_t \operatorname{curl} \vec{A} + \partial_t \operatorname{curl} \vec{A} = 0$.
3. $d(A + df) = dA$. Il cambio è $\phi \mapsto \phi - \partial_t f$ e $\vec{A} \mapsto \vec{A} + \nabla f$.
4. $F = 2 \, dx \wedge dy + dz \wedge dt$, e $A = -y \, dx + x \, dy + z \, dt$ ha $dA = F$. Quindi $\phi = -z$ e $\vec{A} = (-y, x, 0)$. Verifica: $-\nabla\phi = (0, 0, 1)$ e $\operatorname{curl}(-y, x, 0) = (0, 0, 2)$.
:::

::: solution exr:dfm-canonical-nondegenerate
1. Un covettore è $\xi = \sum_i p_i \, dq^i = \sum_j \big( \sum_i p_i \, \partial q^i/\partial \tilde{q}^j \big) d\tilde{q}^j$, e questo dà $\tilde{p}_j$. Su $T^*M$, $d\tilde{q}^j = \sum_l (\partial \tilde{q}^j / \partial q^l) \, dq^l$. Quindi $\sum_j \tilde{p}_j \, d\tilde{q}^j = \sum_{i, l} p_i \big( \sum_j \frac{\partial q^i}{\partial \tilde{q}^j} \frac{\partial \tilde{q}^j}{\partial q^l} \big) dq^l = \sum_i p_i \, dq^i$, poiché le due matrici jacobiane sono inverse.
2. Supponi che $\omega(v, \cdot) = 0$ per qualche $v \ne 0$, e completa $v = e_1$ a una base $e_1, \dots, e_{2n}$. Per l'@eq:dfm-wedge, $\omega^n(e_1, \dots, e_{2n})$ è una somma di prodotti di $n$ valori $\omega(e_a, e_b)$ sulle coppie di una partizione degli indici. Ogni prodotto contiene un valore $\pm\omega(e_1, e_b) = 0$. Quindi $\omega^n = 0$ su una base, e $\omega^n = 0$.
3. Per l'@eq:dfm-canonical, $\omega^n$ è $\pm n!$ volte una $2n$-forma di base, che non è $0$. Per la parte 2, $\omega$ è non degenere in ogni punto.
:::

::: solution exr:dfm-cartan1899
1. $d\alpha = df \wedge dg$, quindi $\alpha \wedge d\alpha = f \, dg \wedge df \wedge dg = 0$.
2. $d\alpha = -dp \wedge dx = dx \wedge dp$, e $\alpha \wedge d\alpha = dz \wedge dx \wedge dp - p \, dx \wedge dx \wedge dp = dz \wedge dx \wedge dp$, che non è $0$ in nessun punto. Per la parte 1, $\alpha$ non è della forma $f \, dg$ su nessun insieme aperto.
3. $g_1 = z$, $f = -p$ e $g_2 = x$. Quindi $\alpha$ richiede tre funzioni, il massimo necessario per una $1$-forma su $\mathbb{R}^3$.
4. Cartan indica con $\omega'$ l'espressione derivata di un'espressione di Pfaff $\omega$, costruita con i differenziali dei suoi coefficienti. È il nostro $d\omega$.
:::

::: solution exr:dfm-maxwell1865
1. $\operatorname{div} B = \partial_y \cos(z - t) = 0$. $\operatorname{curl} E = (0, -\sin(z - t), 0)$ e $\partial_t B = (0, \sin(z - t), 0)$, quindi $\operatorname{curl} E + \partial_t B = 0$ e $dF = 0$ per l'@eq:dfm-maxwell-df. Per ${\star}F$, sostituisci $E$ con $-B$ e $B$ con $E$: $\operatorname{div} E = 0$, e $\operatorname{curl} B = (\sin(z - t), 0, 0) = \partial_t E$. Quindi $d{\star}F = 0$.
2. Con $\rho = 0$, $\operatorname{curl} \operatorname{curl} E = \nabla(\operatorname{div} E) - \Delta E = -\Delta E$. Con $J = 0$, $\operatorname{curl} \operatorname{curl} E = -\partial_t \operatorname{curl} B = -\partial_t^2 E$. Quindi $\partial_t^2 E = \Delta E$, un'onda di velocità $1$ nelle nostre unità.
3. Maxwell confronta il rapporto delle unità elettriche di Weber e Kohlrausch, $v = 310{,}740{,}000$ metri al secondo, con le velocità della luce trovate da Fizeau, $314{,}858{,}000$, da Foucault, $298{,}000{,}000$, e dall'aberrazione delle stelle, $308{,}000{,}000$.
:::

::: solution exr:dfm-compute
1. Il programma stampa `(x2) dx1^dx3 + (x1) dx2^dx3 + (-2*x4) dx1^dx4` e `0`. A mano, $d(x_1 x_2) \wedge dx_3 = x_2 \, dx_1 \wedge dx_3 + x_1 \, dx_2 \wedge dx_3$, e $d(x_4^2) \wedge dx_1 = 2x_4 \, dx_4 \wedge dx_1 = -2x_4 \, dx_1 \wedge dx_4$.
2. Tutte le $200$ forme danno esattamente $d(dw) = 0$, poiché i coefficienti sono polinomi a coefficienti interi e le derivate parziali miste coincidono.
3. Tutte le $100$ prove danno $\mathcal{L}_X w = d(i_X w) + i_X(dw)$, e anche $\mathcal{L}_X(dw) = d(\mathcal{L}_X w)$.
4. Con $q = (x_1, x_2)$ e $p = (x_3, x_4)$, il pacchetto dà $\omega \wedge \omega = -2 \, dx_1 \wedge dx_2 \wedge dx_3 \wedge dx_4$. Questa è l'@eq:dfm-canonical per $n = 2$, con $(-1)^1 \, 2! = -2$.
:::

::: solution exr:dfm-lean
Il lemma `extDeriv_extDeriv` richiede la regolarità $C^2$ e la condizione `minSmoothness ℝ 2 ≤ 2`, che `simp` dimostra.

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) (hω : ContDiff ℝ 2 ω) :
    extDeriv (extDeriv ω) = 0 := by
  exact extDeriv_extDeriv hω (by simp)
```
:::
