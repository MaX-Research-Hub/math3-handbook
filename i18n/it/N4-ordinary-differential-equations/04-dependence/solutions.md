---
title: Soluzioni
source: content/N4-ordinary-differential-equations/04-dependence/solutions.md
source_hash: "04389401"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dep-gronwall
1. Il @thm:dep-gronwall con $\alpha = 2$ e $\beta = 3$ dà $u(t) \le 2e^{3t}$, quindi $u(1) \le 2e^3 \approx 40.2$.
2. L'ipotesi è $u(t) \le 0 + \int_0^t (u(s) + 1) \, ds$, quindi $C = 0$, $L = 1$ e $\varepsilon = 1$, e $u(t) \le e^t - 1$.
3. $u(t) = C e^{L(t - a)}$ soddisfa l'ipotesi con l'uguaglianza e coincide con la stima.
:::

::: answer chk:dep-continuous
1. Per l'@eq:dep-two-starts la distanza è al massimo $10^{-6} e^6 \approx 4.0 \cdot 10^{-4}$.
2. Per l'@eq:dep-continuous con condizioni iniziali uguali, al massimo $10^{-3}(e^2 - 1) \approx 6.4 \cdot 10^{-3}$.
3. Verso la fine dell'intervallo massimale, le soluzioni per punti vicini possono terminare prima, come per $x' = x^2$. Un intervallo compatto dà un tubo compatto, una costante di Lipschitz su di esso e un fattore finito $e^{L(t_1 - t_0)}$.
:::

::: answer chk:dep-variational
1. Qui $f'(x) = 2x$, quindi $X' = \frac{2}{1 - t} X$ con $X(0) = 1$. La soluzione è $X(t) = (1 - t)^{-2}$ su $(-\infty, 1)$.
2. $X(t) = e^{(t - t_0) A}$ con la matrice costante $A = D\mathbf{f}(\mathbf{x}^*)$.
3. La matrice $A(t)$ dipende solo dalla soluzione nota $\mathbf{x}$, e l'incognita $X$ entra solo attraverso il prodotto $A(t)X$.
:::

::: answer chk:dep-differentiable
1. $z = \partial_\mu e^{\mu t} = t e^{\mu t}$. Qui $D_x f = \mu$ e $D_\mu f = x = e^{\mu t}$, e $z' = e^{\mu t} + \mu t e^{\mu t} = \mu z + x$, con $z(0) = 0$.
2. No. La funzione $x^{1/3}$ non è derivabile in $0$ e non è nemmeno localmente lipschitziana lì. Per $0$ passano molte soluzioni, quindi non esiste un flusso vicino a $0$.
3. Il Passo 1 richiede un unico $\rho$ per tutti i $t \in [t_0, t_1]$ e per tutti i punti di una palla intorno a $\mathbf{x}(t)$, e il Passo 2 richiede $A_k \to A$ uniformemente in $t$. La continuità dà un $\rho$ per ogni $t$, non uno unico per tutti i $t$.
:::

::: answer chk:dep-liouville
1. $\operatorname{tr} A = -3$, quindi $\det e^{tA} = e^{-3t}$ per l'@eq:dep-det-exp.
2. La divergenza è $\partial y/\partial x + \partial(x - x^3 - y)/\partial y = -1$, quindi il flusso non conserva l'area. Per la @prop:dep-volume l'immagine del quadrato unitario a $t = 2$ ha area $e^{-2} \approx 0.135$.
3. Per l'@eq:dep-liouville è l'esponenziale di un numero reale.
:::

::: answer chk:dep-one-step
1. L'ordine è $2$. Per l'@eq:dep-global-error la maggiorazione cala del fattore $10^2 = 100$.
2. La maggiorazione @eq:dep-global-error con $p = 1$, $C = 2$ e $\Lambda = 2$ è $\frac{2h}{2}(e^2 - 1) = (e^2 - 1)h \approx 6.4h$.
3. Confronta i valori finali di esecuzioni con $n$, $2n$ e $4n$ passi. Se l'errore è circa $\mathbf{C}h^p$, le due differenze hanno rapporto $2^p$ e la soluzione esatta si elimina.
:::

