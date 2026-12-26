---
title: Soluzioni
source: content/N2-multivariable-calculus/03-curves/solutions.md
source_hash: "f92cd9a7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cur-parametrized
1. $\boldsymbol{\gamma}'(t) = e^t(\cos t - \sin t, \, \sin t + \cos t)$. Il quadrato della velocità scalare è $e^{2t}\big((\cos t - \sin t)^2 + (\sin t + \cos t)^2\big) = 2e^{2t}$, quindi la velocità scalare è $\sqrt{2}\,e^t > 0$ e la curva è regolare.
2. Per $t = \pi/2$ il punto è $(0, 1, \pi/2)$ e la velocità è $(-1, 0, 1)$. La retta tangente è $\{(0, 1, \pi/2) + u(-1, 0, 1) : u \in \mathbb{R}\}$.
:::

::: answer chk:cur-arc-length
1. Per la prima verifica della @sec:cur-parametrized la velocità scalare è $\sqrt{2}\,e^t$, quindi la lunghezza è $\int_0^1 \sqrt{2}\,e^t \, dt = \sqrt{2}(e - 1) \approx 2.43$.
2. Per il segmento $\mathbf{p} + t(\mathbf{q} - \mathbf{p})$ ogni lato di un poligono ha lunghezza $(t_i - t_{i-1})\lVert \mathbf{q} - \mathbf{p} \rVert$ e la somma è $\lVert \mathbf{q} - \mathbf{p} \rVert = L$ per ogni $P$. Per il quarto di circonferenza $(\cos t, \sin t)$, $0 \le t \le \pi/2$, la partizione $\{0, \pi/2\}$ dà $\sqrt{2} < \pi/2$.
:::

::: answer chk:cur-arc-parameter
1. La velocità scalare è $\sqrt{9\sin^2 t + 9\cos^2 t + 16} = 5$, quindi $s = 5t$ e $\boldsymbol{\beta}(s) = (3\cos(s/5), \, 3\sin(s/5), \, 4s/5)$.
2. Qui $\boldsymbol{\gamma} = \mathbf{c} \circ \varphi$ con $\varphi(t) = t^2$, una biiezione di $[0, \infty)$ di classe $C^1$. Ma $\varphi'(0) = 0$, quindi non è una riparametrizzazione nel senso della @def:reparametrization su $[0, \infty)$; lo è su $(0, \infty)$. La velocità $2t(-\sin t^2, \cos t^2)$ è $\mathbf{0}$ in $t = 0$, quindi $\boldsymbol{\gamma}$ non è regolare.
:::

::: answer chk:cur-curvature
1. Per $f = \ln$ si ha $f'(1) = 1$ e $f''(1) = -1$, quindi $\kappa = 1/2^{3/2} = 1/(2\sqrt{2})$ e $\rho = 2\sqrt{2}$. Il grafico si piega verso destra, verso il basso, quindi $\mathbf{N} = (1, -1)/\sqrt{2}$, e la circonferenza osculatrice ha centro $(1, 0) + 2\sqrt{2}\,(1, -1)/\sqrt{2} = (3, -2)$ e raggio $2\sqrt{2}$.
2. $\boldsymbol{\gamma}' = (-\sin t, \cos t, 1)$, $\boldsymbol{\gamma}'' = (-\cos t, -\sin t, 0)$ e $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (\sin t, -\cos t, 1)$, di norma $\sqrt{2}$. Quindi $\kappa = \sqrt{2}/(\sqrt{2})^3 = 1/2$, come nell'@ex:cur-helix-frenet con $r = c = 1$.
:::

::: answer chk:cur-frenet
1. Con $r = c = 1$ e $w = \sqrt{2}$ nell'@ex:cur-helix-frenet, in $t = 0$: $\mathbf{T} = (0, 1, 1)/\sqrt{2}$, $\mathbf{N} = (-1, 0, 0)$, $\mathbf{B} = (0, -1, 1)/\sqrt{2}$ e $\kappa = \tau = 1/2$.
2. Dalle equazioni di Frenet $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$, quindi $\tau\mathbf{B} = \mathbf{0}$ e $\tau = 0$. Per la @prop:cur-torsion-zero-planar la curva è piana.
:::

