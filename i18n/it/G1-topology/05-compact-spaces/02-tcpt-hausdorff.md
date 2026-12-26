---
title: Spazi di Hausdorff e insiemi compatti
source: content/G1-topology/05-compact-spaces/02-tcpt-hausdorff.md
source_hash: "30f72850"
translator: agent
reviewed_by: ""
---

In uno spazio metrico due punti distinti $x$ e $y$ appartengono a palle disgiunte di raggio $d(x, y)/2$. Molte dimostrazioni sugli spazi metrici compatti usano questo fatto, ma in uno spazio topologico può non valere.

::: definition def:tcpt-hausdorff (Spazio di Hausdorff)
Uno spazio topologico $X$ è uno **spazio di Hausdorff** quando per due punti distinti $x$ e $y$ di $X$ esistono insiemi aperti disgiunti $U$ e $V$ con $x \in U$ e $y \in V$.
:::

::: lean def:tcpt-hausdorff
:::

Ogni spazio metrico è uno spazio di Hausdorff, e allo stesso modo ogni sottospazio di uno spazio di Hausdorff. La retta di Sorgenfrey è uno spazio di Hausdorff, poiché la sua topologia è più fine della topologia usuale di $\mathbb{R}$. Questi spazi non sono spazi di Hausdorff:

- uno spazio indiscreto con due punti o più, e lo spazio di Sierpiński;
- un insieme infinito con la topologia cofinita, poiché due insiemi aperti non vuoti si incontrano sempre;
- la retta con due origini della @prop:spq-two-origins.

::: proposition prop:tcpt-unique-limits (Unicità del limite)
In uno spazio di Hausdorff una successione ha al più un limite.
:::

::: proof
Sia $x_n \to x$ e $x_n \to y$ con $x \ne y$. Prendi gli aperti disgiunti $U \ni x$ e $V \ni y$. Per $n$ abbastanza grande il punto $x_n$ sta sia in $U$ sia in $V$, e questo è impossibile.
:::

::: lean prop:tcpt-unique-limits
:::

Il viceversa è falso. Un insieme non numerabile con la topologia conumerabile non è uno spazio di Hausdorff, poiché due insiemi aperti non vuoti si incontrano sempre. Però una successione converge solo se è costante a partire da un certo indice (@prop:tsp-cocountable-sequences), quindi ha al più un limite.

Ora dimostriamo i fatti che rendono utili gli insiemi compatti. Il primo non richiede proprietà di separazione.

::: theorem thm:tcpt-closed-subset (Sottoinsiemi chiusi)
Un sottoinsieme chiuso $F$ di uno spazio compatto $X$ è compatto.
:::

::: proof
Sia $\mathcal{U}$ una famiglia di aperti di $X$ la cui unione contiene $F$. Aggiungi a questa famiglia l'aperto $X \setminus F$. È un ricoprimento aperto di $X$, quindi ha un sottoricoprimento finito. Gli insiemi di $\mathcal{U}$ nel sottoricoprimento ricoprono $F$.
:::

::: lean thm:tcpt-closed-subset
:::

::: theorem thm:tcpt-compact-closed (Gli insiemi compatti sono chiusi)
Sia $X$ uno spazio di Hausdorff, sia $K \subseteq X$ compatto e sia $x \in X \setminus K$. Allora esistono aperti disgiunti $U \supseteq K$ e $V \ni x$. In particolare, $K$ è chiuso.
:::

::: proof
Per ogni $y \in K$ prendi gli aperti disgiunti $U_y \ni y$ e $V_y \ni x$. Gli insiemi $U_y$ ricoprono $K$, quindi un numero finito, $U_{y_1}, \dots, U_{y_n}$, basta a ricoprire $K$. Sia $U$ la loro unione e $V = V_{y_1} \cap \dots \cap V_{y_n}$. Allora $U$ e $V$ sono aperti, $K \subseteq U$, $x \in V$ e $U \cap V = \varnothing$. Quindi ogni punto fuori da $K$ ha un intorno aperto che non incontra $K$, e $X \setminus K$ è aperto.
:::

