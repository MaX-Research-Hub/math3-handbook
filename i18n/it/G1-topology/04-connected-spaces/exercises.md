---
title: Esercizi
source: content/G1-topology/04-connected-spaces/exercises.md
source_hash: "734ba2cb"
translator: agent
reviewed_by: ""
---

::: exercise exr:tcon-plane-sets {level=1}
Quali di questi sottoinsiemi di $\mathbb{R}^2$ sono connessi e quali sono connessi per archi?

1. L'insieme dei punti con almeno una coordinata razionale.
2. L'insieme dei punti con tutte e due le coordinate razionali.
3. L'unione dei dischi aperti di raggio $1$ centrati in $(0, 0)$ e in $(2, 0)$.
4. La stessa unione con il punto $(1, 0)$ aggiunto.
:::

::: exercise exr:tcon-q-cantor {level=1}
1. Dimostra che le componenti di $\mathbb{Q}$ sono i suoi punti e che lo sono anche le sue quasi-componenti.
2. Dimostra che le componenti dell'insieme di Cantor sono i suoi punti.
:::

::: exercise exr:tcon-sorgenfrey {level=1}
Dimostra che ogni insieme $[a, b)$ è clopen nella retta di Sorgenfrey e deducine che la retta è totalmente disconnessa. È localmente connessa?
:::

::: exercise exr:tcon-union-proof {level=2}
Dimostra la parte 2 del @thm:tcon-union. Per induzione dimostra che $A_1 \cup \dots \cup A_n$ è connesso, poi usa la parte 1 per questi insiemi.
:::

::: exercise exr:tcon-cofinite {level=2}
Sia $X$ un insieme infinito con la topologia cofinita.

1. Dimostra che $X$ è connesso e che ogni sottoinsieme infinito di $X$ lo è.
2. Confronta con l'@exr:mcon-countable: uno spazio metrico connesso con due punti è non numerabile. Trova uno spazio connesso numerabile con due punti o più.
:::

::: exercise exr:tcon-path-relation {level=2}
Dimostra che la relazione $\simeq$ della @def:tcon-path-component è una relazione di equivalenza. Scrivi il cammino per il passo transitivo come un'unica applicazione su $[0, 1]$ e dimostra che è continua con il @thm:tmap-pasting.
:::

::: exercise exr:tcon-interval-square {level=2}
1. Dimostra che $[0, 1]$ e $[0, 1]^2$ non sono omeomorfi.
2. Dimostra che la circonferenza senza due punti qualsiasi non è connessa e che la curva theta della @fig:tcon-cut-points senza due punti ben scelti è connessa. Deducine che i due spazi non sono omeomorfi.
3. Dimostra che la circonferenza $S^1$ e la sfera $S^2$ non sono omeomorfe.
:::

::: exercise exr:tcon-sine-local {level=2}
1. Dimostra che la curva sinusoidale del topologo non è localmente connessa nel punto $(0, 0)$.
2. Dimostra che una componente di uno spazio localmente connesso è aperta e chiusa.
:::

::: exercise exr:tcon-lean {level=2 lean=true}
In Mathlib, un insieme `s` è connesso quando vale `IsConnected s`. Dimostra questi due fatti in Lean.

1. L'immagine di un insieme connesso tramite un'applicazione continua è connessa.
2. Sia `s i` un sottoinsieme connesso di `X i` per ogni `i`. Allora l'insieme prodotto `Set.univ.pi s` è connesso.
:::

::: lean exr:tcon-lean
:::

::: exercise exr:tcon-products-proof {level=3}
Siano $(X_i)_{i \in I}$ spazi non vuoti e sia $X = \prod_i X_i$ non vuoto.

1. Dimostra che se $X$ è connesso allora ogni $X_i$ è connesso.
2. Scrivi il passo della dimostrazione del @thm:tcon-products in cui l'insieme $X_F$ è omeomorfo a $\prod_{i \in F} X_i$.
3. Dimostra che l'insieme $D$ di quella dimostrazione non è chiuso quando infiniti $X_i$ hanno due punti o più.
:::

::: exercise exr:tcon-quasi-proof {level=3}
Dimostra le parti 1 e 2 della @prop:tcon-quasi.
:::

::: exercise exr:tcon-local-quotient {level=3}
Sia $X$ localmente connesso e sia $q \colon X \to Y$ un'applicazione quoziente.

1. Sia $W$ un insieme aperto di $Y$ e sia $C$ una componente di $W$. Dimostra che $q^{-1}(C)$ è un'unione di componenti dell'insieme aperto $q^{-1}(W)$.
2. Deducine che $Y$ è localmente connesso.
:::

::: exercise exr:tcon-cofinite-paths {level=3}
Sia $X = \mathbb{N}$ con la topologia cofinita. Dimostra che $X$ non è connesso per archi. Sia $\gamma$ un cammino con $\gamma(0) \ne \gamma(1)$ e usa l'@exr:mcon-sierpinski per gli insiemi $\gamma^{-1}(n)$.
:::

::: exercise exr:tcon-compact-quasi {level=3}
Sia $X$ uno spazio compatto di Hausdorff. Il Capitolo 6 dimostra che due insiemi chiusi disgiunti di $X$ sono contenuti in aperti disgiunti. Usa questo fatto per dimostrare che ogni quasi-componente $Q$ di $X$ è connessa e che quindi $Q$ è una componente.

1. Supponi $Q = A \cup B$ con $A$ e $B$ disgiunti, chiusi e non vuoti, e prendi gli aperti disgiunti $U \supseteq A$ e $V \supseteq B$.
2. Dimostra che un numero finito di insiemi clopen che contengono un punto di $Q$ ha intersezione $W \subseteq U \cup V$.
3. Dimostra che $W \cap U$ è clopen e trova una contraddizione.
:::

::: exercise exr:tcon-sura-bura {level=4 source=engelking1989}
Il lemma di Šura-Bura afferma che in uno spazio compatto di Hausdorff $X$ ogni componente $C$ è l'intersezione degli insiemi clopen che la contengono.

1. Deducine il lemma dall'@exr:tcon-compact-quasi.
2. Sia $U$ un aperto con $C \subseteq U$. Dimostra che esiste un insieme clopen $W$ con $C \subseteq W \subseteq U$.
3. Deducine che uno spazio compatto di Hausdorff totalmente disconnesso ha una base di insiemi clopen.
:::

::: exercise exr:tcon-lennes {level=4 source=lennes1911}
Lennes chiamava separati due insiemi quando nessuno dei due incontra la chiusura dell'altro, e chiamava connesso un insieme che non è l'unione di due insiemi separati non vuoti.

1. Dimostra che un sottoinsieme $A$ di uno spazio $X$ è connesso nel senso della @def:tcon-connected esattamente quando non è l'unione di due insiemi separati non vuoti.
2. Dimostra che due insiemi chiusi disgiunti sono separati, che $(0, 1)$ e $(1, 2)$ sono separati, mentre $(0, 1]$ e $(1, 2)$ non lo sono.
:::
