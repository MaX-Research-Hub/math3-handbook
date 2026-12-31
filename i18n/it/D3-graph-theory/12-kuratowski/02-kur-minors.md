---
title: Suddivisioni e minori
source: content/D3-graph-theory/12-kuratowski/02-kur-minors.md
source_hash: "c80acddc"
translator: agent
reviewed_by: ""
---

Un grafo che contiene un grafo non planare è non planare. «Contenere» può significare tre cose: come sottografo, come suddivisione oppure come minore. Questa sezione le confronta per $K_5$ e $K_{3,3}$.

## Suddivisioni

::: definition def:kur-subdivision (Suddivisione e minore topologico)
Una **suddivisione** di un grafo $H$ sostituisce ogni arco $uv$ di $H$ con un cammino da $u$ a $v$. I vertici interni dei cammini sono nuovi e cammini diversi non hanno alcun vertice interno in comune. I vertici di $H$ sono i [vertici di ramificazione]{.idx} della suddivisione. Un grafo $H$ è un **minore topologico** di $G$ se $G$ ha un sottografo che è una suddivisione di $H$.
:::

::: lean def:kur-subdivision
:::

Un cammino di lunghezza 1 è ammesso, quindi $H$ è una suddivisione di se stesso. Un disegno di una suddivisione di $H$ è un disegno di $H$, se leggiamo ogni cammino come un unico arco. Quindi un grafo che ha un minore topologico non planare non è planare. Un [sottografo di Kuratowski]{.idx} di $G$ è un sottografo che è una suddivisione di $K_5$ o di $K_{3,3}$. La @fig:kur-subdivision ne mostra uno nel grafo di Petersen.

::: figure fig:kur-subdivision {fig=d3-kur-subdivision width=0.42}
Un sottografo di Kuratowski del grafo di Petersen, con linee spesse. I vertici di ramificazione di un lato di $K_{3,3}$ sono i punti, e quelli dell'altro lato sono i quadrati. I cammini spessi hanno uno o due archi. Il vertice vuoto e i suoi tre archi tratteggiati non vengono usati.
:::

Una suddivisione di $H$ ha i gradi di $H$ nei vertici di ramificazione e grado 2 negli altri vertici. Il grafo di Petersen è cubico, quindi non ha suddivisioni di $K_5$, i cui vertici di ramificazione richiedono grado 4.

## Minori

::: definition def:kur-minor (Minore)
Un grafo $H$ è un **minore** di $G$ se $G$ ha insiemi disgiunti $V_h$ di vertici, uno per ogni vertice $h$ di $H$, con due proprietà. Ciascun $G[V_h]$ è connesso e, per ogni arco $hk$ di $H$, qualche arco di $G$ unisce $V_h$ a $V_k$. Gli insiemi $V_h$ sono gli [insiemi di ramificazione]{.idx}.
:::

::: lean def:kur-minor
:::

Contrai tutti gli archi interni a ogni insieme di ramificazione, togli gli altri vertici e togli gli archi che a $H$ non servono. Il risultato è $H$. Viceversa, una successione di eliminazioni e contrazioni (@def:kcon-contraction) dà un minore, i cui insiemi di ramificazione sono gli insiemi dei vertici che si sono fusi. Un minore di un minore è un minore: prendi l'unione degli insiemi di ramificazione.

Una suddivisione di $H$ in $G$ dà $H$ come minore. Come insieme di ramificazione prendi un vertice di ramificazione insieme ai vertici interni dei cammini che partono da esso, tranne un vertice interno per ogni cammino che ha un vertice interno. Quindi un minore topologico è un minore. Il viceversa non vale. La @fig:kur-minor contrae i cinque raggi del grafo di Petersen per ottenere $K_5$, ma il grafo di Petersen non ha suddivisioni di $K_5$.

::: figure fig:kur-minor {fig=d3-kur-minor width=0.42}
Il grafo di Petersen con i cinque insiemi di ramificazione di un minore $K_5$, un colore per ciascuno. Ogni insieme di ramificazione è un raggio, che unisce un vertice esterno a un vertice interno. Due insiemi di ramificazione qualsiasi sono uniti da un arco del ciclo esterno o del pentagramma interno.
:::

Una famiglia di grafi è **chiusa per minori** se contiene ogni minore di ciascuno dei suoi grafi.

::: theorem thm:kur-minor-closed (I grafi planari sono chiusi per minori) {lean="none: needs graph minors and planarity, which Mathlib does not have"}
Ogni minore di un grafo planare è planare.
:::

::: proof
Un disegno di $G$ contiene un disegno di $G - v$ e di $G - e$. Quindi, per l'osservazione dopo la @def:kur-minor, basta disegnare $G/e$ per un arco $e = xy$ di un grafo piano $G$. Sia $A$ la spezzata che disegna $e$. I punti abbastanza vicini ad $A$ formano una striscia sottile attorno ad $A$ che incontra solo gli archi in $x$ e in $y$, ciascuno in un breve pezzo vicino al suo estremo. Togli $A$. Ogni arco $yz$ con $z \ne x$ ora termina nel punto in cui entra nella striscia. Prolungalo all'interno della striscia, lungo $A$, fino a $x$, e tieni i prolungamenti a distanze diverse da $A$, nell'ordine degli archi attorno a $y$. Non si intersecano, e il vertice $x$ fa ora da nuovo vertice di $G/e$. Dove due archi uniscono ora $x$ allo stesso vertice, togline uno.
:::

