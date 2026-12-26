---
title: Esercizi
source: content/N2-multivariable-calculus/05-chain-rule/exercises.md
source_hash: "d816686a"
translator: agent
reviewed_by: ""
---

::: exercise exr:chain-practice {level=1}
1. Siano $f(x, y) = x e^y$ e $\boldsymbol{\gamma}(t) = (t^2, t^3)$. Calcola $(f \circ \boldsymbol{\gamma})'(1)$ con l'@eq:chain-along-curve, e verifica il risultato dalla formula per $f(\boldsymbol{\gamma}(t))$.
2. Siano $\mathbf{F}(x, y) = (x + y, \ x - y)$ e $g(u, v) = u^2 - v^2$. Calcola $\nabla(g \circ \mathbf{F})(1, 2)$ con il @thm:jacobian-product, e verifica il risultato dalla formula per $g(\mathbf{F}(x, y))$.
:::

::: exercise exr:chain-jacobian-practice {level=1}
Siano $\mathbf{f}(x, y) = (xy, \ x^2 + y)$ e $\mathbf{g}(u, v) = (u + v, \ uv, \ v^2)$. Calcola $J_{\mathbf{g} \circ \mathbf{f}}(1, 1)$ come prodotto di due matrici. Indica la dimensione di ciascuna matrice.
:::

::: exercise exr:chain-tree-practice {level=1}
Sia $z = e^x \sin y$ con $x = st$ e $y = s + t$. Disegna l'albero delle variabili, e calcola $\partial z / \partial s$ e $\partial z / \partial t$ in $(s, t) = (0, \pi/2)$.
:::

::: exercise exr:chain-homogeneous-practice {level=1}
Decidi quali funzioni sono omogenee, e di quale grado. Per quelle omogenee, verifica l'@eq:chain-euler.

1. $x^2 y - 4y^3$ su $\mathbb{R}^2$.
2. $(x^2 + y^2 + z^2)^{3/2}$ su $\mathbb{R}^3$.
3. $(x - y)/(x + y)$ sul semipiano $x + y > 0$.
4. $x^2 + y$ su $\mathbb{R}^2$.
:::

::: exercise exr:chain-coordinates-practice {level=1}
1. Calcola le coordinate cilindriche e le coordinate sferiche del punto $(1, 1, \sqrt 2)$.
2. Calcola il punto con coordinate sferiche $\rho = 2$, $\varphi = \pi/3$, $\theta = \pi/2$.
3. Calcola $\det J_{\mathbf{C}}$ nell'@eq:chain-cylindrical sviluppando lungo l'ultima riga.
:::

::: exercise exr:chain-transport {level=2}
Sia $c$ un numero. L'equazione di trasporto è $\dfrac{\partial u}{\partial t} + c \, \dfrac{\partial u}{\partial x} = 0$ per una funzione $u(x, t)$ su $\mathbb{R}^2$.

1. Sia $F \colon \mathbb{R} \to \mathbb{R}$ derivabile. Dimostra che $u(x, t) = F(x - ct)$ risolve l'equazione.
2. Sia $u$ una soluzione differenziabile, e sia $w(\xi, t) = u(\xi + ct, t)$. Dimostra che $\partial w / \partial t = 0$, e deduci che $u(x, t) = u(x - ct, 0)$. Quindi ogni soluzione è un'onda di forma fissa che si muove con velocità $c$.
:::

::: exercise exr:chain-polar-laplacian {level=2}
Sia $u(x, y)$ con derivate parziali seconde continue su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ (le derivate parziali delle sue derivate parziali, che il Capitolo 6 studia), e sia $v(r, \theta) = u(r\cos\theta, r\sin\theta)$.

1. Risolvi l'@eq:chain-polar-partials rispetto a $u_x$ e $u_y$: dimostra che $u_x = \cos\theta \, v_r - \frac{\sin\theta}{r} v_\theta$ e $u_y = \sin\theta \, v_r + \frac{\cos\theta}{r} v_\theta$.
2. Applica la prima formula a $u_x$ al posto di $u$, e la seconda a $u_y$, e deduci che
$$ \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = \frac{\partial^2 v}{\partial r^2} + \frac{1}{r} \frac{\partial v}{\partial r} + \frac{1}{r^2} \frac{\partial^2 v}{\partial \theta^2} . $$
3. Verifica la formula per $u = x^2 + y^2$ e per $u = \ln(x^2 + y^2)$.
:::

