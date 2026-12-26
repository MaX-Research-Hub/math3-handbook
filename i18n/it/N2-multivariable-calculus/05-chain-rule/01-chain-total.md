---
title: La regola della catena per le derivate totali
source: content/N2-multivariable-calculus/05-chain-rule/01-chain-total.md
source_hash: "860f2e1a"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha definito la derivata di un'applicazione di più variabili come un'applicazione lineare. Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $\mathbf{f} \colon U \to \mathbb{R}^m$ e sia $\mathbf{a} \in U$. L'applicazione $\mathbf{f}$ è differenziabile in $\mathbf{a}$ se esiste un'applicazione lineare $T \colon \mathbb{R}^n \to \mathbb{R}^m$ tale che
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + T\mathbf{h} + \mathbf{r}(\mathbf{h}), \qquad \frac{\lVert \mathbf{r}(\mathbf{h}) \rVert}{\lVert \mathbf{h} \rVert} \to 0 \quad (\mathbf{h} \to \mathbf{0}) $$ {#eq:chain-total-derivative}
(@def:total-derivative). L'applicazione $T$ è unica (@thm:total-derivative-unique). La scriviamo $D\mathbf{f}(\mathbf{a})$ e chiamiamo $\mathbf{r}$ il resto. La matrice di $D\mathbf{f}(\mathbf{a})$ nelle basi standard è la matrice jacobiana $J_{\mathbf{f}}(\mathbf{a})$, il cui elemento nella riga $i$ e nella colonna $j$ è la derivata parziale $\partial f_i / \partial x_j (\mathbf{a})$ (@def:jacobian-matrix, @thm:jacobian-represents-derivative). Per una funzione $f \colon U \to \mathbb{R}$ la matrice jacobiana è una riga, e la sua trasposta è il gradiente $\nabla f(\mathbf{a})$ (@def:gradient).

In una variabile la regola della catena afferma che $(g \circ f)'(a) = g'(f(a)) \, f'(a)$ (@thm:chain-rule). Una piccola variazione $h$ dell'ingresso di $f$ produce una variazione di circa $f'(a) h$ nella sua uscita, e $g$ moltiplica questa variazione per circa $g'(f(a))$. In più variabili i numeri diventano applicazioni lineari, e il prodotto di numeri diventa la composizione di applicazioni lineari. Calcoliamo un esempio prima di enunciare il teorema.

::: example ex:chain-first-example (Una composizione a mano e con la regola)
Sia $\mathbf{f}(x, y) = (x + y^2, \ xy)$ e $g(u, v) = uv$, e sia $h = g \circ \mathbf{f}$, così che $h(x, y) = (x + y^2) xy = x^2 y + x y^3$. In $\mathbf{a} = (1, 2)$ le derivate parziali di $h$ sono
$$ \frac{\partial h}{\partial x} = 2xy + y^3 = 12, \qquad \frac{\partial h}{\partial y} = x^2 + 3xy^2 = 13 . $$
Ora prendiamo le due applicazioni una alla volta. Il punto $\mathbf{a}$ va in $\mathbf{b} = \mathbf{f}(1, 2) = (5, 2)$. Le matrici jacobiane sono
$$ J_{\mathbf{f}}(1, 2) = \begin{bmatrix} 1 & 2y \\ y & x \end{bmatrix} = \begin{bmatrix} 1 & 4 \\ 2 & 1 \end{bmatrix}, \qquad J_g(5, 2) = \begin{bmatrix} v & u \end{bmatrix} = \begin{bmatrix} 2 & 5 \end{bmatrix} . $$
Il loro prodotto è $\begin{bmatrix} 2 & 5 \end{bmatrix} \begin{bmatrix} 1 & 4 \\ 2 & 1 \end{bmatrix} = \begin{bmatrix} 12 & 13 \end{bmatrix}$, la riga delle derivate parziali di $h$. Come verifica numerica, $h(1, 2) = 10$ e $h(1.01, 2) = 10.1202$. La variazione $0.1202$ è vicina a $12 \times 0.01$.
:::

Il diagramma della @fig:chain-diagram mostra lo schema. Ogni freccia porta la derivata della sua applicazione, e la derivata della composizione è la composizione delle due derivate, nello stesso ordine delle applicazioni.

::: figure fig:chain-diagram {fig=n2-chain-diagram width=0.8}
La regola della catena come diagramma. L'applicazione $\mathbf{f}$ manda $\mathbf{a} \in \mathbb{R}^n$ in $\mathbf{b} = \mathbf{f}(\mathbf{a}) \in \mathbb{R}^m$, e $\mathbf{g}$ manda $\mathbf{b}$ in $\mathbf{g}(\mathbf{b}) \in \mathbb{R}^p$. Ogni freccia porta la derivata nel suo punto iniziale. La freccia inferiore è la composizione, e la sua derivata è $D\mathbf{g}(\mathbf{b}) \circ D\mathbf{f}(\mathbf{a})$, con matrice $J_{\mathbf{g}}(\mathbf{b}) J_{\mathbf{f}}(\mathbf{a})$ di tipo $p \times n$.
:::

::: theorem thm:chain-rule-rn (Regola della catena in $\mathbb{R}^n$)
Siano $U \subseteq \mathbb{R}^n$ e $V \subseteq \mathbb{R}^m$ aperti, e siano $\mathbf{f} \colon U \to \mathbb{R}^m$ e $\mathbf{g} \colon V \to \mathbb{R}^p$ con $\mathbf{f}(U) \subseteq V$. Se $\mathbf{f}$ è differenziabile in $\mathbf{a}$ e $\mathbf{g}$ è differenziabile in $\mathbf{b} = \mathbf{f}(\mathbf{a})$, allora $\mathbf{g} \circ \mathbf{f}$ è differenziabile in $\mathbf{a}$, e
$$ D(\mathbf{g} \circ \mathbf{f})(\mathbf{a}) = D\mathbf{g}(\mathbf{b}) \circ D\mathbf{f}(\mathbf{a}) . $$
:::

::: proof
Sia $A = D\mathbf{f}(\mathbf{a})$ e $B = D\mathbf{g}(\mathbf{b})$ e scriviamo i due resti come nell'@eq:chain-total-derivative:
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{b} + A\mathbf{h} + \mathbf{r}(\mathbf{h}), \qquad \mathbf{g}(\mathbf{b} + \mathbf{k}) = \mathbf{g}(\mathbf{b}) + B\mathbf{k} + \mathbf{s}(\mathbf{k}) , $$
con $\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$ e $\lVert \mathbf{s}(\mathbf{k}) \rVert / \lVert \mathbf{k} \rVert \to 0$. La seconda formula dà $\mathbf{s}(\mathbf{0}) = \mathbf{0}$. Per $\mathbf{h}$ piccolo, sia $\mathbf{k}(\mathbf{h}) = \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{b} = A\mathbf{h} + \mathbf{r}(\mathbf{h})$. Allora
$$ \mathbf{g}(\mathbf{f}(\mathbf{a} + \mathbf{h})) = \mathbf{g}(\mathbf{b} + \mathbf{k}(\mathbf{h})) = \mathbf{g}(\mathbf{b}) + BA\mathbf{h} + B\mathbf{r}(\mathbf{h}) + \mathbf{s}(\mathbf{k}(\mathbf{h})) . $$
L'applicazione $BA$ è lineare. Resta quindi da dimostrare che gli ultimi due termini, divisi per $\lVert \mathbf{h} \rVert$, tendono a 0.

Per il primo termine, l'@eq:rn-operator-inequality dà $\lVert B\mathbf{r}(\mathbf{h}) \rVert \le \lVert B \rVert \, \lVert \mathbf{r}(\mathbf{h}) \rVert$, e $\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$.

Per il secondo termine, scegliamo $\delta_0 > 0$ tale che $\lVert \mathbf{r}(\mathbf{h}) \rVert \le \lVert \mathbf{h} \rVert$ per $\lVert \mathbf{h} \rVert < \delta_0$. Per questi $\mathbf{h}$,
$$ \lVert \mathbf{k}(\mathbf{h}) \rVert \le \lVert A \rVert \, \lVert \mathbf{h} \rVert + \lVert \mathbf{h} \rVert = (\lVert A \rVert + 1) \lVert \mathbf{h} \rVert . $$ {#eq:chain-k-bound}
Sia $\varepsilon > 0$. Esiste un $\eta > 0$ tale che $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ per $\lVert \mathbf{k} \rVert < \eta$; per $\mathbf{k} = \mathbf{0}$ ciò vale poiché $\mathbf{s}(\mathbf{0}) = \mathbf{0}$. Sia $\delta = \min(\delta_0, \eta / (\lVert A \rVert + 1))$. Per $0 < \lVert \mathbf{h} \rVert < \delta$, l'@eq:chain-k-bound dà $\lVert \mathbf{k}(\mathbf{h}) \rVert < \eta$, e quindi
$$ \frac{\lVert \mathbf{s}(\mathbf{k}(\mathbf{h})) \rVert}{\lVert \mathbf{h} \rVert} \le \frac{\varepsilon \lVert \mathbf{k}(\mathbf{h}) \rVert}{\lVert \mathbf{h} \rVert} \le \varepsilon (\lVert A \rVert + 1) . $$
Poiché $\varepsilon$ è arbitrario, questo rapporto tende a 0. Dunque $\mathbf{g} \circ \mathbf{f}$ è differenziabile in $\mathbf{a}$ con derivata $BA$.
:::

::: lean thm:chain-rule-rn
:::

Il vettore $\mathbf{k}(\mathbf{h})$ può essere $\mathbf{0}$ per qualche $\mathbf{h} \ne \mathbf{0}$, per esempio quando $\mathbf{f}$ è costante lungo una retta. Una dimostrazione che divide per $\lVert \mathbf{k}(\mathbf{h}) \rVert$ non funziona per tali $\mathbf{h}$. La dimostrazione qui sopra non divide mai per $\lVert \mathbf{k} \rVert$: moltiplica per quella norma, nella disuguaglianza $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$, che vale anche per $\mathbf{k} = \mathbf{0}$. La dimostrazione in N1 incontra la stessa difficoltà in una variabile.

Il teorema richiede la derivata totale di $\mathbf{g}$, non solo le sue derivate parziali. L'esempio successivo mostra che la formula non vale senza di essa.

::: example ex:chain-partials-not-enough (Le derivate parziali non bastano)
Sia $g(x, y) = x^2 y / (x^2 + y^2)$ per $(x, y) \ne (0, 0)$ e $g(0, 0) = 0$. Nel Capitolo 2 abbiamo mostrato che $g$ è continua, poiché $|g(x, y)| \le |y|$. Sui due assi $g = 0$, quindi entrambe le derivate parziali nell'origine sono 0. Sia $\boldsymbol{\gamma}(t) = (t, t)$. Allora $g(\boldsymbol{\gamma}(t)) = t^3 / (2t^2) = t/2$ per $t \ne 0$, e $(g \circ \boldsymbol{\gamma})'(0) = 1/2$. Una formula con le derivate parziali darebbe $\frac{\partial g}{\partial x}(0, 0) \cdot 1 + \frac{\partial g}{\partial y}(0, 0) \cdot 1 = 0$. Quindi $g$ non è differenziabile nell'origine: se lo fosse, il @thm:chain-rule-rn darebbe $(g \circ \boldsymbol{\gamma})'(0) = Dg(\mathbf{0})\boldsymbol{\gamma}'(0) = 0$.
:::

La regola della catena fornisce anche le regole per somme e prodotti a partire dalle derivate di due semplici applicazioni. L'applicazione $s(u, v) = u + v$ è lineare, quindi $Ds(u, v)(h, k) = h + k$. Il prodotto $p(u, v) = uv$ soddisfa $p(u + h, v + k) = uv + (vh + uk) + hk$, e $|hk| \le \lVert (h, k) \rVert^2$, quindi $Dp(u, v)(h, k) = vh + uk$.

::: proposition prop:chain-sum-product (Somme e prodotti)
Siano $f, g \colon U \to \mathbb{R}$ differenziabili in $\mathbf{a}$. Allora $f + g$ e $fg$ sono differenziabili in $\mathbf{a}$, con
$$ \nabla(f + g)(\mathbf{a}) = \nabla f(\mathbf{a}) + \nabla g(\mathbf{a}), \qquad \nabla(fg)(\mathbf{a}) = g(\mathbf{a}) \nabla f(\mathbf{a}) + f(\mathbf{a}) \nabla g(\mathbf{a}) . $$
:::

::: proof
L'applicazione $\mathbf{F} = (f, g) \colon U \to \mathbb{R}^2$ è differenziabile in $\mathbf{a}$, poiché le sue componenti lo sono, e la sua matrice jacobiana ha come righe $\nabla f(\mathbf{a})^{\mathsf T}$ e $\nabla g(\mathbf{a})^{\mathsf T}$. Ora $f + g = s \circ \mathbf{F}$ e $fg = p \circ \mathbf{F}$, e il @thm:chain-rule-rn dà le due formule: la riga di $s$ è $(1, 1)$ e la riga di $p$ in $(f(\mathbf{a}), g(\mathbf{a}))$ è $(g(\mathbf{a}), f(\mathbf{a}))$.
:::

::: lean prop:chain-sum-product
:::

::: check chk:chain-rule
1. Sia $\boldsymbol{\gamma}(t) = (t, t^2)$ e $g(x, y) = xy$. Calcola $(g \circ \boldsymbol{\gamma})'(1)$ a partire da $g(\boldsymbol{\gamma}(t)) = t^3$, poi con il @thm:chain-rule-rn.
2. Nella dimostrazione del @thm:chain-rule-rn, perché la disuguaglianza $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ vale in $\mathbf{k} = \mathbf{0}$?
:::
