---
title: Esercizi
source: content/N3-real-analysis/02-open-closed/exercises.md
source_hash: "42081b8c"
translator: agent
reviewed_by: ""
---

::: exercise exr:mtop-open-closed-practice {level=1}
Per ogni insieme decidi se è aperto, chiuso, entrambe le cose o nessuna delle due nello spazio dato.

1. $(0, 1]$, $\mathbb{Z}$, $\{1/n : n \ge 1\}$ e $\mathbb{R} \setminus \mathbb{Q}$ in $\mathbb{R}$.
2. $\{ (x, y) : xy > 1 \}$, $\{ (x, y) : x^2 + y^2 \le 1, \ x \ne 0 \}$ e $\mathbb{Q} \times \mathbb{Q}$ in $\mathbb{R}^2$.
3. $\{ x : x_1 > 0 \}$ e $\{ x : x_k > 0 \text{ per ogni } k \}$ in $\ell^\infty$.
:::

::: exercise exr:mtop-linf-limits {level=1}
Per ogni successione decidi se converge in $\ell^\infty$ e trova il limite in caso affermativo.

1. $x_n = (\tfrac1n, \tfrac1n, \tfrac1n, \dots)$.
2. $x_n = (1, \tfrac12, \tfrac13, \dots, \tfrac1n, 0, 0, \dots)$.
3. $x_n = e^{(1)} + e^{(2)} + \dots + e^{(n)} = (1, \dots, 1, 0, 0, \dots)$, con $n$ uni.
4. Decidi lo stesso per la successione del punto 2 in $\ell^1$.
:::

::: exercise exr:mtop-closure-practice {level=1}
Trova l'interno, la chiusura e il bordo di ogni insieme.

1. $\mathbb{Q} \cap [0, 1]$ in $\mathbb{R}$.
2. $\{ (x, y) : y < x^2 \}$ in $\mathbb{R}^2$.
3. $\{ \tfrac1m + \tfrac1n : m, n \ge 1 \}$ in $\mathbb{R}$.
4. Un insieme $A$ di uno spazio discreto.
:::

::: exercise exr:mtop-boundary-closed {level=2}
Sia $A \subseteq X$.

1. Dimostra che $\partial A = \overline{A} \cap \overline{X \setminus A}$ e deduci che $\partial A$ è chiuso e che $\partial A = \partial (X \setminus A)$.
2. Dimostra che $\partial A = \emptyset$ esattamente quando $A$ è sia aperto sia chiuso.
3. Dimostra che $\operatorname{int} A$, $\partial A$ e $\operatorname{int} (X \setminus A)$ sono a due a due disgiunti con unione $X$.
4. Trova un insieme $A$ di $\mathbb{R}$ tale che $\partial(\partial A) \ne \partial A$.
:::

::: exercise exr:mtop-derived-closed {level=2}
Per $A \subseteq X$, sia $A'$ l'insieme dei punti di accumulazione di $A$, l'insieme derivato di Cantor.

1. Dimostra che un insieme finito non ha punti di accumulazione e deduci che è chiuso.
2. Dimostra che $A'$ è chiuso. Se $x$ è un punto di accumulazione di $A'$, mostra che ogni palla centrata in $x$ contiene infiniti punti di $A$.
3. Dimostra che $\overline{A} = A \cup A'$ e che $(A \cup B)' = A' \cup B'$.
:::

::: exercise exr:mtop-normed-ball-closure {level=2}
1. In $\mathbb{R}^n$ con $d_2$, in $\ell^\infty$ e in $C[a, b]$ con $d_\infty$, mostra che la chiusura di $B(x, r)$ è $\overline{B}(x, r)$ e che l'interno di $\overline{B}(x, r)$ è $B(x, r)$.
2. In $\mathbb{Q}$ con la distanza $2$-adica, mostra che $B(0, 1) = \overline{B}(0, \tfrac12)$, così che la palla $B(0, 1)$ è chiusa. Mostra che $1 \in \overline{B}(0, 1)$ e deduci che la chiusura di $B(0, 1)$ non è $\overline{B}(0, 1)$.
3. Dimostra che in ogni spazio ultrametrico ogni palla aperta è chiusa.
:::

