---
title: Compattezza locale
source: content/G1-topology/05-compact-spaces/05-tcpt-local.md
source_hash: "629c813a"
translator: agent
reviewed_by: ""
---

La retta $\mathbb{R}$ non è compatta, ma ogni suo punto ha l'intorno compatto $[x - 1, x + 1]$. Molti spazi dell'analisi sono compatti in questo senso locale.

::: definition def:tcpt-locally-compact (Spazio compatto localmente)
Uno spazio topologico $X$ è **compatto localmente** quando ogni punto $x$ di $X$ ha un insieme aperto $U$ e un insieme compatto $K$ con $x \in U \subseteq K$.
:::

::: lean def:tcpt-locally-compact
:::

Ogni spazio compatto è compatto localmente, con $K = X$. Lo sono anche $\mathbb{R}^n$, ogni spazio discreto e ogni sottoinsieme aperto o chiuso di $\mathbb{R}^n$. Lo spazio $\mathbb{Q}$ non è compatto localmente. Supponi che sia $0 \in U \subseteq K$ con $U$ aperto e $K$ compatto. Allora $U$ contiene un insieme $(-\varepsilon, \varepsilon) \cap \mathbb{Q}$. Prendi un irrazionale $\delta < \varepsilon$. L'insieme $[-\delta, \delta] \cap \mathbb{Q}$ è chiuso in $\mathbb{Q}$ e contenuto in $K$, quindi sarebbe compatto per il @thm:tcpt-closed-subset. Non lo è: una successione di suoi punti che tende a $\delta$ in $\mathbb{R}$ non ha sottosuccessioni convergenti nell'insieme, in contraddizione con il @thm:cpt-sequential-equivalence.

Uno spazio di Hausdorff compatto localmente ma non compatto lo è quasi. Aggiungiamo un punto, che chiamiamo $\infty$, e come intorni di $\infty$ prendiamo i complementari degli insiemi compatti.

::: definition def:tcpt-one-point (Compattezza per un punto)
Sia $X$ uno spazio topologico e sia $\infty$ un punto non in $X$. Un sottoinsieme di $X^* = X \cup \{ \infty \}$ è aperto quando è un insieme aperto di $X$, oppure quando ha la forma $X^* \setminus K$ con $K$ sottoinsieme chiuso e compatto di $X$. Lo spazio $X^*$ è la **compattezza per un punto** di $X$.
:::

::: lean def:tcpt-one-point
:::

::: theorem thm:tcpt-one-point (Compattezza per un punto)
Sia $X$ uno spazio topologico.

1. Gli insiemi aperti della @def:tcpt-one-point formano una topologia su $X^*$. Lo spazio $X^*$ è compatto e $X$ ne è un sottospazio aperto.
2. Se $X$ è uno spazio di Hausdorff compatto localmente, allora $X^*$ è uno spazio di Hausdorff.
3. Sia $X$ uno spazio di Hausdorff compatto localmente, sia $Y$ uno spazio di Hausdorff compatto e sia $p \in Y$. Se $h \colon X \to Y \setminus \{ p \}$ è un omeomorfismo, allora $h$ e $\infty \mapsto p$ definiscono un omeomorfismo $X^* \to Y$.
:::

::: proof
1. L'insieme vuoto e $X^* = X^* \setminus \varnothing$ sono aperti. Per due insiemi del secondo tipo, $(X^* \setminus K_1) \cap (X^* \setminus K_2) = X^* \setminus (K_1 \cup K_2)$, e un'unione finita di insiemi chiusi compatti è chiusa e compatta. Per $U$ aperto in $X$ vale $U \cap (X^* \setminus K) = U \setminus K$, che è aperto in $X$. Per le unioni, un'unione di insiemi aperti di $X$ è aperta in $X$. Un'unione di insiemi $X^* \setminus K_i$ è $X^* \setminus \bigcap_i K_i$, e $\bigcap_i K_i$ è chiuso in ogni $K_i$, quindi compatto per il @thm:tcpt-closed-subset. Infine $(X^* \setminus K) \cup U = X^* \setminus (K \setminus U)$, e $K \setminus U$ è chiuso e compatto. Un'unione di insiemi aperti dei due tipi si riduce a questi casi. Gli insiemi aperti di $X^*$ contenuti in $X$ sono gli insiemi aperti di $X$, quindi $X$ è un sottospazio aperto. Dato un ricoprimento aperto di $X^*$, un suo insieme $X^* \setminus K$ contiene $\infty$, e un numero finito di altri insiemi ricopre $K$.
2. Due punti di $X$ appartengono a insiemi aperti disgiunti di $X$. Per $x \in X$ e $\infty$, prendi $U$ aperto e $K$ compatto con $x \in U \subseteq K$. L'insieme $K$ è chiuso per il @thm:tcpt-compact-closed, quindi $U$ e $X^* \setminus K$ sono insiemi aperti disgiunti attorno a $x$ e $\infty$.
3. Sia $g \colon X^* \to Y$ la bigezione dell'enunciato. Un insieme $V \subseteq Y$ con $p \notin V$ è aperto in $Y$ esattamente quando è aperto in $Y \setminus \{ p \}$, quindi esattamente quando $g^{-1}(V)$ è aperto in $X$. Sia $p \in V$ e sia $C = Y \setminus V$. Se $V$ è aperto, allora $C$ è chiuso in $Y$, quindi è compatto, e $g^{-1}(C) = h^{-1}(C)$ è un sottoinsieme compatto di $X$, chiuso poiché $X$ è uno spazio di Hausdorff. Se $g^{-1}(C)$ è compatto, allora anche $C = h(g^{-1}(C))$ lo è, ed è chiuso nello spazio di Hausdorff $Y$. Quindi $V$ è aperto esattamente quando $g^{-1}(V) = X^* \setminus g^{-1}(C)$ è aperto, e $g$ è un omeomorfismo.
:::

