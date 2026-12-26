---
title: Il teorema del gradiente
source: content/N2-multivariable-calculus/12-line-integrals/04-li-gradient.md
source_hash: "3b35a434"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale del calcolo dice che $\int_a^b g'(t) \, dt = g(b) - g(a)$. Per integrare una derivata ci servono solo i valori ai due estremi. Lo stesso vale per gli integrali di linea: se il campo è un gradiente, l'integrale di linea dipende solo dal punto iniziale e da quello finale della curva. Questo è il **teorema del gradiente**, chiamato anche teorema fondamentale per gli integrali di linea.

::: theorem thm:gradient-theorem (Teorema del gradiente)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $f \colon U \to \mathbb{R}$ di classe $C^1$ e sia $\boldsymbol{\gamma} \colon [a, b] \to U$ una curva liscia a tratti. Allora
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$ {#eq:li-gradient-theorem}
In particolare l'integrale di linea di $\nabla f$ lungo ogni curva chiusa liscia a tratti in $U$ è 0.
:::

::: proof
Supponiamo dapprima che $\boldsymbol{\gamma}$ sia di classe $C^1$ su $[a, b]$. Sia $g(t) = f(\boldsymbol{\gamma}(t))$. Per la regola della catena (@thm:chain-rule-rn), $g$ è derivabile e
$$ g'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) . $$
Il secondo membro è continuo in $t$, poiché $\nabla f$, $\boldsymbol{\gamma}$ e $\boldsymbol{\gamma}'$ sono continue. Quindi $g$ è di classe $C^1$ e, per il secondo teorema fondamentale (@thm:ftc-second),
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = \int_a^b g'(t) \, dt = g(b) - g(a) = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$
Agli estremi dell'intervallo la derivata di $\boldsymbol{\gamma}$ è unilaterale, e lo è anche quella di $g$. Questo non cambia il ragionamento.

Ora sia $\boldsymbol{\gamma}$ liscia a tratti con partizione $t_0 < t_1 < \dots < t_k$. Applichiamo il primo caso a ogni pezzo e sommiamo:
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = \sum_{i=1}^k \big( f(\boldsymbol{\gamma}(t_i)) - f(\boldsymbol{\gamma}(t_{i-1})) \big) = f(\boldsymbol{\gamma}(t_k)) - f(\boldsymbol{\gamma}(t_0)) . $$
La somma è telescopica: ogni valore interno viene aggiunto una volta e sottratto una volta. Se $\boldsymbol{\gamma}$ è chiusa, i due estremi coincidono e il risultato è 0.
:::

::: lean thm:gradient-theorem
:::

La @fig:li-gradient-contours mostra il teorema in azione. Il gradiente è ortogonale alle curve di livello di $f$ e punta verso i valori più alti. Lungo una curva si guadagna $\nabla f \cdot \boldsymbol{\gamma}' \, dt$ in ogni breve istante, che è la variazione di $f$ lungo quel breve pezzo.

::: figure fig:li-gradient-contours {fig=n2-gradient-field-contours width=0.85}
Il campo gradiente di $f(x, y) = \frac{x^2}{2} + y^2$ con le curve di livello di $f$. Due curve partono da $A = (1, 0)$, dove $f = 0.5$, e arrivano a $B = (-1, \sqrt{1.5})$, dove $f = 2$. Le frecce di $\nabla f$ attraversano le curve di livello ad angolo retto. Lungo ciascuna curva l'integrale di linea di $\nabla f$ vale $f(B) - f(A) = 1.5$.
:::

::: example ex:li-gradient-check (Usare un potenziale)
Sia $\mathbf{F}(x, y) = (2xy, \, x^2 + 3y^2)$ e sia $\boldsymbol{\gamma}(t) = (\cos t, \, t^2)$ per $0 \le t \le \pi$. Un calcolo diretto richiede l'integrale di $-2t^2 \cos t \sin t + 2t(\cos^2 t + 3t^4)$, che è lungo. Ma $\mathbf{F} = \nabla f$ con $f(x, y) = x^2 y + y^3$, poiché $\partial f / \partial x = 2xy$ e $\partial f / \partial y = x^2 + 3y^2$. La curva parte da $(1, 0)$ e finisce in $(-1, \pi^2)$, quindi
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = f(-1, \pi^2) - f(1, 0) = \pi^2 + \pi^6 \approx 971.2 . $$
:::

Per trovare $f$ in un esempio come questo, integriamo la prima componente rispetto a $x$: $\int 2xy \, dx = x^2 y + h(y)$, dove $h$ è una funzione di $y$ soltanto. Poi deriviamo rispetto a $y$ e confrontiamo con la seconda componente: $x^2 + h'(y) = x^2 + 3y^2$, quindi $h(y) = y^3$ a meno di una costante. La @sec:li-conservative spiega quando questo metodo funziona.

## Il lavoro di una forza centrale

Un campo di forze $\mathbf{F}$ su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ è un campo centrale se $\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ per una funzione continua $g$ su $(0, \infty)$. È diretto lungo la retta per l'origine e la sua intensità dipende solo dalla distanza $r = \lVert \mathbf{x} \rVert$. Il campo di gravità dell'@ex:li-gravity è un campo centrale con $g(r) = -GMm/r^2$.

::: proposition prop:li-central (I campi centrali hanno un potenziale)
Sia $g$ continua su $(0, \infty)$, sia $h$ una primitiva di $g$ e sia $\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ su $\mathbb{R}^n \setminus \{\mathbf{0}\}$. Allora $\mathbf{F} = \nabla f$ con $f(\mathbf{x}) = h(\lVert \mathbf{x} \rVert)$. Quindi il lavoro di $\mathbf{F}$ lungo una curva liscia a tratti da $\mathbf{p}$ a $\mathbf{q}$ che non passa per $\mathbf{0}$ è $h(\lVert \mathbf{q} \rVert) - h(\lVert \mathbf{p} \rVert)$.
:::

::: proof
La funzione $r(\mathbf{x}) = \lVert \mathbf{x} \rVert = \sqrt{x_1^2 + \dots + x_n^2}$ è di classe $C^1$ su $\mathbb{R}^n \setminus \{\mathbf{0}\}$ con $\partial r / \partial x_i = x_i / r$, quindi $\nabla r = \mathbf{x} / \lVert \mathbf{x} \rVert$. Per la regola della catena $\nabla (h \circ r) = h'(r) \, \nabla r = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert = \mathbf{F}$. Questo gradiente è continuo, quindi $f$ è di classe $C^1$, e il @thm:gradient-theorem dà il lavoro.
:::

::: lean prop:li-central
:::

Per la gravità, $g(r) = -GMm/r^2$ e $h(r) = GMm/r$. Un corpo di massa $m$ che si sposta dalla distanza $r_1$ alla distanza $r_2$ dal centro della Terra riceve il lavoro $GMm(1/r_2 - 1/r_1)$, lungo qualsiasi cammino. Se $r_2 < r_1$ il lavoro è positivo: il corpo cade e guadagna velocità. La funzione $-h(r) = -GMm/r$ è l'energia potenziale della fisica.

::: remark rem:li-energy (Conservazione dell'energia)
Supponiamo che una particella di massa $m$ si muova lungo una curva $\boldsymbol{\gamma}$ di classe $C^2$ sotto una forza $\mathbf{F} = \nabla f$, così che valga la legge di Newton $m \boldsymbol{\gamma}'' = \nabla f(\boldsymbol{\gamma})$. Il lavoro dal tempo $a$ al tempo $b$ è
$$ \int_a^b m \boldsymbol{\gamma}''(t) \cdot \boldsymbol{\gamma}'(t) \, dt = \int_a^b \frac{d}{dt} \Big( \frac{m}{2} \lVert \boldsymbol{\gamma}'(t) \rVert^2 \Big) dt = \frac{m}{2} \lVert \boldsymbol{\gamma}'(b) \rVert^2 - \frac{m}{2} \lVert \boldsymbol{\gamma}'(a) \rVert^2 . $$
Per il @thm:gradient-theorem vale anche $f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$. Quindi la somma $\frac{m}{2} \lVert \boldsymbol{\gamma}' \rVert^2 - f(\boldsymbol{\gamma})$ dell'energia cinetica e dell'energia potenziale ha lo stesso valore in ogni istante. Ecco perché un campo che ammette un potenziale si dice conservativo.
:::

::: pitfall pit:li-gradient-ends
Il teorema del gradiente richiede un potenziale su un insieme aperto che contenga tutta la curva. Il campo angolare della @sec:li-winding è il gradiente dell'angolo polare $\theta$ sul piano privato del semiasse $x$ negativo. Una curva che attraversa questo semiasse esce dall'insieme dove $\theta$ è un potenziale, e la formula $\theta(\text{fine}) - \theta(\text{inizio})$ dà per questa curva una risposta sbagliata.
:::

::: check chk:li-gradient
1. Calcola $\int_{\boldsymbol{\gamma}} y \, dx + x \, dy$ lungo una qualsiasi curva da $(1, 2)$ a $(3, 4)$.
2. Sia $f(x, y, z) = xyz$. Quanto vale il lavoro di $\nabla f$ lungo la circonferenza $(\cos t, \sin t, 1)$, $0 \le t \le 2\pi$?
3. Per quale costante $c$ il campo $(x^2 + c y, \, x)$ è un campo gradiente?
:::
