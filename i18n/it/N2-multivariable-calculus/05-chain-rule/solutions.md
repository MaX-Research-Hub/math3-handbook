---
title: Soluzioni
source: content/N2-multivariable-calculus/05-chain-rule/solutions.md
source_hash: "0f24230b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:chain-rule
1. Da $g(\boldsymbol{\gamma}(t)) = t \cdot t^2 = t^3$ la derivata in 1 è 3. Con la regola della catena, $\nabla g(x, y) = (y, x)$, quindi $\nabla g(1, 1) = (1, 1)$ e $\boldsymbol{\gamma}'(1) = (1, 2)$. Il prodotto scalare è $1 + 2 = 3$.
2. La formula per $\mathbf{g}(\mathbf{b} + \mathbf{k})$ in $\mathbf{k} = \mathbf{0}$ dà $\mathbf{s}(\mathbf{0}) = \mathbf{0}$, quindi entrambi i membri della disuguaglianza sono 0.
:::

::: answer chk:chain-matrices
1. $J_{\mathbf{f}}$ è $2 \times 3$, $J_{\mathbf{g}}$ è $4 \times 2$ e $J_{\mathbf{g} \circ \mathbf{f}}$ è $4 \times 3$.
2. $J_{\mathbf{f}} = \begin{bmatrix} 2x & -2y \\ 2y & 2x \end{bmatrix}$, quindi $\det J_{\mathbf{f}}(x, y) = 4(x^2 + y^2)$. Poiché $\mathbf{f}(1, 1) = (0, 2)$, l'@eq:chain-det dà $\det J_{\mathbf{f} \circ \mathbf{f}}(1, 1) = \det J_{\mathbf{f}}(0, 2) \cdot \det J_{\mathbf{f}}(1, 1) = 16 \cdot 8 = 128$.
:::

::: answer chk:chain-classical
1. $\partial z / \partial s = y \cdot 2s + x \cdot 1 = 2s(s + t) + s^2$, che vale 5 in $(1, 1)$. Direttamente, $z = s^3 + s^2 t$ e $\partial z / \partial s = 3s^2 + 2st = 5$.
2. Con $F = x^3 + y^3 - 9$ si ha $F_x = 3x^2 = 3$ e $F_y = 3y^2 = 12$ in $(1, 2)$, quindi la pendenza è $-3/12 = -1/4$.
:::

::: answer chk:chain-mvt
1. $D\mathbf{f}(x, y)(h, k) = (h \cos x, \ -\tfrac12 k \sin y)$ e il quadrato della sua norma è $h^2 \cos^2 x + \tfrac14 k^2 \sin^2 y \le h^2 + k^2$. Quindi $\lVert D\mathbf{f}(x, y) \rVert \le 1$ e poiché $\mathbb{R}^2$ è convesso, il @cor:chain-convex-lipschitz dà $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le \lVert \mathbf{x} - \mathbf{y} \rVert$.
2. I punti $\mathbf{a}$ e $\mathbf{b}$ distano entrambi $r \approx 1.5008$ dall'origine. Si va da $\mathbf{a}$ lungo la circonferenza di raggio $r$, in senso antiorario, fino a $\mathbf{b}$. L'arco ha angolo $2\pi - 0.067$, quindi la sua lunghezza è circa $1.5008 \times 6.217 \approx 9.33$.
:::

::: answer chk:chain-homogeneous
1. $f(tx, ty) = \sqrt{t^4(x^4 + y^4)} = t^2 f(x, y)$, quindi il grado è 2. In $(1, 1)$ si ha $f = \sqrt 2$ e $f_x = 2x^3 / \sqrt{x^4 + y^4} = \sqrt 2 = f_y$, quindi $x f_x + y f_y = 2\sqrt 2 = 2f$.
2. Con $k = 0$, l'@eq:chain-euler diventa $\mathbf{x} \cdot \nabla f(\mathbf{x}) = 0$. La derivata di $f$ lungo la semiretta per $\mathbf{x}$ è 0, come deve essere per una funzione costante sulla semiretta.
:::