::: exercise exr:chain-euler-second {level=2}
Sia $f$ omogenea di grado $k$ su un cono aperto, con derivate parziali seconde continue. Applica l'@eq:chain-euler alla funzione $\mathbf{x} \mapsto \mathbf{x} \cdot \nabla f(\mathbf{x})$, oppure deriva due volte rispetto a $t$ l'identità $f(t\mathbf{x}) = t^k f(\mathbf{x})$, e dimostra che
$$ \sum_{i=1}^{n} \sum_{j=1}^{n} x_i x_j \frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{x}) = k(k - 1) f(\mathbf{x}) . $$
Verifica il risultato per $f(x, y) = x^3 - 3xy^2$ in $(1, 1)$.
:::

::: exercise exr:chain-inverse-polar {level=2}
Sul semipiano destro $x > 0$, le coordinate polari sono $r = \sqrt{x^2 + y^2}$ e $\theta = \arctan(y/x)$.

1. Inverti la matrice dell'@eq:chain-polar-jacobian, e ricava $\partial r / \partial x$, $\partial r / \partial y$, $\partial \theta / \partial x$ e $\partial \theta / \partial y$ come funzioni di $r$ e $\theta$.
2. Verifica i quattro risultati derivando le formule per $r$ e $\theta$.
3. Osserva che $\partial r / \partial x = \cos\theta$ e anche $\partial x / \partial r = \cos\theta$, ma che $\partial \theta / \partial x \ne 1 / (\partial x / \partial \theta)$. Spiega perché le derivate parziali non si invertono una per una.
:::

::: exercise exr:chain-level-tangent {level=2}
Sia $f(x, y) = x^2 + xy + y^2$.

1. Calcola $\nabla f(1, 1)$ e un vettore tangente alla curva di livello $f = 3$ in $(1, 1)$, con la @prop:chain-gradient-level-set.
2. Calcola la pendenza $dy/dx$ della curva di livello in $(1, 1)$ con l'@eq:chain-implicit, e scrivi l'equazione della retta tangente.
3. In quali punti della curva di livello $f = 3$ la tangente è verticale?
:::

::: exercise exr:chain-little-o {level=3}
Si scrive $\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$ se $\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$ quando $\mathbf{h} \to \mathbf{0}$, come in N1 (@def:little-o-at-point).

1. Sia $T$ lineare. Dimostra che $T\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$ se $\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$.
2. Sia $\mathbf{s}(\mathbf{k}) = o(\lVert \mathbf{k} \rVert)$ con $\mathbf{s}(\mathbf{0}) = \mathbf{0}$, e sia $\mathbf{k}(\mathbf{h})$ tale che $\lVert \mathbf{k}(\mathbf{h}) \rVert \le C \lVert \mathbf{h} \rVert$ in un intorno di $\mathbf{0}$. Dimostra che $\mathbf{s}(\mathbf{k}(\mathbf{h})) = o(\lVert \mathbf{h} \rVert)$.
3. Dimostra che una somma di due funzioni $o(\lVert \mathbf{h} \rVert)$ è $o(\lVert \mathbf{h} \rVert)$, e scrivi in poche righe la dimostrazione del @thm:chain-rule-rn usando i punti 1 e 2.
:::

::: exercise exr:chain-mvt-curves {level=3}
Sia $\mathbf{f} \colon [a, b] \to \mathbb{R}^m$ continua e derivabile su $(a, b)$.

1. Dimostra che esiste un $c \in (a, b)$ tale che $\lVert \mathbf{f}(b) - \mathbf{f}(a) \rVert \le \lVert \mathbf{f}'(c) \rVert \, (b - a)$.
2. Per $\mathbf{f}(t) = (\cos t, \sin t)$ su $[0, \pi]$, mostra che la disuguaglianza del punto 1 è stretta per ogni $c$.
3. Per $\mathbf{f}(t) = (t, t^2)$ su $[0, 1]$, trova tutti i valori di $c$ per cui il punto 1 vale.
:::

