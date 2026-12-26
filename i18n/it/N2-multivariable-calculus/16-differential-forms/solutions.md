---
title: Soluzioni
source: content/N2-multivariable-calculus/16-differential-forms/solutions.md
source_hash: "d152daee"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:df-why
1. L'insieme è $M = [a, b]$ e il suo bordo è il punto $b$ con segno $+$ e il punto $a$ con segno $-$. La forma è la funzione $\omega = G$ e $d\omega = G'(x) \, dx$. Allora $\int_M d\omega = \int_a^b G' = G(b) - G(a) = \int_{\partial M} \omega$.
2. Una 2-forma su $\mathbb{R}^5$ ha $\binom{5}{2} = 10$ componenti. L'equazione $\binom{n}{2} = n(n - 1)/2 = n$ ha soluzione $n = 3$ per $n \ge 1$. È per questo che solo $\mathbb{R}^3$ ha un rotore che è un campo vettoriale.
:::

::: answer chk:df-one-forms
1. $\omega(1, 1)(2, 3) = 1 \cdot 3 - 1 \cdot 2 = 1$.
2. $df = e^{yz} \, dx + xz e^{yz} \, dy + xy e^{yz} \, dz$.
3. Con $x = \cos t$, $y = \sin t$ e $z = t$ l'integrando è $-t \sin t + \cos^2 t + \sin t$. I tre integrali su $[0, 2\pi]$ sono $2\pi$, $\pi$ e $0$, quindi la risposta è $3\pi$.
:::

::: answer chk:df-k-forms
1. $(dx \wedge dz)(\mathbf{u}, \mathbf{v}) = u_1 v_3 - u_3 v_1 = 1 \cdot (-1) - 3 \cdot 0 = -1$.
2. $(dx + 2 \, dy) \wedge (3 \, dx - dy) = -dx \wedge dy + 6 \, dy \wedge dx = -7 \, dx \wedge dy$.
3. $\binom{5}{3} = 10$.
:::

::: answer chk:df-d
1. $d(xy \, dz + z \, dx) = (y \, dx + x \, dy) \wedge dz + dz \wedge dx = x \, dy \wedge dz + (1 - y) \, dz \wedge dx$.
2. Per l'ultima riga dell'@eq:df-grad-curl-div con $\mathbf{F} = (x, y, z)$, la risposta è $3 \, dx \wedge dy \wedge dz$.
3. La forma è $d(xyz)$, quindi è esatta e perciò chiusa.
:::

::: answer chk:df-pullback
1. $\boldsymbol{\varphi}^{*}(x \, dy) = u^2 \, d(uv) = u^2 v \, du + u^3 \, dv$.
2. $(du + dv) \wedge (du - dv) = -du \wedge dv + dv \wedge du = -2 \, du \wedge dv$. Il determinante di $D\boldsymbol{\varphi}$ è $-2 < 0$, quindi $\boldsymbol{\varphi}$ inverte l'orientazione.
:::

::: answer chk:df-stokes-cube
1. Qui $d\omega = dx \wedge dy$ e $\int_{I^2} d\omega = 1$. Sulle facce $(2, 0)$ e $(2, 1)$ la coordinata $y$ è costante, quindi il pullback di $dy$ è 0. Sulla faccia $(1, 0)$ si ha $x = 0$. Sulla faccia $(1, 1)$, $t \mapsto (1, t)$, il pullback è $dt$, l'integrale è 1 e il segno è $(-1)^{1+1} = +1$. Entrambi i membri valgono 1.
2. Un 3-cubo ha $3 \cdot 2 = 6$ facce. I segni $(-1)^{i + \alpha}$ sono $-1$ per $(1, 0)$, $-1$ per $(2, 1)$ e $+1$ per $(3, 1)$.
:::

::: answer chk:df-poincare
1. Per $k = 2$, $(K\omega)(\mathbf{x})(\mathbf{v}) = \int_0^1 t \, (dx \wedge dy)(\mathbf{x}, \mathbf{v}) \, dt = \frac{1}{2}(x v_2 - y v_1)$. Quindi $K\omega = \frac{1}{2}(x \, dy - y \, dx)$ e $d(K\omega) = \frac{1}{2}(dx \wedge dy - dy \wedge dx) = dx \wedge dy$.
2. Sì. L'insieme $U$ è stellato rispetto a $(1, 0)$, quindi il lemma di Poincaré si applica. Una funzione di questo tipo è l'angolo polare con valori in $(-\pi, \pi)$, cioè $f(x, y) = 2 \arctan\big( y / (x + \sqrt{x^2 + y^2}) \big)$. Il salto della @fig:df-closed-not-exact si trova sulla semiretta che $U$ esclude.
:::

