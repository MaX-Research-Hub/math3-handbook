---
title: Esercizi
source: content/N3-real-analysis/04-compactness/exercises.md
source_hash: "15844c09"
translator: agent
reviewed_by: ""
---

::: exercise exr:cpt-which-compact {level=1}
Decidi quali di questi insiemi sono compatti, con le metriche usuali.

1. In $\mathbb{R}$: $[0, 1] \cup [2, 3]$, $\mathbb{Q} \cap [0, 1]$, $[0, \infty)$ e $\{ (-1)^n + 1/n : n \ge 1 \}$.
2. In $\mathbb{R}^2$: la circonferenza unitaria, l'arco $\{ (x, x^2) : |x| \le 1 \}$, il disco aperto unitario, il triangolo chiuso con vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$ e l'insieme $\{ (x, y) : xy \ge 1 \}$.
3. Per ogni insieme del punto 1 che non è compatto, trova il più piccolo insieme compatto che lo contiene, se esiste.
:::

::: exercise exr:cpt-finite-subcover {level=1}
1. Dimostra che l'intervallo $(-1, \tfrac12)$ e gli intervalli $(1/n, 2)$ con $n \ge 1$ formano un ricoprimento aperto di $[0, 1]$ e trova un sottoricoprimento finito con due elementi.
2. Dimostra che gli intervalli $(-1, 1 - 1/n)$ con $n \ge 1$ ricoprono $[0, 1)$ e che nessuna sottofamiglia finita lo ricopre.
3. Per ogni $x \in [0, 1]$ sia $r(x) = 0.06 + 0.08x$, come nella @fig:cpt-opening. Poni $x_0 = 0$ e $x_{j+1} = x_j + r(x_j)$. Dimostra che gli intervalli $(x_j - r(x_j), x_j + r(x_j))$ per $j = 0, 1, \dots$ ricoprono $[0, x_J]$ per ogni $J$. Dimostra che $x_j \ge 0.06j$ e trova il più piccolo $J$ tale che $x_J + r(x_J) > 1$.
:::

::: exercise exr:cpt-ternary-quarter {level=1}
1. Trova le cifre ternarie di $\tfrac14$ e di $\tfrac34$ e deduci che entrambi i numeri appartengono all'insieme di Cantor.
2. Dimostra che gli estremi degli intervalli degli stadi $C_n$ sono i numeri $k/3^n$ in $C$. Dimostra che $\tfrac14$ non è estremo di nessuno di questi intervalli.
:::

::: exercise exr:cpt-union {level=2}
Sia $X$ uno spazio metrico.

1. Dimostra che un'unione di un numero finito di insiemi compatti di $X$ è compatta, usando i ricoprimenti aperti.
2. Dimostra che l'intersezione di qualsiasi famiglia non vuota di insiemi compatti di $X$ è compatta.
3. Trova una quantità numerabile di insiemi compatti di $\mathbb{R}$ la cui unione non è compatta.
4. Sia $K$ compatto e $F$ chiuso in $X$. Dimostra che $K \cap F$ è compatto.
:::

::: exercise exr:cpt-separable {level=2}
1. Dimostra che ogni spazio metrico totalmente limitato è separabile.
2. Dimostra che $\mathbb{R}$ è separabile ma non totalmente limitato.
3. Dimostra che la palla unitaria chiusa di $\ell^\infty$ contiene una quantità non numerabile di punti a distanza $1$ a due a due. Deduci che non è totalmente limitato, e quindi non è compatto.
:::

::: exercise exr:cpt-cantor-uncountable {level=2}
1. Usa la biiezione $\varphi$ dell'@eq:cpt-cantor-map e il @thm:cantor-diagonal per dare una seconda dimostrazione che l'insieme di Cantor è non numerabile.
2. Dimostra che l'insieme degli estremi degli intervalli di tutti gli stadi $C_n$ è numerabile. Deduci che la maggior parte dei punti di $C$ non sono estremi.
:::

::: exercise exr:cpt-l1-ball {level=2}
Sia $B$ la palla unitaria chiusa di $\ell^1$.

1. Dimostra che $B$ non è compatta, usando i versori.
2. Sia $U_0$ l'insieme degli $x \in \ell^1$ con $|x_k| < \tfrac12$ per ogni $k$ e sia $U_n$ l'insieme degli $x$ con $|x_n| > \tfrac13$. Dimostra che questi insiemi sono aperti in $\ell^1$ e ricoprono $B$, e che nessuna sottofamiglia finita ricopre $B$.
3. Dimostra che l'insieme degli $x \in \ell^1$ con $|x_n| \le 2^{-n}$ per ogni $n$ è compatto.
:::

