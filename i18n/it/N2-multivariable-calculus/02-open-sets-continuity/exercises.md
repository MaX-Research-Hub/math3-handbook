---
title: Esercizi
source: content/N2-multivariable-calculus/02-open-sets-continuity/exercises.md
source_hash: "78405610"
translator: agent
reviewed_by: ""
---

::: exercise exr:top-open-closed-practice {level=1}
Per ciascun insieme, stabilisci se è aperto, chiuso, entrambi o nessuno dei due, e se è compatto. Dai una motivazione in ogni caso.

1. $\{(x, y) : x > 0, \ y \ge 0\}$ in $\mathbb{R}^2$.
2. La circonferenza $\{(x, y) : x^2 + y^2 = 1\}$.
3. L'insieme $\mathbb{Z}^2$ dei punti a coordinate intere.
4. La striscia $\{(x, y) : 0 < x < 1\}$.
5. L'insieme $\{(x, y, z) : x + y + z \le 1, \ x, y, z \ge 0\}$.
:::

::: exercise exr:top-interior-practice {level=1}
Determina l'interno, la chiusura e il bordo di ciascun insieme in $\mathbb{R}^2$.

1. Il disco privato del centro $\{(x, y) : 0 < x^2 + y^2 < 1\}$.
2. L'insieme $\{(x, y) : y > 0\} \cup \{(0, 0)\}$.
3. L'insieme $\{(1/k, 0) : k = 1, 2, 3, \dots\}$.
:::

::: exercise exr:top-sequence-practice {level=1}
Determina il limite di ciascuna successione in $\mathbb{R}^2$ o $\mathbb{R}^3$, oppure dimostra che non ne esiste.

1. $\mathbf{x}_k = \big( 1/k, \ (1 + 1/k)^k \big)$.
2. $\mathbf{x}_k = \big( (\sin k)/k, \ 2^{-k}, \ k/(k + 1) \big)$.
3. $\mathbf{x}_k = \big( \cos(\pi k), \ 1/k \big)$. Trova due sottosuccessioni con limiti diversi.
:::

::: exercise exr:top-continuity-practice {level=1}
1. Dove è continua la funzione $f(x, y) = \dfrac{x^2 + y}{x^2 + y^2 - 1}$?
2. Calcola $\lim_{(x, y) \to (1, 2)} \dfrac{xy - 2}{x + y}$.
3. Dimostra che $\lim_{(x, y) \to (0, 0)} \dfrac{x^3}{x^2 + y^2} = 0$. Usa coordinate polari.
:::

::: exercise exr:top-connected-practice {level=1}
Stabilisci quali di questi sottoinsiemi di $\mathbb{R}^2$ sono convessi e quali sono connessi per cammini.

1. Il quadrato chiuso $[0, 1]^2$.
2. L'unione dei due assi $\{(x, y) : xy = 0\}$.
3. L'iperbole $\{(x, y) : xy = 1\}$.
4. Il piano privato del disco unitario chiuso.
:::

::: exercise exr:top-closure-ball {level=2}
Sia $\mathbf{a} \in \mathbb{R}^n$ e $r > 0$. Dimostra che la chiusura della palla aperta $B(\mathbf{a}, r)$ è la palla chiusa $\overline{B}(\mathbf{a}, r)$ e che il suo bordo è la sfera $\{\mathbf{x} : \lVert \mathbf{x} - \mathbf{a} \rVert = r\}$. Usa i punti $\mathbf{a} + t(\mathbf{x} - \mathbf{a})$ con $t < 1$ vicini a 1.
:::

::: exercise exr:top-unions-fail {level=2}
1. Dai insiemi chiusi $F_1, F_2, \dots$ di $\mathbb{R}$ la cui unione non è chiusa.
2. Dai insiemi aperti $U_1, U_2, \dots$ di $\mathbb{R}^2$ la cui intersezione non è aperta.
3. L'unione delle palle chiuse $\overline{B}(\mathbf{0}, 1 - 1/k)$, per $k \ge 1$, è aperta, chiusa o nessuna delle due?
:::

::: exercise exr:top-limits-two-var {level=2}
Calcola ciascun limite in $(0, 0)$ oppure dimostra che non esiste.

1. $\dfrac{xy}{x^2 + y^2}$.
2. $\dfrac{x^2 y^2}{x^2 + y^2}$.
3. $\dfrac{x^2 y}{x^4 + y^2}$.
4. $\dfrac{\sin(x^2 + y^2)}{x^2 + y^2}$.
:::

::: exercise exr:top-extension {level=2}
Sia $f(x, y) = \dfrac{x^3 - y^3}{x^2 + y^2}$ per $(x, y) \ne (0, 0)$. Dimostra che $f$ ammette limite nell'origine e che, ponendo $f(0, 0)$ uguale a tale limite, $f$ è continua su $\mathbb{R}^2$. Poi mostra che la funzione dell'@ex:top-limit-along-lines non ammette un'estensione continua di questo tipo.
:::

::: exercise exr:top-graph-closed {level=2}
Sia $g \colon \mathbb{R} \to \mathbb{R}$ continua.

