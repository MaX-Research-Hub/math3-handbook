---
title: Soluzioni
source: content/N2-multivariable-calculus/09-lagrange/solutions.md
source_hash: "2f391e6e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lag-curve
1. $f(\cos t, \sin t) = \cos t + \sin t = \sqrt2 \sin(t + \pi/4)$. Il valore massimo è $\sqrt2$, per $t = \pi/4$, nel punto $(1, 1)/\sqrt2$. Il valore minimo è $-\sqrt2$, per $t = 5\pi/4$, nel punto $-(1, 1)/\sqrt2$.
2. $\nabla f = (1, 1)$ e $\nabla g = (2, 0)$. Non sono sulla stessa retta. La direzione tangente in $(1, 0)$ è $(0, 1)$, e $\nabla f \cdot (0, 1) = 1 > 0$, quindi $f$ cresce quando ci si muove verso l'alto lungo la circonferenza in senso antiorario.
:::

::: answer chk:lag-theorem
1. L'ellisse è compatta e $\nabla g = (2x, 8y)$ si annulla solo nell'origine, che non vi appartiene. Le equazioni sono $1 = 2\lambda x$ e $2 = 8\lambda y$, quindi $x = 1/(2\lambda)$ e $y = 1/(4\lambda)$. Il vincolo dà $1/(4\lambda^2) + 1/(4\lambda^2) = 8$, quindi $\lambda = \pm\tfrac14$. Per $\lambda = \tfrac14$ il punto è $(2, 1)$ con $f = 4$; per $\lambda = -\tfrac14$ è $(-2, -1)$ con $f = -4$. Il valore massimo è 4 e quello minimo è $-4$.
2. Ora $1/(2\lambda^2) = c$, quindi $\lambda = 1/\sqrt{2c}$ nel massimo, il punto è $(\sqrt{2c}/2, \sqrt{2c}/4)$ e $M(c) = \sqrt{2c}$. Allora $M'(c) = 1/\sqrt{2c}$, che vale $\tfrac14$ per $c = 8$, il moltiplicatore del punto 1.
:::

::: answer chk:lag-several
1. Le equazioni sono $(1, 0, 0) = \lambda (2x, 2y, 2z) + \mu (0, 1, 1)$. Le ultime due danno $2\lambda y = 2\lambda z = -\mu$. Se $\lambda = 0$, la prima darebbe $1 = 0$, quindi $\lambda \ne 0$ e $y = z$. Il piano dà $y = z = \tfrac12$, e la sfera dà $x^2 = \tfrac12$. Il valore massimo di $x$ è $1/\sqrt2$, in $(1/\sqrt2, \tfrac12, \tfrac12)$, e quello minimo è $-1/\sqrt2$.
2. I gradienti $(2x, 2y, 2z)$ e $(0, 1, 1)$ sono dipendenti solo se $x = 0$ e $y = z$. Allora il piano dà $y = z = \tfrac12$, e $x^2 + y^2 + z^2 = \tfrac12 \ne 1$. Quindi nessun punto di questo tipo appartiene alla circonferenza.
:::

::: answer chk:lag-applications
1. Per la @prop:lag-am-gm con $n = 3$, si ha $xyz \le \big((x + y + z)/3\big)^3 = 8$, con uguaglianza in $(2, 2, 2)$. Quindi il valore massimo è 8.
2. La matrice è $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, con autovalori 3 e 1 e autovettori $(1, 1)$ e $(1, -1)$. Per la @prop:rayleigh-quotient-extremum il valore massimo è 3, in $\pm(1, 1)/\sqrt2$, e quello minimo è 1, in $\pm(1, -1)/\sqrt2$.
:::