::: exercise exr:mtop-integers-open {level=2}
1. Dimostra che ogni sottoinsieme di $\mathbb{Z}$ è aperto e chiuso in $\mathbb{Z}$, e che una successione in $\mathbb{Z}$ converge esattamente quando è costante da un certo indice in poi.
2. Sui numeri interi positivi poni $d(m, n) = |\tfrac1m - \tfrac1n|$. Dimostra che $d$ è una metrica equivalente alla metrica discreta, e che nessuna disuguaglianza $\delta \le b\, d$ vale, dove $\delta$ è la metrica discreta.
3. Sia $Y = [0, 1) \cup \{2\}$ con la distanza di $\mathbb{R}$. Mostra che $\{2\}$ e $[0, 1)$ sono entrambi aperti e chiusi in $Y$.
:::

::: exercise exr:mtop-arctan-metric {level=2}
Sia $d(x, y) = |\arctan x - \arctan y|$ per $x$ e $y$ reali.

1. Dimostra che $d$ è una metrica su $\mathbb{R}$ equivalente alla metrica usuale.
2. Dimostra che $\mathbb{R}$ è limitato rispetto a $d$ e che $d$ non è confrontabile con la metrica usuale.
3. Dimostra che rispetto a $d$ la successione $x_n = n$ ha termini che si avvicinano, $d(x_m, x_n) \to 0$ per $m, n \to \infty$, e che non ha limite in $\mathbb{R}$.
:::

::: exercise exr:mtop-closed-lean {level=2 lean=true}
In Mathlib, `IsClosed s` afferma che un insieme `s` di uno spazio metrico è chiuso, e `Filter.Tendsto x Filter.atTop (nhds a)` afferma che la successione `x` converge ad `a`. Dimostra in Lean che `Metric.closedBall a r` è chiuso, e che se `x n ∈ s` per ogni `n` e `x` converge ad `a`, con `s` chiuso, allora `a ∈ s`.
:::

::: lean exr:mtop-closed-lean
:::

::: exercise exr:mtop-binary-compute {level=2 compute=true}
1. Per $n \le 12$, elenca le $2^n$ parole di $\{0, 1\}^n$ e verifica che due parole diverse qualsiasi sono a distanza $d_\infty$ pari a 1.
2. Dato un elenco $w_1, \dots, w_n$ di parole di lunghezza $n$, sia $v$ la parola la cui lettera $k$ differisce dalla lettera $k$ di $w_k$. Verifica su molti elenchi casuali che $d_\infty(v, w_k) = 1$ per ogni $k$.
3. Spiega come il punto 2 mostra che nessuna successione di punti di $\ell^\infty$ incontra ciascuna delle palle $B(s, \tfrac12)$ per $s \in \{0, 1\}^{\mathbb{N}}$.
:::

::: exercise exr:mtop-countable-base {level=3}
Sia $X$ uno spazio metrico.

1. Sia $D$ un sottoinsieme numerabile e denso di $X$. Dimostra che ogni insieme aperto di $X$ è unione di palle $B(a, 1/m)$ con $a \in D$ e $m \ge 1$, così che $X$ ammette una famiglia numerabile di insiemi aperti con questa proprietà, una base numerabile.
2. Viceversa, dimostra che uno spazio metrico con una base numerabile è separabile.
3. Deduci che ogni sottospazio di uno spazio metrico separabile è separabile.
4. Trova un sottoinsieme denso di $\mathbb{R}^2$ che non contenga alcun punto del sottospazio $\{ (x, 0) : x \in \mathbb{R} \}$, e spiega perché il punto 3 richiede una dimostrazione.
:::

::: exercise exr:mtop-open-sets-of-r {level=3}
Sia $U$ un insieme aperto di $\mathbb{R}$.

