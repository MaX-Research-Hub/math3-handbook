---
title: Esercizi
source: content/G1-topology/07-urysohn-tietze/exercises.md
source_hash: "27a30cc1"
translator: agent
reviewed_by: ""
---

::: exercise exr:ury-metric-formula {level=1}
In $\mathbb{R}$, siano $A = (-\infty, 0]$ e $B = [2, 3]$. Scrivi la funzione $g(x) = d(x, A)/(d(x, A) + d(x, B))$ della @sec:ury-metric come formula su ogni intervallo e disegna il suo grafico. Trova gli insiemi $\{ g < r \}$ per $r = \tfrac14, \tfrac12, \tfrac34$.
:::

::: exercise exr:ury-partition-03 {level=1}
Sia $X = [0, 3]$ con il ricoprimento aperto $U_1 = [0, 2)$ e $U_2 = (1, 3]$. Trova una partizione dell'unità $\varphi_1, \varphi_2$ subordinata a questo ricoprimento, con ogni $\varphi_i$ lineare su ognuno degli intervalli $[0, \tfrac54]$, $[\tfrac54, \tfrac74]$ e $[\tfrac74, 3]$.
:::

::: exercise exr:ury-supports {level=1}
Trova il supporto di ogni funzione $\mathbb{R} \to \mathbb{R}$.

1. $f(x) = \max(0, 1 - |x|)$.
2. $f(x) = x \sin(1/x)$ per $x \ne 0$, e $f(0) = 0$.
3. $f(x) = 0$ per $x \le 0$, e $f(x) = x^2$ per $x > 0$.
:::

::: exercise exr:ury-converse-proof {level=2}
Dimostra la @prop:ury-converse. Usa gli insiemi $\{ f < \tfrac12 \}$ e $\{ f > \tfrac12 \}$.
:::

::: exercise exr:ury-cr-regular {level=2}
Dimostra la parte 2 della @prop:ury-hierarchy: uno spazio completamente regolare è regolare.
:::

::: exercise exr:ury-extend-gap {level=2}
Sia $A = \{ 0, 1 \} \cup [2, 3]$ e sia $f \colon A \to [-1, 1]$ data da $f(0) = 1$, $f(1) = -1$ e $f(x) = 2x - 5$ su $[2, 3]$. Trova un prolungamento continuo $F \colon \mathbb{R} \to [-1, 1]$ con il metodo dell'@ex:ury-line, e un secondo che non sia lineare sull'intervallo $(0, 1)$.
:::

