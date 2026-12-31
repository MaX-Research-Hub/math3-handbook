---
title: Esercizi
source: content/C8-classical-mechanics/09-hamilton-jacobi/exercises.md
source_hash: "f96d9ecb"
translator: agent
reviewed_by: ""
---

::: exercise exr:hjac-identity {level=1}
Dimostra che $S = \sum_i q^iP_i$ genera l'identità. Quale applicazione genera $S = \sum_i (q^i + a^i)P_i$ per una costante $a$?
:::

::: exercise exr:hjac-swap {level=1}
Per $n = 1$ dimostra che $S_1(q, Q) = qQ$ genera $(q, p) \mapsto (p, -q)$. Quale dei quattro tipi ha questa applicazione?
:::

::: exercise exr:hjac-free {level=1}
Scrivi l'@eq:hjac-time per una particella libera di massa $m$ in $\mathbb{R}^n$. Dimostra che $S = m\lvert q - P \rvert^2/(2t)$ è un integrale completo per $t > 0$. Che cosa significano qui $P$ e $Q$?
:::

::: exercise exr:hjac-generating {level=2}
Dimostra la @prop:hjac-generating. Scrivi l'applicazione come $\beta \circ \alpha^{-1}$ con $\alpha(q, P) = (q, \partial S/\partial q)$ e $\beta(q, P) = (\partial S/\partial P, P)$.
:::

::: exercise exr:hjac-oscillator {level=2}
Nell'@ex:hjac-oscillator prendi il parametro $I = E/\nu$ al posto di $E$. Trova $S(q, I)$, la nuova posizione e $K(I)$. Confronta con l'@ex:cano-polar per $\nu = 1$.
:::

::: exercise exr:hjac-falling {level=2}
Una massa unitaria si muove nel piano con $U = by$, $b > 0$. Trova un integrale completo con i parametri $P_1 = p_x$ ed $E$. Mostra con il teorema di Jacobi che l'orbita è una parabola se $P_1 \ne 0$.
:::

::: exercise exr:hjac-central {level=2}
1. Ricava la seconda equazione dell'@eq:hjac-central-motion da $r' = w_r/m$ e $\theta' = M/(mr^2)$.
2. Nell'@eq:hjac-kepler-s sia $\psi \in (-\frac\pi2, \frac\pi2)$ l'angolo dal nodo, quindi $\cos\vartheta = \sin\iota\sin\psi$. Dimostra che l'integrale in $\vartheta$ ha derivate $\psi$ rispetto a $M$ e $-(\varphi - h)$ rispetto a $M_3$.
:::

::: exercise exr:hjac-running {level=2}
Calcola $E$, $a$, $\Lambda$ e $\ell'$ per $m = k = 1$, $\mathbf{x} = (1, 0, 0)$ e $\mathbf{p} = (0, 1.2, 0)$. A quale istante $\ell = \pi/2$ per la prima volta? Il corpo si trova allora a un quarto di giro attorno al centro?
:::

::: exercise exr:hjac-compute {level=2 compute=true}
Esegui l'@alg:hjac-quadrature per l'orbita di esempio con $s_1 = \pi$ e $N = 1, 2, 4, 8$. Confronta $2t$ con il periodo e $2\theta$ con $2\pi$. Perché $t$ è esatto già per $N = 1$?
:::

::: exercise exr:hjac-lean {level=2 lean=true}
Dimostra in Lean che $S(x) = \int_0^xf(s)\,ds$ ha derivata $f(x)$ se $f$ è continua.

```lean
example (f : ℝ → ℝ) (hf : Continuous f) (x : ℝ) :
    HasDerivAt (fun u => ∫ s in (0 : ℝ)..u, f s) (f x) x := by
  sorry
```
:::

::: exercise exr:hjac-time {level=3}
Dimostra la @prop:hjac-time. Usa $(q, P, t)$ come coordinate, applica $d$ a $dS$ e caratterizza le soluzioni con la forma $\sum_i dq^i \wedge dp_i + dH \wedge dt$.
:::

::: exercise exr:hjac-jacobi {level=3}
Dimostra il @thm:hjac-jacobi. Per la parte 1 deriva l'@eq:hjac-jacobi rispetto a $t$, e l'@eq:hjac-time rispetto a $P_i$ e a $q^i$.
:::

::: exercise exr:hjac-principal-function {level=3}
Dimostra il @thm:hjac-principal-function.
:::

::: exercise exr:hjac-turning {level=3}
Dimostra il @lem:hjac-turning. Scrivi $g = (r - \rho)h$ con una funzione liscia $h$, e poni $s = \rho + y^2$.
:::

::: exercise exr:hjac-two-centers {level=3}
Dimostra la @prop:hjac-two-centers. Per le parti 1 e 2 usa $x + iy = c\cosh(\xi + i\eta)$. Per la parte 3 mostra prima che $\{F, H\} = 0$ nel caso 2 della @prop:hjac-separation, con $F = -(A_1 - HB_1)$.
:::

::: exercise exr:hjac-parabolic {level=3}
Una massa unitaria si muove nel piano con $U = -k/r + bx$. Separa l'equazione di Hamilton-Jacobi nelle coordinate dell'@eq:hjac-parabolic. Dimostra che $p_yM - kx/r - \frac12by^2$ è costante, con $M = xp_y - yp_x$.
:::

::: exercise exr:hjac-optics {level=4 source=hamilton1834}
Il metodo di Hamilton tratta tutti e due gli estremi di un raggio allo stesso modo [@hamilton1834], [@hamilton1835]. Sia $W(q_0, q, E)$ la funzione caratteristica di una massa $m$ in $\mathbb{R}^3$ come funzione di tutti e due gli estremi.

1. Dimostra che $dW = p\,dq - p_0\,dq_0 + t\,dE$, e scrivi le due equazioni alle derivate parziali per $W$.
2. In un mezzo con indice $\mathsf{n}(q)$ i raggi luminosi sono le curve stazionarie di $\int\mathsf{n}\,d\lvert q \rvert$ (il principio di Fermat). Per quale indice queste curve sono le orbite di energia $E$?
3. Sia $m = 1$, $U = by$, $\rho = \lvert q - q_0 \rvert$ e $s = 2E - b(y + y_0) > b\rho$. Dimostra che
$$ W = \frac{(s + b\rho)^{3/2} - (s - b\rho)^{3/2}}{3b} $$
soddisfa tutte e due le equazioni.
:::

::: exercise exr:hjac-ellipsoid {level=4 source=jacobi1866}
Sia $a_1 > a_2 > a_3 > 0$. Sull'ellissoide $\sum x_i^2/a_i = 1$ prendi un punto con tutte le $x_i \ne 0$.

1. Dimostra che $\sum x_i^2/(a_i - \mu) = 1$ ha le radici $0$, $\mu_1 \in (a_3, a_2)$ e $\mu_2 \in (a_2, a_1)$, e trova $x_i^2$ in termini di $\mu_1$, $\mu_2$.
2. Dimostra che $\mu_1$, $\mu_2$ sono coordinate ortogonali. Con $A(\mu) = -4\prod_i(a_i - \mu)/\mu$ dimostra che una massa unitaria libera sull'ellissoide ha
$$ H = \frac{A(\mu_1)p_1^2 - A(\mu_2)p_2^2}{2(\mu_2 - \mu_1)} . $$
3. Separa l'equazione di Hamilton-Jacobi e trova così le geodetiche per quadrature.
:::
