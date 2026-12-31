---
title: Esercizi
source: content/G4-manifolds/08-forms-on-manifolds/exercises.md
source_hash: "9874de1e"
translator: agent
reviewed_by: ""
---

::: exercise exr:dfm-wedge-compute {level=1}
Calcola questi prodotti esterni su $\mathbb{R}^3$ e su $\mathbb{R}^4$ con l'@eq:dfm-wedge e le regole della @sec:dfm-alternating.

1. $(dx + dy) \wedge (dx - dy)$.
2. $(dx + 2 \, dy + dz) \wedge (dy - dz)$.
3. $(dx \wedge dy + dz \wedge dw) \wedge (dx \wedge dy + dz \wedge dw)$ su $\mathbb{R}^4$ con le coordinate $(x, y, z, w)$.
:::

::: exercise exr:dfm-wedge-eval {level=1}
Sia $\alpha = dx \wedge dy + 3 \, dy \wedge dz$ su $\mathbb{R}^3$, e siano $u = (1, 0, 2)$ e $v = (0, 1, 1)$.

1. Calcola $\alpha(u, v)$ con l'@eq:dfm-wedge-det.
2. Trova il vettore $n$ tale che $\alpha(u, v) = n \cdot (u \times v)$ per ogni $u$ e $v$, e verifica con esso il valore della parte 1.
3. Trova due vettori $u$, $v$ non paralleli tali che $\alpha(u, v) = 0$. Che cosa hanno in comune tutti questi piani?
:::

::: exercise exr:dfm-interior {level=1}
Calcola questi prodotti interni con l'@eq:dfm-interior-covectors.

1. $i_X(dx \wedge dy)$ per $X = \partial_x$, e per il campo di rotazione $X = -y \, \partial_x + x \, \partial_y$.
2. $i_X(dx \wedge dy \wedge dz)$ per $X = \partial_x$ e per $X = x \, \partial_x + y \, \partial_y + z \, \partial_z$.
3. Verifica che $i_X i_X (dx \wedge dy \wedge dz) = 0$ per il secondo campo della parte 2.
:::

::: exercise exr:dfm-polar-pullback {level=1}
Sia $P(r, t) = (r \cos t, r \sin t)$. Calcola $P^*(x \, dy - y \, dx)$, $P^*(x \, dx + y \, dy)$ e $P^*(dx \wedge dy)$ con le regole della @sec:dfm-pullback. Verifica l'ultimo con la @prop:dfm-top-pullback.
:::

::: exercise exr:dfm-curl-grad {level=2}
Usa l'@eq:dfm-grad-curl-div per dimostrare che $d(df) = 0$ per una funzione $f$ su un insieme aperto di $\mathbb{R}^3$ equivale all'identità $\operatorname{curl} \operatorname{grad} f = 0$. Poi dimostra che $d(d\omega) = 0$ per una $1$-forma $\omega$ equivale all'identità $\operatorname{div} \operatorname{curl} F = 0$. Verifica le due identità per $f = x^2 y z$ e per $F = (yz, xz^2, x^3)$.
:::

::: exercise exr:dfm-angle-not-exact {level=2}
Sia $d\theta = (x \, dy - y \, dx)/(x^2 + y^2)$ su $\mathbb{R}^2 \setminus \{0\}$.

1. Dimostra che $d\theta$ è chiusa.
2. Sia $c(s) = (0.2 + 1.3 \cos s, -0.1 + 0.9 \sin s)$ il laccio $A$ della @fig:dfm-angle. Supponi che $d\theta = df$ per una funzione $f$. Dimostra che $\int_0^{2\pi} (c^* d\theta) = 0$, e spiega perché la figura lo contraddice.
3. Il laccio $B$ della figura sta nel semipiano $x > 0$. Trova una funzione $f$ su quel semipiano tale che $df = d\theta$, e spiega perché l'integrale su $B$ è $0$.
:::

::: exercise exr:dfm-sphere-stereo {level=2}
La carta stereografica sud $\varphi_S(x, y, z) = (x, y)/(1 + z)$ di $S^2$ ha inversa $\psi_S(w) = (2w_1, 2w_2, 1 - \lvert w \rvert^2)/(1 + \lvert w \rvert^2)$.

1. Calcola $\psi_S^*\omega$ in $w = 0$, dove $\psi_S(0)$ è il polo nord.
2. Dimostra che $\psi_S^*\omega = 4 (1 + \lvert w \rvert^2)^{-2} \, dw_1 \wedge dw_2$ ovunque. Usa l'applicazione di transizione $w = u/\lvert u \rvert^2$, l'@eq:dfm-area-stereo e la @prop:dfm-top-pullback.
3. Spiega il cambio di segno tra le due carte.
:::