::: answer chk:dep-step-control
1. Il metodo di Heun ha $p = 2$, quindi l'errore dei due passi è circa $3 \cdot 10^{-6}/(2^2 - 1) = 10^{-6}$.
2. Viene respinto, poiché $\mathrm{est} > \mathrm{tol}$. Il fattore è $0.9 \cdot 32^{-1/5} = 0.9/2 = 0.45$, quindi il risolutore prova il passo $0.45h$ dallo stesso punto.
3. I passi sono limitati dalla stabilità, non dall'accuratezza. Per la parte lineare $-50y$ un passo moltiplica un errore per $R(-50h)$, e $|R(-50h)| \le 1$ richiede $50h \le 3.3$, quindi $h \le 0.066$.
:::

::: answer chk:dep-sensitive
1. Con $x = y = \sqrt{72}$ e $z = 27$: $x' = 10 \cdot 0 = 0$, $y' = \sqrt{72}(28 - 27) - \sqrt{72} = 0$ e $z' = 72 - \tfrac83 \cdot 27 = 0$.
2. L'errore $10^{-6} e^{0.9t}$ raggiunge $0.1$ quando $t = \ln(10^5)/0.9 \approx 12.8$. Con $10^{-12}$ il tempo è $\ln(10^{11})/0.9 \approx 28.1$. Sei cifre in più danno solo circa $15$ unità di tempo in più.
3. No. Il flusso della rotazione è una rotazione del piano, quindi $\lVert \varphi_t(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert = \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert$ per ogni $t \ge 0$. Dato un $\delta > 0$ prendiamo $\varepsilon = \delta$: ogni $\boldsymbol{\eta}$ con $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \varepsilon$ resta a distanza minore di $\delta$ da $\varphi_t(\boldsymbol{\xi})$, quindi nessun $\delta$ ha la proprietà della @def:dep-sensitive.
:::

## Esercizi

::: solution exr:dep-gronwall-2u
Il @thm:dep-gronwall con $\alpha = 1$ e $\beta = 2$ dà $u(t) \le e^{2t}$. La funzione $u = e^{2t}$ dà l'uguaglianza, poiché $1 + \int_0^t 2e^{2s} \, ds = e^{2t}$. La funzione $u = 0$ soddisfa l'ipotesi, poiché $0 \le 1$. Il teorema dà solo una maggiorazione.
:::

::: solution exr:dep-variational-square
Lungo $x(t) = \xi/(1 - t\xi)$ l'equazione variazionale è $X' = 2x(t) X = \frac{2\xi}{1 - t\xi} X$, $X(0) = 1$. Poiché $\int_0^t \frac{2\xi}{1 - s\xi} \, ds = -2\log(1 - t\xi)$, si ha $X(t) = (1 - t\xi)^{-2}$. Direttamente, $\partial_\xi \frac{\xi}{1 - t\xi} = \frac{(1 - t\xi) + t\xi}{(1 - t\xi)^2} = (1 - t\xi)^{-2}$, la stessa funzione, sull'intervallo dove la soluzione esiste.
:::

::: solution exr:dep-divergence
1. $\operatorname{div} = \partial y/\partial x + \partial(-x^3)/\partial y = 0$. Il flusso conserva l'area, come per ogni equazione $x'' = g(x)$.
2. $\operatorname{div} = (1 - y) + (-1 + x) = x - y$. Non è $0$, quindi il flusso non conserva l'area: vicino a punti con $x > y$ le aree crescono e vicino a punti con $x < y$ si riducono.
3. $\operatorname{div} = -1 - 2 = -3$. Le aree si riducono del fattore $e^{-3t}$.
:::

::: solution exr:dep-linear-lambda
La soluzione è $(\xi e^{-t}, \eta e^{\lambda t})$, con derivata $\begin{bmatrix} e^{-t} & 0 \\ 0 & e^{\lambda t} \end{bmatrix}$ rispetto a $(\xi, \eta)$, e derivata $\mathbf{z} = (0, t\eta e^{\lambda t})$ rispetto a $\lambda$. Nell'@eq:dep-parameter-variational, $D_{\mathbf{x}} \mathbf{f} = \begin{bmatrix} -1 & 0 \\ 0 & \lambda \end{bmatrix}$ e $D_\lambda \mathbf{f} = (0, y)$. Quindi $z_1' = -z_1$, $z_1(0) = 0$ dà $z_1 = 0$, e $z_2' = \lambda z_2 + \eta e^{\lambda t}$, $z_2(0) = 0$, si risolve con $z_2 = t\eta e^{\lambda t}$, poiché $z_2' = \eta e^{\lambda t} + \lambda t \eta e^{\lambda t}$.
:::

::: solution exr:dep-initial-time
Per ogni $s$ vicino a $0$, la soluzione per $(t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi}))$ è la stessa soluzione, per unicità:
$$ \mathbf{x}\big(t; t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})\big) = \mathbf{x}(t; t_0, \boldsymbol{\xi}) . $$
Il membro di destra non dipende da $s$. Quello sinistro è di classe $C^1$ in $s$, per il @thm:dep-differentiable applicato al sistema autonomo con $\tau' = 1$. Deriviamo in $s = 0$ con la regola della catena:
$$ \frac{\partial \mathbf{x}}{\partial t_0}(t; t_0, \boldsymbol{\xi}) + X(t) \, \mathbf{f}(t_0, \boldsymbol{\xi}) = \mathbf{0} , $$
poiché la derivata di $\mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})$ in $s$ in $0$ è $\mathbf{f}(t_0, \boldsymbol{\xi})$, e la derivata rispetto alla condizione iniziale è $X(t)$. Per $x' = tx$ la soluzione è $\xi e^{(t^2 - t_0^2)/2}$. La sua derivata in $t_0$ è $-t_0 \xi e^{(t^2 - t_0^2)/2}$, e $X(t) = e^{(t^2 - t_0^2)/2}$, $f(t_0, \xi) = t_0 \xi$, come dice la formula.
:::