::: answer chk:cur-circle
1. L'arco è un quarto della circonferenza di raggio 3, quindi la sua lunghezza è $3 \cdot \pi/2 = 3\pi/2 \approx 4.71$.
2. $p_4 = 8\sin(\pi/4) = 4\sqrt{2} \approx 5.66$, minore di $2\pi \approx 6.28$.
:::

## Esercizi

::: solution exr:cur-lengths-practice
1. La velocità scalare è $\sqrt{4\sin^2 t + 4\cos^2 t + 1} = \sqrt{5}$, quindi la lunghezza è $4\pi\sqrt{5} \approx 28.1$.
2. La velocità è $(2t, 3t^2)$ e la velocità scalare è $\sqrt{4t^2 + 9t^4} = t\sqrt{4 + 9t^2}$ per $t \ge 0$. Con la sostituzione $u = 4 + 9t^2$,
$$ \int_0^1 t\sqrt{4 + 9t^2} \, dt = \Big[ \tfrac{1}{27}(4 + 9t^2)^{3/2} \Big]_0^1 = \frac{13\sqrt{13} - 8}{27} \approx 1.44 . $$
3. La velocità scalare di $(x, \cosh x)$ è $\sqrt{1 + \sinh^2 x} = \cosh x$, quindi la lunghezza è $\sinh 1 \approx 1.18$.
:::

::: solution exr:cur-velocity-practice
1. La velocità è $(1, 2t, 3t^2)$ e la velocità scalare è $\sqrt{1 + 4t^2 + 9t^4}$. La prima coordinata della velocità è 1, quindi la curva è regolare. Per $t = 1$ la retta tangente è $\{(1, 1, 1) + u(1, 2, 3) : u \in \mathbb{R}\}$.
2. La velocità è $(-3\cos^2 t \sin t, \, 3\sin^2 t\cos t) = 3\sin t\cos t \, (-\cos t, \sin t)$, quindi la velocità scalare è $3|\sin t\cos t| = \tfrac{3}{2}|\sin 2t|$. È nulla per $t = 0, \pi/2, \pi, 3\pi/2, 2\pi$, nei quattro punti $(\pm 1, 0)$ e $(0, \pm 1)$. Lì la curva non è regolare e la sua immagine ha delle cuspidi. La lunghezza è
$$ \int_0^{2\pi} \tfrac{3}{2}|\sin 2t| \, dt = 4\int_0^{\pi/2} \tfrac{3}{2}\sin 2t \, dt = 4 \cdot \tfrac{3}{2} = 6 . $$
:::

::: solution exr:cur-curvature-practice
1. Per $f = \exp$ si ha $f'(0) = f''(0) = 1$, quindi dall'@eq:cur-curvature-graph $\kappa = 1/2^{3/2} = \sqrt{2}/4 \approx 0.354$.
2. Con $a = 3$ e $b = 2$ nell'@ex:cur-curvature-examples, la curvatura è $a/b^2 = 3/4$ in $(3, 0)$ e $b/a^2 = 2/9$ in $(0, 2)$.
3. $\boldsymbol{\gamma}'(0) = (1, 0, 0)$ e $\boldsymbol{\gamma}''(0) = (0, 2, 0)$, con prodotto vettoriale $(0, 0, 2)$. Dall'@eq:cur-curvature-space, $\kappa = 2/1^3 = 2$.
:::

