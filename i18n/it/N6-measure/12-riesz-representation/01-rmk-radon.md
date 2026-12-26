---
title: Le misure di Radon
source: content/N6-measure/12-riesz-representation/01-rmk-radon.md
source_hash: "06bbffc4"
translator: agent
reviewed_by: ""
---

In questo capitolo $X$ è uno [[locally-compact|spazio localmente compatto]] [[hausdorff-space|di Hausdorff]] (@def:tcpt-locally-compact). Esempi sono $\mathbb{R}^n$, gli sottoinsiemi aperti e chiusi di $\mathbb{R}^n$, gli spazi discreti e gli spazi di Hausdorff compatti. Una misura di Borel su $X$ è una misura sulla σ-algebra $\mathcal{B}(X)$ degli insiemi di Borel, generata dagli aperti di $X$.

La @def:omeas-regular chiama una misura su $\mathbb{R}^n$ [[outer-regular-measure|esternamente regolare]] su un insieme $E$ quando $\mu(E)$ è l'estremo inferiore di $\mu(U)$ al variare degli aperti $U \supseteq E$. È [[inner-regular-measure|internamente regolare]] su $E$ quando $\mu(E)$ è l'estremo superiore di $\mu(K)$ al variare dei compatti $K \subseteq E$. Usiamo le stesse parole per le misure di Borel su $X$. La misura di Lebesgue su $\mathbb{R}$ e la misura di Dirac $\delta_0$ sono finite sui compatti e hanno entrambi i tipi di regolarità.

::: definition def:rmk-radon (Misura di Radon)
Una misura di Borel $\mu$ su $X$ è una **misura di Radon** se

1. $\mu(K) < \infty$ per ogni compatto $K$,
2. $\mu$ è esternamente regolare su ogni insieme di Borel, e
3. $\mu$ è internamente regolare su ogni aperto.
:::

::: example ex:rmk-radon-examples (Misure di Radon)
1. La misura di Lebesgue $m_n$ sugli insiemi di Borel di $\mathbb{R}^n$. Un compatto è limitato, quindi ha misura finita. La regolarità esterna è la parte 2 del @thm:omeas-regularity, che vale in $\mathbb{R}^n$ (@sec:omeas-rn). Per un aperto $U$, la parte 4 dà chiusi $F \subseteq U$ con $m_n(U \setminus F)$ piccolo, e i compatti $F \cap [-k, k]^n$ crescono verso $F$.
2. La misura di Dirac $\delta_x$ in un punto $x \in X$, con $\delta_x(E) = 1$ se $x \in E$ e $\delta_x(E) = 0$ altrimenti. Se $x \notin E$, l'insieme $X \setminus \{x\}$ è aperto, poiché i punti sono chiusi in uno spazio di Hausdorff, contiene $E$ e ha misura $0$. Se $x \in U$, il compatto $\{x\} \subseteq U$ ha misura $1$.
3. La misura di conteggio su $\mathbb{Z}$. I compatti sono gli insiemi finiti. Ogni insieme è aperto, e ogni insieme è l'unione dei suoi sottoinsiemi finiti.
:::

::: proposition prop:rmk-counting-not-radon (Misura di conteggio sulla retta)
La misura di conteggio su $\mathbb{R}$ è internamente regolare su ogni insieme, ma non è finita sui compatti e non è esternamente regolare su $\{0\}$.
:::

::: proof
La misura di $[0, 1]$ è $\infty$. Ogni aperto che contiene $0$ è infinito, mentre $\{0\}$ ha misura $1$. Gli insiemi finiti sono compatti, e ogni insieme è l'unione dei suoi sottoinsiemi finiti.
:::

Quindi le tre condizioni della @def:rmk-radon dicono cose diverse.

La definizione richiede la regolarità interna solo sugli aperti. Questa è la regolarità che la @sec:rmk-theorem riesce a dimostrare per ogni funzionale positivo. Su alcuni spazi una misura di Radon non è internamente regolare su ogni insieme di Borel [@folland1999, Capitolo 7]. Ma è internamente regolare sugli insiemi di misura finita.

::: proposition prop:rmk-inner-finite (Regolarità interna sugli insiemi di misura finita)
Una misura di Radon $\mu$ è internamente regolare su ogni insieme di Borel $E$ con $\mu(E) < \infty$.
:::

::: proof
Sia $\varepsilon > 0$. La regolarità esterna dà un aperto $U \supseteq E$ con $\mu(U) < \mu(E) + \varepsilon$. La regolarità interna su $U$ dà un compatto $F \subseteq U$ con $\mu(F) > \mu(U) - \varepsilon$. Poiché $\mu(E) < \infty$, si ha $\mu(U \setminus E) = \mu(U) - \mu(E) < \varepsilon$, quindi esiste un aperto $V \supseteq U \setminus E$ con $\mu(V) < \varepsilon$. L'insieme $K = F \setminus V$ è chiuso in $F$, quindi è compatto per il @thm:tcpt-closed-subset, e $K \subseteq U \setminus (U \setminus E) = E$. Poiché $F \subseteq K \cup V$,
$$ \mu(K) \ge \mu(F) - \mu(V) > \mu(U) - 2 \varepsilon \ge \mu(E) - 2 \varepsilon . $$
:::

::: check chk:rmk-radon
1. Sia $\mu = 2 \delta_0 + \delta_1$ su $\mathbb{R}$. Calcola $\mu((0, 1])$ e trova un aperto $U \supseteq (0, 1]$ con $\mu(U) = \mu((0, 1])$.
2. Perché la misura di conteggio su $\mathbb{Z}$ è internamente regolare su ogni insieme?
3. In quale punto della dimostrazione della @prop:rmk-inner-finite si usa $\mu(E) < \infty$?
:::