::: answer chk:chain-coordinates
1. Per $(-1, \sqrt 3)$: $r = 2$ e $\theta = 2\pi/3$. Per $(0, 1, 1)$: $\rho = \sqrt 2$, $\cos\varphi = 1/\sqrt 2$ quindi $\varphi = \pi/4$, e $\theta = \pi/2$.
2. $v = r\cos\theta$, quindi $v_r = \cos\theta$ e $v_\theta = -r\sin\theta$. Allora $v_r^2 + v_\theta^2 / r^2 = \cos^2\theta + \sin^2\theta = 1 = \lVert (1, 0) \rVert^2 = \lVert \nabla u \rVert^2$.
:::

## Esercizi

::: solution exr:chain-practice
1. $\nabla f = (e^y, \ x e^y)$, $\boldsymbol{\gamma}(1) = (1, 1)$ e $\boldsymbol{\gamma}'(1) = (2, 3)$. Quindi $(f \circ \boldsymbol{\gamma})'(1) = 2e + 3e = 5e$. Direttamente, $f(\boldsymbol{\gamma}(t)) = t^2 e^{t^3}$, con derivata $(2t + 3t^4) e^{t^3}$, che vale $5e$ in $t = 1$.
2. $\mathbf{F}(1, 2) = (3, -1)$ e $J_g(3, -1) = \begin{bmatrix} 2u & -2v \end{bmatrix} = \begin{bmatrix} 6 & 2 \end{bmatrix}$. Con $J_{\mathbf{F}} = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ il prodotto è $\begin{bmatrix} 8 & 4 \end{bmatrix}$. Direttamente, $g(\mathbf{F}(x, y)) = (x + y)^2 - (x - y)^2 = 4xy$, il cui gradiente in $(1, 2)$ è $(4y, 4x) = (8, 4)$.
:::

::: solution exr:chain-jacobian-practice
$\mathbf{f}(1, 1) = (1, 2)$. Le matrici sono
$$ J_{\mathbf{g}}(1, 2) J_{\mathbf{f}}(1, 1) = \begin{bmatrix} 1 & 1 \\ v & u \\ 0 & 2v \end{bmatrix} \begin{bmatrix} y & x \\ 2x & 1 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 2 & 1 \\ 0 & 4 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 2 & 1 \end{bmatrix} = \begin{bmatrix} 3 & 2 \\ 4 & 3 \\ 8 & 4 \end{bmatrix} , $$
di tipo $3 \times 2$, $2 \times 2$ e $3 \times 2$. Come verifica, $\mathbf{g}(\mathbf{f}(x, y)) = \big( xy + x^2 + y, \ x^3 y + x y^2, \ (x^2 + y)^2 \big)$, le cui derivate parziali in $(1, 1)$ sono $(3, 2)$, $(4, 3)$ e $(8, 4)$.
:::

::: solution exr:chain-tree-practice
L'albero ha $z$ in cima, $x$ e $y$ sotto di esso, e $s$ e $t$ sotto ciascuno di $x$ e $y$. In $(s, t) = (0, \pi/2)$ si ha $x = 0$ e $y = \pi/2$, quindi $z_x = e^x \sin y = 1$ e $z_y = e^x \cos y = 0$. Con $x_s = t$, $x_t = s$ e $y_s = y_t = 1$,
$$ \frac{\partial z}{\partial s} = 1 \cdot \frac{\pi}{2} + 0 \cdot 1 = \frac{\pi}{2}, \qquad \frac{\partial z}{\partial t} = 1 \cdot 0 + 0 \cdot 1 = 0 . $$
:::

::: solution exr:chain-homogeneous-practice
1. Grado 3. $x(2xy) + y(x^2 - 12y^2) = 3x^2 y - 12 y^3 = 3f$.
2. Grado 3. Il gradiente è $3(x^2 + y^2 + z^2)^{1/2} (x, y, z)$ e il suo prodotto scalare con $(x, y, z)$ è $3(x^2 + y^2 + z^2)^{3/2} = 3f$.
3. Grado 0. $f_x = 2y/(x + y)^2$ e $f_y = -2x/(x + y)^2$, quindi $x f_x + y f_y = 0$.
4. Non omogenea: sull'asse $y$ la funzione $f(0, t) = t$ cresce come $t^1$, mentre sull'asse $x$ la funzione $f(t, 0) = t^2$ cresce come $t^2$.
:::