::: solution exr:dep-volume-rate
Sia $v(t) = \operatorname{vol} \varphi_t(D)$. Per la proprietà di gruppo $\varphi_{t + s}(D) = \varphi_s(\varphi_t(D))$ quando entrambi i membri sono definiti, quindi per la @prop:dep-volume applicata all'insieme compatto $\varphi_t(D)$,
$$ v(t + s) = \int_{\varphi_t(D)} \exp\Big( \int_0^s \operatorname{div} \mathbf{f}(\varphi_r(\boldsymbol{\eta})) \, dr \Big) \, d\boldsymbol{\eta} . $$
Per $|s|$ piccolo l'integrando è $1 + s \operatorname{div} \mathbf{f}(\boldsymbol{\eta}) + R(s, \boldsymbol{\eta})$ con $|R(s, \boldsymbol{\eta})| \le \epsilon(s) |s|$, dove $\epsilon(s) \to 0$ uniformemente sull'insieme compatto $\varphi_t(D)$, per la continuità uniforme di $\operatorname{div} \mathbf{f}$ e del flusso. Quindi $\big(v(t + s) - v(t)\big)/s \to \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$.
:::

::: solution exr:dep-rk4-lipschitz
Sia $d = \lVert \mathbf{u} - \mathbf{v} \rVert$, e siano $\mathbf{s}_i$ e $\tilde{\mathbf{s}}_i$ le pendenze da $\mathbf{u}$ e $\mathbf{v}$. Allora $\lVert \mathbf{s}_1 - \tilde{\mathbf{s}}_1 \rVert \le Ld$, e
$$ \lVert \mathbf{s}_2 - \tilde{\mathbf{s}}_2 \rVert \le L\big(d + \tfrac12 h Ld\big) , \quad \lVert \mathbf{s}_3 - \tilde{\mathbf{s}}_3 \rVert \le Ld\big(1 + \tfrac12 hL + \tfrac14 h^2L^2\big) , \quad \lVert \mathbf{s}_4 - \tilde{\mathbf{s}}_4 \rVert \le Ld\big(1 + hL + \tfrac12 h^2L^2 + \tfrac14 h^3L^3\big) . $$
La somma pesata $\tfrac16(1 \cdot \mathbf{s}_1 + 2\mathbf{s}_2 + 2\mathbf{s}_3 + \mathbf{s}_4)$ dà
$$ \tfrac16 Ld \big( 6 + 3hL + h^2L^2 + \tfrac14 h^3L^3 \big) = Ld \big( 1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3 \big) . $$
:::