::: lean thm:tcpt-compact-closed
:::

La @fig:tcpt-separate illustra la dimostrazione. Senza la proprietà di Hausdorff il teorema non vale: in uno spazio cofinito infinito ogni sottoinsieme è compatto, e solo i sottoinsiemi finiti e l'intero spazio sono chiusi.

::: figure fig:tcpt-separate {fig=g1-tcpt-separate width=0.8}
Un insieme compatto $K$ e un punto $x$ fuori da $K$. Ogni punto $y_i$ di $K$ ha un aperto $U_i$ che non incontra un aperto $V_i$ intorno a $x$. Tre insiemi $U_i$ ricoprono $K$, e l'intersezione dei tre insiemi $V_i$ è l'insieme in colore intorno a $x$.
:::

::: theorem thm:tcpt-image (Immagini continue)
Sia $f \colon X \to Y$ continua e sia $K \subseteq X$ compatto. Allora $f(K)$ è compatto.
:::

::: proof
Sia $\mathcal{V}$ una famiglia di aperti di $Y$ la cui unione contiene $f(K)$. Le controimmagini $f^{-1}(V)$ con $V \in \mathcal{V}$ sono aperte e la loro unione contiene $K$. Un numero finito, $f^{-1}(V_1), \dots, f^{-1}(V_n)$, basta a ricoprire $K$. Allora $V_1, \dots, V_n$ ricoprono $f(K)$.
:::

::: lean thm:tcpt-image
:::

Quindi una funzione continua da uno spazio compatto a $\mathbb{R}$ è limitata e raggiunge un valore massimo e un valore minimo, come nel @thm:mcont-extreme-value. La sua immagine è un sottoinsieme compatto di $\mathbb{R}$, quindi chiuso e limitato. I tre teoremi portano al prossimo risultato, che per gli spazi metrici è il @thm:mcont-compact-bijection.

::: theorem thm:tcpt-homeomorphism (Biiezioni da uno spazio compatto)
Sia $X$ compatto, sia $Y$ uno spazio di Hausdorff e sia $f \colon X \to Y$ continua. Allora $f$ è un'applicazione chiusa. Se $f$ è una biiezione, allora è un omeomorfismo.
:::

::: proof
Sia $F \subseteq X$ chiuso. Allora $F$ è compatto per il @thm:tcpt-closed-subset, quindi $f(F)$ è compatto per il @thm:tcpt-image e chiuso per il @thm:tcpt-compact-closed. Se $f$ è una biiezione, l'inversa $g$ soddisfa $g^{-1}(F) = f(F)$ per ogni chiuso $F$. Quindi $g$ è continua e $f$ è un omeomorfismo.
:::

::: lean thm:tcpt-homeomorphism
:::

Questo teorema è un modo comune di dimostrare che due spazi sono omeomorfi. Per esempio, l'applicazione $[0, 1] \to S^1$ definita da $t \mapsto (\cos 2\pi t, \sin 2\pi t)$ incolla $0$ e $1$ e dà una biiezione continua dal quoziente $[0, 1]/\{0, 1\}$ a $S^1$. Il quoziente è compatto come immagine continua di $[0, 1]$ e $S^1$ è uno spazio di Hausdorff, quindi i due sono omeomorfi. Le condizioni servono. L'identità da $[0, 1]$ con la topologia discreta a $[0, 1]$ con la topologia usuale è una biiezione continua verso uno spazio di Hausdorff. Non è un omeomorfismo, poiché lo spazio discreto non è compatto.

::: check chk:tcpt-hausdorff
1. Quali di questi spazi sono spazi di Hausdorff: $\mathbb{Q}$, lo spazio di Sierpiński, $\mathbb{R}$ con la topologia conumerabile?
2. Nella retta con due origini $L$, dimostra che l'insieme $K = q([-1, 1] \times \{ 1 \})$ è compatto e che $0_2$ appartiene alla sua chiusura. Quindi $K$ non è chiuso.
3. Trova una biiezione continua da $[0, 1)$ a $S^1$. Perché non contraddice il @thm:tcpt-homeomorphism?
:::
