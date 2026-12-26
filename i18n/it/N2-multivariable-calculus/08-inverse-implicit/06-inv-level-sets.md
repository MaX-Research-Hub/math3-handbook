---
title: Insiemi di livello e spazi tangenti
source: content/N2-multivariable-calculus/08-inverse-implicit/06-inv-level-sets.md
source_hash: "fb8bab07"
translator: agent
reviewed_by: ""
---

Un insieme di livello $\{\mathbf{x} : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$ può essere una superficie liscia, come una sfera, oppure può avere spigoli e intersezioni, come un cono nel suo vertice o una curva a forma di otto nel suo centro. Il teorema delle funzioni implicite distingue i punti buoni da quelli cattivi: in un punto dove la matrice jacobiana ha rango massimo, l'insieme di livello è un grafico, e le sue direzioni tangenti formano un sottospazio. Il Capitolo 9 usa questi fatti per trovare estremi su insiemi di livello.

## Valori regolari

::: definition def:regular-value (Punto regolare e valore regolare)
Sia $U \subseteq \mathbb{R}^n$ aperto e sia $\mathbf{F} \colon U \to \mathbb{R}^m$ di classe $C^1$ con $m \le n$. Un punto $\mathbf{x}$ di $U$ è un **punto regolare** di $\mathbf{F}$ quando la matrice $D\mathbf{F}(\mathbf{x})$ ha rango $m$. Un vettore $\mathbf{c}$ di $\mathbb{R}^m$ è un **valore regolare** di $\mathbf{F}$ quando ogni punto $\mathbf{x}$ di $U$ tale che $\mathbf{F}(\mathbf{x}) = \mathbf{c}$ è un punto regolare. Quando $\mathbf{F}(\mathbf{a}) = \mathbf{c}$ e $\mathbf{a}$ è un punto regolare, diciamo che $\mathbf{c}$ è un valore regolare vicino ad $\mathbf{a}$.
:::

::: lean def:regular-value
:::

Il rango $m$ è il rango massimo possibile di una matrice $m \times n$. Significa che le $m$ righe di $D\mathbf{F}(\mathbf{x})$, i gradienti delle componenti $F_1, \dots, F_m$, sono linearmente indipendenti. Per una sola funzione, $m = 1$, un punto è regolare quando $\nabla F(\mathbf{x}) \ne \mathbf{0}$, quindi i punti che non sono regolari sono i punti critici del Capitolo 7 (@def:critical-point). Un valore che $\mathbf{F}$ non assume è un valore regolare, poiché non c'è nulla da verificare.

Le parole «valore regolare vicino a $\mathbf{a}$» sono giustificate dalla continuità. Se $D\mathbf{F}(\mathbf{a})$ ha rango $m$, allora alcune $m$ delle sue colonne formano una matrice con determinante non nullo. Questo determinante è un polinomio negli elementi di $D\mathbf{F}(\mathbf{x})$ (@thm:det-formula), quindi è una funzione continua di $\mathbf{x}$ e resta non nullo su una palla intorno a $\mathbf{a}$. Perciò anche tutti i punti vicini a $\mathbf{a}$ sono punti regolari.

::: corollary cor:inv-level-set-graph (Insiemi di livello vicino a punti regolari) {lean="none: the statement chooses m of the n coordinates and puts them last, and this library states the implicit function theorem only for a given split of the coordinates"}
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $\mathbf{F} \colon U \to \mathbb{R}^m$ di classe $C^1$ con $m < n$, e sia $\mathbf{a}$ un punto regolare di $\mathbf{F}$ tale che $\mathbf{F}(\mathbf{a}) = \mathbf{c}$. Sia $S = \{\mathbf{x} \in U : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$. Allora esistono $m$ coordinate e un insieme aperto $W$ con $\mathbf{a} \in W$ tali che i punti di $S$ in $W$ formano il grafico di un'applicazione di classe $C^1$. Questa applicazione esprime le $m$ coordinate come funzioni delle altre $n - m$.
:::

::: proof
La matrice $D\mathbf{F}(\mathbf{a})$ ha $m$ colonne linearmente indipendenti. La matrice quadrata formata da queste colonne è invertibile. Rinumeriamo le coordinate in modo che queste colonne siano le ultime, e applichiamo il @thm:implicit-function.
:::

Quindi vicino a un punto regolare, l'insieme di livello assomiglia a un pezzo di $\mathbb{R}^{n-m}$ piegato nello spazio: una curva quando $n - m = 1$, una superficie quando $n - m = 2$.

## Lo spazio tangente

Quali sono le direzioni lungo cui si può lasciare un punto $\mathbf{a}$ di un insieme di livello $S$ restando in $S$? Una curva in $S$ passante per $\mathbf{a}$ ha una velocità in $\mathbf{a}$, e raccogliamo queste velocità.

::: definition def:tangent-space-level-set (Spazio tangente a un insieme di livello)
Sia $S$ un insieme di $\mathbb{R}^n$ e sia $\mathbf{a} \in S$. Un vettore $\mathbf{v}$ di $\mathbb{R}^n$ è un **vettore tangente** a $S$ in $\mathbf{a}$ quando esistono un $\delta > 0$ e una curva $\boldsymbol{\gamma} \colon (-\delta, \delta) \to \mathbb{R}^n$ di classe $C^1$ a valori in $S$ tale che $\boldsymbol{\gamma}(0) = \mathbf{a}$ e $\boldsymbol{\gamma}'(0) = \mathbf{v}$. L'insieme dei vettori tangenti a $S$ in $\mathbf{a}$ è lo **spazio tangente** di $S$ in $\mathbf{a}$, scritto $T_{\mathbf{a}}S$.
:::

::: lean def:tangent-space-level-set
:::

Il vettore nullo è sempre un vettore tangente: basta prendere la curva costante. Per un insieme di livello in un punto regolare, lo spazio tangente è un sottospazio, e la matrice jacobiana lo descrive.

::: proposition prop:tangent-space-kernel (Lo spazio tangente è un nucleo)
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $\mathbf{F} \colon U \to \mathbb{R}^m$ di classe $C^1$ con $m < n$, sia $S = \{\mathbf{x} \in U : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$, e sia $\mathbf{a}$ un punto di $S$ che è un punto regolare di $\mathbf{F}$. Allora
$$ T_{\mathbf{a}}S = \ker D\mathbf{F}(\mathbf{a}) = \{ \mathbf{v} \in \mathbb{R}^n : D\mathbf{F}(\mathbf{a})\mathbf{v} = \mathbf{0} \} . $$ {#eq:inv-tangent-kernel}
In particolare $T_{\mathbf{a}}S$ è un sottospazio di $\mathbb{R}^n$ di dimensione $n - m$.
:::

::: proof
Sia $\mathbf{v}$ un vettore tangente, con la curva $\boldsymbol{\gamma}$. Allora $\mathbf{F}(\boldsymbol{\gamma}(t)) = \mathbf{c}$ per $|t| < \delta$. Deriviamo in $t = 0$ per la regola della catena (@thm:chain-rule-rn): $D\mathbf{F}(\mathbf{a})\boldsymbol{\gamma}'(0) = \mathbf{0}$. Quindi $\mathbf{v}$ appartiene al nucleo.

Viceversa, sia $D\mathbf{F}(\mathbf{a})\mathbf{v} = \mathbf{0}$. Rinumeriamo le coordinate come nel @cor:inv-level-set-graph, in modo che $D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} A & B \end{bmatrix}$ con $B$ invertibile, $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$, e scriviamo $\mathbf{v} = (\mathbf{p}, \mathbf{q})$ nello stesso modo. Allora $A\mathbf{p} + B\mathbf{q} = \mathbf{0}$, quindi $\mathbf{q} = -B^{-1}A\mathbf{p}$. Prendiamo $V$, $W$ e $\boldsymbol{\varphi}$ dal @thm:implicit-function. Poiché $V$ è aperto, esiste un $\delta > 0$ tale che $\mathbf{b} + t\mathbf{p} \in V$ per $|t| < \delta$. Poniamo
$$ \boldsymbol{\gamma}(t) = \big(\mathbf{b} + t\mathbf{p}, \ \boldsymbol{\varphi}(\mathbf{b} + t\mathbf{p})\big) . $$
Questa curva appartiene a $S$ per l'@eq:inv-implicit-graph, è di classe $C^1$, $\boldsymbol{\gamma}(0) = \mathbf{a}$, e per la regola della catena e l'@eq:inv-implicit-jacobian
$$ \boldsymbol{\gamma}'(0) = \big(\mathbf{p}, \ D\boldsymbol{\varphi}(\mathbf{b})\mathbf{p}\big) = (\mathbf{p}, \ -B^{-1}A\mathbf{p}) = (\mathbf{p}, \mathbf{q}) = \mathbf{v} . $$
Quindi $\mathbf{v}$ è un vettore tangente. Rinumerare le coordinate non cambia il ragionamento, poiché permuta le coordinate di $\mathbf{v}$ e le colonne di $D\mathbf{F}(\mathbf{a})$ nello stesso modo.

Il nucleo di una matrice $m \times n$ di rango $m$ ha dimensione $n - m$, per il teorema del rango (@thm:rank-nullity-maps).
:::

::: lean prop:tangent-space-kernel
:::

Il nucleo è formato dai vettori ortogonali a tutte le righe di $D\mathbf{F}(\mathbf{a})$, cioè ai gradienti $\nabla F_1(\mathbf{a}), \dots, \nabla F_m(\mathbf{a})$. Per una sola equazione, $T_{\mathbf{a}}S$ è il piano ortogonale a $\nabla F(\mathbf{a})$, come nel Capitolo 5 (@prop:chain-gradient-level-set). L'insieme $\mathbf{a} + T_{\mathbf{a}}S$ è il piano tangente, o la retta tangente quando $n - m = 1$. Quando $S$ è il grafico di una funzione di due variabili, questo è il piano tangente del Capitolo 4 (@def:tangent-plane).

## Esempi

::: example ex:inv-ellipsoid (Un ellissoide)
Sia $F(x, y, z) = x^2 + 2y^2 + 3z^2$. Il suo gradiente $(2x, 4y, 6z)$ è nullo solo nell'origine, dove $F = 0$. Quindi ogni valore $c \ne 0$ è un valore regolare, e per $c > 0$ l'insieme di livello è un ellissoide. Prendiamo $c = 6$ e $\mathbf{a} = (1, 1, 1)$. Allora $\nabla F(\mathbf{a}) = (2, 4, 6)$, e
$$ T_{\mathbf{a}}S = \{ \mathbf{v} : 2v_1 + 4v_2 + 6v_3 = 0 \} = \{ \mathbf{v} : v_1 + 2v_2 + 3v_3 = 0 \} . $$
Il piano tangente $\mathbf{a} + T_{\mathbf{a}}S$ è $x + 2y + 3z = 6$, come nella @fig:inv-level-surface. Poiché $F_z(\mathbf{a}) = 6 \ne 0$, vicino ad $\mathbf{a}$ l'ellissoide è il grafico $z = \varphi(x, y)$, qui $\varphi(x, y) = \sqrt{(6 - x^2 - 2y^2)/3}$, e
$$ \frac{\partial \varphi}{\partial x}(1, 1) = -\frac{F_x}{F_z} = -\frac13, \qquad \frac{\partial \varphi}{\partial y}(1, 1) = -\frac{F_y}{F_z} = -\frac23 . $$
Il piano tangente al grafico, $z = 1 - \tfrac13(x - 1) - \tfrac23(y - 1)$, è lo stesso piano.
:::

::: figure fig:inv-level-surface {fig=n2-level-surface width=0.6}
L'ellissoide $x^2 + 2y^2 + 3z^2 = 6$, un insieme di livello di un valore regolare. In $\mathbf{a} = (1, 1, 1)$ il gradiente $(2, 4, 6)$ è normale alla superficie, e il piano tangente $x + 2y + 3z = 6$ la tocca.
:::

::: example ex:inv-lemniscate (Una curva a forma di otto)
Sia $F(x, y) = (x^2 + y^2)^2 - 2(x^2 - y^2)$. Il suo gradiente è
$$ \nabla F(x, y) = \big( 4x(x^2 + y^2 - 1), \ 4y(x^2 + y^2 + 1) \big) . $$
La seconda componente è nulla solo per $y = 0$, e allora la prima è nulla per $x = 0$ e $x = \pm 1$. Quindi i punti critici sono $(0, 0)$, con $F = 0$, e $(\pm 1, 0)$, con $F = -1$. Ogni valore $c$ diverso da $0$ e $-1$ è regolare. La @fig:inv-figure-eight mostra gli insiemi di livello. Per $c = -0.6$ l'insieme di livello è formato da due ovali, e per $c = 0.6$ è una singola curva chiusa. Entrambi sono curve lisce, con una retta tangente in ogni punto.

L'insieme di livello $F = 0$ è la lemniscata di Bernoulli, una curva a forma di otto. Vicino all'origine $F(x, y) = -2(x^2 - y^2) + (x^2 + y^2)^2$, e la curva assomiglia alle due rette $y = \pm x$. Non è un grafico su nessuno dei due assi vicino a $(0, 0)$. Le velocità delle curve per l'origine appartenenti all'insieme includono $(1, 1)$ e $(1, -1)$, ma non la loro somma $(2, 0)$. Infatti, per una curva $\boldsymbol{\gamma}$ di classe $C^1$ nella lemniscata con $\boldsymbol{\gamma}(0) = \mathbf{0}$ e $\boldsymbol{\gamma}'(0) = \mathbf{v}$, dividiamo $F(\boldsymbol{\gamma}(t)) = 0$ per $t^2$ e facciamo tendere $t \to 0$. Si ottiene $v_1^2 = v_2^2$. Quindi i vettori tangenti nell'origine non formano un sottospazio. L'insieme di livello $F = -1$ è formato dai due punti $(\pm 1, 0)$, che non è affatto una curva.
:::

::: figure fig:inv-figure-eight {fig=n2-figure-eight width=0.75}
Curve di livello di $F(x, y) = (x^2 + y^2)^2 - 2(x^2 - y^2)$. Il livello $0$ è la lemniscata, che incrocia se stessa nel punto critico $(0, 0)$. I livelli regolari $-0.6$ (due ovali attorno ai punti di minimo $(\pm 1, 0)$) e $0.6$ (una curva) sono curve lisce.
:::

::: example ex:inv-cone (Un cono)
L'insieme di livello $x^2 + y^2 - z^2 = 0$ è un cono doppio. Il gradiente $(2x, 2y, -2z)$ è nullo nel vertice $\mathbf{0}$, quindi $0$ non è un valore regolare. Ogni retta $t\mathbf{v}$ con $v_1^2 + v_2^2 = v_3^2$ appartiene al cono, quindi ogni $\mathbf{v}$ di questo tipo è un vettore tangente nel vertice. Altri vettori non lo sono: una curva di classe $C^1$ nel cono con $\boldsymbol{\gamma}(0) = \mathbf{0}$ soddisfa $\gamma_1(t)^2 + \gamma_2(t)^2 = \gamma_3(t)^2$, e dividendo per $t^2$ e facendo tendere $t \to 0$ si ottiene $v_1^2 + v_2^2 = v_3^2$. Quindi i vettori tangenti nel vertice formano il cono stesso, che non è un sottospazio. In ogni altro punto del cono il gradiente non è nullo, e il cono è una superficie liscia in quel punto.
:::

::: check chk:inv-level-sets
1. Trova i valori critici di $F(x, y) = x^3 - 3x - y^2$. Per quali $c$ l'insieme di livello $F = c$ è una curva liscia in ogni suo punto?
2. Sia $\mathbf{F}(x, y, z) = (x^2 + y^2 - z^2, \ z)$. Dimostra che $(0, \sqrt2)$ è un valore regolare di $\mathbf{F}$, e trova lo spazio tangente dell'insieme di livello $\mathbf{F} = (0, \sqrt2)$ in $(1, 1, \sqrt2)$.
:::