::: solution exr:dep-euler-local
La soluzione esatta è $e^t$, quindi $\tau(t, h) = e^{t + h} - e^t - he^t = e^t(e^h - 1 - h)$, che è circa $\tfrac12 e^t h^2$. Il metodo dà $y_k = (1 + h)^k$, e a $t = 1$, $k = N = 1/h$, quindi l'errore è $e - (1 + h)^{1/h}$. Poiché $\tfrac1h \log(1 + h) = 1 - \tfrac12 h + O(h^2)$, si ha $(1 + h)^{1/h} = e \cdot e^{-h/2 + O(h^2)} = e - \tfrac12 eh + O(h^2)$. Per $h = 0.01$ l'errore è $0.01347$ e $\tfrac12 eh = 0.01359$. Il @thm:dep-global-error con $\Lambda = 1$ e $C = \tfrac12 e^{1 + h}$ dà circa $\tfrac12 e(e - 1) h \approx 2.3h$, che è maggiore del vero $1.36h$ per un fattore inferiore a $2$.
:::

::: solution exr:dep-heun-global
$\Phi(t, y, h) = \tfrac12\big(-y - (y - hy)\big) = -y(1 - \tfrac12 h)$, quindi $\Lambda = 1 - \tfrac12 h \le 1$, e possiamo prendere $\Lambda = 1$. La soluzione esatta è $e^{-t}$, e $\tau(t, h) = e^{-t}\big(e^{-h} - 1 + h - \tfrac12 h^2\big)$. Per il teorema di Taylor $|e^{-h} - 1 + h - \tfrac12 h^2| \le \tfrac16 h^3$, quindi $|\tau| \le \tfrac16 h^3$, con $p = 2$ e $C = \tfrac16$. La maggiorazione a $t = 1$ è $\tfrac{h^2}{6}(e - 1) \approx 2.9 \cdot 10^{-3}$ per $h = 0.1$. Il metodo dà $y_{10} = 0.905^{10} = 0.368541$, e $e^{-1} = 0.367879$, quindi l'errore vero è $6.6 \cdot 10^{-4}$, circa un quarto della maggiorazione.
:::

::: solution exr:dep-damped
Il sistema $x' = v$, $v' = -kx - cv$ ha matrice $\begin{bmatrix} 0 & 1 \\ -k & -c \end{bmatrix}$ con traccia $-c$. Per l'@eq:dep-det-exp, $\det D\varphi_t = e^{-ct}$. Il disco ha area $e^{-0.5 \cdot 4} = e^{-2} \approx 0.135$ a $t = 4$, per ogni $k$. La rigidità $k$ cambia la forma dell'immagine ma non la sua area.
:::

::: solution exr:dep-second-variation
Per il @cor:dep-ck, $x$ è di classe $C^2$ in $(t, \xi)$, e le derivate parziali miste commutano. Deriviamo $X' = f'(x) X$ in $\xi$: $Y' = f''(x) X \cdot X + f'(x) Y$. Il valore iniziale $X(0; \xi) = 1$ non dipende da $\xi$, quindi $Y(0) = 0$. Per $f(x) = x^2$, $Y = \partial_\xi (1 - t\xi)^{-2} = 2t(1 - t\xi)^{-3}$. La sua derivata in $t$ è $\frac{2 + 4t\xi}{(1 - t\xi)^4}$, e $2xY + 2X^2 = \frac{4t\xi}{(1 - t\xi)^4} + \frac{2}{(1 - t\xi)^4}$, la stessa cosa.
:::