::: lean thm:tcpt-one-point
:::

Quando $X$ è compatto, l'insieme $X^* \setminus X = \{ \infty \}$ è aperto, e $\infty$ è un punto isolato. Quindi la costruzione è interessante solo per spazi non compatti. Allora $X$ è denso in $X^*$, poiché ogni insieme aperto attorno a $\infty$ incontra $X$.

::: proposition prop:tcpt-sphere (Sfere)
Per $n \ge 1$ la compattezza per un punto di $\mathbb{R}^n$ è omeomorfa alla sfera $S^n = \{ (u, v) \in \mathbb{R}^n \times \mathbb{R} : |u|^2 + v^2 = 1 \}$.
:::

::: proof
Sia $N = (0, 1)$ il polo nord. L'applicazione $\sigma(u, v) = u / (1 - v)$ da $S^n \setminus \{ N \}$ a $\mathbb{R}^n$ è continua. Come nella @prop:tmap-stereographic, che tratta il caso $n = 1$, un calcolo diretto mostra che è una bigezione, con inversa continua
$$ \tau(t) = \Big( \frac{2 t}{|t|^2 + 1}, \frac{|t|^2 - 1}{|t|^2 + 1} \Big) . $$
La sfera è chiusa e limitata in $\mathbb{R}^{n + 1}$, quindi è compatta e di Hausdorff. Ora basta il punto 3 del @thm:tcpt-one-point con $h = \tau$.
:::

::: lean prop:tcpt-sphere
:::

La @fig:tcpt-sphere mostra l'applicazione per $n = 2$. I punti del piano lontani da $0$ vanno in punti della sfera vicini a $N$, quindi il punto all'infinito va in $N$. Per $n = 2$ questa è la sfera di Riemann dell'analisi complessa.

::: figure fig:tcpt-sphere {fig=g1-tcpt-sphere width=0.8}
La proiezione stereografica dal polo nord $N$. La retta da $N$ per un punto $t$ del piano incontra la sfera in un altro punto $\tau(t)$. Le circonferenze di raggio $1/2$, $1$ e $2$ attorno a $0$ vanno in circonferenze della sfera che si avvicinano a $N$.
:::

Un secondo esempio è $\mathbb{N}$ con la topologia discreta. I suoi insiemi compatti sono quelli finiti, quindi gli insiemi aperti attorno a $\infty$ sono quelli che contengono $\infty$ e tutti i numeri tranne un numero finito. Il sottospazio $L = \{ 1/n : n \ge 1 \} \cup \{ 0 \}$ di $\mathbb{R}$ è compatto e di Hausdorff, e $n \mapsto 1/(n + 1)$ è un omeomorfismo da $\mathbb{N}$ su $L \setminus \{ 0 \}$. Per il punto 3 del teorema, $\mathbb{N}^*$ è omeomorfo a $L$, come mostra la @fig:tcpt-onepoint-n.

::: figure fig:tcpt-onepoint-n {fig=g1-tcpt-onepoint-n width=0.9}
In alto: lo spazio discreto $\mathbb{N}$, con il punto $\infty$ aggiunto a destra. In basso: il sottospazio $\{ 1/n \} \cup \{ 0 \}$ di $\mathbb{R}$. L'applicazione con $n \mapsto 1/(n + 1)$ e $\infty \mapsto 0$ è un omeomorfismo; un insieme aperto attorno a $\infty$ contiene tutti tranne un numero finito di punti.
:::

::: check chk:tcpt-local
1. L'insieme $[0, 1) \cup \{ 2 \}$, come sottospazio di $\mathbb{R}$, è compatto localmente?
2. Descrivi la compattezza per un punto di $[0, 1)$.
3. Dimostra che $\mathbb{N}^*$ è uno spazio di Hausdorff direttamente dalla @def:tcpt-one-point.
:::
