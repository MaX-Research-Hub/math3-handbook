---
title: Esercizi
source: content/N2-multivariable-calculus/04-total-derivative/exercises.md
source_hash: "0f5d9241"
translator: agent
reviewed_by: ""
---

::: exercise exr:tot-partial-practice {level=1}
Trova tutte le derivate parziali di ciascuna funzione.

1. $f(x, y) = x^3 y^2 - 4xy + y^5$.
2. $f(x, y) = \arctan(y/x)$ per $x > 0$.
3. $f(x, y, z) = z \, e^{x^2 + y^2}$.
4. $f(\mathbf{x}) = \mathbf{c} \cdot \mathbf{x}$ su $\mathbb{R}^n$, per un vettore fisso $\mathbf{c}$.
:::

::: exercise exr:tot-gradient-practice {level=1}
1. Trova $\nabla f(1, 1)$ per $f(x, y) = x^2 y + \ln(x + y)$.
2. Trova la derivata direzionale di $f(x, y, z) = xy + yz + zx$ nel punto $(1, 2, 3)$ nella direzione del vettore $(1, 1, 1)$, come tasso per unità di distanza.
3. In quali punti del piano il gradiente di $f(x, y) = x^3 - 3x + y^2$ è uguale a $\mathbf{0}$?
:::

::: exercise exr:tot-tangent-plane-practice {level=1}
Trova il piano tangente al grafico di $f$ nel punto sopra $(a, b)$.

1. $f(x, y) = x^2 - y^2$ in $(a, b) = (2, 1)$.
2. $f(x, y) = e^{x} \sin y$ in $(a, b) = (0, \pi/2)$.
3. $f(x, y) = xy$ in un punto generale $(a, b)$. Dimostra che il piano tangente in $(0, 0)$ è il piano $z = 0$, e che esso interseca il grafico secondo due rette.
:::

::: exercise exr:tot-jacobian-practice {level=1}
Trova la matrice jacobiana di ciascuna applicazione, e il suo determinante quando è quadrata.

1. $\mathbf{f}(x, y) = (x^2 - y^2, \; 2xy)$.
2. $\mathbf{f}(x, y, z) = (x + 2y + 3z, \; xyz)$.
3. $\mathbf{f}(t) = (\cos t, \; \sin t, \; t)$.
:::

::: exercise exr:tot-polar-spherical {level=2}
1. Trova la matrice jacobiana dell'applicazione polare $\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ in $(2, \pi/3)$, e usala per stimare $\mathbf{P}(2.01, \pi/3 + 0.02)$.
2. L'applicazione sferica è $\mathbf{S}(\rho, \varphi, \theta) = (\rho\sin\varphi\cos\theta, \; \rho\sin\varphi\sin\theta, \; \rho\cos\varphi)$. Trova la sua matrice jacobiana, e dimostra che il suo determinante è $\rho^2 \sin\varphi$.
3. Dimostra che le tre colonne di $J_{\mathbf{S}}$ sono ortogonali tra loro, e trova le loro lunghezze.
:::

::: exercise exr:tot-differentiable-not-c1 {level=2}
Sia $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 \sin(1/\lVert \mathbf{x} \rVert)$ per $\mathbf{x} \ne \mathbf{0}$ in $\mathbb{R}^2$, e $f(\mathbf{0}) = 0$, come nel @pit:tot-c1-not-necessary.

1. Dimostra che $f$ è differenziabile in $\mathbf{0}$ con $Df(\mathbf{0}) = 0$.
2. Calcola $f_x(x, y)$ per $(x, y) \ne (0, 0)$, e dimostra che $f_x(x, 0)$ non ha limite per $x \to 0$.
3. Dimostra che $f$ è differenziabile in ogni punto di $\mathbb{R}^2$ ma non è di classe $C^1$ su $\mathbb{R}^2$.
:::

::: exercise exr:tot-square-root {level=2}
Sia $f(x, y) = \sqrt{|xy|}$.

1. Dimostra che $f_x(0, 0) = f_y(0, 0) = 0$ e che $f$ è continua nell'origine.
2. Dimostra che $f$ non è differenziabile nell'origine. Considera i punti $(t, t)$.
:::

::: exercise exr:tot-norm-derivative {level=2}
Sia $f(\mathbf{x}) = \lVert \mathbf{x} \rVert$ su $\mathbb{R}^n$.

1. Dimostra che $f$ è differenziabile in ogni $\mathbf{a} \ne \mathbf{0}$ con $\nabla f(\mathbf{a}) = \mathbf{a} / \lVert \mathbf{a} \rVert$. Usa il @thm:c1-implies-differentiable.
2. Dimostra che $f$ non ha derivate parziali in $\mathbf{0}$, quindi non è differenziabile lì.
3. Descrivi a parole la direzione di massima crescita di $f$ in $\mathbf{a} \ne \mathbf{0}$, e gli insiemi di livello di $f$.
:::