::: solution exr:dep-order-compute
Il test `TestOrderRoot` del pacchetto `rk` esegue entrambi i calcoli. Per il pendolo, $n = 50, 100, 200, 400$ danno gli ordini misurati $3.873$, $3.944$, $3.973$ e $3.987$, che tendono a $4$. Per $y' = \sqrt{t}$ ogni $n$ dà $1.500$. Il campo non è derivabile in $t = 0$, quindi la condizione di ordine della @def:dep-order non è soddisfatta. Al primo passo l'incremento esatto è $\tfrac23 h^{3/2}$, e il metodo dà $\tfrac16 h \big(0 + 4\sqrt{h/2} + \sqrt{h}\big) \approx 0.638\, h^{3/2}$. Quindi il primo passo da solo produce un errore di circa $0.029\, h^{3/2}$, e l'errore globale è dell'ordine $h^{3/2}$.
:::

::: solution exr:dep-lean
Il primo enunciato è la maggiorazione di Mathlib con $\delta = 1$, $K = 2$ e $\varepsilon = 0$; `gronwallBound_ε0` valuta la maggiorazione in $e^{2x}$. Il secondo applica `discrete_gronwall` con le successioni costanti $c_k = h$ e $b_k = C$. Il file è stato verificato rispetto a Mathlib.

```lean
open Set Real
theorem dep_gronwall (f f' : ℝ → ℝ) (b : ℝ)
    (hf : ContinuousOn f (Icc 0 b))
    (hf' : ∀ x ∈ Ico 0 b, HasDerivWithinAt f (f' x) (Ici x) x)
    (h0 : ‖f 0‖ ≤ 1) (hb : ∀ x ∈ Ico 0 b, ‖f' x‖ ≤ 2 * ‖f x‖) :
    ∀ x ∈ Icc 0 b, ‖f x‖ ≤ exp (2 * x) := by
  intro x hx
  have h := norm_le_gronwallBound_of_norm_deriv_right_le (δ := 1) (K := 2) (ε := 0)
    hf hf' h0 (fun y hy => by simpa using hb y hy) x hx
  simpa [gronwallBound_ε0] using h

theorem dep_discrete (u : ℕ → ℝ) (h C : ℝ) (hh : 0 ≤ h) (hC : 0 ≤ C) (u0 : u 0 = 0)
    (hu : ∀ n, u (n + 1) ≤ (1 + h) * u n + C) (n : ℕ) :
    u n ≤ n * C * exp (n * h) := by
  have := discrete_gronwall (u := u) (c := fun _ => h) (b := fun _ => C) (n₀ := 0)
    (by simp [u0]) (fun k _ => hu k) (fun _ _ => hh) (fun _ _ => hC) (Nat.zero_le n)
  simpa [u0, Finset.sum_const, Nat.card_Ico, nsmul_eq_mul] using this
```
:::

::: solution exr:dep-gronwall-zero
Il @thm:dep-gronwall con $\alpha = 0$ dà $u \le 0$, quindi $u = 0$. Per l'unicità, siano $\mathbf{x}$ e $\mathbf{y}$ soluzioni dello stesso problema su $[t_0, t_1]$. I loro grafici formano un sottoinsieme compatto di $U$, e il @lem:exu-compact-lipschitz dà una costante $L$ su di esso. Le equazioni integrali danno $\lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \int_{t_0}^t L \lVert \mathbf{x}(s) - \mathbf{y}(s) \rVert \, ds$, quindi $\mathbf{x} = \mathbf{y}$ su $[t_0, t_1]$. L'intervallo a sinistra è lo stesso con il tempo invertito.
:::