1. Dimostra che il grafico $\{(x, g(x)) : x \in \mathbb{R}\}$ è chiuso in $\mathbb{R}^2$. Usa la @prop:top-preimages con la funzione $(x, y) \mapsto y - g(x)$.
2. Dimostra che la regione $\{(x, y) : y > g(x)\}$ sopra il grafico è aperta.
3. Dai un esempio di funzione $g$ non continua il cui grafico è chiuso.
:::

::: exercise exr:top-uniform-practice {level=2}
1. Dimostra che l'applicazione $\mathbf{x} \mapsto \lVert \mathbf{x} \rVert$ è uniformemente continua su $\mathbb{R}^n$.
2. Dimostra che $f(x, y) = 1/(x^2 + y^2)$ non è uniformemente continua sul disco privato del centro $\{0 < x^2 + y^2 < 1\}$.
3. La funzione $f$ del punto 2 è uniformemente continua sulla corona circolare $\{1/4 \le x^2 + y^2 \le 1\}$?
:::

::: exercise exr:top-compact-lean {level=2 lean=true}
In Mathlib, la palla chiusa $\overline{B}(\mathbf{a}, r)$ è `Metric.closedBall a r` e un insieme `K` è compatto quando vale `IsCompact K`. Dimostra in Lean che ogni palla chiusa di `EuclideanSpace ℝ (Fin 2)` è compatta. Poi dimostra che ogni insieme chiuso e limitato di questo spazio è compatto, come nel @thm:heine-borel.
:::

::: lean exr:top-compact-lean
:::

::: exercise exr:top-image-compact {level=3}
Sia $K \subseteq \mathbb{R}^n$ compatto e sia $\mathbf{f} \colon K \to \mathbb{R}^m$ continua.

1. Dimostra che l'immagine $\mathbf{f}(K)$ è compatta.
2. Deduci il @thm:extreme-value-rn dal punto 1 e dal fatto che un insieme compatto non vuoto di $\mathbb{R}$ contiene il proprio estremo superiore.
3. Mostra con un esempio che l'immagine di un insieme chiuso tramite un'applicazione continua non è sempre chiusa.
:::

::: exercise exr:top-distance-closed-set {level=3}
Sia $F \subseteq \mathbb{R}^n$ chiuso e non vuoto, e poni $d_F(\mathbf{x}) = \inf \{ \lVert \mathbf{x} - \mathbf{y} \rVert : \mathbf{y} \in F \}$.

1. Dimostra che $|d_F(\mathbf{x}) - d_F(\mathbf{z})| \le \lVert \mathbf{x} - \mathbf{z} \rVert$, e quindi che $d_F$ è uniformemente continua.
2. Dimostra che l'estremo inferiore è raggiunto: esiste un $\mathbf{y} \in F$ tale che $\lVert \mathbf{x} - \mathbf{y} \rVert = d_F(\mathbf{x})$.
3. Dimostra che $d_F(\mathbf{x}) = 0$ se e solo se $\mathbf{x} \in F$.
4. Sia $K$ compatto, $F$ chiuso e $K \cap F$ vuoto. Dimostra che esiste un $\delta > 0$ tale che $\lVert \mathbf{x} - \mathbf{y} \rVert \ge \delta$ per ogni $\mathbf{x} \in K$ e $\mathbf{y} \in F$. Mostra che ciò non vale per due insiemi chiusi disgiunti qualsiasi.
:::

::: exercise exr:top-open-connected {level=3}
Sia $U \subseteq \mathbb{R}^n$ aperto e non vuoto, e supponi che $U$ non sia l'unione di due insiemi aperti non vuoti e disgiunti. Dimostra che $U$ è connesso per cammini. Fissato un punto $\mathbf{a} \in U$, sia $V$ l'insieme dei punti di $U$ che sono uniti a $\mathbf{a}$ tramite un cammino in $U$. Mostra che $V$ e $U \setminus V$ sono entrambi aperti.
:::

::: exercise exr:top-sine-curve {level=3}
Sia $G = \{(x, \sin(1/x)) : 0 < x \le 1\}$ e sia $A = G \cup \{(0, y) : -1 \le y \le 1\}$.

1. Dimostra che $G$ è connesso per cammini e che $A$ è la chiusura di $G$, quindi che $A$ è compatto.
2. Dimostra che nessun cammino in $A$ unisce $(0, 0)$ a $(1, \sin 1)$.
:::

::: exercise exr:top-lebesgue-number {level=4 source=lebesgue1904}
Sia $K \subseteq \mathbb{R}^n$ compatto e sia $\mathcal{U}$ una famiglia di insiemi aperti la cui unione contiene $K$.

1. Dimostra che esiste un numero $\lambda > 0$ tale che per ogni $\mathbf{x} \in K$ la palla $B(\mathbf{x}, \lambda)$ è contenuta in un insieme di $\mathcal{U}$. Un tale $\lambda$ è un numero di Lebesgue del ricoprimento.
2. Deduci che un numero finito di insiemi di $\mathcal{U}$ ricopre $K$.
:::