::: solution exr:chain-coordinates-practice
1. Cilindriche: $r = \sqrt 2$, $\theta = \pi/4$, $z = \sqrt 2$. Sferiche: $\rho = \sqrt{1 + 1 + 2} = 2$, $\cos\varphi = \sqrt 2 / 2$ quindi $\varphi = \pi/4$, e $\theta = \pi/4$.
2. $\big( 2 \sin\tfrac{\pi}{3} \cos\tfrac{\pi}{2}, \ 2 \sin\tfrac{\pi}{3} \sin\tfrac{\pi}{2}, \ 2 \cos\tfrac{\pi}{3} \big) = (0, \sqrt 3, 1)$.
3. L'ultima riga è $(0, 0, 1)$, quindi il determinante è $1 \cdot \det \begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix} = r$.
:::

::: solution exr:chain-transport
1. Per la regola della catena, $u_t = -c F'(x - ct)$ e $u_x = F'(x - ct)$, quindi $u_t + c u_x = 0$.
2. Per la regola della catena, $w_t = u_x(\xi + ct, t) \cdot c + u_t(\xi + ct, t) = 0$. Per $\xi$ fissato, la funzione $t \mapsto w(\xi, t)$ ha derivata nulla su $\mathbb{R}$, quindi è costante per la @prop:zero-derivative-constant, e $w(\xi, t) = w(\xi, 0) = u(\xi, 0)$. Con $\xi = x - ct$ si ottiene $u(x, t) = u(x - ct, 0)$.
:::

::: solution exr:chain-polar-laplacian
1. In forma matriciale, $\begin{bmatrix} v_r & v_\theta \end{bmatrix} = \begin{bmatrix} u_x & u_y \end{bmatrix} J_{\mathbf{P}}$, quindi $\begin{bmatrix} u_x & u_y \end{bmatrix} = \begin{bmatrix} v_r & v_\theta \end{bmatrix} J_{\mathbf{P}}^{-1}$ con
$$ J_{\mathbf{P}}^{-1} = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta / r & \cos\theta / r \end{bmatrix} . $$
Le due colonne danno le due formule.
2. Sia $W = \cos\theta \, v_r - \frac{\sin\theta}{r} v_\theta$, la funzione $u_x$ in coordinate polari. Allora $u_{xx} = \cos\theta \, W_r - \frac{\sin\theta}{r} W_\theta$, con
$$ W_r = \cos\theta \, v_{rr} + \frac{\sin\theta}{r^2} v_\theta - \frac{\sin\theta}{r} v_{\theta r}, \qquad W_\theta = -\sin\theta \, v_r + \cos\theta \, v_{r\theta} - \frac{\cos\theta}{r} v_\theta - \frac{\sin\theta}{r} v_{\theta\theta} . $$
Quindi
$$ u_{xx} = \cos^2\theta \, v_{rr} + \frac{\sin^2\theta}{r} v_r + \frac{\sin^2\theta}{r^2} v_{\theta\theta} + \frac{2 \sin\theta\cos\theta}{r^2} v_\theta - \frac{\sin\theta\cos\theta}{r} (v_{r\theta} + v_{\theta r}) . $$
Con gli stessi passaggi per $u_y$ si ottiene
$$ u_{yy} = \sin^2\theta \, v_{rr} + \frac{\cos^2\theta}{r} v_r + \frac{\cos^2\theta}{r^2} v_{\theta\theta} - \frac{2 \sin\theta\cos\theta}{r^2} v_\theta + \frac{\sin\theta\cos\theta}{r} (v_{r\theta} + v_{\theta r}) . $$
Nella somma i termini misti si cancellano e $\cos^2\theta + \sin^2\theta = 1$ dà la formula.
3. Per $u = x^2 + y^2$ si ha $v = r^2$ e il secondo membro è $2 + 2 + 0 = 4 = u_{xx} + u_{yy}$. Per $u = \ln(x^2 + y^2)$ si ha $v = 2\ln r$ e il secondo membro è $-2/r^2 + 2/r^2 = 0$. Direttamente, $u_{xx} = 2(y^2 - x^2)/(x^2 + y^2)^2$ e $u_{yy} = 2(x^2 - y^2)/(x^2 + y^2)^2$, con somma 0.
:::