::: answer chk:lag-inequality
1. All'interno, $\nabla(xy) = (y, x) = \mathbf{0}$ solo nell'origine, dove $f = 0$. È un punto di sella: $f > 0$ sulla retta $y = x$ e $f < 0$ sulla retta $y = -x$. Sul bordo, l'@ex:lag-circle dà il valore massimo 1 in $\pm(1, 1)$ e il valore minimo $-1$ in $\pm(1, -1)$. Questi sono i valori estremi sul disco.
2. In $(1, 1)$ le equazioni $(1, 1) = \lambda (2, 2)$ danno $\lambda = \tfrac12 \ge 0$, come richiede la @prop:lag-boundary-sign in un massimo. Nei punti di minimo $\lambda = -\tfrac12 \le 0$.
:::

## Esercizi

::: solution exr:lag-practice
1. Le equazioni sono $2xy = 2\lambda x$ e $x^2 = 2\lambda y$. Se $x = 0$, allora $y = \pm\sqrt3$ e $f = 0$. Se $x \ne 0$, allora $y = \lambda$ e $x^2 = 2y^2$, quindi $3y^2 = 3$ e $y = \pm 1$, $x = \pm\sqrt2$, $f = 2y$. Il valore massimo è 2, in $(\pm\sqrt2, 1)$, e quello minimo è $-2$, in $(\pm\sqrt2, -1)$.
2. Le equazioni dicono $(1, -2, 2) = 2\lambda (x, y, z)$, quindi il punto è un multiplo di $(1, -2, 2)$, la cui lunghezza è 3. I punti della sfera sono $\pm(1, -2, 2)$. Il valore massimo è $f(1, -2, 2) = 9$ e quello minimo è $-9$.
3. Come nell'@ex:lag-quartic: il valore massimo è $\sqrt2$, in $(\pm 2^{-1/4}, \pm 2^{-1/4})$, e quello minimo è 1, in $(\pm 1, 0)$ e $(0, \pm 1)$.
:::

::: solution exr:lag-ellipse-distance
Cerchiamo il minimo e il massimo di $f = x^2 + y^2$. L'insieme $x^2 + xy + y^2 = 3$ è chiuso, ed è limitato poiché $x^2 + xy + y^2 \ge \tfrac12 (x^2 + y^2)$. Il gradiente $(2x + y, x + 2y)$ si annulla solo nell'origine. Le equazioni $2x = \lambda (2x + y)$ e $2y = \lambda (x + 2y)$ danno, moltiplicando la prima per $y$ e la seconda per $x$ e sottraendo, $0 = \lambda (y^2 - x^2)$. Qui $\lambda \ne 0$, altrimenti $x = y = 0$. Quindi $y = x$ oppure $y = -x$. Se $y = x$, allora $3x^2 = 3$, i punti sono $\pm(1, 1)$ e la distanza è $\sqrt2$. Se $y = -x$, allora $x^2 = 3$, i punti sono $\pm(\sqrt3, -\sqrt3)$ e la distanza è $\sqrt6$. Quindi i punti più vicini sono $\pm(1, 1)$ e quelli più lontani sono $\pm(\sqrt3, -\sqrt3)$.
:::

::: solution exr:lag-can
L'area è $A = 2\pi r^2 + 2\pi r h$ e il vincolo è $\pi r^2 h = V$, con $r, h > 0$. Sul vincolo, $A \ge 2\pi r h = 2V/r$ e $A \ge 2\pi r^2$, quindi $A$ diventa grande quando $r$ è piccolo o grande. Fissiamo una lattina di area $A_0$. Le lattine con $A \le A_0$ hanno $r$ in un intervallo chiuso $[r_0, r_1]$ con $r_0 > 0$, e $h = V/(\pi r^2)$, quindi formano un insieme compatto, e $A$ vi ammette un valore minimo. Questo è il minimo fra tutte le lattine.

Le equazioni sono $4\pi r + 2\pi h = \lambda \cdot 2\pi r h$ e $2\pi r = \lambda \pi r^2$. La seconda dà $\lambda = 2/r$, e allora la prima dà $4\pi r + 2\pi h = 4\pi h$, quindi $h = 2r$.
:::