::: solution exr:cur-reparam-practice
La velocità è $e^t(\cos t - \sin t, \, \sin t + \cos t, \, 1)$ e il quadrato della velocità scalare è $e^{2t}(2 + 1)$, quindi questa è $\sqrt{3}\,e^t$. La funzione lunghezza d'arco è $s(t) = \int_0^t \sqrt{3}\,e^u \, du = \sqrt{3}(e^t - 1)$, con inversa $t = \ln(1 + s/\sqrt{3})$ per $s > -\sqrt{3}$. Poniamo $q = 1 + s/\sqrt{3}$. Allora
$$ \boldsymbol{\beta}(s) = \big( q\cos\ln q, \ q\sin\ln q, \ q \big) . $$
:::

::: solution exr:cur-regular-graph
Poiché $x'$ è continua e $x'(t_0) \ne 0$, esiste un intervallo aperto $J \ni t_0$ su cui $x'$ ha il segno di $x'(t_0)$. Per il teorema di Lagrange $x$ è strettamente monotona su $J$, quindi è una biiezione da $J$ a $x(J)$, che è un intervallo aperto per il teorema dei valori intermedi. Per il @thm:inverse-derivative l'inversa $x^{-1}$ è derivabile con derivata $1/x'(x^{-1}(u))$, che è continua. Quindi $g = y \circ x^{-1}$ è di classe $C^1$ su $x(J)$ per la regola della catena. Per $t \in J$ si ha $\boldsymbol{\gamma}(t) = (x(t), g(x(t)))$, quindi l'immagine su $J$ è il grafico di $g$.

Se $x'(t_0) = 0$, allora $y'(t_0) \ne 0$, poiché la curva è regolare. Lo stesso ragionamento con $x$ e $y$ scambiate mostra che vicino a $t_0$ l'immagine è un grafico $x = h(y)$ di una funzione di classe $C^1$.
:::

::: solution exr:cur-unit-speed-unique
Per la regola della catena, $1 = \lVert \boldsymbol{\beta}_2'(u) \rVert = |\varphi'(u)| \, \lVert \boldsymbol{\beta}_1'(\varphi(u)) \rVert = |\varphi'(u)|$. Quindi $\varphi'(u) = \pm 1$ per ogni $u$. La funzione $\varphi'$ è continua su un intervallo e assume solo i valori $1$ e $-1$, quindi per il teorema dei valori intermedi è costante. Se $\varphi' = 1$, allora $\varphi(u) - u$ ha derivata nulla ed è una costante $c$ per la @prop:zero-derivative-constant. Se $\varphi' = -1$, vale lo stesso per $\varphi(u) + u$.
:::

::: solution exr:cur-constant-curvature
1. L'applicazione $J$ è lineare con $J(J\mathbf{v}) = -\mathbf{v}$. Dall'@eq:cur-signed-curvature, $\mathbf{N}' = J\mathbf{T}' = J(kJ\mathbf{T}) = -k\mathbf{T}$. La funzione $k = x'y'' - y'x''$ è continua e $|k| = \kappa_0$, quindi $k$ assume solo i valori $\pm\kappa_0$. Per il teorema dei valori intermedi è costante.
2. Poiché $k$ è una costante diversa da 0, $\mathbf{c}' = \mathbf{T} + \mathbf{N}'/k = \mathbf{T} - \mathbf{T} = \mathbf{0}$, e $\mathbf{c}$ è costante per la @prop:zero-derivative-constant in ogni coordinata. Allora $\lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert = \lVert \mathbf{N}(s) \rVert / |k| = 1/\kappa_0$ per ogni $s$. Quindi la curva sta sulla circonferenza di centro $\mathbf{c}$ e raggio $1/\kappa_0$.
:::

::: solution exr:cur-graph-curvature
Per $f = \ln$, $f'(x) = 1/x$ e $f''(x) = -1/x^2$. Per l'@eq:cur-curvature-graph,
$$ \kappa(x) = \frac{1/x^2}{(1 + 1/x^2)^{3/2}} = \frac{x}{(1 + x^2)^{3/2}} . $$
La derivata è $\kappa'(x) = (1 + x^2)^{-5/2}\big((1 + x^2) - 3x^2\big) = (1 - 2x^2)(1 + x^2)^{-5/2}$. Essa è positiva per $x < 1/\sqrt{2}$ e negativa per $x > 1/\sqrt{2}$. Quindi la curvatura è massima nel punto $(1/\sqrt{2}, \, -\tfrac{1}{2}\ln 2)$, dove $\kappa = 2/(3\sqrt{3}) \approx 0.385$. Per $x \to 0$ e per $x \to \infty$ la curvatura tende a 0: vicino a 0 il grafico è quasi una retta verticale, mentre lontano dall'origine è quasi orizzontale.
:::