::: exercise exr:dfm-cartan-functions {level=2}
1. Verifica la formula di Cartan @eq:dfm-cartan per una funzione $f$ e per il suo differenziale $df$.
2. Sia $X = -y \, \partial_x + x \, \partial_y$ su $\mathbb{R}^2$. Calcola $\mathcal{L}_X(x \, dy)$ con la formula di Cartan e con l'@eq:dfm-lie-coordinates.
3. Calcola $\mathcal{L}_X(dx \wedge dy)$ per lo stesso campo, e di' che cosa significa per il flusso.
:::

::: exercise exr:dfm-pendulum {level=2}
Sia $H = \frac12 p^2 - \cos q$ sul cilindro $T^*S^1$ con $\omega = dq \wedge dp$.

1. Calcola $X_H$ dall'@eq:dfm-hamiltonian, e verifica che $X_H H = 0$.
2. Dimostra che $H = 2k^2 - 1$ sulla curva $q = 2 \arcsin(k \sin s)$, $p = 2k \cos s$ per $0 < k < 1$, e che $H = 1$ su $p = \pm 2 \cos(q/2)$.
3. Trova gli zeri di $X_H$ sul cilindro, e il valore di $H$ in ognuno.
4. Su $S^2$ con la forma d'area, trova $X_H$ per $H = x$.
:::

::: exercise exr:dfm-torus-forms {level=2}
Sul toro $T^2$ con gli angoli $(\theta, \varphi)$, l'applicazione $F(\theta, \varphi) = (2\theta + \varphi, \theta + \varphi)$ è ben definita.

1. Calcola $F^*d\theta$, $F^*d\varphi$ e $F^*(d\theta \wedge d\varphi)$.
2. Dimostra che $a \, d\theta + b \, d\varphi$ è esatta solo per $a = b = 0$. Usa le circonferenze $\varphi = 0$ e $\theta = 0$.
3. $F^*d\theta$ è esatta? $F$ è un diffeomorfismo?
:::

::: exercise exr:dfm-prove-d {level=3}
Questo esercizio fornisce una seconda dimostrazione dell'esistenza nel @thm:dfm-exterior-derivative, e una verifica della @prop:dfm-invariant-formula.

1. Per una carta $(U, \varphi)$, definisci $d_\varphi \omega = \varphi^* \, d\big( (\varphi^{-1})^* \omega \big)$ su $U$, con $d$ di N2 su $\varphi(U)$. Usa il @thm:pullback-commutes-d per dimostrare che $d_\varphi \omega = d_{\tilde\varphi} \omega$ sull'intersezione di due carte.
2. Dimostra che il secondo membro dell'@eq:dfm-invariant-formula è $C^\infty(M)$-lineare in $Y$: quando si sostituisce $Y$ con $fY$ resta solo moltiplicato per $f$.
3. Spiega perché la parte 2 e l'antisimmetria in $X$, $Y$ dimostrano che il secondo membro è una $2$-forma.
:::

::: exercise exr:dfm-prove-cartan {level=3}
1. Verifica la formula di Cartan su $f \, dg$ direttamente dalle regole di $\mathcal{L}_X$, dall'@eq:dfm-interior-antiderivation e da $d^2 = 0$.
2. Dimostra che $\mathcal{L}_X i_Y - i_Y \mathcal{L}_X = i_{[X, Y]}$ sulle forme. Verificalo prima sulle funzioni e sulle forme $df$, poi usa il fatto che tutti e due i membri sono locali e sono antiderivazioni di grado $-1$.
3. Dimostra che $\mathcal{L}_X \mathcal{L}_Y - \mathcal{L}_Y \mathcal{L}_X = \mathcal{L}_{[X, Y]}$ sulle forme.
:::

::: exercise exr:dfm-gauge {level=3}
Sia $A = -\phi \, dt + A_x \, dx + A_y \, dy + A_z \, dz$ su $\mathbb{R}^4$, e $F = dA$.

1. Calcola $dA$, e ricava $B = \operatorname{curl} \vec{A}$ ed $E = -\nabla \phi - \partial_t \vec{A}$.
2. Usa $d(dA) = 0$ e la @prop:dfm-maxwell per dimostrare che queste $E$ e $B$ soddisfano le due equazioni di Maxwell omogenee. Quali identità del calcolo vettoriale hai usato?
3. Dimostra che $A + df$ dà gli stessi $E$ e $B$, e scrivi la variazione di $\phi$ e $\vec{A}$.
4. Trova un potenziale per i campi costanti $E = (0, 0, 1)$ e $B = (0, 0, 2)$.
:::

