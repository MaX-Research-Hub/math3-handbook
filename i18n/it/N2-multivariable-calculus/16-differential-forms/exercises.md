---
title: Esercizi
source: content/N2-multivariable-calculus/16-differential-forms/exercises.md
source_hash: "a4f98ab1"
translator: agent
reviewed_by: ""
---

::: exercise exr:df-compute-d {level=1}
Calcola la derivata esterna di ciascuna forma.

1. $x^2 y \, dx + e^z \, dy$ su $\mathbb{R}^3$.
2. $\sin(xy) \, dz \wedge dx$ su $\mathbb{R}^3$.
3. $f(x, y) \, dx \wedge dy$ su $\mathbb{R}^2$, per una funzione liscia $f$.
4. $x_1 \, dx_2 + x_3 \, dx_4$ su $\mathbb{R}^4$.
:::

::: exercise exr:df-wedge {level=1}
Su $\mathbb{R}^3$ siano $\alpha = x \, dx + y \, dy$, $\beta = z \, dx - dz$ e $\gamma = dy$.

1. Calcola $\alpha \wedge \beta$ e scrivilo nella base $dy \wedge dz$, $dz \wedge dx$, $dx \wedge dy$.
2. Calcola $\alpha \wedge \beta \wedge \gamma$ e $\beta \wedge \beta$.
3. Nel punto $(1, 1, 1)$, calcola $(\alpha \wedge \beta)(\mathbf{u}, \mathbf{v})$ per $\mathbf{u} = (1, 0, 0)$ e $\mathbf{v} = (0, 1, 1)$ in due modi: dal punto 1, e dal punto 3 della @prop:df-wedge-rules.
:::

::: exercise exr:df-line-integral-form {level=1}
Sia $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$ per $0 \le t \le \pi$.

1. Dimostra che $\omega = 2xy \, dx + x^2 \, dy + dz$ è il differenziale di una funzione $f$, e calcola $\int_{\boldsymbol{\gamma}} \omega$ con l'@eq:df-gradient-theorem.
2. Calcola lo stesso integrale con l'@eq:df-line-integral.
3. Calcola $\int_{\boldsymbol{\gamma}} (-y \, dx + x \, dy)$.
:::

::: exercise exr:df-closed-exact {level=1}
Decidi se ciascuna forma su $\mathbb{R}^3$ è chiusa. Per ogni forma chiusa, trova una forma $\eta$ tale che $d\eta = \omega$.

1. $\omega = y \, dx + x \, dy$.
2. $\omega = y \, dx - x \, dy$.
3. $\omega = yz \, dy \wedge dz$.
4. $\omega = x \, dy \wedge dz + y \, dz \wedge dx$.
:::

::: exercise exr:df-dd-vector {level=2}
1. Usa l'@eq:df-grad-curl-div per mostrare che il @thm:d-squared-zero per 0-forme su $\mathbb{R}^3$ è l'identità $\operatorname{curl} \nabla f = \mathbf{0}$, e per 1-forme è $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$.
2. Che cosa afferma il @thm:d-squared-zero per 0-forme su $\mathbb{R}^2$, nel linguaggio del Capitolo 13?
3. Perché il @thm:d-squared-zero non dice nulla per 2-forme su $\mathbb{R}^3$?
:::

::: exercise exr:df-polar {level=2}
Sia $\mathbf{P}(r, \theta) = (r \cos\theta, r \sin\theta)$ su $(0, \infty) \times \mathbb{R}$.

1. Calcola $\mathbf{P}^{*}(x \, dx + y \, dy)$ e $\mathbf{P}^{*}(-y \, dx + x \, dy)$.
2. Dimostra che $\mathbf{P}^{*} d\theta = d\theta$, dove $d\theta$ a sinistra è la forma angolare dell'@eq:df-angle-form e a destra è il differenziale della coordinata $\theta$.
3. Sia $c(t) = (\cos 2\pi t, \sin 2\pi t)$. Scrivi $c = \mathbf{P} \circ b$ con un 1-cubo $b$ nel piano $(r, \theta)$, e calcola $\int_c d\theta$ come $\int_b \mathbf{P}^{*} d\theta$.
:::

::: exercise exr:df-spherical {level=2}
Sia $\mathbf{S}(\rho, \varphi, \theta) = (\rho \sin\varphi \cos\theta, \ \rho \sin\varphi \sin\theta, \ \rho \cos\varphi)$ l'applicazione sferica della @def:spherical-map. In questo esercizio usiamo la sua formula per tutti i valori reali di $\varphi$ e $\theta$.

1. Usa l'@eq:df-pullback-det e la @prop:chain-spherical-determinant per mostrare che $\mathbf{S}^{*}(dx \wedge dy \wedge dz) = \rho^2 \sin\varphi \, d\rho \wedge d\varphi \wedge d\theta$.
2. Sia $\boldsymbol{\sigma}(\varphi, \theta) = \mathbf{S}(1, \varphi, \theta)$ e $\omega = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$. Dimostra che $\boldsymbol{\sigma}^{*} \omega = \sin\varphi \, d\varphi \wedge d\theta$.
3. Sia $c(s, t) = \boldsymbol{\sigma}(\pi s, 2\pi t)$. Calcola $\int_c \omega$.
:::

::: exercise exr:df-stokes-check {level=2}
1. Sia $c$ un 2-cubo singolare. Scrivi $\partial c$ come una catena di quattro 1-cubi, e mostra che $\partial(\partial c) = 0$: ogni spigolo del quadrato compare due volte, con segni opposti.
2. Sia $c(s, t) = (s, t, st)$ e $\omega = z \, dx$ su $\mathbb{R}^3$. Calcola $\int_c d\omega$ e $\int_{\partial c} \omega$, e verifica che sono uguali.
:::

