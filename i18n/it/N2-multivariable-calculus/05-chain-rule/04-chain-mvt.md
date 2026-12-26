---
title: La disuguaglianza del valor medio
source: content/N2-multivariable-calculus/05-chain-rule/04-chain-mvt.md
source_hash: "d4d8816c"
translator: agent
reviewed_by: ""
---

Il teorema di Lagrange di N1 (@thm:mean-value) dice che $f(b) - f(a) = f'(c)(b - a)$ per un opportuno $c$ compreso tra $a$ e $b$. In più variabili il cammino da $\mathbf{a}$ a $\mathbf{b}$ è il segmento
$$ [\mathbf{a}, \mathbf{b}] = \{ \mathbf{a} + t(\mathbf{b} - \mathbf{a}) : 0 \le t \le 1 \} . $$
Lungo il segmento una funzione di più variabili diventa una funzione della sola variabile $t$, e a essa si applica N1.

::: proposition prop:chain-mvt-scalar (Teorema di Lagrange per una funzione di più variabili)
Sia $f \colon U \to \mathbb{R}$ differenziabile su un insieme aperto $U \subseteq \mathbb{R}^n$, e siano $\mathbf{a}, \mathbf{b} \in U$ con $[\mathbf{a}, \mathbf{b}] \subseteq U$. Allora esiste un punto $\mathbf{c} \in [\mathbf{a}, \mathbf{b}]$ tale che
$$ f(\mathbf{b}) - f(\mathbf{a}) = \nabla f(\mathbf{c}) \cdot (\mathbf{b} - \mathbf{a}) . $$
:::

::: proof
Poniamo $\varphi(t) = f(\mathbf{a} + t(\mathbf{b} - \mathbf{a}))$ per $t \in [0, 1]$. L'applicazione $t \mapsto \mathbf{a} + t(\mathbf{b} - \mathbf{a})$ è affine con velocità $\mathbf{b} - \mathbf{a}$, quindi per l'@eq:chain-along-curve la funzione $\varphi$ è derivabile con $\varphi'(t) = \nabla f(\mathbf{a} + t(\mathbf{b} - \mathbf{a})) \cdot (\mathbf{b} - \mathbf{a})$. Per il @thm:mean-value esiste un $\tau \in (0, 1)$ tale che $\varphi(1) - \varphi(0) = \varphi'(\tau)$. Poniamo $\mathbf{c} = \mathbf{a} + \tau(\mathbf{b} - \mathbf{a})$.
:::

::: lean prop:chain-mvt-scalar
:::

La @fig:chain-mvt-segment mostra il segmento in un insieme convesso. Per un'applicazione $\mathbf{f}$ a valori in $\mathbb{R}^m$ potremmo applicare la proposizione a ciascuna componente, ma ogni componente avrebbe il proprio punto $\mathbf{c}_i$. In generale non esiste un unico punto valido per tutte le componenti.

::: figure fig:chain-mvt-segment {fig=n2-mvt-segment width=0.55}
Un insieme aperto convesso $U$, due suoi punti $\mathbf{a}$ e $\mathbf{b}$, e il segmento $[\mathbf{a}, \mathbf{b}]$ contenuto in $U$. Il punto $\mathbf{c} = \mathbf{a} + \tau(\mathbf{b} - \mathbf{a})$ appartiene al segmento, e la funzione $\varphi(t) = f(\mathbf{a} + t(\mathbf{b} - \mathbf{a}))$ riporta il problema all'intervallo $[0, 1]$.
:::

::: example ex:chain-circle-no-mvt (Nessuna uguaglianza del valor medio per le curve)
Sia $\mathbf{f}(t) = (\cos t, \sin t)$ su $[0, 2\pi]$. Allora $\mathbf{f}(2\pi) - \mathbf{f}(0) = \mathbf{0}$, ma $\mathbf{f}'(c)(2\pi - 0) = 2\pi(-\sin c, \cos c)$ ha lunghezza $2\pi$ per ogni $c$. Quindi nessun $c$ soddisfa $\mathbf{f}(2\pi) - \mathbf{f}(0) = \mathbf{f}'(c)(2\pi - 0)$.
:::

La disuguaglianza invece resiste. Per le applicazioni in $\mathbb{R}^m$ la forma utile del teorema di Lagrange è la **disuguaglianza del valor medio**.