::: exercise exr:chain-partial-x-zero {level=3}
Sia $U = \mathbb{R}^2 \setminus \{(0, y) : y \ge 0\}$, il piano privato di una semiretta. Sia $f(x, y) = y^2$ se $x > 0$ e $y > 0$, e $f(x, y) = 0$ negli altri punti di $U$.

1. Dimostra che $U$ è aperto e connesso per cammini.
2. Dimostra che $f$ è differenziabile su $U$, con $\partial f / \partial x = 0$ in ogni punto di $U$.
3. Mostra che $f(1, 1) \ne f(-1, 1)$. Quindi $f$ non è una funzione di $y$ soltanto, benché $\partial f / \partial x = 0$ su un insieme aperto connesso per cammini.
4. Dimostra che se $U$ è convesso, o se $U$ interseca ogni retta orizzontale in un intervallo, allora $\partial f / \partial x = 0$ su $U$ implica che $f(x, y)$ dipende solo da $y$.
:::

::: exercise exr:chain-homogeneous-linear {level=3}
1. Sia $f \colon \mathbb{R}^n \to \mathbb{R}$ omogenea di grado 1. Mostra che $f(\mathbf{0}) = 0$. Dimostra che se $f$ è differenziabile in $\mathbf{0}$, allora $f(\mathbf{x}) = \nabla f(\mathbf{0}) \cdot \mathbf{x}$ per ogni $\mathbf{x}$, quindi $f$ è lineare.
2. Sia $f(x, y) = x^3 / (x^2 + y^2)$ per $(x, y) \ne (0, 0)$ e $f(0, 0) = 0$. Mostra che $f$ è omogenea di grado 1 e ha una derivata direzionale nell'origine in ogni direzione, e deduci dal punto 1 che $f$ non è differenziabile nell'origine.
:::

::: exercise exr:chain-hadamard {level=4 source=hadamard1906}
Un'applicazione con matrice jacobiana invertibile in ogni punto non è sempre iniettiva. Hadamard trovò una condizione che la rende biettiva.

1. Sia $\mathbf{F}(x, y) = (e^x \cos y, \ e^x \sin y)$. Mostra che $\det J_{\mathbf{F}}(x, y) = e^{2x} > 0$ per ogni $(x, y)$, e che $\mathbf{F}$ non è iniettiva.
2. Sia $\mathbf{F} \colon \mathbb{R}^n \to \mathbb{R}^n$ differenziabile con $\lVert D\mathbf{F}(\mathbf{x}) - I \rVert \le \tfrac12$ per ogni $\mathbf{x}$. Applica il @cor:chain-convex-lipschitz a $\mathbf{G}(\mathbf{x}) = \mathbf{F}(\mathbf{x}) - \mathbf{x}$, e dimostra che $\lVert \mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) \rVert \ge \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$. Deduci che $\mathbf{F}$ è iniettiva.
3. Il teorema di Hadamard dice: se $\mathbf{F} \colon \mathbb{R}^n \to \mathbb{R}^n$ è di classe $C^1$, $J_{\mathbf{F}}(\mathbf{x})$ è invertibile per ogni $\mathbf{x}$, e $\lVert J_{\mathbf{F}}(\mathbf{x})^{-1} \rVert \le M$ per ogni $\mathbf{x}$, allora $\mathbf{F}$ è una biiezione di $\mathbb{R}^n$. Mostra che l'applicazione del punto 1 non soddisfa questa limitazione.
4. Dimostra il teorema di Hadamard per $n = 1$.
:::

## Riflessioni

- La regola della catena compone le applicazioni lineari nello stesso ordine delle applicazioni stesse. Perché il prodotto di matrici $J_{\mathbf{g}} J_{\mathbf{f}}$ ha $J_{\mathbf{f}}$ a destra?
- La notazione classica $\partial z / \partial x$ indica una quantità, non una funzione. Quando questo aiuta e quando nasconde quali variabili restano fisse?
- Il teorema di Lagrange vale come uguaglianza per funzioni reali e solo come disuguaglianza per applicazioni a valori in $\mathbb{R}^2$. Che cosa nella dimostrazione di N1 usa l'ordine dei numeri reali?
- L'identità di Eulero mette in relazione una proprietà lungo le semirette (omogeneità) con una proprietà in ogni punto (un'equazione differenziale). Sai pensare ad altre proprietà che una funzione ha su tutto un insieme perché la sua derivata soddisfa una condizione in ogni punto?
