---
title: Esercizi
source: content/G1-topology/05-compact-spaces/exercises.md
source_hash: "d2fe05ba"
translator: agent
reviewed_by: ""
---

::: exercise exr:tcpt-which {level=1}
Quali di questi spazi sono compatti? Per ognuno dà un motivo.

1. L'insieme $\{ 0, 1, 2 \}$ con una qualsiasi topologia.
2. L'insieme $\{ (x, y) : x^2 + y^2 < 1 \}$ del piano.
3. La sfera unitaria $S^2$.
4. Un insieme infinito con la topologia conumerabile.
5. L'insieme $[0, 1]$ nella retta di Sorgenfrey.
6. L'insieme $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ nella retta di Sorgenfrey.
7. L'insieme $\mathbb{Z}$ con la topologia cofinita.
:::

::: exercise exr:tcpt-no-subcover {level=1}
Indica un ricoprimento aperto senza sottoricoprimento finito per ognuno di questi spazi: $\mathbb{R}$; il disco aperto del piano; $\mathbb{Q} \cap [0, 1]$; lo spazio $[0, \omega_1)$.
:::

::: exercise exr:tcpt-interval-circle {level=1}
Dimostra che la compattificazione a un punto di $(0, 1)$ è omeomorfa a $S^1$, e che la compattificazione a un punto di $[0, 1)$ è omeomorfa a $[0, 1]$.
:::

::: exercise exr:tcpt-tube-proof {level=2}
Dimostra il @thm:tcpt-tube. Per ogni $y \in Y$ scegli un aperto della base $U_y \times V_y$ con $(x, y) \in U_y \times V_y \subseteq N$, e usa la compattezza di $Y$.
:::

::: exercise exr:tcpt-two-compact {level=2}
Siano $K$ e $L$ sottoinsiemi compatti e disgiunti di uno spazio di Hausdorff $X$. Dimostra che esistono insiemi aperti disgiunti $U \supseteq K$ e $V \supseteq L$.
:::

::: exercise exr:tcpt-intersection {level=2}
1. Dimostra che l'intersezione di due sottoinsiemi compatti di uno spazio di Hausdorff è compatta.
2. Nella retta con due origini, trova due insiemi compatti la cui intersezione non è compatta.
:::

::: exercise exr:tcpt-order-max {level=2}
Sia $Y$ un insieme totalmente ordinato con la sua topologia d'ordine, sia $X$ compatto e sia $f \colon X \to Y$ continua. Dimostra che $f$ raggiunge un valore massimo. (In caso contrario, gli insiemi $f^{-1}((-\infty, y))$ con $y \in f(X)$ ricoprono $X$.)
:::

::: exercise exr:tcpt-product-factors {level=2}
Sia $X \times Y$ compatto e sia $Y$ non vuoto. Dimostra che $X$ è compatto. Poi usa il lemma del tubo per dimostrare che la proiezione $X \times Y \to X$ è un'applicazione chiusa quando $Y$ è compatto, e trova un insieme chiuso di $\mathbb{R} \times \mathbb{R}$ la cui proiezione sul primo fattore non è chiusa.
:::

::: exercise exr:tcpt-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che un sottoinsieme chiuso di uno spazio compatto è compatto, e che un sottoinsieme compatto di uno spazio di Hausdorff è chiuso. Gli enunciati sono `IsClosed s → IsCompact s` sotto `[CompactSpace X]`, e `IsCompact s → IsClosed s` sotto `[T2Space X]`.
:::

::: lean exr:tcpt-lean
:::

::: exercise exr:tcpt-omega-one-closed {level=3}
1. Dimostra che $[0, \omega_1]$ con la sua topologia d'ordine è compatto. (Sia $\mathcal{U}$ un ricoprimento aperto e sia $\beta$ il più piccolo ordinale tale che $[\beta, \omega_1]$ sia ricoperto da un numero finito di insiemi di $\mathcal{U}$. Dimostra che $\beta = 0$.)
2. Deducine che $[0, \omega_1]$ è la compattificazione a un punto di $[0, \omega_1)$.
3. Dimostra che $[0, \omega_1]$ è sequenzialmente compatto.
:::

::: exercise exr:tcpt-q-star {level=3}
Dimostra che la compattificazione a un punto $\mathbb{Q}^*$ di $\mathbb{Q}$ è compatta e non è uno spazio di Hausdorff. Quale parte della dimostrazione del @thm:tcpt-one-point non vale più?
:::

::: exercise exr:tcpt-closed-fibres {level=3}
Sia $f \colon X \to Y$ un'applicazione continua e chiusa tale che ogni fibra $f^{-1}(y)$ sia compatta. Dimostra che $f$ è propria. (Sia $K \subseteq Y$ compatto e sia $\mathcal{U}$ un ricoprimento di $f^{-1}(K)$. Per ogni $y \in K$ sia $U_y$ un'unione finita di insiemi di $\mathcal{U}$ che contiene $f^{-1}(y)$. L'insieme $V_y = Y \setminus f(X \setminus U_y)$ è aperto e contiene $y$.)
:::

::: exercise exr:tcpt-compact-nbhds {level=3}
Sia $X$ uno spazio di Hausdorff localmente compatto, sia $x \in X$ e sia $W$ un intorno aperto di $x$. Dimostra che esiste un intorno aperto $V$ di $x$ con chiusura compatta $\overline{V} \subseteq W$. (Usa il @thm:tcpt-compact-closed in un insieme compatto $K$ che contiene un intorno di $x$.)
:::

::: exercise exr:tcpt-not-sequential {level=3}
Sia $X = \{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$, il prodotto di copie dello spazio discreto $\{ 0, 1 \}$ indicizzato dai sottoinsiemi di $\mathbb{N}$. Il Capitolo 9 dimostra che $X$ è compatto. Sia $x_n \in X$ il punto tale che $x_n(S) = 1$ quando $n \in S$ e $x_n(S) = 0$ quando $n \notin S$. Dimostra che la successione $(x_n)$ non ha sottosuccessioni convergenti. (Per una sottosuccessione $(x_{n_k})$, considera la coordinata $S = \{ n_2, n_4, n_6, \dots \}$.)
:::

::: exercise exr:tcpt-bicompact {level=4 source=alexandroffurysohn1924}
Fréchet chiamava uno spazio compatto quando ogni sottoinsieme infinito ha un punto di accumulazione, la compattezza per punti di accumulazione della @def:tcpt-limit-point-compact. Aleksandrov e Urysohn chiamavano uno spazio bicompatto quando ogni ricoprimento aperto ha un sottoricoprimento finito. Leggi le definizioni nel loro articolo. Poi dimostra che le due nozioni coincidono per uno spazio di Hausdorff con base numerabile. (Una base numerabile dà a ogni ricoprimento aperto un sottoricoprimento numerabile; poi usa il @thm:tcpt-variants.)
:::

::: exercise exr:tcpt-alexandroff {level=4 source=alexandroff1924}
Aleksandrov introdusse il punto aggiunto in un articolo sulla metrizzazione degli spazi localmente compatti. Sia $X$ uno spazio di Hausdorff localmente compatto la cui compattificazione a un punto $X^*$ è metrizzabile, con una metrica $d$. Dimostra che $X$ è metrizzabile, e che $X$ è l'unione degli insiemi compatti $K_n = \{ x \in X : d(x, \infty) \ge 1/n \}$. Trova uno spazio metrico localmente compatto la cui compattificazione a un punto non è metrizzabile.
:::