::: solution exr:cur-polar-length
1. La velocità è $(f'\cos\theta - f\sin\theta, \ f'\sin\theta + f\cos\theta)$. Elevando al quadrato e sommando, i termini misti $\mp 2ff'\sin\theta\cos\theta$ si cancellano e resta $f'^2(\cos^2\theta + \sin^2\theta) + f^2(\sin^2\theta + \cos^2\theta) = f^2 + f'^2$.
2. Per $f = 1 + \cos\theta$ si ha $f^2 + f'^2 = 1 + 2\cos\theta + \cos^2\theta + \sin^2\theta = 2 + 2\cos\theta = 4\cos^2(\theta/2)$. Quindi la velocità scalare è $2|\cos(\theta/2)|$ e la lunghezza è
$$ \int_0^{2\pi} 2\left|\cos\tfrac{\theta}{2}\right| d\theta = 4\int_0^{\pi} |\cos u| \, du = 8 . $$
:::

::: solution exr:cur-circle-lean
La derivata di una coppia è la coppia delle derivate, e Mathlib contiene le derivate del coseno e del seno:

```lean
example (t : ℝ) :
    HasDerivAt (fun t => (Real.cos t, Real.sin t)) (-Real.sin t, Real.cos t) t :=
  (Real.hasDerivAt_cos t).prod (Real.hasDerivAt_sin t)

example (t : ℝ) : (-Real.sin t) ^ 2 + Real.cos t ^ 2 = 1 := by
  rw [neg_sq]
  exact Real.sin_sq_add_cos_sq t
```

La prima dimostrazione segue la @def:cur-velocity: `HasDerivAt.prod` combina le derivate delle due coordinate. La seconda è la @prop:sin-sq-add-cos-sq dopo che `neg_sq` elimina il segno. Osserviamo che Mathlib dà a `ℝ × ℝ` la norma del massimo, quindi la norma della velocità lì è $\max(|\sin t|, |\cos t|)$ e non 1. Il piano euclideo di questo libro è `EuclideanSpace ℝ (Fin 2)`.
:::

::: hint exr:cur-lipschitz-rectifiable
1. In 0 usa $|f(t)/t| \le t$. Per $t > 0$, $f'(t) = 2t\sin(1/t) - \cos(1/t)$, e in $t = 1/(2k\pi)$ vale $-1$.
2. Per il teorema di Lagrange $|f(t) - f(u)| \le 3|t - u|$, quindi ogni lato di un poligono inscritto ha lunghezza al più $\sqrt{1 + 9}\,(t_i - t_{i-1})$.
3. Per $t\sin(1/t)$ la derivata $\sin(1/t) - \cos(1/t)/t$ non è limitata e non esiste alcuna limitazione $|f(t) - f(u)| \le M|t - u|$.
:::

