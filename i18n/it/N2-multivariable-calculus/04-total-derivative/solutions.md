---
title: Soluzioni
source: content/N2-multivariable-calculus/04-total-derivative/solutions.md
source_hash: "153b956c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tot-partial
$f_x = e^x \cos y$ e $f_y = -e^x \sin y$. Per la derivata direzionale poni $\varphi(t) = f(t\cos\theta, t\sin\theta) = e^{t\cos\theta} \cos(t\sin\theta)$. Allora $\varphi'(t) = \cos\theta \, e^{t\cos\theta} \cos(t\sin\theta) - \sin\theta \, e^{t\cos\theta} \sin(t\sin\theta)$, quindi $D_{\mathbf{u}} f(0, 0) = \varphi'(0) = \cos\theta$.
:::

::: answer chk:tot-not-enough
Per $\mathbf{u} = (1, -1)$ si ottiene $u_1^2/u_2 = -1$, mentre per $\mathbf{u} = (2, 1)$ si ottiene $4/1 = 4$. Sulla retta $y = 0$ la funzione $g$ vale 0 in ogni punto, quindi la sua restrizione a tale retta è costante e continua. La funzione $g$ su $\mathbb{R}^2$ non è comunque continua nell'origine.
:::

::: answer chk:tot-derivative
$f(1 + h, 2 + k) - f(1, 2) = 2h + 4k + h^2 + k^2$. Con $T(h, k) = 2h + 4k$ l'errore è $h^2 + k^2 = \lVert (h, k) \rVert^2$ e, diviso per $\lVert (h, k) \rVert$, tende a 0. Quindi $Df(1, 2)(h, k) = 2h + 4k$. La funzione $g$ non è continua nell'origine, quindi per la @prop:differentiable-continuous-rn non è differenziabile lì.
:::

::: answer chk:tot-jacobian
Le righe sono le derivate parziali di $x + y$, $xy$ ed $e^x$: $(1 \;\; 1)$, $(y \;\; x)$ ed $(e^x \;\; 0)$. In $(0, 1)$ la matrice è
$$ \begin{pmatrix} 1 & 1 \\ 1 & 0 \\ 1 & 0 \end{pmatrix} . $$
:::

::: answer chk:tot-c1
$f_x = 2xy\cos(x^2 y) + e^{x - y}$ e $f_y = x^2 \cos(x^2 y) - e^{x - y}$. Entrambe sono continue su $\mathbb{R}^2$, quindi $f$ è di classe $C^1$ e differenziabile in ogni punto per il @thm:c1-implies-differentiable. Nell'origine $f_x = 1$ e $f_y = -1$, quindi $Df(0, 0)(h, k) = h - k$.
:::

::: answer chk:tot-gradient
$\nabla f = (2x, 4y)$, che vale $(2, 2)$ in $(1, 0.5)$. La direzione di massima crescita è $(1, 1)/\sqrt{2}$ e il tasso massimo è $\lVert (2, 2) \rVert = 2\sqrt{2}$. Poiché $f(1, 0.5) = 1.5$, il piano tangente è $z = 1.5 + 2(x - 1) + 2(y - 0.5)$, ovvero $z = 2x + 2y - 1.5$.
:::

## Esercizi

::: solution exr:tot-partial-practice
1. $f_x = 3x^2 y^2 - 4y$ e $f_y = 2x^3 y - 4x + 5y^4$.
2. Per la regola della catena di N1, $f_x = \dfrac{1}{1 + y^2/x^2} \cdot \Big(-\dfrac{y}{x^2}\Big) = -\dfrac{y}{x^2 + y^2}$ e $f_y = \dfrac{1}{1 + y^2/x^2} \cdot \dfrac{1}{x} = \dfrac{x}{x^2 + y^2}$.
3. $\partial_1 f = 2xz \, e^{x^2 + y^2}$, $\partial_2 f = 2yz \, e^{x^2 + y^2}$ e $\partial_3 f = e^{x^2 + y^2}$.
4. $f(\mathbf{x}) = c_1 x_1 + \dots + c_n x_n$, quindi $\partial_i f = c_i$ in ogni punto.
:::