::: solution exr:lag-two-constraints-practice
La curva è chiusa e limitata, e i gradienti $(1, 1, 1)$ e $(0, 2y, 2z)$ sono indipendenti su di essa, poiché $y = z = 0$ non appartiene al cilindro. Le equazioni $(1, 2, 0) = \lambda (1, 1, 1) + \mu (0, 2y, 2z)$ danno $\lambda = 1$, $2\mu y = 1$ e $2\mu z = -1$. Quindi $z = -y$, e il cilindro dà $y = \pm\sqrt2$. Il piano dà $x = 1 - y - z = 1$. Il valore massimo è $1 + 2\sqrt2$, in $(1, \sqrt2, -\sqrt2)$, e quello minimo è $1 - 2\sqrt2$, in $(1, -\sqrt2, \sqrt2)$.
:::

::: solution exr:lag-weighted-am-gm
Fissiamo $s > 0$ e consideriamo $P(\mathbf{x}) = x_1^{w_1} \cdots x_n^{w_n}$ sull'insieme compatto $T$ dei punti con $x_i \ge 0$ e $w_1 x_1 + \dots + w_n x_n = s$. La funzione è continua su $T$, positiva in $(s, \dots, s)$ e nulla quando qualche $x_i = 0$. Quindi il suo valore massimo è raggiunto in un punto $\mathbf{a}$ con tutti gli $a_i > 0$. Lì $\partial_i P = w_i P / x_i$ e $\nabla g = (w_1, \dots, w_n)$, quindi $w_i P(\mathbf{a})/a_i = \lambda w_i$ e tutti gli $a_i$ sono uguali a $P(\mathbf{a})/\lambda$. Il vincolo dà $a_i = s$, e $P(\mathbf{a}) = s^{w_1 + \dots + w_n} = s$. Quindi $P \le s$ su $T$, con uguaglianza solo in $\mathbf{a}$. Prendiamo $s = w_1 x_1 + \dots + w_n x_n$.
:::

::: solution exr:lag-plane-distance
Minimizziamo $f(\mathbf{x}) = \lVert \mathbf{x} - \mathbf{p} \rVert^2$ sull'iperpiano. Un valore minimo esiste, come per la parabola nella @sec:lag-applications: ci si restringe all'insieme compatto dei punti dell'iperpiano contenuti in una palla chiusa centrata in $\mathbf{p}$ che lo intersechi. Il gradiente di $g = \mathbf{a} \cdot \mathbf{x}$ è $\mathbf{a} \ne \mathbf{0}$. L'equazione $2(\mathbf{x} - \mathbf{p}) = \lambda \mathbf{a}$ dice che $\mathbf{x} = \mathbf{p} + t\mathbf{a}$ con $t = \lambda/2$. Il vincolo dà $\mathbf{a} \cdot \mathbf{p} + t \lVert \mathbf{a} \rVert^2 = b$, quindi $t = (b - \mathbf{a} \cdot \mathbf{p}) / \lVert \mathbf{a} \rVert^2$. Questo è l'unico candidato, e la distanza è $|t| \lVert \mathbf{a} \rVert = |\mathbf{a} \cdot \mathbf{p} - b| / \lVert \mathbf{a} \rVert$. Per $\mathbf{p} = \mathbf{0}$ essa vale $|b| / \lVert \mathbf{a} \rVert$, come nella @prop:rn-distance-hyperplane.
:::

::: solution exr:lag-snell
1. Il pezzo sopra la retta ha lunghezza $a / \cos\theta_1$ e quello sotto ha lunghezza $b / \cos\theta_2$, quindi $T = a/(v_1 \cos\theta_1) + b/(v_2 \cos\theta_2)$, con $\theta_1, \theta_2$ in $(-\pi/2, \pi/2)$. Il cammino attraversa la retta in $x = a \tan\theta_1$ e termina in $x = a\tan\theta_1 + b\tan\theta_2$, quindi il vincolo è $a\tan\theta_1 + b\tan\theta_2 = d$.
2. Le equazioni sono
$$ \frac{a \sin\theta_1}{v_1 \cos^2\theta_1} = \frac{\lambda a}{\cos^2\theta_1} , \qquad \frac{b \sin\theta_2}{v_2 \cos^2\theta_2} = \frac{\lambda b}{\cos^2\theta_2} , $$
quindi $\sin\theta_1 / v_1 = \lambda = \sin\theta_2 / v_2$. Il gradiente del vincolo, $(a/\cos^2\theta_1, b/\cos^2\theta_2)$, non si annulla mai, e $T$ tende a infinito quando un angolo tende a $\pm\pi/2$, quindi esiste un tempo minimo che soddisfa queste equazioni.
:::