::: exercise exr:cpt-discrete {level=2}
1. Dimostra che uno spazio metrico con la metrica discreta è compatto esattamente quando è finito.
2. Sia $K$ un insieme compatto di uno spazio metrico in cui ogni punto è un punto isolato di $K$. Dimostra che $K$ è finito.
3. Dimostra che uno spazio metrico compatto infinito ha un punto che non è isolato.
:::

::: exercise exr:cpt-compact-lean {level=2 lean=true}
In Mathlib, `IsCompact s` afferma che ogni ricoprimento aperto dell'insieme `s` ha un sottoricoprimento finito, e `Bornology.IsBounded s` afferma che `s` è limitato. Dimostra in Lean che `Set.Icc (0 : ℝ) 1` è compatto, con `isCompact_Icc`. Poi dimostra che un insieme compatto di uno spazio metrico è chiuso e limitato, con `IsCompact.isClosed` e `IsCompact.isBounded`, e che un insieme chiuso e limitato di $\mathbb{R}$ è compatto, con `Metric.isCompact_of_isClosed_isBounded`.
:::

::: lean exr:cpt-compact-lean
:::

::: exercise exr:cpt-lebesgue-fails {level=2}
1. Dimostra che il ricoprimento di $(0, 1]$ dato dagli intervalli $(1/n, 2)$ non ha numero di Lebesgue.
2. Sia $A = \{ n : n \ge 2 \} \cup \{ n + 1/n : n \ge 2 \}$ in $\mathbb{R}$. Dimostra che $A$ è chiuso. Ricopri ogni punto di $A$ con un intervallo aperto che non contiene alcun altro punto di $A$ e dimostra che questo ricoprimento non ha numero di Lebesgue.
3. Sia $X$ uno spazio metrico totalmente limitato in cui ogni ricoprimento aperto ha un numero di Lebesgue. Dimostra che $X$ è compatto.
:::

::: exercise exr:cpt-tb-cauchy-subsequence {level=3}
1. Dimostra che un insieme $A$ di uno spazio metrico è totalmente limitato esattamente quando ogni successione in $A$ ha una sottosuccessione di Cauchy.
2. Deduci che uno spazio metrico è totalmente limitato esattamente quando il suo completamento (@def:cmpl-completion) è compatto.
3. Dimostra che $\mathbb{Q} \cap [0, 1]$ è totalmente limitato e trova il suo completamento.
:::

::: exercise exr:cpt-hilbert-diagonal {level=3}
Sia $H$ il cubo di Hilbert della @def:cpt-hilbert-cube.

1. Dimostra che una successione $(x^{(k)})$ di $H$ converge a $x \in H$ rispetto a $d_2$ esattamente quando $x^{(k)}_n \to x_n$ per ogni $n$.
2. Deduci dal @thm:cpt-countable-product una seconda dimostrazione che $H$ è compatto.
3. Dimostra che il punto 1 non vale sulla palla unitaria chiusa di $\ell^2$: trova una successione di essa in cui ogni termine converge ma che non converge rispetto a $d_2$.
:::

::: exercise exr:cpt-l2-tails {level=3}
Sia $K \subseteq \ell^2$. Diciamo che $K$ ha code uniformemente piccole quando per ogni $\varepsilon > 0$ esiste un $N$ tale che $\sum_{n > N} x_n^2 < \varepsilon^2$ per ogni $x \in K$.

1. Dimostra che se $K$ è chiuso, limitato e ha code uniformemente piccole, allora $K$ è compatto.
2. Dimostra che un insieme compatto di $\ell^2$ ha code uniformemente piccole. Usa una $\varepsilon$-rete finita.
3. Sia $c_n \ge 0$. Dimostra che l'insieme degli $x \in \ell^2$ con $|x_n| \le c_n$ per ogni $n$ è compatto esattamente quando $\sum c_n^2$ converge.
:::

::: exercise exr:cpt-box-dimension {level=3}
Sia $N(s)$ il minor numero di intervalli di lunghezza $s$ che ricoprono l'insieme di Cantor $C$.

1. Mostra che $N(s)$ non cresce al crescere di $s$. Per $3^{-n-1} \le s \le 3^{-n}$, usa l'@eq:cpt-cantor-boxes per stimare $\log N(s) / \log(1/s)$ da entrambe le parti, e mostra che tende a $\log 2 / \log 3$ per $s \to 0$.
2. Sia $D_0 = [0, 1]$ e sia $D_{n+1}$ l'insieme che si ottiene da $D_n$ conservando i quarti esterni di ogni intervallo, così che $D_1 = [0, \tfrac14] \cup [\tfrac34, 1]$. Mostra che $D = \bigcap_n D_n$ è compatto e non numerabile, e che il limite del punto 1 per $D$ è $\tfrac12$.
:::

