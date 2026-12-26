---
title: Esercizi
source: content/N2-multivariable-calculus/03-curves/exercises.md
source_hash: "ba1061ff"
translator: agent
reviewed_by: ""
---

::: exercise exr:cur-lengths-practice {level=1}
Trova la lunghezza di ciascuna curva.

1. L'elica $(2\cos t, 2\sin t, t)$ per $0 \le t \le 4\pi$.
2. La curva $(t^2, t^3)$ per $0 \le t \le 1$.
3. Il grafico di $y = \cosh x$ per $0 \le x \le 1$.
:::

::: exercise exr:cur-velocity-practice {level=1}
1. Trova la velocità e la velocità scalare della [cubica torta]{.idx} $(t, t^2, t^3)$, dimostra che è regolare e trova la sua retta tangente in $t = 1$.
2. L'[astroide]{.idx} è la curva $(\cos^3 t, \sin^3 t)$ per $0 \le t \le 2\pi$. Trova la sua velocità scalare, gli istanti in cui non è regolare e la sua lunghezza.
:::

::: exercise exr:cur-curvature-practice {level=1}
Trova la curvatura di:

1. il grafico di $y = e^x$ in $x = 0$;
2. l'ellisse $x^2/9 + y^2/4 = 1$ nei punti $(3, 0)$ e $(0, 2)$;
3. la cubica torta $(t, t^2, t^3)$ in $t = 0$.
:::

::: exercise exr:cur-reparam-practice {level=1}
Trova la funzione lunghezza d'arco della curva $(e^t\cos t, \, e^t\sin t, \, e^t)$ a partire da $t = 0$ e la sua parametrizzazione per lunghezza d'arco.
:::

::: exercise exr:cur-regular-graph {level=2}
Sia $\boldsymbol{\gamma} = (x, y)$ una curva piana regolare di classe $C^1$ su un intervallo aperto $I$, e sia $t_0 \in I$ con $x'(t_0) \ne 0$. Dimostra che esiste un intervallo aperto $J \ni t_0$ su cui $x$ è strettamente monotona. Dimostra che l'immagine di $\boldsymbol{\gamma}$ su $J$ è il grafico di una funzione $g$ di classe $C^1$ sull'intervallo $x(J)$. Che cosa succede quando $x'(t_0) = 0$?
:::

::: exercise exr:cur-unit-speed-unique {level=2}
Sia $\boldsymbol{\beta}_1$ una curva a velocità unitaria e sia $\boldsymbol{\beta}_2 = \boldsymbol{\beta}_1 \circ \varphi$ una sua riparametrizzazione che ha anch'essa velocità unitaria. Dimostra che $\varphi(u) = u + c$ per ogni $u$ oppure $\varphi(u) = -u + c$ per ogni $u$, con una costante $c$.
:::

::: exercise exr:cur-constant-curvature {level=2}
Sia $\boldsymbol{\beta}$ una curva piana a velocità unitaria di classe $C^2$ su un intervallo, con curvatura costante $\kappa_0 > 0$. Sia $k$ la sua curvatura orientata dell'@eq:cur-signed-curvature e sia $\mathbf{N} = J\mathbf{T}$.

1. Dimostra che $\mathbf{N}' = -k\mathbf{T}$ e che $k$ è costante.
2. Dimostra che $\mathbf{c} = \boldsymbol{\beta} + \mathbf{N}/k$ è costante e concludi che $\boldsymbol{\beta}$ sta su una circonferenza di raggio $1/\kappa_0$.
:::

::: exercise exr:cur-graph-curvature {level=2}
Trova la curvatura del grafico di $y = \ln x$ come funzione di $x > 0$. Trova il punto in cui è massima e i suoi limiti per $x \to 0$ e per $x \to \infty$.
:::

::: exercise exr:cur-polar-length {level=2}
Una curva in [forma polare]{.idx} è $\boldsymbol{\gamma}(\theta) = (f(\theta)\cos\theta, \, f(\theta)\sin\theta)$ per una funzione $f \ge 0$ di classe $C^1$.

