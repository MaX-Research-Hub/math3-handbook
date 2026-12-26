---
title: Insiemi connessi per cammini
source: content/N2-multivariable-calculus/02-open-sets-continuity/06-top-connected.md
source_hash: "52d954cf"
translator: agent
reviewed_by: ""
---

Il teorema dei valori intermedi di N1 (@thm:intermediate-value) dice che una funzione continua su un intervallo assume ogni valore compreso tra due dei suoi valori. In $\mathbb{R}^n$ l'intervallo diventa un insieme in cui due punti qualsiasi possono essere uniti da un cammino.

::: definition def:path-connected (Cammino e insieme connesso per cammini)
Un **cammino** in un insieme $A \subseteq \mathbb{R}^n$ è una funzione continua $\boldsymbol{\gamma} \colon [0, 1] \to A$. Unisce il suo punto iniziale $\boldsymbol{\gamma}(0)$ al suo punto finale $\boldsymbol{\gamma}(1)$. L'insieme $A$ è **connesso per cammini** se due punti qualsiasi di $A$ sono uniti da un cammino in $A$.
:::

::: lean def:path-connected
:::

Il segmento da $\mathbf{a}$ a $\mathbf{b}$ è il cammino $\boldsymbol{\gamma}(t) = (1 - t)\mathbf{a} + t\mathbf{b}$, che è continuo per la @prop:top-continuity-rules. Un insieme $A$ è un **insieme convesso** se contiene il segmento tra due suoi punti qualsiasi. Gli insiemi convessi sono connessi per cammini. Ogni palla è convessa: se $\mathbf{a}, \mathbf{b} \in B(\mathbf{c}, r)$ e $0 \le t \le 1$, allora
$$ \lVert (1 - t)\mathbf{a} + t\mathbf{b} - \mathbf{c} \rVert \le (1 - t)\lVert \mathbf{a} - \mathbf{c} \rVert + t \lVert \mathbf{b} - \mathbf{c} \rVert < r . $$
Anche le scatole, i semispazi e $\mathbb{R}^n$ sono convessi. La corona circolare $\{1 < \lVert \mathbf{x} \rVert < 2\}$ in $\mathbb{R}^2$ non è convessa, ma è connessa per cammini: si percorre un raggio fino alla circonferenza di raggio $3/2$, poi lungo la circonferenza, poi lungo un raggio, come nella @fig:top-path-connected (a). Per $n \ge 2$ l'insieme $\mathbb{R}^n \setminus \{\mathbf{0}\}$ è connesso per cammini nello stesso modo. Per $n = 1$ è $(-\infty, 0) \cup (0, \infty)$, e non lo è, per la proposizione seguente.

::: figure fig:top-path-connected {fig=n2-path-connected width=0.85}
(a) Un insieme connesso per cammini nel piano, una corona circolare, con un cammino che unisce due suoi punti attorno al buco. (b) L'insieme $\{(x, y) : |x| \ge 1\}$ di due semipiani chiusi non è connesso per cammini. Un cammino da un punto con $x \le -1$ a un punto con $x \ge 1$ deve attraversare la striscia $|x| < 1$.
:::

::: proposition prop:path-connected-ivt (Valori intermedi su insiemi connessi per cammini)
Sia $A \subseteq \mathbb{R}^n$ connesso per cammini e sia $f \colon A \to \mathbb{R}$ continua. Se $\mathbf{a}, \mathbf{b} \in A$ e $c$ è un numero compreso tra $f(\mathbf{a})$ e $f(\mathbf{b})$, allora $f(\mathbf{x}) = c$ per qualche $\mathbf{x} \in A$.
:::

::: proof
Sia $\boldsymbol{\gamma}$ un cammino in $A$ da $\mathbf{a}$ a $\mathbf{b}$. La funzione $g = f \circ \boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}$ è continua per la @prop:top-continuity-rules, con $g(0) = f(\mathbf{a})$ e $g(1) = f(\mathbf{b})$. Per il @thm:intermediate-value esiste un $t \in [0, 1]$ tale che $g(t) = c$. Prendiamo $\mathbf{x} = \boldsymbol{\gamma}(t)$.
:::

::: lean prop:path-connected-ivt
:::

La proposizione permette di dimostrare che un insieme non è connesso per cammini. Sull'insieme $A = \{(x, y) : |x| \ge 1\}$ della @fig:top-path-connected (b), la funzione $f(x, y) = x$ assume i valori $-1$ e $1$ ma non il valore 0. Quindi $A$ non è connesso per cammini. Allo stesso modo, l'insieme $\{(x, y) : xy \ne 0\}$, il piano privato dei due assi, non è connesso per cammini: $f(x, y) = xy$ assume i valori $\pm 1$ ma non 0.

::: example ex:top-sphere-antipodal (Temperature su una circonferenza)
Sia $f$ una funzione continua sulla circonferenza unitaria $S^1 \subseteq \mathbb{R}^2$, come la temperatura lungo l'equatore. Allora esiste un punto $\mathbf{x}$ tale che $f(\mathbf{x}) = f(-\mathbf{x})$. Sia $g(\mathbf{x}) = f(\mathbf{x}) - f(-\mathbf{x})$. Allora $g(-\mathbf{x}) = -g(\mathbf{x})$, quindi per ogni punto $\mathbf{x}_0$ i valori $g(\mathbf{x}_0)$ e $g(-\mathbf{x}_0)$ hanno segni opposti oppure sono nulli. La circonferenza è connessa per cammini, quindi $g$ ha uno zero per la @prop:path-connected-ivt.
:::

::: remark rem:top-connected (Insiemi connessi)
Un insieme $A$ è [connesso]{.idx} se non è l'unione di due insiemi non vuoti e disgiunti, ciascuno aperto rispetto ad $A$. Ogni insieme connesso per cammini è connesso, e per gli insiemi aperti di $\mathbb{R}^n$ le due nozioni coincidono (@exr:top-open-connected). La maggior parte dei libri di topologia inizia con la connettività, poiché usa solo insiemi aperti. In questo libro bastano i cammini.
:::

::: check chk:top-connected
1. L'insieme $\{(x, y) : y > x^2\}$ è convesso? È connesso per cammini?
2. L'insieme $\{(x, y) : x^2 - y^2 \ne 0\}$ è connesso per cammini? Usa la funzione $x^2 - y^2$.
:::