::: hint exr:cur-planar-torsion
Deriva due volte $(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{n} = 0$ per ottenere $\mathbf{T} \cdot \mathbf{n} = 0$ e $\mathbf{N} \cdot \mathbf{n} = 0$. Allora $\mathbf{n}$ è ortogonale a $\mathbf{T}$ e $\mathbf{N}$, quindi $\mathbf{B} \cdot \mathbf{n} = \pm 1$. Questa è una funzione continua su un intervallo, quindi è costante, e $\mathbf{B}' = \mathbf{0}$.
:::

::: hint exr:cur-torsion-formula
Scrivi $\boldsymbol{\gamma}' = v\mathbf{T}$ e deriva con le equazioni di Frenet, dove $d/dt = v \, d/ds$: $\boldsymbol{\gamma}'' = v'\mathbf{T} + v^2\kappa\mathbf{N}$, e il termine in $\mathbf{B}$ di $\boldsymbol{\gamma}'''$ è $v^3\kappa\tau\mathbf{B}$. Per la cubica torta in 0, $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, 0, 2)$ e $\boldsymbol{\gamma}''' = (0, 0, 6)$, quindi $\tau = 12/4 = 3$.
:::

::: hint exr:cur-osculating-contact
Il teorema di Taylor in ogni coordinata dà $\boldsymbol{\beta}(s) = \boldsymbol{\beta}(0) + s\mathbf{T}(0) + \tfrac{1}{2}s^2\kappa(0)\mathbf{N}(0) + O(s^3)$. Quindi $\boldsymbol{\beta}(s) - \mathbf{c} = s\mathbf{T}(0) + (\tfrac{1}{2}s^2\kappa(0) - \rho)\mathbf{N}(0) + O(s^3)$; calcola il quadrato della sua norma. La distanza da un punto $\mathbf{x}$ a $C_\rho$ è $\big| \lVert \mathbf{x} - \mathbf{c} \rVert - \rho \big| = |g| / (\lVert \mathbf{x} - \mathbf{c} \rVert + \rho)$, e il denominatore è vicino a $2\rho$.
:::

::: hint exr:cur-polygon-error
1. Usa $\sin x = x - x^3/6 + O(x^5)$ con $x = \pi/n$.
2. Esegui l'@alg:arc-length per $\mathbf{c}(t) = (\cos t, \sin t)$ su $[0, 2\pi]$. Con $m$ passi uguali il poligono è quello regolare di $m$ lati e l'errore è $2\pi - p_m$.
3. Dalla tabella, $m^2$ volte l'errore è circa $15.3$, $15.9$, $15.9$ e $15.9$. La regola generale è che una corda di un arco di lunghezza $\Delta s$ è più corta di circa $\kappa^2(\Delta s)^3/24$, il che dà un errore di circa $\tfrac{h^2}{24}\int_a^b \kappa^2 v^3 \, dt$ per una curva di classe $C^3$.
:::

::: hint exr:cur-four-vertex
1. Con l'@ex:cur-curvature-examples, $\kappa' = 0$ esattamente dove la derivata di $a^2\sin^2 t + b^2\cos^2 t$, cioè $2(a^2 - b^2)\sin t\cos t$, è 0.
2. La funzione $k$ è periodica, quindi il primo integrale è 0. Integra per parti il secondo: $\int_0^L k'\boldsymbol{\beta} \, ds = -\int_0^L k\mathbf{T} \, ds = \int_0^L \mathbf{N}' \, ds = \mathbf{0}$, poiché $\mathbf{N}' = -k\mathbf{T}$ come nell'@exr:cur-constant-curvature.
3. La funzione continua $k$ ha un massimo e un minimo sulla curva chiusa, quindi esistono almeno due vertici. Se $k' = 0$ su un intero arco, ce ne sono infiniti. Altrimenti $k'$ cambia segno un numero pari di volte lungo la curva chiusa. Supponi che cambi segno in soli due punti. La retta passante per essi divide la curva convessa in due archi e su ciascun arco $k'$ ha un solo segno. Scegli $\mathbf{a}$ e $c$ in modo che $\mathbf{a} \cdot \boldsymbol{\beta}(s) + c$ abbia il segno di $k'(s)$ per ogni $s$. Allora l'integrale $\int_0^L k'(s)(\mathbf{a} \cdot \boldsymbol{\beta}(s) + c) \, ds$ è positivo, ma il punto 2 dice che è 0. Quindi $k'$ cambia segno almeno quattro volte. Mukhopadhyaya dimostrò il teorema nel 1909 [@mukhopadhyaya1909].
:::