::: solution exr:lag-entropy
1. $\partial_i H = -\ln p_i - 1$ e $\nabla g = (1, \dots, 1)$. Quindi $-\ln p_i - 1 = \lambda$ per ogni $i$, tutti i $p_i$ sono uguali, e $p_i = 1/n$. Lì $H = -n \cdot \tfrac1n \ln \tfrac1n = \ln n$.
2. La funzione $t \ln t$ tende a 0 per $t \to 0^+$, quindi l'estensione di $H$ è continua sull'insieme compatto $T_n$ dei punti con $p_i \ge 0$ e $\sum p_i = 1$, e vi ammette un valore massimo. Per $n = 1$ l'insieme ha un solo punto e $H = 0 = \ln 1$. Sia $n \ge 2$. In un punto con $p_j = 0$, $H$ è l'entropia degli altri $n - 1$ numeri, quindi per induzione $H \le \ln(n - 1) < \ln n$. Poiché $H(1/n, \dots, 1/n) = \ln n$, il valore massimo è raggiunto in un punto con tutti i $p_i > 0$, dove vale il punto 1. Quindi il valore massimo è $\ln n$.
:::

::: solution exr:lag-multiplier-rate
1. Le equazioni $(1, 1) = 2\lambda (x, y)$ danno $x = y$, quindi $x = y = \sqrt{c/2}$ nel massimo, $M(c) = 2\sqrt{c/2} = \sqrt{2c}$, e $\lambda = 1/(2x) = 1/\sqrt{2c}$. Infatti $M'(c) = 1/\sqrt{2c}$.
2. Le equazioni $(y, x) = \lambda (1, 1)$ danno $x = y = c/2$, quindi $M(c) = c^2/4$ e $\lambda = c/2$. Infatti $M'(c) = c/2$. Il massimo esiste perché $xy$ è continua sul segmento chiuso $x, y \ge 0$, $x + y = c$, e vale 0 agli estremi.
:::

::: solution exr:lag-disc-practice
All'interno, $\nabla f = (2x, 1 - 2y) = \mathbf{0}$ solo in $(0, \tfrac12)$, con $f = \tfrac14$. La matrice hessiana è $\begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}$, quindi si tratta di un punto di sella. Sulla circonferenza, $2x = 2\lambda x$ e $1 - 2y = 2\lambda y$.

- Se $x = 0$, allora $y = \pm 1$. In $(0, 1)$, $f = 0$ e $\lambda = -\tfrac12$. In $(0, -1)$, $f = -2$ e $\lambda = -\tfrac32$.
- Se $\lambda = 1$, allora $1 - 2y = 2y$, quindi $y = \tfrac14$ e $x = \pm\sqrt{15}/4$, con $f = \tfrac{15}{16} - \tfrac{1}{16} + \tfrac14 = \tfrac98$.

Il valore massimo è $\tfrac98$, in $(\pm\sqrt{15}/4, \tfrac14)$, con $\lambda = 1 \ge 0$. Il valore minimo è $-2$, in $(0, -1)$, con $\lambda = -\tfrac32 \le 0$. Il punto $(0, 1)$ ha $\lambda < 0$, quindi può essere solo un candidato al minimo, e il suo valore 0 non è il minimo.
:::

