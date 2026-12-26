---
title: Esercizi
source: content/N3-real-analysis/09-baire/exercises.md
source_hash: "722f2075"
translator: agent
reviewed_by: ""
---

::: exercise exr:baire-nowhere-dense-sets {level=1}
Decidi quali insiemi sono rari nello spazio dato.

1. L'insieme $\{ 1/n : n \ge 1 \} \cup \{ 0 \}$ in $\mathbb{R}$.
2. L'insieme $\mathbb{Q} \cap [0, 1]$ in $\mathbb{R}$.
3. L'insieme dei numeri in $[0, 1]$ con uno sviluppo decimale che non contiene mai la cifra $5$, in $\mathbb{R}$.
4. Il grafico $\{ (x, f(x)) : x \in \mathbb{R} \}$ di una funzione continua $f \colon \mathbb{R} \to \mathbb{R}$, in $\mathbb{R}^2$.
5. La circonferenza unitaria $\{ (x, y) : x^2 + y^2 = 1 \}$, in $\mathbb{R}^2$ e in se stessa.
:::

::: exercise exr:baire-meagre-sets {level=1}
1. Dimostra che l'unione di $\mathbb{Q}$ e l'insieme di Cantor è magro in $\mathbb{R}$. Quindi un insieme magro può essere denso e non numerabile.
2. Dimostra che $[0, 1]$ non è magro in $\mathbb{R}$.
3. L'insieme $\mathbb{R} \times \{0\}$ è magro in $\mathbb{R}^2$? L'insieme $\mathbb{Q} \times \mathbb{R}$ è magro in $\mathbb{R}^2$?
:::

::: exercise exr:baire-g-delta-forms {level=1}
Scrivi ogni insieme come intersezione numerabile di aperti di $\mathbb{R}$, e, dove è possibile, come unione numerabile di chiusi di $\mathbb{R}$.

1. L'intervallo chiuso $[0, 1]$.
2. L'intervallo aperto $(0, 1)$.
3. L'insieme $\{ 1/n : n \ge 1 \}$.
4. L'insieme $\mathbb{R} \setminus \{ 1/n : n \ge 1 \}$.
:::

::: exercise exr:baire-continuity-points-examples {level=1}
Trova l'insieme dei punti di continuità di ciascuna funzione $\mathbb{R} \to \mathbb{R}$, e scrivilo come insieme $G_\delta$.

1. La funzione $f(x) = x \, \mathbf{1}_{\mathbb{Q}}(x)$, uguale a $x$ nei razionali e a $0$ negli irrazionali.
2. La funzione uguale a $\sin(1/x)$ per $x \ne 0$ e a $0$ in $0$.
3. La funzione $\mathbf{1}_{[0, 1)}$.
:::

::: exercise exr:baire-closed-sets {level=2}
Sia $X$ uno spazio metrico.

1. Dimostra che un insieme chiuso di $X$ è raro esattamente quando ha interno vuoto.
2. Dimostra che il bordo $\overline{U} \setminus U$ di un aperto $U$ è raro.
3. Dimostra che un insieme è raro esattamente quando la sua chiusura è rara, e trova un insieme con interno vuoto che non è raro.
:::

::: exercise exr:baire-real-line {level=2}
Dimostra senza il @thm:baire-category che $\mathbb{R}$ non è l'unione numerabile di insiemi rari $A_1, A_2, \dots$. Suggerimento: scegli intervalli chiusi limitati $I_1 \supseteq I_2 \supseteq \cdots$ di lunghezza positiva con $I_n \cap A_n = \varnothing$, e usa la proprietà degli intervalli incapsulati (@prop:reals-nested-intervals).
:::

::: exercise exr:baire-irrationals {level=2}
1. Dimostra che l'insieme $\mathbb{R} \setminus \mathbb{Q}$ è un insieme $G_\delta$, e che non è un insieme $F_\sigma$.
2. Dimostra che l'insieme $\{ x \in \mathbb{R} : x \sqrt 2 \notin \mathbb{Q} \}$ è un insieme $G_\delta$ denso.
3. Dimostra che un insieme numerabile denso di uno spazio metrico completo non vuoto senza punti isolati non è un insieme $G_\delta$.
:::