::: exercise exr:dfm-canonical-nondegenerate {level=3}
1. Sia $\tilde{q}$ una seconda carta di $M$, e siano $\tilde{p}$ gli impulsi della carta canonica di $T^*M$ che determina. Dimostra che $\tilde{p}_j = \sum_i p_i \, \partial q^i / \partial \tilde{q}^j$, e verifica direttamente che $\sum_j \tilde{p}_j \, d\tilde{q}^j = \sum_i p_i \, dq^i$.
2. Sia $\omega$ una $2$-forma su uno spazio vettoriale di dimensione $2n$. Dimostra che se $\omega^n \ne 0$, allora $\omega$ è non degenere.
3. Usa la parte 2 e l'@eq:dfm-canonical per dare una seconda dimostrazione del fatto che $-d\lambda$ è non degenere.
:::

::: exercise exr:dfm-cartan1899 {level=4 source=cartan1899}
Il problema di Pfaff chiede il numero minimo di funzioni in cui si può scrivere una $1$-forma. L'articolo di Cartan del 1899 lo risolse con la derivata esterna. Una forma $\alpha = f \, dg$ richiede due funzioni.

1. Dimostra che $\alpha \wedge d\alpha = 0$ quando $\alpha = f \, dg$.
2. Sia $\alpha = dz - p \, dx$ su $\mathbb{R}^3$ con le coordinate $(x, z, p)$. Calcola $d\alpha$ e $\alpha \wedge d\alpha$, e concludi che $\alpha$ non è della forma $f \, dg$ su alcun insieme aperto.
3. Trova delle funzioni tali che $\alpha = dg_1 + f \, dg_2$.
4. Leggi le prime sezioni di [@cartan1899]. Come scrive Cartan la forma derivata di un'espressione di Pfaff?
:::

::: exercise exr:dfm-maxwell1865 {level=4 source=maxwell1865}
Siano $E = (\cos(z - t), 0, 0)$ e $B = (0, \cos(z - t), 0)$.

1. Verifica che $dF = 0$ e $d{\star}F = 0$ per la loro forma di campo, con l'@eq:dfm-maxwell-df e l'@eq:dfm-minkowski-star.
2. Dimostra che in una regione con $\rho = 0$ e $J = 0$, ogni componente di $E$ soddisfa l'equazione d'onda $\partial_t^2 E = \Delta E$. Usa $\operatorname{curl} \operatorname{curl} = \nabla \operatorname{div} - \Delta$.
3. In [@maxwell1865], Parte VI, Maxwell ricava queste onde e confronta la loro velocità con quella della luce. Quali numeri confronta?
:::

::: exercise exr:dfm-compute {level=2 compute=true}
Il pacchetto `examples/G4/forms` memorizza una forma su $\mathbb{R}^n$ come un'applicazione dagli insiemi di indici ai polinomi (@alg:dfm-exterior-algebra, @alg:dfm-d).

1. Costruisci $w = x_1 x_2 \, dx_3 + x_4^2 \, dx_1$ su $\mathbb{R}^4$ con `NewForm` e `Plus`, e stampa `w.D()` e `w.D().D()`. Verifica il primo a mano.
2. Usa `RandomForm` per verificare che $d \circ d = 0$ su $200$ forme casuali di grado da $0$ a $3$ su $\mathbb{R}^4$, con coefficienti di grado al più $4$.
3. Usa `Lie`, `Interior` e `D` per verificare la formula di Cartan su $100$ forme casuali di grado da $0$ a $4$, con campi polinomiali casuali.
4. Calcola $\omega \wedge \omega$ per $\omega = dx_1 \wedge dx_3 + dx_2 \wedge dx_4$, e confronta il risultato con l'@eq:dfm-canonical.
:::

::: exercise exr:dfm-lean {level=2 lean=true}
In Mathlib, una $k$-forma su uno spazio normato $E$ è un'applicazione `E → E [⋀^Fin k]→L[ℝ] ℝ` verso le applicazioni multilineari alternate continue, e `extDeriv` è la sua derivata esterna. Dimostra che $d \circ d = 0$ per una forma di classe $C^2$.

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) (hω : ContDiff ℝ 2 ω) :
    extDeriv (extDeriv ω) = 0 := by
  sorry
```
:::

::: lean exr:dfm-lean
:::