::: solution exr:chain-euler-second
Sia $\varphi(t) = f(t\mathbf{x}) = t^k f(\mathbf{x})$. Per l'@eq:chain-along-curve, $\varphi'(t) = \sum_i x_i \, \partial_i f(t\mathbf{x})$. Ciascuna $\partial_i f$ ha derivate parziali continue, quindi è differenziabile (@thm:c1-implies-differentiable), e la regola della catena dà ancora $\varphi''(t) = \sum_i \sum_j x_i x_j \, \partial_j \partial_i f(t\mathbf{x})$. Dall'altro lato, $\varphi''(t) = k(k - 1) t^{k-2} f(\mathbf{x})$. Poniamo $t = 1$.

Per $f = x^3 - 3xy^2$: $f_{xx} = 6x$, $f_{xy} = f_{yx} = -6y$ e $f_{yy} = -6x$. In $(1, 1)$ la somma è $6 - 6 - 6 - 6 = -12$, e $k(k - 1) f = 6 \cdot (-2) = -12$.
:::

::: solution exr:chain-inverse-polar
1. La matrice inversa si trova nella soluzione dell'@exr:chain-polar-laplacian. Le sue righe sono i gradienti di $r$ e $\theta$: $\partial r / \partial x = \cos\theta$, $\partial r / \partial y = \sin\theta$, $\partial \theta / \partial x = -\sin\theta / r$ e $\partial \theta / \partial y = \cos\theta / r$.
2. $r_x = x/r = \cos\theta$ e $r_y = y/r = \sin\theta$. Per $\theta = \arctan(y/x)$, $\theta_x = \dfrac{-y/x^2}{1 + y^2/x^2} = -\dfrac{y}{x^2 + y^2} = -\dfrac{\sin\theta}{r}$ e $\theta_y = \dfrac{x}{x^2 + y^2} = \dfrac{\cos\theta}{r}$.
3. $\partial x / \partial \theta = -r\sin\theta$, quindi $1/(\partial x / \partial \theta) = -1/(r\sin\theta)$, che differisce da $\partial\theta / \partial x = -\sin\theta / r$ a meno che $\sin^2\theta = 1$. La derivata $\partial \theta / \partial x$ mantiene fissa $y$, mentre $\partial x / \partial \theta$ mantiene fisso $r$: descrivono variazioni lungo curve diverse. Le matrici jacobiane si invertono nel loro complesso, non elemento per elemento.
:::

::: solution exr:chain-level-tangent
1. $\nabla f = (2x + y, \ x + 2y) = (3, 3)$ in $(1, 1)$. Un vettore tangente è ortogonale a esso, per esempio $(1, -1)$.
2. La pendenza è $-f_x / f_y = -1$ e la retta tangente è $y - 1 = -(x - 1)$, cioè $x + y = 2$.
3. La tangente è verticale dove $f_y = 0$ e $f_x \ne 0$. Da $x + 2y = 0$ si ricava $x = -2y$, e $f = 4y^2 - 2y^2 + y^2 = 3y^2 = 3$ dà $y = \pm 1$. I punti sono $(-2, 1)$ e $(2, -1)$, dove $f_x = \mp 3 \ne 0$.
:::

