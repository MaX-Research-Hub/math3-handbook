---
title: Funzioni omogenee e identità di Eulero
source: content/N2-multivariable-calculus/05-chain-rule/05-chain-homogeneous.md
source_hash: "45be78d5"
translator: agent
reviewed_by: ""
---

Prendiamo $f(x, y) = x^3 - 3xy^2$ e raddoppiamo entrambe le variabili. Ogni termine ha grado 3, quindi $f(2x, 2y) = 8 f(x, y)$, e per ogni $t > 0$ si ottiene $f(tx, ty) = t^3 f(x, y)$. Ora calcoliamo $x \,  \partial f / \partial x + y \, \partial f / \partial y$:
$$ x(3x^2 - 3y^2) + y(-6xy) = 3x^3 - 9xy^2 = 3 f(x, y) . $$
Il fattore 3 è di nuovo il grado. Questa sezione mostra che i due fatti sono uno solo, visto attraverso la regola della catena.

Un insieme $C \subseteq \mathbb{R}^n$ è un cono se $t\mathbf{x} \in C$ per ogni $\mathbf{x} \in C$ e ogni $t > 0$. Esempi di coni aperti sono $\mathbb{R}^n$, $\mathbb{R}^n \setminus \{\mathbf{0}\}$ e il quadrante aperto $\{x > 0, \ y > 0\}$.

::: definition def:homogeneous-function (Funzione omogenea)
Sia $C \subseteq \mathbb{R}^n$ un cono e $k$ un numero reale. Una funzione $f \colon C \to \mathbb{R}$ è **omogenea** di grado $k$ se
$$ f(t\mathbf{x}) = t^k f(\mathbf{x}) \quad \text{per ogni } \mathbf{x} \in C \text{ e } t > 0 . $$
:::

::: lean def:homogeneous-function
:::

Su ogni semiretta $\{t\mathbf{x} : t > 0\}$ una funzione omogenea di grado $k$ è un multiplo di $t^k$. Perciò i suoi valori sulla sfera unitaria la determinano ovunque: $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^k f(\mathbf{x} / \lVert \mathbf{x} \rVert)$ per $\mathbf{x} \ne \mathbf{0}$.

::: example ex:chain-homogeneous-examples (Funzioni omogenee)
1. Un polinomio i cui termini hanno tutti grado $k$, come $x^2 y + y^3$ oppure $x^3 - 3xy^2$, è omogeneo di grado $k$ su $\mathbb{R}^n$. Un tale polinomio è una forma di grado $k$; le forme quadratiche di A1 sono il caso $k = 2$ (@def:quadratic-form).
2. La norma $\lVert \mathbf{x} \rVert$ è omogenea di grado 1, e $1 / \lVert \mathbf{x} \rVert$, il potenziale di una massa puntiforme, è omogenea di grado $-1$ su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$.
3. La funzione $x/y$ sul semipiano $y > 0$ è omogenea di grado 0. È costante su ogni semiretta per l'origine.
4. In economia, la produzione di un'impresa con capitale $K > 0$ e lavoro $L > 0$ è spesso modellata da $F(K, L) = K^{\alpha} L^{1 - \alpha}$ con $0 < \alpha < 1$, una funzione di Cobb-Douglas. Essa è omogenea di grado 1: raddoppiare il capitale e raddoppiare il lavoro dà il doppio della produzione.
:::

::: proposition prop:euler-homogeneous (Identità di Eulero)
Sia $C \subseteq \mathbb{R}^n$ un cono aperto e $f \colon C \to \mathbb{R}$ differenziabile. Allora $f$ è omogenea di grado $k$ se e solo se
$$ \mathbf{x} \cdot \nabla f(\mathbf{x}) = \sum_{i=1}^{n} x_i \frac{\partial f}{\partial x_i}(\mathbf{x}) = k f(\mathbf{x}) \quad \text{per ogni } \mathbf{x} \in C . $$ {#eq:chain-euler}
:::

::: proof
Fissiamo $\mathbf{x} \in C$. La curva $t \mapsto t\mathbf{x}$ per $t > 0$ ha velocità $\mathbf{x}$, quindi per l'@eq:chain-along-curve
$$ \frac{d}{dt} f(t\mathbf{x}) = \nabla f(t\mathbf{x}) \cdot \mathbf{x} . $$
Supponiamo prima che $f$ sia omogenea di grado $k$. Allora $f(t\mathbf{x}) = t^k f(\mathbf{x})$, la cui derivata rispetto a $t$ è $k t^{k-1} f(\mathbf{x})$. Ponendo $t = 1$, le due derivate danno l'@eq:chain-euler.

Viceversa, supponiamo che valga l'@eq:chain-euler. Sia $\psi(t) = t^{-k} f(t\mathbf{x})$ per $t > 0$. Per la regola del prodotto e per l'@eq:chain-euler nel punto $t\mathbf{x}$,
$$ \psi'(t) = -k t^{-k-1} f(t\mathbf{x}) + t^{-k} \, \nabla f(t\mathbf{x}) \cdot \mathbf{x} = t^{-k-1} \big( (t\mathbf{x}) \cdot \nabla f(t\mathbf{x}) - k f(t\mathbf{x}) \big) = 0 . $$
Per la @prop:zero-derivative-constant, $\psi$ è costante su $(0, \infty)$, quindi $\psi(t) = \psi(1) = f(\mathbf{x})$, cioè $f(t\mathbf{x}) = t^k f(\mathbf{x})$.
:::

::: lean prop:euler-homogeneous
:::

::: example ex:chain-cobb-douglas (Identità di Eulero in economia)
Per $F(K, L) = K^{\alpha} L^{1 - \alpha}$ di grado 1, l'@eq:chain-euler diventa
$$ K \frac{\partial F}{\partial K} + L \frac{\partial F}{\partial L} = F(K, L) . $$
Le derivate parziali sono i prodotti marginali: la produzione aggiuntiva da un'unità in più di capitale o di lavoro. Se ogni unità di capitale riceve il proprio prodotto marginale, e lo stesso vale per ogni unità di lavoro, la somma dei pagamenti è la produzione totale. Con $\alpha = 0.3$, il capitale riceve $K \cdot 0.3 F / K = 0.3 F$ e il lavoro riceve $0.7 F$.
:::

Le derivate parziali di una funzione omogenea sono anch'esse omogenee, di un grado in meno. Deriviamo $f(t\mathbf{x}) = t^k f(\mathbf{x})$ rispetto a $x_i$ con $t$ fisso. La regola della catena dà un fattore $t$ al primo membro, quindi $t \, \frac{\partial f}{\partial x_i}(t\mathbf{x}) = t^k \frac{\partial f}{\partial x_i}(\mathbf{x})$, e
$$ \frac{\partial f}{\partial x_i}(t\mathbf{x}) = t^{k-1} \frac{\partial f}{\partial x_i}(\mathbf{x}) . $$
Per $f = \lVert \mathbf{x} \rVert$ di grado 1, il gradiente $\mathbf{x} / \lVert \mathbf{x} \rVert$ ha grado 0: è lo stesso versore lungo ogni semiretta.

::: check chk:chain-homogeneous
1. Di quale grado è omogenea $f(x, y) = \sqrt{x^4 + y^4}$? Verifica l'@eq:chain-euler per essa nel punto $(1, 1)$.
2. Una funzione di grado 0 su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ è costante su ogni semiretta. Perché l'@eq:chain-euler dice che il suo gradiente è ortogonale a $\mathbf{x}$?
:::