::: exercise exr:tot-product-rule {level=2}
Siano $f, g \colon U \to \mathbb{R}$ differenziabili in $\mathbf{a}$. Dimostra dalla @def:total-derivative che $fg$ è differenziabile in $\mathbf{a}$ con
$$ D(fg)(\mathbf{a})\mathbf{h} = f(\mathbf{a}) \, Dg(\mathbf{a})\mathbf{h} + g(\mathbf{a}) \, Df(\mathbf{a})\mathbf{h} , \qquad \nabla(fg)(\mathbf{a}) = f(\mathbf{a}) \nabla g(\mathbf{a}) + g(\mathbf{a}) \nabla f(\mathbf{a}) . $$
:::

::: exercise exr:tot-product-lean {level=2 lean=true}
In Mathlib, `HasFDerivAt f f' p` afferma che `f` ha derivata totale `f'` in `p`, dove `f'` è un'applicazione lineare continua. Prendi il piano come tipo prodotto `ℝ × ℝ`, con le proiezioni `ContinuousLinearMap.fst ℝ ℝ ℝ` e `ContinuousLinearMap.snd ℝ ℝ ℝ`. Dimostra in Lean che $f(x, y) = xy$ ha in $\mathbf{p} = (p_1, p_2)$ derivata $p_1 \, \mathrm{snd} + p_2 \, \mathrm{fst}$. Poi dimostra che questa applicazione manda $(h, k)$ in $p_1 k + p_2 h$, come nell'@ex:tot-derivative-examples.
:::

::: lean exr:tot-product-lean
:::

::: exercise exr:tot-weaker-c1 {level=3}
Sia $f \colon U \to \mathbb{R}$ con $U \subseteq \mathbb{R}^2$ aperto, e sia $\mathbf{a} \in U$. Supponi che $f_x$ esista in $\mathbf{a}$, e che $f_y$ esista in una palla attorno a $\mathbf{a}$ e sia continua in $\mathbf{a}$. Dimostra che $f$ è differenziabile in $\mathbf{a}$. Quindi per una delle derivate parziali non serve alcuna continuità.
:::

::: exercise exr:tot-gradient-level {level=3}
Sia $f \colon U \to \mathbb{R}$ differenziabile in $\mathbf{a}$ e sia $\boldsymbol{\gamma} \colon (-\delta, \delta) \to U$ una curva con $\boldsymbol{\gamma}(0) = \mathbf{a}$ derivabile in 0.

1. Dimostra dall'@eq:tot-remainder che $t \mapsto f(\boldsymbol{\gamma}(t))$ ha derivata $\nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0)$ in $t = 0$. Tratta con cura il caso $\boldsymbol{\gamma}(t) = \mathbf{a}$.
2. Concludi che se $\boldsymbol{\gamma}$ sta nell'insieme di livello $\{f = c\}$, allora $\nabla f(\mathbf{a})$ è ortogonale a $\boldsymbol{\gamma}'(0)$.
3. Verifica ciò per $f(x, y) = x^2 + 2y^2$ e la curva $(\cos t, \sin(t)/\sqrt{2})$.
:::

::: exercise exr:tot-mean-value {level=3}
Sia $U$ aperto e convesso, e sia $f \colon U \to \mathbb{R}$ differenziabile su $U$ con $\lVert \nabla f(\mathbf{x}) \rVert \le M$ per ogni $\mathbf{x} \in U$.

1. Per $\mathbf{x}, \mathbf{y} \in U$ poni $\varphi(t) = f(\mathbf{x} + t(\mathbf{y} - \mathbf{x}))$ per $t \in [0, 1]$. Dimostra che $\varphi'(t) = \nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) \cdot (\mathbf{y} - \mathbf{x})$.
2. Dimostra che $|f(\mathbf{y}) - f(\mathbf{x})| \le M \lVert \mathbf{y} - \mathbf{x} \rVert$.
3. Mostra con un esempio che la conclusione può non valere quando $U$ non è convesso. Prova con l'angolo $\theta$ delle coordinate polari sulla corona circolare $1 < \lVert \mathbf{x} \rVert < 2$ privato dei punti dell'asse $x$ negativo.
:::

::: exercise exr:tot-zero-gradient {level=3}
Sia $U$ aperto e connesso per cammini, e sia $f \colon U \to \mathbb{R}$ differenziabile con $\nabla f = \mathbf{0}$ su $U$. Dimostra che $f$ è costante su $U$. Usa l'@exr:tot-mean-value su palle piccole, e usa il cammino tra due punti insieme alla compattezza di $[0, 1]$.
:::

::: exercise exr:tot-frechet-example {level=4 source=frechet1912}
Sia $f(x, y) = x^3 y / (x^4 + y^2)$ per $(x, y) \ne (0, 0)$ e $f(0, 0) = 0$.

1. Dimostra che $f$ è continua nell'origine.
2. Dimostra che $D_{\mathbf{u}} f(0, 0) = 0$ per ogni $\mathbf{u}$. Quindi l'applicazione $\mathbf{u} \mapsto D_{\mathbf{u}} f(0, 0)$ esiste ed è lineare.
3. Dimostra che $f$ non è differenziabile nell'origine.

Un'applicazione le cui derivate direzionali esistono e dipendono linearmente dalla direzione è detta differenziabile nel senso di Gateaux. L'esempio mostra che ciò è più debole della derivata totale, anche per una funzione continua. Il lavoro di Fréchet del 1912 confronta il differenziale costruito dalle derivate parziali con la definizione della @sec:tot-derivative [@frechet1912].
:::