::: solution exr:chain-little-o
1. $\lVert T\mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \le \lVert T \rVert \, \lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$, per l'@eq:rn-operator-inequality.
2. Sia $\varepsilon > 0$ e scegliamo $\eta > 0$ tale che $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ per $\lVert \mathbf{k} \rVert < \eta$; ciò vale anche in $\mathbf{k} = \mathbf{0}$. Se la disuguaglianza su $\mathbf{k}(\mathbf{h})$ vale per $\lVert \mathbf{h} \rVert < \delta_1$, allora per $\lVert \mathbf{h} \rVert < \min(\delta_1, \eta / C)$ si ha $\lVert \mathbf{k}(\mathbf{h}) \rVert < \eta$ e $\lVert \mathbf{s}(\mathbf{k}(\mathbf{h})) \rVert \le \varepsilon C \lVert \mathbf{h} \rVert$.
3. La somma di due funzioni di questo tipo è $o(\lVert \mathbf{h} \rVert)$ per la disuguaglianza triangolare. Nella notazione della dimostrazione del @thm:chain-rule-rn, $\mathbf{g}(\mathbf{f}(\mathbf{a} + \mathbf{h})) = \mathbf{g}(\mathbf{b}) + BA\mathbf{h} + B\mathbf{r}(\mathbf{h}) + \mathbf{s}(\mathbf{k}(\mathbf{h}))$. Il termine $B\mathbf{r}(\mathbf{h})$ è $o(\lVert \mathbf{h} \rVert)$ per il punto 1. Poiché $\lVert \mathbf{k}(\mathbf{h}) \rVert \le (\lVert A \rVert + 1) \lVert \mathbf{h} \rVert$ in un intorno di $\mathbf{0}$, il termine $\mathbf{s}(\mathbf{k}(\mathbf{h}))$ è $o(\lVert \mathbf{h} \rVert)$ per il punto 2. La loro somma è $o(\lVert \mathbf{h} \rVert)$, quindi $BA$ è la derivata.
:::

::: solution exr:chain-mvt-curves
1. Sia $\mathbf{v} = \mathbf{f}(b) - \mathbf{f}(a)$; se $\mathbf{v} = \mathbf{0}$ ogni $c$ va bene. Altrimenti $\varphi(t) = \mathbf{v} \cdot \mathbf{f}(t)$ è continua su $[a, b]$ e derivabile su $(a, b)$ con $\varphi' = \mathbf{v} \cdot \mathbf{f}'$. Per il @thm:mean-value esiste un $c$ tale che $\lVert \mathbf{v} \rVert^2 = \varphi(b) - \varphi(a) = \mathbf{v} \cdot \mathbf{f}'(c) (b - a) \le \lVert \mathbf{v} \rVert \, \lVert \mathbf{f}'(c) \rVert (b - a)$. Dividiamo per $\lVert \mathbf{v} \rVert$.
2. $\lVert \mathbf{f}(\pi) - \mathbf{f}(0) \rVert = \lVert (-2, 0) \rVert = 2$, mentre $\lVert \mathbf{f}'(c) \rVert \pi = \pi > 2$ per ogni $c$.
3. $\lVert \mathbf{f}(1) - \mathbf{f}(0) \rVert = \sqrt 2$ e $\lVert \mathbf{f}'(c) \rVert = \sqrt{1 + 4c^2}$. La disuguaglianza $\sqrt 2 \le \sqrt{1 + 4c^2}$ vale per $c \ge 1/2$, quindi i valori di $c$ del punto 1 sono quelli in $[1/2, 1)$.
:::

::: solution exr:chain-partial-x-zero
1. La semiretta rimossa è l'intersezione degli insiemi chiusi $\{x = 0\}$ e $\{y \ge 0\}$, quindi è chiusa e $U$ è aperto. Ciascun punto $(x, y)$ di $U$ con $y < 0$ è unito a $(0, -1)$ da un segmento su cui $y < 0$. Ciascun punto con $x \ne 0$ è unito a $(x, -1)$ da un segmento verticale su cui $x \ne 0$, e poi a $(0, -1)$. Quindi $U$ è connesso per cammini.
2. In un intorno di un punto con $x > 0$ e $y > 0$, $f = y^2$. In un intorno di un punto con $x < 0$, oppure con $y < 0$, $f = 0$. In un intorno di un punto $(x, 0)$ con $x > 0$, $f(x, y) = \max(y, 0)^2$, che è differenziabile con derivata 0 in $y = 0$, poiché $\max(y, 0)^2 \le y^2$. In ogni caso $f$ non dipende da $x$ nell'intorno del punto, quindi $\partial f / \partial x = 0$.
3. $f(1, 1) = 1$ e $f(-1, 1) = 0$.
4. Se $U$ interseca la retta di ordinata $y$ in un intervallo, la funzione $x \mapsto f(x, y)$ su tale intervallo ha derivata nulla, quindi è costante per la @prop:zero-derivative-constant. Un insieme convesso interseca ogni retta in un sottoinsieme convesso della retta, cioè in un intervallo.
:::