::: solution exr:tot-gradient-practice
1. $f_x = 2xy + 1/(x + y)$ e $f_y = x^2 + 1/(x + y)$, quindi $\nabla f(1, 1) = (5/2, \, 3/2)$.
2. $\nabla f = (y + z, \, x + z, \, x + y) = (5, 4, 3)$ in $(1, 2, 3)$. La funzione è un polinomio, quindi è differenziabile, e la @prop:directional-from-gradient si applica con il versore $\mathbf{u} = (1, 1, 1)/\sqrt{3}$. Il tasso è $(5 + 4 + 3)/\sqrt{3} = 4\sqrt{3}$.
3. $\nabla f = (3x^2 - 3, \, 2y)$, che è $\mathbf{0}$ esattamente in $(1, 0)$ e $(-1, 0)$.
:::

::: solution exr:tot-tangent-plane-practice
1. $f(2, 1) = 3$, $f_x = 2x = 4$ e $f_y = -2y = -2$. Il piano è $z = 3 + 4(x - 2) - 2(y - 1)$.
2. $f(0, \pi/2) = 1$, $f_x = e^x \sin y = 1$ e $f_y = e^x \cos y = 0$. Il piano è $z = 1 + x$.
3. $f_x = y$ e $f_y = x$, quindi il piano è $z = ab + b(x - a) + a(y - b) = bx + ay - ab$. In $(0, 0)$ è $z = 0$. Il grafico interseca questo piano dove $xy = 0$, che è l'unione dell'asse $x$ e dell'asse $y$.
:::

::: solution exr:tot-jacobian-practice
1. $J_{\mathbf{f}} = \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$, con determinante $4x^2 + 4y^2$.
2. $J_{\mathbf{f}} = \begin{pmatrix} 1 & 2 & 3 \\ yz & xz & xy \end{pmatrix}$.
3. $J_{\mathbf{f}}(t)$ è la colonna $(-\sin t, \, \cos t, \, 1)$, cioè la velocità dell'elica.
:::

::: solution exr:tot-polar-spherical
1. Per l'@ex:tot-polar-jacobian,
$$ J_{\mathbf{P}}(2, \pi/3) = \begin{pmatrix} 1/2 & -\sqrt{3} \\ \sqrt{3}/2 & 1 \end{pmatrix} , \qquad \mathbf{P}(2, \pi/3) = (1, \sqrt{3}) . $$
Con $\mathbf{h} = (0.01, 0.02)$ si ottiene $J_{\mathbf{P}}\mathbf{h} \approx (-0.02964, \, 0.02866)$, quindi $\mathbf{P}(2.01, \pi/3 + 0.02) \approx (0.97036, \, 1.76071)$. Il valore esatto è $(0.96999, \, 1.76046)$.
2. Le colonne di $J_{\mathbf{S}}$ sono le derivate parziali rispetto a $\rho$, $\varphi$ e $\theta$:
$$ \partial_\rho \mathbf{S} = (\sin\varphi\cos\theta, \, \sin\varphi\sin\theta, \, \cos\varphi) , \qquad \partial_\varphi \mathbf{S} = (\rho\cos\varphi\cos\theta, \, \rho\cos\varphi\sin\theta, \, -\rho\sin\varphi) , $$
$$ \partial_\theta \mathbf{S} = (-\rho\sin\varphi\sin\theta, \, \rho\sin\varphi\cos\theta, \, 0) . $$
Sviluppiamo il determinante lungo la terza riga $(\cos\varphi, \, -\rho\sin\varphi, \, 0)$. Il minore del primo elemento è $\rho^2 \cos\varphi \sin\varphi (\cos^2\theta + \sin^2\theta) = \rho^2 \cos\varphi\sin\varphi$ e il minore del secondo elemento è $\rho \sin^2\varphi$. Quindi il determinante è $\cos\varphi \cdot \rho^2 \cos\varphi\sin\varphi + \rho\sin\varphi \cdot \rho\sin^2\varphi = \rho^2 \sin\varphi$.
3. $\partial_\rho \mathbf{S} \cdot \partial_\varphi \mathbf{S} = \rho\sin\varphi\cos\varphi - \rho\cos\varphi\sin\varphi = 0$, e gli altri due prodotti scalari si annullano nello stesso modo, poiché i termini in $\sin\theta\cos\theta$ si cancellano. Le lunghezze sono 1, $\rho$ e $\rho|\sin\varphi|$. Il loro prodotto $\rho^2 \sin\varphi$ è il valore assoluto del determinante per $0 \le \varphi \le \pi$, come deve essere nel caso di colonne ortogonali.
:::