## Esercizi

::: solution exr:df-compute-d
1. $d(x^2 y) \wedge dx + d(e^z) \wedge dy = x^2 \, dy \wedge dx + e^z \, dz \wedge dy = -x^2 \, dx \wedge dy - e^z \, dy \wedge dz$.
2. $d(\sin(xy)) \wedge dz \wedge dx = x \cos(xy) \, dy \wedge dz \wedge dx = x \cos(xy) \, dx \wedge dy \wedge dz$. Il termine con $dx$ è 0, perché $dx$ compare due volte.
3. Il risultato è una 3-forma su $\mathbb{R}^2$, quindi è 0. In dettaglio, $f_x \, dx \wedge dx \wedge dy + f_y \, dy \wedge dx \wedge dy = 0$.
4. $dx_1 \wedge dx_2 + dx_3 \wedge dx_4$.
:::

::: solution exr:df-wedge
1. $\alpha \wedge \beta = xz \, dx \wedge dx - x \, dx \wedge dz + yz \, dy \wedge dx - y \, dy \wedge dz = -y \, dy \wedge dz + x \, dz \wedge dx - yz \, dx \wedge dy$.
2. Sopravvive solo il termine senza $dy$: $\alpha \wedge \beta \wedge \gamma = x \, dz \wedge dx \wedge dy = x \, dx \wedge dy \wedge dz$. Inoltre $\beta \wedge \beta = 0$, come per ogni 1-forma.
3. In $(1, 1, 1)$, $\alpha \wedge \beta = -dy \wedge dz + dz \wedge dx - dx \wedge dy$. Su $\mathbf{u}$, $\mathbf{v}$ le tre forme di base danno $0$, $-1$ e $1$, quindi il valore è $0 - 1 - 1 = -2$. Con il secondo metodo, $\alpha = dx + dy$ e $\beta = dx - dz$ in questo punto, con $\alpha(\mathbf{u}) = 1$, $\alpha(\mathbf{v}) = 1$, $\beta(\mathbf{u}) = 1$ e $\beta(\mathbf{v}) = -1$. Il determinante è $1 \cdot (-1) - 1 \cdot 1 = -2$.
:::

::: solution exr:df-line-integral-form
1. $\omega = df$ con $f = x^2 y + z$. La curva va da $(1, 0, 0)$ a $(-1, 0, \pi)$, quindi $\int_{\boldsymbol{\gamma}} \omega = \pi - 0 = \pi$.
2. L'integrando è $-2 \sin^2 t \cos t + \cos^3 t + 1$. Il primo termine ha primitiva $-\frac{2}{3} \sin^3 t$, che vale 0 a entrambi gli estremi. Il secondo termine è dispari rispetto a $t = \pi/2$, quindi il suo integrale su $[0, \pi]$ è 0. La risposta è $\pi$.
3. L'integrando è $\sin^2 t + \cos^2 t = 1$, quindi l'integrale è $\pi$.
:::

::: solution exr:df-closed-exact
1. Chiusa, con $\eta = xy$.
2. Non chiusa: $d\omega = dy \wedge dx - dx \wedge dy = -2 \, dx \wedge dy$.
3. Chiusa: $d\omega = \partial_x(yz) \, dx \wedge dy \wedge dz = 0$. Proviamo con $\eta = g \, dz$. Allora $d\eta = g_x \, dx \wedge dz + g_y \, dy \wedge dz$, quindi servono $g_x = 0$ e $g_y = yz$. La funzione $g = y^2 z / 2$ funziona, e $\eta = \frac{1}{2} y^2 z \, dz$.
4. Non chiusa: $d\omega = (1 + 1) \, dx \wedge dy \wedge dz$.
:::

::: solution exr:df-dd-vector
1. Per la prima riga dell'@eq:df-grad-curl-div, $df$ è la forma di lavoro di $\nabla f$. Per la seconda riga, $d(df)$ è la forma di flusso di $\operatorname{curl} \nabla f$. Una forma di flusso è 0 esattamente quando il suo campo è $\mathbf{0}$, quindi $d(df) = 0$ dice $\operatorname{curl} \nabla f = \mathbf{0}$. Allo stesso modo, per la forma di lavoro $\omega$ di $\mathbf{F}$, $d\omega$ è la forma di flusso di $\operatorname{curl} \mathbf{F}$, e $d(d\omega) = \operatorname{div} \operatorname{curl} \mathbf{F} \, dx \wedge dy \wedge dz$.
2. $d(df) = d(f_x \, dx + f_y \, dy) = (f_{yx} - f_{xy}) \, dx \wedge dy = 0$: il rotore scalare di un campo gradiente è 0.
3. Per una 2-forma $\omega$ su $\mathbb{R}^3$, $d(d\omega)$ è una 4-forma su $\mathbb{R}^3$, e ogni 4-forma su $\mathbb{R}^3$ è 0.
:::