::: solution exr:chain-homogeneous-linear
1. $f(\mathbf{0}) = f(2 \cdot \mathbf{0}) = 2 f(\mathbf{0})$, quindi $f(\mathbf{0}) = 0$. Sia $\mathbf{x} \ne \mathbf{0}$ e $t > 0$. Allora $f(\mathbf{x}) = f(t\mathbf{x}) / t = \nabla f(\mathbf{0}) \cdot \mathbf{x} + r(t\mathbf{x}) / t$, dove $r$ è il resto in $\mathbf{0}$. Quando $t \to 0^+$, $|r(t\mathbf{x})| / t = \lVert \mathbf{x} \rVert \, |r(t\mathbf{x})| / \lVert t\mathbf{x} \rVert \to 0$, quindi $f(\mathbf{x}) = \nabla f(\mathbf{0}) \cdot \mathbf{x}$.
2. $f(tx, ty) = t^3 x^3 / (t^2(x^2 + y^2)) = t f(x, y)$. Per un vettore unitario $\mathbf{u} = (u_1, u_2)$, $f(t\mathbf{u})/t = f(\mathbf{u}) = u_1^3$ per $t > 0$, e anche per $t < 0$ poiché $f(-\mathbf{x}) = -f(\mathbf{x})$. Quindi la derivata direzionale è $u_1^3$. Se $f$ fosse differenziabile nell'origine, il punto 1 darebbe $f(x, y) = f(1, 0) x + f(0, 1) y = x$. Ma $f(1, 1) = 1/2$.
:::

::: solution exr:chain-hadamard
1. $J_{\mathbf{F}} = e^x \begin{bmatrix} \cos y & -\sin y \\ \sin y & \cos y \end{bmatrix}$, con determinante $e^{2x}(\cos^2 y + \sin^2 y) = e^{2x}$. Ma $\mathbf{F}(0, 0) = \mathbf{F}(0, 2\pi) = (1, 0)$.
2. $D\mathbf{G}(\mathbf{x}) = D\mathbf{F}(\mathbf{x}) - I$ ha norma al più $\tfrac12$, e $\mathbb{R}^n$ è convesso, quindi $\lVert \mathbf{G}(\mathbf{x}) - \mathbf{G}(\mathbf{y}) \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$. Allora $\mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) = (\mathbf{x} - \mathbf{y}) + (\mathbf{G}(\mathbf{x}) - \mathbf{G}(\mathbf{y}))$, e la disuguaglianza triangolare inversa dà $\lVert \mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) \rVert \ge \lVert \mathbf{x} - \mathbf{y} \rVert - \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$. Se $\mathbf{F}(\mathbf{x}) = \mathbf{F}(\mathbf{y})$, ciò impone $\mathbf{x} = \mathbf{y}$.
3. $J_{\mathbf{F}}^{-1} = e^{-x} \begin{bmatrix} \cos y & \sin y \\ -\sin y & \cos y \end{bmatrix}$ è $e^{-x}$ volte una rotazione, quindi la sua norma è $e^{-x}$, che non è limitata quando $x \to -\infty$.
4. Sia $f \colon \mathbb{R} \to \mathbb{R}$ di classe $C^1$ con $f'(x) \ne 0$ e $|1/f'(x)| \le M$, cioè $|f'(x)| \ge 1/M$. Poiché $f'$ è continua e non si annulla mai, ha segno costante per il teorema dei valori intermedi; diciamo $f' \ge 1/M$. Allora $f$ è strettamente crescente, quindi iniettiva, e per il @thm:mean-value si ha $f(x) \ge f(0) + x/M$ per $x > 0$ e $f(x) \le f(0) + x/M$ per $x < 0$. Quindi $f$ assume valori arbitrariamente grandi e arbitrariamente piccoli, e per il teorema dei valori intermedi assume ogni valore.
:::