::: theorem thm:mean-value-inequality (Disuguaglianza del valor medio)
Sia $\mathbf{f} \colon U \to \mathbb{R}^m$ differenziabile su un insieme aperto $U \subseteq \mathbb{R}^n$, sia $[\mathbf{a}, \mathbf{b}] \subseteq U$ e supponiamo che $\lVert D\mathbf{f}(\mathbf{x}) \rVert \le M$ per ogni $\mathbf{x} \in [\mathbf{a}, \mathbf{b}]$. Allora
$$ \lVert \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a}) \rVert \le M \lVert \mathbf{b} - \mathbf{a} \rVert . $$
:::

::: proof
Poniamo $\mathbf{v} = \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a})$. Se $\mathbf{v} = \mathbf{0}$ non c'è nulla da dimostrare. Altrimenti poniamo
$$ \varphi(t) = \mathbf{v} \cdot \mathbf{f}(\mathbf{a} + t(\mathbf{b} - \mathbf{a})), \qquad 0 \le t \le 1 . $$
Si tratta della composizione del cammino affine, dell'applicazione $\mathbf{f}$ e della funzione lineare $\mathbf{y} \mapsto \mathbf{v} \cdot \mathbf{y}$. Per il @thm:chain-rule-rn essa è derivabile, con $\varphi'(t) = \mathbf{v} \cdot D\mathbf{f}(\mathbf{x}_t)(\mathbf{b} - \mathbf{a})$, dove $\mathbf{x}_t = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$. Per il @thm:mean-value esiste un $\tau \in (0, 1)$ tale che $\varphi(1) - \varphi(0) = \varphi'(\tau)$. Il primo membro è $\mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2$. Al secondo membro, la disuguaglianza di Cauchy-Schwarz e l'@eq:rn-operator-inequality danno
$$ \lVert \mathbf{v} \rVert^2 = \mathbf{v} \cdot D\mathbf{f}(\mathbf{x}_\tau)(\mathbf{b} - \mathbf{a}) \le \lVert \mathbf{v} \rVert \, \lVert D\mathbf{f}(\mathbf{x}_\tau) \rVert \, \lVert \mathbf{b} - \mathbf{a} \rVert \le \lVert \mathbf{v} \rVert \, M \, \lVert \mathbf{b} - \mathbf{a} \rVert . $$
Dividiamo per $\lVert \mathbf{v} \rVert > 0$.
:::

::: lean thm:mean-value-inequality
:::

La scelta di $\mathbf{v}$ è l'idea della dimostrazione. Tra tutte le componenti di $\mathbf{f}$ nelle varie direzioni, quella nella direzione di $\mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a})$ porta l'intera variazione, e per questa funzione reale a una variabile si applica N1. Per la circonferenza dell'@ex:chain-circle-no-mvt si ha $\lVert \mathbf{f}'(t) \rVert = 1$, e il teorema dà $\lVert \mathbf{f}(t) - \mathbf{f}(s) \rVert \le |t - s|$: una corda non è più lunga del suo arco.

Se $U$ è convesso, ogni segmento tra due punti di $U$ appartiene a $U$, e il teorema vale per tutte le coppie di punti.

::: corollary cor:chain-convex-lipschitz (Una limitazione sulla derivata in un insieme convesso)
Sia $U \subseteq \mathbb{R}^n$ aperto e convesso, e sia $\mathbf{f} \colon U \to \mathbb{R}^m$ differenziabile con $\lVert D\mathbf{f}(\mathbf{x}) \rVert \le M$ per ogni $\mathbf{x} \in U$. Allora $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le M \lVert \mathbf{x} - \mathbf{y} \rVert$ per ogni $\mathbf{x}, \mathbf{y} \in U$.
:::

::: lean cor:chain-convex-lipschitz
:::

La convessità è essenziale. La @fig:chain-mvt-failure mostra un insieme aperto non convesso e una funzione su di esso con derivata piccola ma un grande salto.