::: solution exr:df-polar
1. Con l'@ex:df-polar-pullback, $\mathbf{P}^{*}(x \, dx + y \, dy) = r \cos\theta (\cos\theta \, dr - r \sin\theta \, d\theta) + r \sin\theta (\sin\theta \, dr + r \cos\theta \, d\theta) = r \, dr$. Allo stesso modo $\mathbf{P}^{*}(-y \, dx + x \, dy) = r^2 \, d\theta$.
2. Il pullback del coefficiente $1/(x^2 + y^2)$ è $1/r^2$. Quindi $\mathbf{P}^{*} d\theta = r^2 \, d\theta / r^2 = d\theta$.
3. Sia $b(t) = (1, 2\pi t)$. Allora $c = \mathbf{P} \circ b$ e $c^{*} = b^{*} \mathbf{P}^{*}$, quindi $\int_c d\theta = \int_b \mathbf{P}^{*} d\theta = \int_b d\theta = \int_0^1 2\pi \, dt = 2\pi$.
:::

::: solution exr:df-spherical
1. Per l'@eq:df-pullback-det con $g = 1$, $\mathbf{S}^{*}(dx \wedge dy \wedge dz) = \det D\mathbf{S} \; d\rho \wedge d\varphi \wedge d\theta$, e il determinante è $\rho^2 \sin\varphi$.
2. Per l'@eq:df-pullback-value e l'@eq:df-two-form-flux con $\mathbf{F}(\mathbf{x}) = \mathbf{x}$, il coefficiente di $\boldsymbol{\sigma}^{*} \omega$ è $\boldsymbol{\sigma} \cdot (\boldsymbol{\sigma}_\varphi \times \boldsymbol{\sigma}_\theta)$. Qui $\boldsymbol{\sigma}_\varphi = (\cos\varphi \cos\theta, \cos\varphi \sin\theta, -\sin\varphi)$, $\boldsymbol{\sigma}_\theta = (-\sin\varphi \sin\theta, \sin\varphi \cos\theta, 0)$ e $\boldsymbol{\sigma}_\varphi \times \boldsymbol{\sigma}_\theta = \sin\varphi \, \boldsymbol{\sigma}$. Poiché $\lVert \boldsymbol{\sigma} \rVert = 1$, il coefficiente è $\sin\varphi$.
3. Sia $L(s, t) = (\pi s, 2\pi t)$, così che $c = \boldsymbol{\sigma} \circ L$. Allora $c^{*} \omega = L^{*}(\sin\varphi \, d\varphi \wedge d\theta) = 2\pi^2 \sin(\pi s) \, ds \wedge dt$, e $\int_c \omega = 2\pi^2 \int_0^1 \sin(\pi s) \, ds = 2\pi^2 \cdot \frac{2}{\pi} = 4\pi$.
:::

::: solution exr:df-stokes-check
1. $\partial c = -c_{(1,0)} + c_{(1,1)} + c_{(2,0)} - c_{(2,1)}$. Il bordo di un 1-cubo $b$ è $b(1) - b(0)$. Quindi
$$ \partial(\partial c) = -\big( c(0,1) - c(0,0) \big) + \big( c(1,1) - c(1,0) \big) + \big( c(1,0) - c(0,0) \big) - \big( c(1,1) - c(0,1) \big) = 0 . $$
2. $d\omega = dz \wedge dx$, e $c^{*}(dz \wedge dx) = (t \, ds + s \, dt) \wedge ds = -s \, ds \wedge dt$. Quindi $\int_c d\omega = -\int_0^1 \int_0^1 s \, ds \, dt = -\frac{1}{2}$. Sulle facce $(1, 0)$ e $(1, 1)$ la coordinata $x$ è costante, e sulla faccia $(2, 0)$ si ha $z = 0$, quindi queste facce danno 0. La faccia $(2, 1)$ è $s \mapsto (s, 1, s)$, il pullback di $z \, dx$ è $s \, ds$ e il suo segno è $-1$. Quindi $\int_{\partial c} \omega = -\frac{1}{2}$, lo stesso valore.
:::