::: solution exr:lag-second-eigenvalue
1. L'insieme è chiuso e limitato, quindi $\lambda_2$ esiste. I gradienti di $\mathbf{x} \cdot \mathbf{x}$ e $\mathbf{x} \cdot \mathbf{v}_1$ sono $2\mathbf{x}$ e $\mathbf{v}_1$. Sono linearmente dipendenti solo se $\mathbf{x}$ è un multiplo di $\mathbf{v}_1$, il che è impossibile per un versore ortogonale a $\mathbf{v}_1$.
2. Per il @thm:lagrange-several-constraints, $2A\mathbf{u} = 2\mu \mathbf{u} + \nu \mathbf{v}_1$. Per la @prop:rayleigh-quotient-extremum, $A\mathbf{v}_1 = \lambda_1 \mathbf{v}_1$, quindi $\mathbf{v}_1 \cdot A\mathbf{u} = A\mathbf{v}_1 \cdot \mathbf{u} = \lambda_1 \mathbf{v}_1 \cdot \mathbf{u} = 0$. Prendiamo il prodotto scalare dell'equazione con $\mathbf{v}_1$: $0 = 0 + \nu$. Dunque $A\mathbf{u} = \mu \mathbf{u}$ e $\mu = \mathbf{u} \cdot A\mathbf{u} = \lambda_2$.
3. $Q = 4x^2 + 2xy + 4y^2 + 2z^2$. Il valore massimo sulla sfera è $\lambda_1 = 5$, in $\mathbf{v}_1 = (1, 1, 0)/\sqrt2$. Sui vettori con $x + y = 0$, scriviamo $\mathbf{x} = (t, -t, s)$ con $2t^2 + s^2 = 1$. Allora $Q = 6t^2 + 2s^2 = 3(2t^2) + 2s^2 \le 3$, con uguaglianza quando $s = 0$. Dunque $\lambda_2 = 3$, in $\mathbf{u} = \pm(1, -1, 0)/\sqrt2$, e infatti $A\mathbf{u} = 3\mathbf{u}$.
:::

::: solution exr:lag-degenerate
1. Sulla curva, $(x - 1)^3 = y^2 \ge 0$, quindi $x \ge 1$ e $f \ge x^2 \ge 1$. L'uguaglianza vale solo in $(1, 0)$, che appartiene alla curva.
2. Le equazioni sono $2x = 3\lambda (x - 1)^2$ e $2y = -2\lambda y$. La seconda dà $y = 0$ oppure $\lambda = -1$. Se $y = 0$, la curva dà $x = 1$ e la prima equazione diventa $2 = 0$. Se $\lambda = -1$, la prima equazione è $3x^2 - 4x + 3 = 0$, che non ha radici reali poiché $16 - 36 < 0$.
3. In $(1, 0)$, $\nabla g = \mathbf{0}$, quindi $\mu = 0$ e $\lambda = 1$ funzionano. In generale: se $\nabla g(\mathbf{a}) = \mathbf{0}$, prendiamo $\mu = 0$ e $\lambda = 1$. Altrimenti, il @thm:lagrange-one-constraint fornisce $\lambda$ con $\nabla f = \lambda \nabla g$, e $\mu = 1$ funziona. Questa forma è dovuta a Fritz John (1948) ed è la forma in cui Mathlib enuncia il teorema.
:::