::: exercise exr:cpt-cantor-sum {level=3}
1. Dimostra che ogni $z \in [0, 1]$ è della forma $(x + y)/2$ per alcuni $x, y \in C$. Scrivi $z$ in base 3 e spezza ogni cifra $0$, $1$ o $2$ come semisomma di due cifre $0$ o $2$.
2. Deduci che $C + C = \{ x + y : x, y \in C \}$ è l'intervallo $[0, 2]$.
3. Dimostra che $C - C = \{ x - y : x, y \in C \}$ è $[-1, 1]$. Usa il fatto che $1 - y \in C$ per $y \in C$.
:::

::: exercise exr:cpt-borel-countable {level=4 source=borel1895}
Il teorema di ricoprimento di Borel afferma che se una quantità numerabile di intervalli aperti $J_1, J_2, \dots$ ricopre un intervallo chiuso e limitato $[a, b]$, allora un numero finito di essi lo ricopre. Dimostra questo risultato usando la completezza di $\mathbb{R}$ e senza il @thm:cpt-heine-borel.

1. Supponi che nessuna sottofamiglia finita ricopra $[a, b]$ e sia $K_n = [a, b] \setminus (J_1 \cup \dots \cup J_n)$. Dimostra che ogni $K_n$ è un insieme chiuso non vuoto e che $K_1 \supseteq K_2 \supseteq \cdots$.
2. Sia $m_n$ il minimo elemento di $K_n$. Dimostra che $m_n$ esiste, che la successione $(m_n)$ non decresce e che il suo limite $m$ appartiene a ogni $K_n$.
3. Giungi a una contraddizione dall'intervallo $J_k$ che contiene $m$.
4. Ogni insieme aperto di $\mathbb{R}$ è un'unione di intervalli aperti con estremi razionali. Usa questo fatto per dedurre dal teorema di Borel che ogni ricoprimento aperto di $[a, b]$ ha un sottoricoprimento finito.
:::

::: exercise exr:cpt-cantor-image {level=4 source=kechris1995}
Sia $K$ uno spazio metrico compatto non vuoto. Una funzione $f \colon C \to K$ è continua per $x_k \to x$ in $C$ implica $f(x_k) \to f(x)$ in $K$. Questo esercizio mostra che esiste una funzione continua da $C$ su $K$.

1. Sia $L$ un insieme compatto non vuoto di $K$ e sia $\varepsilon > 0$. Dimostra che $L$ è l'unione di $2^m$ insiemi chiusi non vuoti di diametro al più $\varepsilon$, per un opportuno $m$, dove gli insiemi possono ripetersi.
2. Costruisci insiemi chiusi non vuoti $K_w \subseteq K$, uno per ogni parola finita $w$ di 0 e 1, con $K_\emptyset = K$, con $K_w = K_{w0} \cup K_{w1}$ e con $\sup_{|w| = n} \operatorname{diam} K_w \to 0$ al crescere di $n$. Usa il punto 1 per blocchi di lettere.
3. Per $\sigma \in \{0, 1\}^{\mathbb{N}}$, dimostra che gli insiemi $K_{\sigma_1 \dots \sigma_n}$ hanno esattamente un punto comune $g(\sigma)$. Dimostra che $g$ porta $\{0, 1\}^{\mathbb{N}}$ su tutto $K$, e che $g(\sigma)$ e $g(\tau)$ sono vicini quando $\sigma$ e $\tau$ coincidono su una parola iniziale lunga.
4. Deduci che $f = g \circ \varphi^{-1}$, con $\varphi$ dell'@eq:cpt-cantor-map, è una funzione continua da $C$ su $K$.
:::

::: exercise exr:cpt-box-count {level=2 compute=true}
1. Scrivi un programma che elenchi gli estremi sinistri dei $2^m$ intervalli di $C_m$ come numeri interi divisi per $3^m$. Per $m = 10$ e $n = 0, \dots, 10$, conta le scatole $[j 3^{-n}, (j + 1) 3^{-n})$ che contengono un estremo sinistro e verifica che il conteggio sia $2^n$.
2. Per $m = 14$, conta le scatole di lato $2^{-n}$ che contengono un estremo sinistro, per $n = 4, \dots, 20$. Adatta una retta ai punti $(n \log 2, \log N_n)$ e confronta la sua pendenza con $\log 2 / \log 3$.
3. Ripeti il punto 2 per l'insieme $D$ dell'@exr:cpt-box-dimension, con estremi sinistri scritti in base 4 con cifre 0 e 3.
:::