::: solution exr:tot-differentiable-not-c1
1. $|f(\mathbf{h})| \le \lVert \mathbf{h} \rVert^2$, quindi $|f(\mathbf{h}) - f(\mathbf{0}) - 0| / \lVert \mathbf{h} \rVert \le \lVert \mathbf{h} \rVert \to 0$. Quindi l'@eq:tot-derivative è verificata con $T = 0$.
2. Scriviamo $r = \sqrt{x^2 + y^2}$, così che $\partial r / \partial x = x/r$. Allora
$$ f_x(x, y) = 2x \sin(1/r) + r^2 \cos(1/r) \cdot \Big(-\frac{1}{r^2}\Big) \cdot \frac{x}{r} = 2x\sin(1/r) - \frac{x}{r}\cos(1/r) . $$
Per $x > 0$ e $y = 0$ ciò dà $2x\sin(1/x) - \cos(1/x)$. In $x = 1/(2k\pi)$ vale $-1$, mentre in $x = 1/((2k + 1)\pi)$ vale $1$. Entrambe le successioni tendono a 0, quindi $f_x(x, 0)$ non ha limite per $x \to 0^+$.
3. Sull'insieme aperto $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ entrambe le derivate parziali sono continue, dalla formula del punto 2 e dall'analoga formula per $f_y$. Quindi $f$ è differenziabile lì per il @thm:c1-implies-differentiable, e in $\mathbf{0}$ per il punto 1. Per il punto 2 la funzione $f_x$ non è continua in $\mathbf{0}$, quindi $f$ non è di classe $C^1$ su $\mathbb{R}^2$.
:::

::: solution exr:tot-square-root
1. Su entrambi gli assi $f = 0$, quindi i rapporti incrementali nell'origine sono 0, e $f_x(0, 0) = f_y(0, 0) = 0$. Poiché $|xy| \le (x^2 + y^2)/2$, si ha $f(x, y) \le \lVert (x, y) \rVert / \sqrt{2}$, che tende a 0.
2. Se $f$ fosse differenziabile nell'origine, allora $Df(0, 0) = 0$ per il @thm:jacobian-represents-derivative, e $f(\mathbf{h}) / \lVert \mathbf{h} \rVert$ tenderebbe a 0. In $\mathbf{h} = (t, t)$ con $t \ne 0$ si ha $f(\mathbf{h}) = |t|$ e $\lVert \mathbf{h} \rVert = \sqrt{2}\,|t|$. Il rapporto vale $1/\sqrt{2}$ per ogni $t$, quindi non tende a 0.
:::

::: solution exr:tot-norm-derivative
1. Sull'insieme aperto $\mathbb{R}^n \setminus \{\mathbf{0}\}$ si ha $f = (x_1^2 + \dots + x_n^2)^{1/2}$ e, per la regola della catena di N1, $\partial_i f(\mathbf{x}) = x_i / \lVert \mathbf{x} \rVert$. Queste funzioni sono continue lì, quindi $f$ è differenziabile in ogni $\mathbf{a} \ne \mathbf{0}$ con $\nabla f(\mathbf{a}) = \mathbf{a} / \lVert \mathbf{a} \rVert$.
2. $\big(f(t\mathbf{e}_i) - f(\mathbf{0})\big)/t = |t|/t$, che vale $1$ per $t > 0$ e $-1$ per $t < 0$. Non ha limite, quindi $\partial_i f(\mathbf{0})$ non esiste e, per il @thm:jacobian-represents-derivative, $f$ non è differenziabile in $\mathbf{0}$.
3. Il gradiente è il versore che punta dall'origine verso $\mathbf{a}$. Quindi $f$ cresce più rapidamente allontanandosi direttamente dall'origine, con tasso 1. Gli insiemi di livello $\{f = c\}$ per $c > 0$ sono le sfere di raggio $c$ centrate nell'origine, e il gradiente è ortogonale ad essi.
:::