::: exercise exr:baire-dense-g-delta {level=2}
Sia $X$ uno spazio metrico completo non vuoto senza punti isolati, e sia $G$ un insieme $G_\delta$ denso di $X$.

1. Dimostra che $G$ è non numerabile. Suggerimento: se $G = \{ g_1, g_2, \dots \}$, interseca $G$ con gli aperti densi $X \setminus \{g_n\}$.
2. Dimostra che l'intersezione di due insiemi $G_\delta$ densi di $X$ è un insieme $G_\delta$ denso.
3. Deduci che nessun sottoinsieme $G_\delta$ di $\mathbb{R}$ è contemporaneamente denso e numerabile, e che l'intersezione di ogni intervallo aperto con un insieme $G_\delta$ denso di $\mathbb{R}$ è non numerabile.
:::

::: exercise exr:baire-quotients-compute {level=2 compute=true}
Usa un programma per l'@alg:baire-difference-quotients, come il pacchetto `examples/N3/weierstrass`.

1. Calcola $Q_k$ per $k = 4, \dots, 40$ per la funzione di Weierstrass con $a = \tfrac12$ e $b = 3$, e con $a = \tfrac12$ e $b = 13$, nel punto diadico più vicino a $\tfrac13$ con $46$ cifre binarie. Trova le pendenze di $\log_2 Q_k$, e confrontale con $1 - \log 2/\log b$.
2. Calcola $Q_k$ per la funzione di Takagi in $0$ e in $\tfrac{3}{10}$, arrotondato a un punto diadico. Spiega la crescita in $0$ tramite le pendenze $D_n = n$ di N1.
3. Calcola $Q_k$ per $f(x) = x^2$ in $\tfrac12$, e spiega perché i valori smettono di coincidere con $1 + 2^{-k}$ per $k$ grande.
:::

::: exercise exr:baire-lean {level=2 lean=true}
Enuncia questi fatti in Lean 4 con Mathlib. Mathlib scrive `Dense s`, `IsOpen s` e `IsGδ s`, e `BaireSpace X` per uno spazio di Baire.

1. In uno spazio metrico completo, l'intersezione di una successione di aperti densi è densa.
2. L'insieme dei numeri irrazionali è un insieme $G_\delta$ di $\mathbb{R}$.
3. L'insieme dei punti in cui una funzione $f \colon \mathbb{R} \to \mathbb{R}$ è continua è un insieme $G_\delta$.
4. Il principio di limitatezza uniforme, punto 1 del @thm:baire-uniform-boundedness.
:::

::: lean exr:baire-lean
:::

::: exercise exr:baire-hamel {level=3}
Una base di Hamel di uno spazio vettoriale $V$ è un insieme $B$ tale che ogni vettore di $V$ è una combinazione lineare finita dei vettori di $B$ in modo unico.

1. Sia $V$ uno spazio di Banach con una base di Hamel numerabile $e_1, e_2, \dots$. Dimostra che l'inviluppo $V_n$ di $e_1, \dots, e_n$ è chiuso con interno vuoto. Suggerimento: usa il @cor:nsp-finite-dim, e dimostra che un sottospazio che contiene una palla è tutto lo spazio.
2. Deduci che uno spazio di Banach con una base di Hamel numerabile ha dimensione finita.
3. Deduci che lo spazio dei polinomi non ammette una norma che lo renda uno spazio di Banach.
:::

::: exercise exr:baire-monotone {level=3}
Sia $M_{c,d}$ l'insieme delle funzioni $f \in C[0, 1]$ che sono crescenti su $[c, d]$, per $c < d$ razionali in $[0, 1]$.

1. Dimostra che $M_{c,d}$ è chiuso in $C[0, 1]$.
2. Dimostra che $M_{c,d}$ ha interno vuoto. Suggerimento: aggiungi un piccolo dente di sega con pendenze grandi.
3. Deduci che le funzioni in $C[0, 1]$ monotone su qualche intervallo formano un insieme magro.
:::

