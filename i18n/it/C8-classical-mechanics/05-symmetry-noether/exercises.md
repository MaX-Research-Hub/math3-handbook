---
title: Esercizi
source: content/C8-classical-mechanics/05-symmetry-noether/exercises.md
source_hash: "63401b23"
translator: agent
reviewed_by: ""
---

::: exercise exr:symn-charge {level=1}
Per la carica del @pit:symn-momentum con $z = 0$, usa $p_y$ per dimostrare che $x'' = -\nu^2(x - x_0)$ con $\nu = eB/m$ e una costante $x_0$.
:::

::: exercise exr:symn-lifts {level=1}
Quali applicazioni sono simmetrie di $L = \frac12(x'^2 + y'^2) - x^2y^2$: l'applicazione $(x, y) \mapsto (y, x)$, l'applicazione $(-x, y)$, la rotazione di $90$ gradi, l'applicazione $(2x, \frac12y)$? Il teorema di Noether dà un integrale?
:::

::: exercise exr:symn-screw-chart {level=1}
Scrivi la $L$ dell'@ex:symn-screw in coordinate cilindriche $(r, \theta, z)$ con $U = f(r, \theta - z/\beta)$. Trova l'integrale in queste coordinate. Sostituisci $\theta$ con $w = \theta - z/\beta$. La coordinata $z$ è ciclica nella carta $(r, w, z)$?
:::

::: exercise exr:symn-polar {level=1}
Per $L = \frac12m(r'^2 + r^2\theta'^2) - U(r, \theta)$, quando $\theta$ è ciclica? Trova $dp_\theta/dt$ per il peso $U = mgr\sin\theta$ e interpretalo come momento della forza.
:::

::: exercise exr:symn-cyclic {level=2}
Ricava la prima parte della @prop:symn-cyclic dal @thm:symn-noether.
:::

::: exercise exr:symn-clairaut {level=2}
Un punto si muove liberamente su una superficie di rotazione. Sia $r$ la sua distanza dall'asse e $\alpha$ l'angolo tra la sua velocità e il parallelo. Dimostra che $r\cos\alpha$ è costante. Dimostra che un punto che parte lungo un parallelo di raggio $r_0$ non si avvicina mai all'asse più di $r_0$.
:::

::: exercise exr:symn-so2 {level=2}
Sia $L = \frac12m\lvert\mathbf{v}\rvert^2 + \frac12eB(x_1v_2 - x_2v_1)$ sul piano. Dimostra che $SO(2)$ lascia invariata $L$ e trova l'applicazione momento. Il momento angolare è costante?
:::

::: exercise exr:symn-oscillator {level=2}
Usa la @prop:symn-similarity per determinare come il periodo di $x'' = -x^{2n-1}$, $n \ge 1$, dipende dall'ampiezza. Per quali valori di $n$ non ne dipende?
:::

::: exercise exr:symn-virial {level=2}
Dimostra la @prop:symn-virial.
:::

::: exercise exr:symn-spherical {level=2}
Ricava l'@eq:symn-spherical-r. Per $c \ne 0$ trova l'angolo $\theta_0$ per cui $U_{\mathrm{eff}}$ è minimo e dimostra che piccole oscillazioni di $\theta$ attorno a questo valore hanno pulsazione $\nu$ con $\nu^2 = \frac g\ell(1 + 3\cos^2\theta_0)/\cos\theta_0$.
:::

::: exercise exr:symn-lean {level=2 lean=true}
Dimostra in Lean l'identità di Jacobi del prodotto vettoriale e la formula della parentesi che sta dietro la @prop:symn-so3. Mathlib contiene `jacobi_cross`, `lie_lie` e l'istanza `Cross.lieRing`.

```lean
example (a b c : Fin 3 → ℝ) :
    crossProduct a (crossProduct b c) + crossProduct b (crossProduct c a)
      + crossProduct c (crossProduct a b) = 0 := by
  sorry

attribute [local instance] Cross.lieRing

example (a b c : Fin 3 → ℝ) :
    ⁅⁅a, b⁆, c⁆ = crossProduct a (crossProduct b c) - crossProduct b (crossProduct a c) := by
  sorry
```
:::