::: solution exr:df-pullback-comp
1. $\boldsymbol{\varphi}^{*} \omega = v \, d(uv) = v^2 \, du + uv \, dv$, e $d(\boldsymbol{\varphi}^{*} \omega) = 2v \, dv \wedge du + v \, du \wedge dv = -v \, du \wedge dv$.
2. $d\omega = dy \wedge dz$, e $\boldsymbol{\varphi}^{*}(dy \wedge dz) = dv \wedge (v \, du + u \, dv) = -v \, du \wedge dv$. I due risultati coincidono.
3. Il pullback è una 3-forma su $\mathbb{R}^2$, quindi è 0. L'immagine di $\boldsymbol{\varphi}$ è una superficie, e una superficie non ha volume.
:::

## Suggerimenti

::: hint exr:df-green-cube
1. L'applicazione $c$ manda il bordo del quadrato su $\partial D$. Con i segni, le facce percorrono il quadrato in senso antiorario (@fig:df-cube-boundary), e $\det Dc > 0$ conserva questo verso.
2. Il primo membro è $\int_{[0, 1]^2} c^{*}(d\omega) = \int_D d\omega$ per l'@eq:df-cov-forms, e il secondo membro è l'integrale di linea lungo $\partial D$.
3. La dimostrazione funziona sul quadrato con il teorema di Fubini e il teorema fondamentale del calcolo, e il pullback porta il risultato a $c$.
:::

::: hint exr:df-poincare-one
1. Usa la regola della catena, poi la condizione di chiusura $\partial a_i / \partial x_j = \partial a_j / \partial x_i$.
2. Deriva sotto il segno di integrale con il @lem:li-differentiate-under, e usa il punto 1 e il teorema fondamentale del calcolo.
:::

::: hint exr:df-annulus
1. Le facce $(1, 0)$ e $(1, 1)$ sono le circonferenze di raggio 1 e 2, in senso antiorario, con i segni $-1$ e $+1$. Le facce $(2, 0)$ e $(2, 1)$ sono entrambe $s \mapsto (1 + s, 0)$, con segni opposti.
2. Applica il @thm:stokes-cube con $d\omega = 0$.
3. Il teorema dice che i due integrali sono uguali, non che sono 0.
:::

::: hint exr:df-sphere-not-exact
1. Il campo ha divergenza 0 (@ex:sg-radial). Usa l'ultima riga dell'@eq:df-grad-curl-div.
2. Le facce $s = 0$ e $s = 1$ vanno nei poli, quindi su queste facce il pullback di ogni 1-forma è 0. Le facce $t = 0$ e $t = 1$ sono lo stesso semimeridiano con segni opposti.
3. Sulla sfera unitaria $\lVert \mathbf{x} \rVert = 1$, quindi l'@exr:df-spherical dà $\int_c \omega = 4\pi$. Se $\omega = d\eta$, allora il @thm:stokes-cube e il punto 2 danno 0.
:::

::: hint exr:df-lean
1. Un enunciato è `example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] (ω : E → E [⋀^Fin 1]→L[ℝ] ℝ) (h : ContDiff ℝ ∞ ω) : extDeriv (extDeriv ω) = 0`. La dimostrazione è `extDeriv_extDeriv h _`, dove il secondo argomento dimostra `minSmoothness ℝ 2 ≤ ∞`. Il lemma `minSmoothness_of_isRCLikeNormedField` riscrive `minSmoothness ℝ 2` in `2`, e `norm_cast` o `simp` chiude il resto.
2. Una 1-forma su $\mathbb{R}^3$ è la forma di lavoro di un campo $\mathbf{F}$, e l'enunciato è $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$.
:::

::: hint exr:df-poincare-k
1. Il valore $dx_I(\mathbf{x}, \mathbf{v}_1, \dots, \mathbf{v}_{k-1})$ è un determinante con prima colonna $(x_{i_1}, \dots, x_{i_k})$. Sviluppalo lungo quella colonna.
2. Sia $A(\mathbf{x}) = \int_0^1 t^{k-1} a(t\mathbf{x}) \, dt$ e $B_j(\mathbf{x}) = \int_0^1 t^k \, \partial_j a(t\mathbf{x}) \, dt$, così che $\partial_j A = B_j$. I termini di $d(K\omega)$ con $dx_{i_l} \wedge dx_{I \setminus i_l}$ danno $k A \, dx_I$. I termini con $\partial_j A$ si annullano con i termini di $K(d\omega)$ con $x_{i_l}$. Ciò che resta è $\big( kA + \sum_j x_j B_j \big) dx_I$, e $\frac{d}{dt}\big( t^k a(t\mathbf{x}) \big)$ è l'integrando di questo coefficiente.
:::