::: exercise exr:baire-c-one-meagre {level=3}
Sia $C^1[0, 1]$ l'insieme delle funzioni in $C[0, 1]$ con derivata continua su $[0, 1]$, unilaterale agli estremi.

1. Per $n \ge 1$, dimostra che l'insieme $L_n$ delle funzioni con $|f(t) - f(s)| \le n |t - s|$ per ogni $s, t$ è chiuso con interno vuoto in $C[0, 1]$.
2. Deduci che $C^1[0, 1]$ è magro in $C[0, 1]$, senza il @thm:baire-nowhere-differentiable.
3. $C^1[0, 1]$ è denso in $C[0, 1]$?
:::

::: exercise exr:baire-smooth {level=3}
Sia $f \colon \mathbb{R} \to \mathbb{R}$ dotata di derivate di ogni ordine, e supponi che per ogni $x$ esista un $n \ge 0$ tale che $f^{(n)}(x) = 0$.

1. Dimostra che gli insiemi $A_n = \{ x : f^{(n)}(x) = 0 \}$ sono chiusi e coprono $\mathbb{R}$.
2. Deduci che $f$ coincide con un polinomio su qualche intervallo di lunghezza positiva.
3. Dimostra che i pezzi polinomiali sono densi: ogni intervallo aperto contiene un intervallo su cui $f$ è un polinomio.
:::

::: exercise exr:baire-one-sided {level=4 source=banach1931}
Sia $R_n$ l'insieme delle funzioni $f \in C[0, 1]$ per cui qualche $x \in [0, 1 - \tfrac1n]$ soddisfa $|f(x + h) - f(x)| \le n h$ per ogni $h \in (0, \tfrac1n]$.

1. Dimostra che $R_n$ è chiuso e ha interno vuoto.
2. Dimostra che ogni funzione con derivata destra finita in qualche punto di $[0, 1)$ appartiene a qualche $R_n$.
3. Deduci che le funzioni con derivata destra finita in nessun punto di $[0, 1)$ formano un insieme residuale di $C[0, 1]$.
:::

::: exercise exr:baire-holder {level=4 source=hardy1916}
Siano $0 < a < 1$ e $b > 1$ con $ab > 1$, sia $W$ la funzione dell'@eq:baire-weierstrass, e sia $\alpha = \log(1/a)/\log b$, in modo che $0 < \alpha < 1$.

1. Dimostra che $|W(x + h) - W(x)| \le C |h|^\alpha$ per ogni $x$ e ogni $h$ con $0 < |h| \le 1$, con una costante $C$. Suggerimento: spezza la serie in corrispondenza dell'$m$ tale che $b^{-m} \le |h| < b^{1-m}$, e usa il teorema di Lagrange per i termini con $k < m$.
2. Sia $b$ un intero dispari con $ab > 1 + \tfrac{3\pi}{2}$. Usa i punti $y_m$ della dimostrazione della @prop:baire-weierstrass-function per mostrare che per nessun $x$ e nessun $\beta > \alpha$ esiste una stima $|W(t) - W(x)| \le C |t - x|^\beta$ per ogni $t$ vicino a $x$.
:::

::: exercise exr:baire-class-one-closed {level=4 source=baire1899}
Sia $X$ uno spazio metrico completo e sia $f \colon X \to \mathbb{R}$.

1. Sia $f$ di prima classe di Baire. Dimostra che per ogni insieme chiuso non vuoto $F \subseteq X$, la restrizione di $f$ a $F$ ha un punto di continuità.
2. Sia $E$ l'insieme degli estremi degli intervalli che costituiscono gli stadi $C_n$ dell'insieme di Cantor. Dimostra che $\mathbf{1}_E$ non è di prima classe di Baire su $\mathbb{R}$.
3. Baire dimostrò il viceversa del punto 1 per $X = \mathbb{R}$. Usa il fatto per dimostrare che la funzione di Thomae è di prima classe di Baire.
:::