::: exercise exr:ury-tietze-normal {level=2}
Sia $X$ uno spazio $T_1$ in cui ogni funzione continua da un insieme chiuso a $[0, 1]$ si prolunga a una funzione continua su $X$. Dimostra che $X$ è normale. (Usa l'insieme chiuso $A \cup B$.)
:::

::: exercise exr:ury-sorgenfrey-cr {level=2}
Dimostra che la retta di Sorgenfrey è completamente regolare, con la funzione uguale a $0$ su un insieme della base $[a, b)$ e a $1$ altrove. Perché questa funzione non è continua su $\mathbb{R}$?
:::

::: exercise exr:ury-dyadic-compute {level=2 compute=true}
Usa il programma dell'@alg:ury-dyadic sulla griglia di larghezza $120$ e altezza $60$, con le strisce $A = \{ x \le 5 \}$ e $B = \{ x \ge 114 \}$.

1. Esegui il programma con profondità $3$ e con profondità $6$. Dimostra che la funzione dipende solo da $x$.
2. Dimostra che con profondità $7$ deve fermarsi con un errore. Ogni insieme $U_{k+1}$ contiene la chiusura di $U_k$, quindi ha almeno una colonna in più.
3. Confronta la funzione di profondità $6$ con $(x - 5)/109$, la funzione metrica della @sec:ury-metric con la distanza misurata in passi.
:::

::: exercise exr:ury-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che due insiemi chiusi disgiunti di uno spazio normale sono contenuti in insiemi aperti disgiunti, con il lemma di Urysohn `exists_continuous_zero_one_of_isClosed`, che dà una funzione `f : C(X, ℝ)` che vale $0$ sul primo insieme, $1$ sul secondo e assume valori in $[0, 1]$.
:::

::: lean exr:ury-lean
:::

::: exercise exr:ury-manifold-proof {level=3}
Dimostra il @thm:ury-manifold-embedding con l'applicazione $F$ della @sec:ury-partitions.

1. Dimostra che $\varphi_i h_i$, posta uguale a $0$ fuori da $U_i$, è continua su $X$. Usa gli insiemi aperti $U_i$ e $X \setminus \operatorname{supp} \varphi_i$ e il @thm:tmap-pasting.
2. Dimostra che $F$ è iniettiva. Se $F(x) = F(y)$, prendi $i$ tale che $\varphi_i(x) > 0$.
3. Concludi con il @thm:tcpt-homeomorphism.
:::

::: exercise exr:ury-cube-proof {level=3}
Dimostra il @thm:ury-cube-embedding.

1. Dimostra che $[0, 1]^J$ è completamente regolare, e deducine il verso facile.
2. Sia $X$ completamente regolare e sia $e$ l'applicazione della @sec:ury-completely-regular. Dimostra che $e$ è iniettiva.
3. Sia $U$ un insieme aperto di $X$ e sia $x \in U$. Scegli $f$ con $f(x) = 0$ e $f = 1$ fuori da $U$. Dimostra che $e(U)$ contiene l'insieme dei punti $e(y)$ con $p_f(e(y)) < 1$. Deducine che $e$ è un'immersione.
:::

::: exercise exr:ury-moore-cr {level=3}
Dimostra che il piano di Moore è completamente regolare. Per un punto $p = (a, 0)$ dell'asse e l'insieme della base $\{ p \} \cup D$, dove $D$ è il disco aperto di raggio $\varepsilon$ centrato in $(a, \varepsilon)$, poni $f(p) = 0$ e
$$ f(u, v) = \min \Big( 1, \frac{(u - a)^2 + v^2}{2 \varepsilon v} \Big) $$
negli altri punti del piano sopra l'asse, e $f = 1$ negli altri punti dell'asse. Dimostra che $f$ è continua, che $f < 1$ esattamente su $\{ p \} \cup D$, e tratta i punti sopra l'asse.
:::

::: exercise exr:ury-urysohn-paper {level=4 source=urysohn1925}
Il lemma di Urysohn compare nella sua memoria sulla potenza degli insiemi connessi, pubblicata nel 1925, dopo la sua morte nell'agosto 1924. Lo usò per contare i punti di uno spazio connesso.

1. Sia $X$ uno spazio normale connesso con due punti $x \ne y$. Dimostra che $X$ ha almeno $\mathfrak{c}$ punti. Usa una funzione di Urysohn per $\{ x \}$ e $\{ y \}$, e dimostra che è suriettiva su $[0, 1]$.
2. Deducine che uno spazio regolare connesso e numerabile ha al più un punto. Usa il @thm:sax-lindelof-normal.
3. Urysohn diede anche uno spazio di Hausdorff connesso e numerabile. Perché questo non contraddice la parte 2?
:::

::: exercise exr:ury-tietze-paper {level=4 source=tietze1915}
L'articolo di Tietze del 1915 dimostra il teorema di prolungamento per un insieme chiuso di uno spazio metrico $X$. Con la metrica c'è una dimostrazione breve con una formula. Sia $A$ un insieme chiuso e non vuoto di $X$ e sia $f \colon A \to [1, 2]$ continua. Poni $F = f$ su $A$ e
$$ F(x) = \inf_{a \in A} \frac{f(a)\, d(x, a)}{d(x, A)} \qquad \text{per } x \notin A . $$

1. Dimostra che $1 \le F \le 2$.
2. Dimostra che $F$ è continua sull'insieme aperto $X \setminus A$.
3. Sia $a_0 \in A$ e $\varepsilon > 0$. Dimostra che $|F(x) - f(a_0)| < \varepsilon$ per $x$ vicino ad $a_0$. Separa l'estremo inferiore nei punti $a$ vicini ad $a_0$ e nei punti lontani.
:::