::: exercise exr:df-pullback-comp {level=2}
Sia $\boldsymbol{\varphi}(u, v) = (u^2, v, uv)$ da $\mathbb{R}^2$ a $\mathbb{R}^3$, e sia $\omega = y \, dz$.

1. Calcola $\boldsymbol{\varphi}^{*} \omega$ e $d(\boldsymbol{\varphi}^{*} \omega)$.
2. Calcola $d\omega$ e $\boldsymbol{\varphi}^{*}(d\omega)$, e verifica il @thm:pullback-commutes-d.
3. Calcola $\boldsymbol{\varphi}^{*}(dx \wedge dy \wedge dz)$ senza fare calcoli, e spiega la tua risposta.
:::

::: exercise exr:df-green-cube {level=3}
Sia $c$ un 2-cubo singolare in $\mathbb{R}^2$ che è un diffeomorfismo da un aperto che contiene $[0, 1]^2$ sulla sua immagine, con $\det Dc > 0$. Sia $D = c([0, 1]^2)$ e $\omega = P \, dx + Q \, dy$.

1. Mostra che le quattro facce di $c$, con i segni dell'@eq:df-cube-boundary, percorrono $\partial D$ una volta, in senso antiorario.
2. Deduci l'@eq:df-stokes-cube per $c$ e $\omega$ dal teorema di Green per $D$.
3. Spiega perché la dimostrazione del @thm:stokes-cube non ha bisogno del teorema di Green.
:::

::: exercise exr:df-poincare-one {level=3}
Sia $U \subseteq \mathbb{R}^n$ aperto e stellato rispetto a $\mathbf{0}$, e sia $\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$ una 1-forma chiusa su $U$. Sia $f = K\omega$ come nell'@eq:df-cone, quindi $f(\mathbf{x}) = \int_0^1 \sum_i a_i(t\mathbf{x}) \, x_i \, dt$.

1. Dimostra che $\frac{\partial}{\partial x_j} \big( \sum_i a_i(t\mathbf{x}) \, x_i \big) = \frac{d}{dt} \big( t \, a_j(t\mathbf{x}) \big)$.
2. Concludi che $df = \omega$.
:::

::: exercise exr:df-annulus {level=3}
Sia $c(s, t) = \big( (1 + s) \cos 2\pi t, \ (1 + s) \sin 2\pi t \big)$, un 2-cubo singolare la cui immagine è la corona circolare $1 \le \lVert \mathbf{x} \rVert \le 2$.

1. Calcola le quattro facce di $c$ e $\partial c$. Mostra che le facce $(2, 0)$ e $(2, 1)$ sono lo stesso 1-cubo.
2. Sia $\omega$ una 1-forma chiusa su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$. Mostra che il suo integrale lungo la circonferenza di raggio 2 è uguale al suo integrale lungo la circonferenza di raggio 1, entrambi in senso antiorario.
3. La forma angolare dà $2\pi$ lungo entrambe le circonferenze. Spiega perché questo non contraddice il @thm:stokes-cube, anche se la corona circolare ha un buco.
:::

::: exercise exr:df-sphere-not-exact {level=3}
Sia $\omega = (x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy) / \lVert \mathbf{x} \rVert^3$ su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$, la forma di flusso del campo inversamente proporzionale al quadrato della distanza.

1. Mostra che $\omega$ è chiusa.
2. Sia $c(s, t) = \mathbf{S}(1, \pi s, 2\pi t)$, la sfera unitaria come 2-cubo singolare. Mostra che $\int_{\partial c} \eta = 0$ per ogni 1-forma $\eta$.
3. Calcola $\int_c \omega$, e concludi che $\omega$ non è esatta.
:::

::: exercise exr:df-lean {level=3 lean=true}
In Mathlib una $k$-forma su uno spazio normato reale $E$ è un'applicazione `ω : E → E [⋀^Fin k]→L[ℝ] ℝ`, che assegna a ogni punto un'applicazione multilineare alternata continua di $k$ vettori. La derivata esterna è `extDeriv`, e il lemma `extDeriv_extDeriv` afferma `extDeriv (extDeriv ω) = 0` sotto le ipotesi `ContDiff ℝ r ω` e `minSmoothness ℝ 2 ≤ r`.

1. Enuncia in Lean: per ogni 1-forma `ω` su $E$ di classe $C^\infty$, `extDeriv (extDeriv ω) = 0`. Dimostralo con `extDeriv_extDeriv`.
2. Per $E = \mathbb{R}^3$, quale identità del Capitolo 15 corrisponde a questo enunciato?
:::

::: lean exr:df-lean
:::

::: exercise exr:df-poincare-k {level=4 source=spivak1965}
Dimostra l'@eq:df-homotopy-formula. Sia $U$ aperto e stellato rispetto a $\mathbf{0}$, e sia $\omega = a \, dx_I$ con $I = (i_1, \dots, i_k)$.

1. Usa l'@eq:df-dx-list per scrivere $K\omega$ in coordinate:
$$ K\omega(\mathbf{x}) = \sum_{l=1}^{k} (-1)^{l-1} \Big( \int_0^1 t^{k-1} a(t\mathbf{x}) \, dt \Big) \, x_{i_l} \, dx_{i_1} \wedge \dots \wedge \widehat{dx_{i_l}} \wedge \dots \wedge dx_{i_k} . $$
2. Calcola $d(K\omega)$ e $K(d\omega)$, e mostra che la loro somma è $\omega$.
:::