::: solution exr:tot-product-rule
Per l'@eq:tot-remainder, $f(\mathbf{a} + \mathbf{h}) = A + B + C$ e $g(\mathbf{a} + \mathbf{h}) = A' + B' + C'$, con $A = f(\mathbf{a})$, $B = Df(\mathbf{a})\mathbf{h}$, $C = \lVert \mathbf{h} \rVert \varepsilon_1(\mathbf{h})$, e $A'$, $B'$, $C'$ sono gli analoghi termini per $g$. Il prodotto è $AA' + (AB' + BA') + R$ con
$$ R = BB' + AC' + CA' + BC' + CB' + CC' . $$
L'applicazione $\mathbf{h} \mapsto AB' + BA'$ è lineare. Mostriamo che $R / \lVert \mathbf{h} \rVert \to 0$. Con le norme operatore, $|B| \le \lVert Df(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert$ e $|B'| \le \lVert Dg(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert$. Quindi $|BB'| / \lVert \mathbf{h} \rVert \le \lVert Df(\mathbf{a}) \rVert \, \lVert Dg(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert \to 0$. Inoltre $AC' / \lVert \mathbf{h} \rVert = f(\mathbf{a}) \varepsilon_2(\mathbf{h}) \to 0$, e $CA'$ è analogo. Ciascuno tra $BC'$, $CB'$ e $CC'$ è $\lVert \mathbf{h} \rVert$ volte un fattore limitato volte $\varepsilon_1$ o $\varepsilon_2$, e vale lo stesso ragionamento. Ciò dà la formula per $D(fg)(\mathbf{a})$. La sua matrice è $f(\mathbf{a}) J_g(\mathbf{a}) + g(\mathbf{a}) J_f(\mathbf{a})$, che dà la formula per il gradiente.
:::

::: solution exr:tot-product-lean
Mathlib contiene le derivate delle proiezioni, `hasFDerivAt_fst` e `hasFDerivAt_snd`, e la regola del prodotto `HasFDerivAt.mul`. Per $c = \mathrm{fst}$ e $d = \mathrm{snd}$ la regola del prodotto dà la derivata $c(\mathbf{p}) \, d' + d(\mathbf{p}) \, c' = p_1 \, \mathrm{snd} + p_2 \, \mathrm{fst}$:

```lean
example (p : ℝ × ℝ) :
    HasFDerivAt (fun q : ℝ × ℝ => q.1 * q.2)
      (p.1 • ContinuousLinearMap.snd ℝ ℝ ℝ + p.2 • ContinuousLinearMap.fst ℝ ℝ ℝ) p :=
  hasFDerivAt_fst.mul hasFDerivAt_snd

example (p h : ℝ × ℝ) :
    (p.1 • ContinuousLinearMap.snd ℝ ℝ ℝ + p.2 • ContinuousLinearMap.fst ℝ ℝ ℝ) h
      = p.1 * h.2 + p.2 * h.1 := by
  simp
```

Il secondo enunciato sviluppa la somma e i multipli di applicazioni lineari continue, cosa che `simp` fa con i lemmi per `add_apply`, `smul_apply`, `fst` e `snd`. Il risultato $p_1 k + p_2 h$ è la derivata dell'@ex:tot-derivative-examples. La matrice di questa applicazione è la riga $(p_2 \;\; p_1)$ e, per applicazioni tra gli spazi `Fin n → ℝ`, Mathlib calcola tali matrici con `LinearMap.toMatrix'`.
:::

::: hint exr:tot-weaker-c1
Scrivi $f(a + h, b + k) - f(a, b) = \big[f(a + h, b + k) - f(a + h, b)\big] + \big[f(a + h, b) - f(a, b)\big]$. Nella prima parentesi solo $y$ varia, quindi il teorema di Lagrange dà $k \, f_y(a + h, b + \theta k)$ con $0 < \theta < 1$, e la continuità di $f_y$ in $(a, b)$ controlla $f_y(a + h, b + \theta k) - f_y(a, b)$. La seconda parentesi è $h f_x(a, b) + h \, \varepsilon(h)$ per la @prop:linear-approximation. Somma i due errori e dividi per $\lVert (h, k) \rVert$.
:::

::: hint exr:tot-gradient-level
1. Poni $\mathbf{k}(t) = \boldsymbol{\gamma}(t) - \mathbf{a}$. Per l'@eq:tot-remainder, $f(\boldsymbol{\gamma}(t)) - f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{k}(t) + \lVert \mathbf{k}(t) \rVert \, \varepsilon(\mathbf{k}(t))$, anche quando $\mathbf{k}(t) = \mathbf{0}$, poiché $\varepsilon(\mathbf{0}) = 0$. Dividi per $t$. Il rapporto $\mathbf{k}(t)/t$ tende a $\boldsymbol{\gamma}'(0)$, quindi $\lVert \mathbf{k}(t) \rVert / |t|$ resta limitato, e $\varepsilon(\mathbf{k}(t)) \to 0$ perché $\mathbf{k}(t) \to \mathbf{0}$.
2. La funzione $t \mapsto f(\boldsymbol{\gamma}(t))$ è costante.
3. $f(\cos t, \sin(t)/\sqrt{2}) = \cos^2 t + \sin^2 t = 1$. In $t = 0$ il punto è $(1, 0)$, $\nabla f = (2, 0)$ e $\boldsymbol{\gamma}'(0) = (0, 1/\sqrt{2})$.
:::

::: hint exr:tot-mean-value
1. Il rapporto incrementale di $\varphi$ in $t$ è il rapporto incrementale di $f$ in $\mathbf{x} + t(\mathbf{y} - \mathbf{x})$ lungo il vettore $\mathbf{y} - \mathbf{x}$. Usa la @prop:directional-from-gradient.
2. Applica il teorema di Lagrange a $\varphi$ su $[0, 1]$ e poi la disuguaglianza di Cauchy-Schwarz.
3. L'angolo $\theta \in (-\pi, \pi)$ ha gradiente $(-y, x)/(x^2 + y^2)$, di norma $1/\lVert \mathbf{x} \rVert \le 1$ sulla corona circolare. Confronta i punti $(-1.5, \pm\varepsilon)$ per $\varepsilon > 0$ piccolo.
:::

::: hint exr:tot-zero-gradient
Su ogni palla contenuta in $U$ la funzione $f$ è costante, per l'@exr:tot-mean-value con $M = 0$. Per un cammino $\boldsymbol{\gamma} \colon [0, 1] \to U$ da $\mathbf{x}$ a $\mathbf{y}$, sia $s$ l'estremo superiore dei $t$ tali che $f(\boldsymbol{\gamma}(u)) = f(\mathbf{x})$ per ogni $u \in [0, t]$. Usa una palla intorno a $\boldsymbol{\gamma}(s)$ e la continuità di $\boldsymbol{\gamma}$ per dimostrare che $s = 1$ e che l'estremo superiore è raggiunto.
:::

::: hint exr:tot-frechet-example
1. $|x^3 y| = |x| \cdot |x^2 y| \le |x| \, (x^4 + y^2)/2$.
2. Per $u_2 \ne 0$ il rapporto incrementale è $t u_1^3 u_2 / (t^2 u_1^4 + u_2^2)$.
3. Per la @prop:tot-directional-linear l'unico candidato è $Df(\mathbf{0}) = 0$. Verifica il rapporto $f(\mathbf{h}) / \lVert \mathbf{h} \rVert$ sulla parabola $\mathbf{h} = (x, x^2)$, dove $f = x/2$.
:::