::: exercise exr:symn-three-bodies {level=2 compute=true}
Calcola il moto dell'@ex:symn-three-bodies per $0 \le t \le 5$ con il metodo di Runge-Kutta e i passi $h = 0.02$, $0.01$, $0.005$. Registra gli errori massimi di $\mathbf{P}$, $\mathbf{K}$, $\mathbf{M}$ ed $E$. Quali di essi decrescono come $h^4$?
:::

::: exercise exr:symn-noether {level=3}
Dimostra la @prop:symn-up-to-derivative. Deduci che $I_X$ è costante lungo i moti se $X$ lascia invariata $L$. Poi prendi $L = \frac12m\lvert\mathbf{v}\rvert^2 - mgz$ e $X = \mathbf{e}_3$, e trova $f$ e l'integrale.
:::

::: exercise exr:symn-equivariance {level=3}
Scrivi $\Phi_g(p) = g \cdot p$. Dimostra che $\xi_Q(g \cdot p) = d(\Phi_g)_p\bigl( (\mathrm{Ad}_{g^{-1}}\xi)_Q(p) \bigr)$. Poi dimostra la @prop:symn-equivariance.
:::

::: exercise exr:symn-ten-integrals {level=3}
Dimostra la @prop:symn-ten-integrals. Per la parte 1, mostra prima che $U(R\mathbf{x} + \mathbf{b}) - U(\mathbf{x})$ non dipende da $\mathbf{x}$.
:::

::: exercise exr:symn-boost {level=3}
Dimostra la @prop:symn-boost.
:::

::: exercise exr:symn-noether1918 {level=4 source=noether1918}
Noether studiò gli integrali che un gruppo di trasformazioni lascia invariati. Il suo primo teorema riguarda un gruppo con $\rho$ parametri, e il suo secondo riguarda un gruppo che dipende da $\rho$ funzioni arbitrarie. Scrivi $\mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i}$ lungo una curva.

1. I campi $X_1, \dots, X_\rho$ lascino invariata $L$. Dimostra che lungo ogni curva liscia, che sia un moto o no, $\sum_i \mathcal{E}_iX_a^i$ è la derivata di una funzione dello stato, per ogni $a$.
2. Per la $\hat{L}$ dell'@eq:symn-extended mostra che $\hat{L}(q, t, \kappa w, \kappa u) = \kappa\hat{L}(q, t, w, u)$ per $\kappa > 0$. Concludi che $\int\hat{L}\,d\tau$ non cambia per nessun cambio di parametro con derivata positiva.
3. Siano $\hat{\mathcal{E}}_i$, $\hat{\mathcal{E}}_t$ relativi a $\hat{L}$. Dimostra che $\sum_i \hat{\mathcal{E}}_iw^i + \hat{\mathcal{E}}_tu = 0$ lungo ogni curva.
4. Dimostra che la matrice delle derivate seconde di $\hat{L}$ rispetto a $(w, u)$ non è mai invertibile.
:::

::: exercise exr:symn-jacobi {level=4 source=jacobi1836}
Due corpi di masse $1 - \mu$ e $\mu$, con $0 < \mu < 1$, si muovono su circonferenze attorno al loro centro di massa, alla distanza $1$ l'uno dall'altro e con velocità angolare $1$, con $G = 1$. Un terzo corpo, troppo leggero per influire sui primi due, si muove nel loro piano. Nel sistema di riferimento che ruota con essi, restano in $(-\mu, 0)$ e $(1 - \mu, 0)$. Siano $r_1$ e $r_2$ le distanze di $\mathbf{y} = (y_1, y_2)$ da essi, e
$$ V(\mathbf{y}) = -\frac{1 - \mu}{r_1} - \frac{\mu}{r_2} - \tfrac12\lvert\mathbf{y}\rvert^2 . $$

1. Dimostra che $\frac12\lvert\mathbf{y}'\rvert^2 + V(\mathbf{y})$ è costante. (Molti testi usano $-2$ volte questo valore.)
2. Dimostra che esattamente due punti di equilibrio hanno $y_2 \ne 0$ e che per essi $r_1 = r_2 = 1$.
3. Dimostra che esattamente tre hanno $y_2 = 0$, uno in ogni intervallo che i due corpi determinano sulla retta.
4. Calcola tutti e cinque i valori di $V$ per $\mu = 0.01$.
:::