1. Dimostra che la sua velocità scalare è $\sqrt{f(\theta)^2 + f'(\theta)^2}$.
2. Trova la lunghezza della [cardioide]{.idx} $f(\theta) = 1 + \cos\theta$, $0 \le \theta \le 2\pi$.
:::

::: exercise exr:cur-circle-lean {level=2 lean=true}
In Mathlib, `HasDerivAt f f' t` afferma che la funzione `f` di una variabile reale ha derivata `f'` in `t`, e il piano può essere il tipo prodotto `ℝ × ℝ`. Dimostra in Lean che la curva $t \mapsto (\cos t, \sin t)$ in `ℝ × ℝ` ha derivata $(-\sin t, \cos t)$ in ogni $t$. Poi dimostra che $(-\sin t)^2 + (\cos t)^2 = 1$, così che la velocità scalare euclidea è 1.
:::

::: lean exr:cur-circle-lean
:::

::: exercise exr:cur-lipschitz-rectifiable {level=3}
Sia $f(t) = t^2\sin(1/t)$ per $t > 0$ e $f(0) = 0$, e sia $\boldsymbol{\gamma}(t) = (t, f(t))$ su $[0, 1]$.

1. Dimostra che $f$ è derivabile su $[0, 1]$ con $|f'| \le 3$, ma che $f'$ non è continua in 0.
2. Dimostra che $\boldsymbol{\gamma}$ è rettificabile con $L(\boldsymbol{\gamma}) \le \sqrt{10}$.
3. Spiega perché lo stesso ragionamento non funziona per la curva dell'@ex:cur-non-rectifiable.
:::

::: exercise exr:cur-planar-torsion {level=3}
Sia $\boldsymbol{\beta}$ una curva a velocità unitaria in $\mathbb{R}^3$ di classe $C^3$ con $\kappa > 0$ che sta in un piano con un vettore normale unitario $\mathbf{n}$. Dimostra che $\mathbf{B} = \pm\mathbf{n}$ con un segno fisso lungo tutta la curva, e concludi che $\tau = 0$.
:::

::: exercise exr:cur-torsion-formula {level=3}
Sia $\boldsymbol{\gamma}$ una curva regolare in $\mathbb{R}^3$ di classe $C^3$ con $\kappa > 0$, e sia $v$ la sua velocità scalare. Dimostra che
$$ \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = v^3 \kappa \, \mathbf{B} \quad \text{e} \quad (\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}''' = v^6 \kappa^2 \tau , $$
e deduci l'@eq:cur-torsion-formula. Usala per trovare la torsione della cubica torta $(t, t^2, t^3)$ in $t = 0$.
:::

::: exercise exr:cur-osculating-contact {level=3}
Sia $\boldsymbol{\beta}$ una curva piana a velocità unitaria di classe $C^3$ con $\kappa(0) > 0$. Per $\rho > 0$ sia $C_\rho$ la circonferenza di raggio $\rho$ con centro $\mathbf{c} = \boldsymbol{\beta}(0) + \rho\mathbf{N}(0)$. Essa è tangente alla curva in $\boldsymbol{\beta}(0)$. Sia $g(s) = \lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert^2 - \rho^2$.

1. Dimostra che $g(s) = (1 - \rho\kappa(0)) s^2 + O(s^3)$ quando $s \to 0$.
2. Concludi che la distanza da $\boldsymbol{\beta}(s)$ a $C_\rho$ è dell'ordine di $s^3$ o più piccola per la circonferenza osculatrice $\rho = 1/\kappa(0)$, ed esattamente dell'ordine di $s^2$ per ogni altro $\rho$.
:::

::: exercise exr:cur-polygon-error {level=3 compute=true}
Sia $p_n = 2n\sin(\pi/n)$ il perimetro dell'$n$-agono regolare inscritto nella circonferenza unitaria.

1. Dimostra che $2\pi - p_n = \pi^3/(3n^2) + O(n^{-4})$.
2. Esegui l'@alg:arc-length per la circonferenza unitaria con $m = 8, 16, 32, 64$, e verifica che $m^2$ volte l'errore della lunghezza del poligono tende a $\pi^3/3 \approx 10.34$.
3. Fai lo stesso con la tabella per l'ellisse nella @sec:cur-arc-length. Anche lì $m^2$ volte l'errore è circa costante?
:::

::: exercise exr:cur-four-vertex {level=4 source=mukhopadhyaya1909}
Un [vertice]{.idx} di una curva piana di classe $C^3$ è un punto in cui la derivata della curvatura orientata è 0.

1. Dimostra che un'ellisse che non è una circonferenza ha esattamente quattro vertici, gli estremi dei suoi assi.
2. Sia $\boldsymbol{\beta}$ una curva piana chiusa a velocità unitaria e lunghezza $L$ con $k > 0$, la cui immagine delimita una regione convessa. Dimostra che $\int_0^L k'(s) \, ds = 0$ e $\int_0^L k'(s) \, \boldsymbol{\beta}(s) \, ds = \mathbf{0}$.
3. Dimostra il [teorema dei quattro vertici]{.idx}: una tale curva ha almeno quattro vertici.
:::