1. Per $x \in U$, sia $I_x$ l'unione di tutti gli intervalli aperti che contengono $x$ e sono contenuti in $U$. Dimostra che $I_x$ è un intervallo aperto, eventualmente non limitato, e che due intervalli di questo tipo sono uguali o disgiunti.
2. Dimostra che ogni intervallo $I_x$ contiene un numero razionale e deduci che $U$ è l'unione di una quantità numerabile di intervalli aperti disgiunti.
3. Vale lo stesso per gli insiemi aperti di $\mathbb{R}^2$ con dischi aperti al posto degli intervalli?
:::

::: exercise exr:mtop-sequences-c0 {level=3}
Sia $c_0$ l'insieme delle successioni reali che convergono a 0.

1. Dimostra che $c_0$ è un sottoinsieme chiuso di $\ell^\infty$.
2. Dimostra che $c_0$ è separabile.
3. Per un insieme infinito $X$, mostra che lo spazio $B(X)$ delle funzioni limitate con la distanza uniforme non è separabile.
:::

::: exercise exr:mtop-cantor-set {level=3}
Sia $C_0 = [0, 1]$ e sia $C_{n+1}$ l'insieme che si ottiene rimuovendo il terzo aperto centrale da ogni intervallo di $C_n$. L'insieme di Cantor è $C = \bigcap_n C_n$.

1. Dimostra che $C$ è chiuso e ha interno vuoto.
2. Dimostra che $C$ non ha punti isolati.
3. Dimostra che $C$ è l'insieme dei numeri $\sum_{k \ge 1} a_k 3^{-k}$ con ogni $a_k \in \{0, 2\}$, e deduci che $C$ è non numerabile.
:::

::: exercise exr:mtop-derived-sets {level=3}
Sia $A'$ l'insieme derivato di $A$, come nell'@exr:mtop-derived-closed, e poni $A^{(2)} = (A')'$, e così via.

1. Per $A = \{ \tfrac1m + \tfrac1n : m, n \ge 1 \}$, trova $A'$, $A^{(2)}$ e $A^{(3)}$.
2. Per ogni $k \ge 1$, trova un insieme $A$ di $\mathbb{R}$ tale che $A^{(k)} = \{0\}$.
3. Trova un insieme $A$ di $\mathbb{R}$ tale che $A^{(k)} \ne \emptyset$ per ogni $k$ e $\bigcap_k A^{(k)} = \emptyset$.
:::

::: exercise exr:mtop-cantor-bendixson {level=4 source=cantor1884}
Un insieme $P$ è perfetto quando è chiuso e non ha punti isolati. Un punto $x$ è un punto di condensazione di $A \subseteq \mathbb{R}$ quando ogni palla centrata in $x$ contiene una quantità non numerabile di punti di $A$. Sia $F$ un insieme chiuso di $\mathbb{R}$ e sia $P$ l'insieme dei punti di condensazione di $F$.

1. Dimostra che $F \setminus P$ è numerabile. Ciascun suo punto appartiene a un intervallo a estremi razionali che interseca $F$ in un insieme numerabile.
2. Dimostra che $P \subseteq F$ e che $P$ è perfetto.
3. Deduci che ogni insieme chiuso di $\mathbb{R}$ è l'unione di un insieme perfetto e di un insieme numerabile.
:::

::: exercise exr:mtop-perfect-uncountable {level=4 source=kechris1995}
Sia $P$ un insieme perfetto non vuoto di $\mathbb{R}$, come nell'@exr:mtop-cantor-bendixson.

1. A ogni parola finita $s$ di 0 e 1 associa un intervallo chiuso $I_s$ di lunghezza al più $2^{-|s|}$, il cui interno incontra $P$, con $I_{s0}$ e $I_{s1}$ disgiunti e contenuti in $I_s$. Mostra che ciò è possibile.
2. Per $\sigma \in \{0, 1\}^{\mathbb{N}}$, mostra che gli intervalli $I_{\sigma_1 \dots \sigma_n}$ hanno intersezione ridotta a un punto $f(\sigma)$ di $P$, e che $f$ è iniettiva.
3. Deduci che ogni insieme perfetto non vuoto è non numerabile, e che ogni insieme chiuso non numerabile di $\mathbb{R}$ contiene un insieme in biiezione con $\{0, 1\}^{\mathbb{N}}$.
:::