::: solution exr:lag-lean
Per prima cosa mostriamo che `ν ≠ 0`. Se `ν = 0`, allora `μ ≠ 0`, e l'equazione diventa `μ • g' = 0`, quindi `g' = 0`, il che è falso. Poi dividiamo per `ν`: da `ν • f' = -(μ • g')` si ricava `f' = -(μ / ν) • g'`. Questa dimostrazione è stata verificata con Mathlib:

```lean
import Mathlib.Analysis.Calculus.LagrangeMultipliers

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
    {f g : E → ℝ} {a : E} {f' g' : StrongDual ℝ E}
    (hext : IsLocalExtrOn f {x | g x = g a} a)
    (hg : HasStrictFDerivAt g g' a) (hf : HasStrictFDerivAt f f' a) (hg0 : g' ≠ 0) :
    ∃ c : ℝ, f' = c • g' := by
  obtain ⟨μ, ν, hne, h⟩ := hext.exists_multipliers_of_hasStrictFDerivAt_1d hg hf
  have hν : ν ≠ 0 := by
    rintro rfl
    have hμ : μ ≠ 0 := by
      intro hμ
      exact hne (by simp [hμ])
    rw [zero_smul, add_zero] at h
    exact hg0 ((smul_eq_zero.mp h).resolve_left hμ)
  refine ⟨-(μ / ν), ?_⟩
  have h2 : ν • f' = -(μ • g') := eq_neg_of_add_eq_zero_right h
  calc f' = ν⁻¹ • (ν • f') := by rw [smul_smul, inv_mul_cancel₀ hν, one_smul]
    _ = -(μ / ν) • g' := by
      rw [h2, smul_neg, smul_smul, div_eq_inv_mul]
      exact (neg_smul _ _).symm
```

Il numero `c = -(μ / ν)` è il moltiplicatore $\lambda$. In $\mathbb{R}^n$, l'applicazione lineare `f'` è $\mathbf{v} \mapsto \nabla f(\mathbf{a}) \cdot \mathbf{v}$, quindi `f' = c • g'` dice $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$.
:::

::: solution exr:lag-second-order
1. Sia $\varphi(t) = f(\boldsymbol{\gamma}(t))$. Applicando due volte la regola della catena si ottiene $\varphi''(0) = \mathbf{v} \cdot H_f(\mathbf{a}) \mathbf{v} + \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}''(0)$. Allo stesso modo, $g(\boldsymbol{\gamma}(t)) = c$ dà $0 = \mathbf{v} \cdot H_g(\mathbf{a}) \mathbf{v} + \nabla g(\mathbf{a}) \cdot \boldsymbol{\gamma}''(0)$. Sottraiamo $\lambda$ volte la seconda dalla prima. I termini con $\boldsymbol{\gamma}''(0)$ si cancellano, poiché $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$, e $H_f - \lambda H_g = H_L$.
2. $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{v} = \lambda \nabla g(\mathbf{a}) \cdot \mathbf{v} = 0$, poiché $\nabla g(\mathbf{a}) \cdot \mathbf{v}$ è la derivata di $g(\boldsymbol{\gamma}(t)) = c$. Quindi $\varphi'(0) = 0$ e $\varphi''(0) < 0$, e il criterio della derivata seconda di N1 dà un massimo locale stretto.
3. Qui $\lambda = \tfrac12$, $H_f = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, $H_g = 2I$, quindi $H_L = \begin{pmatrix} -1 & 1 \\ 1 & -1 \end{pmatrix}$. La velocità è $\mathbf{v} = (-1, 1)$, e $\mathbf{v} \cdot H_L \mathbf{v} = -4$. Direttamente, $f(\boldsymbol{\gamma}(t)) = 2\cos(\pi/4 + t)\sin(\pi/4 + t) = \sin(\pi/2 + 2t) = \cos 2t$, la cui derivata seconda in 0 è $-4$.
:::

::: solution exr:lag-isoperimetric-polygon
1. L'insieme degli angoli è compatto, quindi $A$ ha un valore massimo. Se qualche $\theta_j = 0$, allora un altro $\theta_k$ è positivo; spostando una piccola quantità $\varepsilon$ da $\theta_k$ a $\theta_j$ si cambia $2A$ con tasso $\cos 0 - \cos\theta_k > 0$, quindi $A$ cresce. Se qualche $\theta_j = \pi$, allora, poiché $n \ge 3$, un altro $\theta_k$ è minore di $\pi$, e lo si può supporre positivo grazie al primo caso. Spostare $\varepsilon$ da $\theta_j$ a $\theta_k$ cambia $2A$ con tasso $-\cos\pi + \cos\theta_k = 1 + \cos\theta_k > 0$. Quindi il valore massimo è raggiunto in un punto con tutti i $\theta_i$ in $(0, \pi)$, un insieme aperto, e il teorema di Lagrange dà $\tfrac12 \cos\theta_i = \lambda$ per ogni $i$. Il coseno è iniettivo su $(0, \pi)$, quindi tutti i $\theta_i$ sono uguali a $2\pi/n$.
2. Il centro e l'$i$-esimo lato formano un triangolo di altezza $r$ e base $2r\tan\alpha_i$, quindi la sua area è $r^2 \tan\alpha_i$ e il lato ha lunghezza $2r\tan\alpha_i$. Sommiamo su $i$. Allora $p^2 = 4r^2 (\sum \tan\alpha_i)^2$, quindi $p^2 / (4 \sum \tan\alpha_i) = r^2 \sum \tan\alpha_i = A$.
3. Sia $F_0 = n \tan(\pi/n)$, il valore negli angoli uguali. I punti dell'insieme dove $F \le F_0$ e tutti gli $\alpha_i \ge 0$ formano un insieme compatto: $F \le F_0$ mantiene ogni $\alpha_i$ al più $\arctan F_0 < \pi/2$. Quindi $F$ vi ammette un valore minimo. Se qualche $\alpha_j = 0$, un altro $\alpha_k$ è positivo, e spostare $\varepsilon$ da $\alpha_k$ ad $\alpha_j$ cambia $F$ con tasso $1 - 1/\cos^2\alpha_k < 0$; quindi il valore minimo è raggiunto in un punto con tutti gli $\alpha_i > 0$. Il teorema di Lagrange dà $1/\cos^2\alpha_i = \lambda$ per ogni $i$, e $1/\cos^2$ è iniettiva su $(0, \pi/2)$, quindi tutti gli $\alpha_i = \pi/n$ e $F \ge n\tan(\pi/n)$. Per il punto 2, $A \le p^2/(4n\tan(\pi/n))$, con uguaglianza solo quando tutti gli $\alpha_i$ sono uguali, cioè nel poligono regolare.
4. $\tan x > x$ per $0 < x < \pi/2$, poiché la derivata di $\tan x - x$ è $\tan^2 x > 0$. Con $x = \pi/n$ questo dà $n \tan(\pi/n) > \pi$, quindi $A < p^2/(4\pi)$, l'area del cerchio di perimetro $p$. Inoltre $n \tan(\pi/n) = \pi \cdot \tan x / x$ con $x = \pi/n \to 0$, che tende a $\pi$.
:::

::: hint exr:lag-second-eigenvalue
Per il punto 2, il teorema di Lagrange con due vincoli dà $2A\mathbf{u} = 2\mu\mathbf{u} + \nu\mathbf{v}_1$. Prendi il prodotto scalare con $\mathbf{v}_1$ per mostrare che $\nu = 0$.
:::

::: hint exr:lag-degenerate
Per il punto 2, la seconda equazione impone $y = 0$ oppure $\lambda = -1$; prova entrambi i casi. Per il punto 3, distingui i casi $\nabla g(\mathbf{a}) = \mathbf{0}$ e $\nabla g(\mathbf{a}) \ne \mathbf{0}$.
:::

::: hint exr:lag-lean
Ottieni `μ` e `ν` dal teorema di Mathlib con `obtain`. Dimostra che `ν ≠ 0` per assurdo con `smul_eq_zero`, e poi prendi `c = -(μ / ν)`.
:::

::: hint exr:lag-second-order
La regola della catena dà $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$. Deriva ancora una volta con la regola del prodotto; la derivata di $\nabla f(\boldsymbol{\gamma}(t))$ è $H_f(\boldsymbol{\gamma}(t)) \boldsymbol{\gamma}'(t)$.
:::

::: hint exr:lag-isoperimetric-polygon
Nei punti 1 e 3, allontana prima il punto estremo dal bordo dell'insieme degli angoli spostando un piccolo angolo da un lato a un altro e calcolando il tasso di variazione. All'interno, le equazioni di Lagrange dicono che $\cos\theta_i$, oppure $1/\cos^2\alpha_i$, è lo stesso per ogni $i$.
:::