Per due grafi di grado massimo 3 le due nozioni coincidono. La dimostrazione usa il seguente lemma su tre vertici in un grafo connesso.

::: lemma lem:kur-tripod (Tre vertici in un grafo connesso) {lean="none: Mathlib has no internally disjoint paths; the proof is long"}
Sia $D$ un grafo connesso e $a, b, c$ vertici di $D$. Allora $D$ ha un vertice $z$ e tre cammini da $z$ ad $a$, $b$ e $c$ che si incontrano solo in $z$. Un cammino può avere lunghezza 0.
:::

::: proof
Prendi un cammino $P$ da $a$ a $b$ in $D$, e un cammino $Q$ di lunghezza minima da $c$ a un vertice di $P$. Sia $z$ l'estremo di $Q$ su $P$. Le due parti di $P$ da $z$ ad $a$ e a $b$, e $Q$ da $z$ a $c$, si incontrano solo in $z$, poiché $Q$ ha solo $z$ su $P$.
:::

::: theorem thm:kur-k5-k33-minor (Minori e suddivisioni dei grafi di Kuratowski) {lean="none: needs graph minors and subdivisions, which Mathlib does not have"}
1. Se $K_{3,3}$ è un minore di $G$, allora $G$ ha una suddivisione di $K_{3,3}$.
2. Se $K_5$ è un minore di $G$, allora $G$ ha una suddivisione di $K_5$ o di $K_{3,3}$.

Quindi $G$ ha un minore $K_5$ o $K_{3,3}$ se e solo se $G$ ha un sottografo di Kuratowski.
:::

::: proof
1. Siano $V_h$ gli insiemi di ramificazione. Per ogni arco $hk$ di $K_{3,3}$ scegli un arco di $G$ da $V_h$ a $V_k$. Ciascun $V_h$ incontra tre archi scelti, nei vertici $a$, $b$ e $c$ di $V_h$, non necessariamente distinti. Il @lem:kur-tripod in $G[V_h]$ dà un vertice $z_h$ con tre cammini ad $a$, $b$ e $c$ che si incontrano solo in $z_h$. I vertici $z_h$, i cammini e gli archi scelti formano una suddivisione di $K_{3,3}$ con vertici di ramificazione $z_h$.

2. Scegli gli archi tra gli insiemi di ramificazione come prima. Ora ogni $V_h$ incontra quattro archi scelti, in $a, b, c, d$. Il @lem:kur-tripod dà un vertice $z$ con cammini ad $a$, $b$ e $c$ in $G[V_h]$ che si incontrano solo in $z$. Prendi un cammino $Q$ di lunghezza minima da $d$ a un vertice $y$ di questi tre cammini. Se $y = z$, quattro cammini vanno da $z$ ad $a, b, c, d$ e si incontrano solo in $z$; diciamo allora che $V_h$ è una stella. Se tutti e cinque gli insiemi di ramificazione sono stelle, otteniamo una suddivisione di $K_5$ come nella parte 1.

Altrimenti qualche $V_v$ non è una stella, e $y \ne z$ appartiene a uno dei tre cammini, diciamo quello verso $c$. Poni $x = z$, e sia $R$ la parte di quel cammino da $x$ a $y$. Allora due cammini vanno da $x$ ad $a$ e $b$, due cammini vanno da $y$ a $c$ e $d$, e questi cammini e $R$ si incontrano solo nei loro estremi. Siano $a_1, a_2$ i due insiemi di ramificazione raggiunti dagli archi scelti dalla parte di $x$, e $b_1, b_2$ quelli raggiunti dalla parte di $y$. In ciascuno di $V_{a_1}, V_{a_2}, V_{b_1}, V_{b_2}$, il @lem:kur-tripod dà un centro con tre cammini: in $V_{a_i}$ verso gli archi scelti verso $V_v$, $V_{b_1}$ e $V_{b_2}$, e in $V_{b_i}$ verso quelli verso $V_v$, $V_{a_1}$ e $V_{a_2}$. Questa è una suddivisione di $K_{3,3}$ con i lati $\{x, b_1, b_2\}$ e $\{y, a_1, a_2\}$, dove $b_i$ e $a_i$ indicano i centri. Il cammino $R$ dà l'arco da $x$ a $y$.

L'ultima affermazione segue, poiché un sottografo di Kuratowski dà un minore per le osservazioni sopra.
:::

::: lemma lem:kur-contraction (Contrazione e sottografi di Kuratowski) {lean="none: needs edge contraction and subdivisions, which Mathlib does not have"}
Se $G/e$ ha un sottografo di Kuratowski, allora anche $G$ ne ha uno.
:::

::: proof
Per il @thm:kur-k5-k33-minor il grafo $G/e$ ha $K_5$ o $K_{3,3}$ come minore. Un minore di $G/e$ è un minore di $G$. Quindi $G$ ha lo stesso minore, e il @thm:kur-k5-k33-minor dà un sottografo di Kuratowski di $G$.
:::

::: check chk:kur-minors
1. $K_4$ è un minore del cubo $Q_3$? È un minore topologico?
2. Quale grafo si ottiene dal ciclo $C_6$ contraendo due archi opposti?
3. Perché una suddivisione di $K_5$ ha almeno cinque vertici di grado 4?
:::