::: example ex:chain-angle-jump (L'angolo su una corona circolare tagliata)
Sia $U$ la corona circolare $1 < x^2 + y^2 < 4$ privata dei suoi punti sull'asse $x$ positivo, e sia $\theta(x, y) \in (0, 2\pi)$ l'angolo polare di $(x, y)$. Lontano dal taglio, $\theta$ è una funzione differenziabile. Il suo gradiente è $\nabla \theta = (-y, x) / (x^2 + y^2)$, con $\lVert \nabla \theta \rVert = 1/r < 1$ su $U$. Siano $\mathbf{a} = (1.5, 0.05)$ e $\mathbf{b} = (1.5, -0.05)$. Allora $\lVert \mathbf{b} - \mathbf{a} \rVert = 0.1$, ma $\theta(\mathbf{a}) \approx 0.033$ e $\theta(\mathbf{b}) \approx 2\pi - 0.033$, quindi il salto è circa $6.22$. Il segmento $[\mathbf{a}, \mathbf{b}]$ attraversa il taglio, quindi il @thm:mean-value-inequality non si applica. All'interno di $U$ ogni cammino da $\mathbf{a}$ a $\mathbf{b}$ aggira il buco, e la sua lunghezza è maggiore di $2\pi$.
:::

::: figure fig:chain-mvt-failure {fig=n2-mvt-failure width=0.55}
La corona circolare $1 < r < 2$, tagliata lungo l'asse $x$ positivo, con il suo angolo polare $\theta \in (0, 2\pi)$. I punti $\mathbf{a}$ e $\mathbf{b}$ si trovano a distanza $0.1$ sui due lati del taglio, dove $|\nabla \theta| < 1$, ma $\theta(\mathbf{b}) - \theta(\mathbf{a}) \approx 6.22$. Il segmento che li unisce esce dall'insieme; un cammino interno all'insieme deve aggirare il buco.
:::

## Derivata nulla

In N1 una funzione con derivata nulla su un intervallo è costante (@prop:zero-derivative-constant). In $\mathbb{R}^n$ l'intervallo diventa un insieme aperto connesso per cammini (@def:path-connected).

::: proposition prop:zero-derivative-constant-rn (Derivata nulla su un insieme aperto connesso per cammini)
Sia $U \subseteq \mathbb{R}^n$ aperto e connesso per cammini, e sia $\mathbf{f} \colon U \to \mathbb{R}^m$ differenziabile con $D\mathbf{f}(\mathbf{x}) = 0$ per ogni $\mathbf{x} \in U$. Allora $\mathbf{f}$ è costante su $U$.
:::

::: proof
Innanzitutto $\mathbf{f}$ è costante su ogni palla $B \subseteq U$: una palla è convessa, e il @cor:chain-convex-lipschitz con $M = 0$ dà $\mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{y})$ per $\mathbf{x}, \mathbf{y} \in B$.

Siano ora $\mathbf{a}, \mathbf{b} \in U$ e sia $\boldsymbol{\gamma} \colon [0, 1] \to U$ un cammino continuo con $\boldsymbol{\gamma}(0) = \mathbf{a}$ e $\boldsymbol{\gamma}(1) = \mathbf{b}$. Sia $T$ l'insieme dei $t \in [0, 1]$ tali che $\mathbf{f}(\boldsymbol{\gamma}(u)) = \mathbf{f}(\mathbf{a})$ per ogni $u \in [0, t]$ e sia $s = \sup T$; l'insieme $T$ contiene 0. Scegliamo una palla $B = B(\boldsymbol{\gamma}(s), r) \subseteq U$. Poiché $\boldsymbol{\gamma}$ è continua in $s$, esiste un $\delta > 0$ tale che $\boldsymbol{\gamma}(u) \in B$ per ogni $u \in [0, 1]$ con $|u - s| < \delta$. Per la definizione di $s$ esiste un $t \in T$ con $t > s - \delta$ e $\boldsymbol{\gamma}(t) \in B$. Su $B$ l'applicazione $\mathbf{f}$ assume un solo valore e in $\boldsymbol{\gamma}(t)$ tale valore è $\mathbf{f}(\mathbf{a})$. Quindi $\mathbf{f}(\boldsymbol{\gamma}(u)) = \mathbf{f}(\mathbf{a})$ per ogni $u \in [0, 1]$ con $u < s + \delta$. Così $\min(s + \delta/2, 1) \in T$. Ogni numero di $T$ è al più $s$, quindi questo minimo non è $s + \delta/2$. Dunque è 1, e $1 \in T$, il che dà $\mathbf{f}(\mathbf{b}) = \mathbf{f}(\mathbf{a})$.
:::

::: lean prop:zero-derivative-constant-rn
:::

L'insieme deve essere connesso per cammini. Sull'unione di due dischi aperti disgiunti, la funzione che vale 0 su un disco e 1 sull'altro ha derivata nulla ovunque e non è costante.

::: check chk:chain-mvt
1. Sia $\mathbf{f}(x, y) = (\sin x, \ \tfrac12 \cos y)$. Dimostra che $\lVert D\mathbf{f}(x, y) \rVert \le 1$ e deduci una limitazione per $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert$.
2. Nell'@ex:chain-angle-jump, trova un cammino in $U$ da $\mathbf{a}$ a $\mathbf{b}$ e stima la sua lunghezza.
:::