::: solution exr:dep-abel
Il sistema per $(y, y')$ ha matrice $A(t) = \begin{bmatrix} 0 & 1 \\ -q & -p \end{bmatrix}$, con $\operatorname{tr} A = -p$. La matrice $X = \begin{bmatrix} y_1 & y_2 \\ y_1' & y_2' \end{bmatrix}$ risolve $X' = AX$, e $\det X = w$. Il @lem:dep-det dà $w(t) = w(t_0) \exp\big(-\int_{t_0}^t p\big)$. L'esponenziale non è mai $0$, quindi $w$ si annulla in un punto esattamente quando $w(t_0) = 0$, e allora in ogni punto.
:::

::: solution exr:dep-variable-steps
Come nella dimostrazione del @thm:dep-global-error, $e_{k+1} \le (1 + h_k \Lambda) e_k + C h_k^{p+1} \le (1 + h_k\Lambda) e_k + C h^p h_k$. Affermiamo che $e_k \le (Ch^p/\Lambda)(e^{\Lambda(t_k - t_0)} - 1)$. Ciò vale per $k = 0$. Se vale per $k$, allora
$$ e_{k+1} \le \frac{Ch^p}{\Lambda} \Big( (1 + h_k\Lambda)\big(e^{\Lambda(t_k - t_0)} - 1\big) + h_k \Lambda \Big) = \frac{Ch^p}{\Lambda} \Big( (1 + h_k\Lambda) e^{\Lambda(t_k - t_0)} - 1 \Big) , $$
e la disuguaglianza $1 + h_k \Lambda \le e^{h_k \Lambda}$ dà l'affermazione per $k + 1$. Un risolutore adattativo sceglie passi variabili e la maggiorazione dipende solo dal passo più grande.
:::

::: solution exr:dep-gronwall-paper
Per $M > 0$, il @cor:dep-gronwall-affine con $C = 0$, $L = M$ e $\varepsilon = A$ dà
$$ z(x) \le \frac{A}{M}\big(e^{M(x - x_0)} - 1\big) . $$
Poiché $e^{s} - 1 = \int_0^s e^r \, dr \le s e^s$ per $s \ge 0$, il secondo membro è al massimo $A (x - x_0) e^{M(x - x_0)} \le A h e^{Mh}$, che è il lemma. Per $M = 0$ l'ipotesi dà direttamente $z(x) \le A(x - x_0) \le Ah$. La maggiorazione del corollario è migliore, per il fattore $(1 - e^{-Mh})/(Mh) < 1$ in $x = x_0 + h$.

Per un parametro, sia $\mathbf{q} = (\mathbf{x}(t; \mu + \Delta\mu) - \mathbf{x}(t; \mu))/\Delta\mu$, e sia $\mathbf{z}$ la soluzione dell'@eq:dep-parameter-variational. Le loro equazioni integrali differiscono di un termine piccolo quando $\Delta\mu$ è piccolo, come nel Passo 1 della dimostrazione del @thm:dep-differentiable. Quindi $z = \lVert \mathbf{q} - \mathbf{z} \rVert$ soddisfa l'ipotesi del lemma con un $A$ piccolo, e il lemma la rende piccola su tutto l'intervallo. Quindi la derivata rispetto al parametro esiste e risolve l'equazione variazionale.
:::

::: solution exr:dep-order-three
Con $b = (\tfrac14, 0, \tfrac34)$ e $c = (0, \tfrac13, \tfrac23)$: $\sum b_i = 1$, $\sum b_i c_i = \tfrac34 \cdot \tfrac23 = \tfrac12$, $\sum b_i c_i^2 = \tfrac34 \cdot \tfrac49 = \tfrac13$, e $\sum b_i a_{ij} c_j = b_3 a_{32} c_2 = \tfrac34 \cdot \tfrac23 \cdot \tfrac13 = \tfrac16$. Queste sono le quattro condizioni per l'ordine $3$. Ma $\sum b_i c_i^3 = \tfrac34 \cdot \tfrac8{27} = \tfrac29 \ne \tfrac14$, quindi una condizione per l'ordine $4$ non è soddisfatta, e per [@hairer1993, Sezione II.2] l'ordine è esattamente $3$.

Per $y' = \lambda y$ e $z = h\lambda$ le pendenze sono $\lambda y$, $\lambda y(1 + \tfrac13 z)$ e $\lambda y\big(1 + \tfrac23 z + \tfrac29 z^2\big)$. Quindi $R(z) = 1 + \tfrac14 z + \tfrac34 z\big(1 + \tfrac23 z + \tfrac29 z^2\big) = 1 + z + \tfrac12 z^2 + \tfrac16 z^3$, il polinomio di Taylor di $e^z$ di grado $3$.
:::
