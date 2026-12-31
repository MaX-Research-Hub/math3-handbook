---
title: Sottografi e complementari
source: content/D1-discrete-mathematics/09-graphs/05-subgraphs-complements.md
source_hash: "cd7c010e"
translator: agent
reviewed_by: ""
---

Un grafo spesso contiene un grafo più piccolo che interessa per una domanda: un triangolo di amici, un cammino tra due città, gli esami di una classe. Questa sezione rende preciso «contiene» in due modi, e poi rovescia un grafo con il suo complementare.

## Sottografi

::: definition def:subgraph (Sottografo)
Un grafo $H$ è un **sottografo** di un grafo $G$ quando $V(H) \subseteq V(G)$ e $E(H) \subseteq E(G)$. Scrivi $H \subseteq G$. Quando $V(H) = V(G)$, il sottografo è [ricoprente]{.idx}.
:::

::: lean def:subgraph
:::

Un sottografo mantiene alcuni vertici e alcuni archi, e ogni arco che mantiene deve mantenere anche i suoi due estremi, poiché $H$ è un grafo. Un sottografo ricoprente mantiene tutti i vertici ed elimina alcuni archi. Il Capitolo 11 cerca sottografi ricoprenti che sono alberi, e il Capitolo 12 cerca sottografi ricoprenti in cui ogni vertice ha grado 1.

::: definition def:induced-subgraph (Sottografo indotto)
Sia $G = (V, E)$ un grafo e $S \subseteq V$. Il sottografo **indotto** da $S$ è il grafo $G[S]$ con insieme dei vertici $S$ e con archi tutti gli archi di $G$ con entrambi gli estremi in $S$.
:::

::: lean def:induced-subgraph
:::

Quindi $G[S]$ è il più grande sottografo di $G$ con insieme dei vertici $S$: mantiene ogni arco che può mantenere. Un sottografo $H$ di $G$ è un [sottografo indotto]{.idx} quando $H = G[V(H)]$. La @fig:subgraph-induced mostra la differenza.

::: figure fig:subgraph-induced {fig=d1-subgraph-induced width=1.0}
Nel primo riquadro: un grafo $G$ con cinque vertici e sette archi. Nel secondo: un sottografo $H$ con insieme dei vertici $S = \{1, 2, 3, 4\}$ e i tre archi $12$, $23$, $34$. Gli archi tratteggiati $14$ e $13$ di $G$ uniscono vertici di $S$ ma non sono in $H$, quindi $H$ non è indotto. Nel terzo: il sottografo indotto $G[S]$, che mantiene tutti e cinque gli archi di $G$ interni a $S$.
:::

Due operazioni danno sottografi indotti e sottografi ricoprenti. Per un vertice $v$, il grafo $G - v = G[V \setminus \{v\}]$ elimina $v$ e tutti gli archi incidenti in $v$. Per un arco $e$, il grafo $G - e = (V, E \setminus \{e\})$ elimina $e$ e mantiene entrambi i suoi estremi. Le dimostrazioni per induzione sul numero di vertici spesso eliminano un vertice, come nella dimostrazione del @thm:graph-havel-hakimi.

Un insieme $S$ di vertici è una [clique]{.idx} quando $G[S]$ è completo, e un [insieme indipendente]{.idx} quando $G[S]$ non ha archi. In un grafo di amicizie, una clique è un gruppo in cui tutti si conoscono, e un insieme indipendente è un gruppo di estranei. Il Capitolo 14 mostra che ogni grafo grande ha una clique grande o un insieme indipendente grande.

::: example ex:graph-subgraph-count (Quanti sottografi?)
Quanti sottografi ricoprenti ha $K_4$? Un sottografo ricoprente è una scelta di un sottoinsieme dei 6 archi, quindi ce ne sono $2^6 = 64$. Quanti sottografi indotti ha $K_4$ con almeno un vertice? Un sottografo indotto è una scelta di un sottoinsieme non vuoto dei 4 vertici, quindi ce ne sono $2^4 - 1 = 15$, e ciascuno è un grafo completo.
:::

## Il complementare

::: definition def:complement-graph (Complementare)
La **complementare** di un grafo $G = (V, E)$ è il grafo $\overline{G}$ con lo stesso insieme dei vertici $V$ in cui due vertici distinti sono adiacenti esattamente quando non lo sono in $G$.
:::

::: lean def:complement-graph
:::

Gli archi di $G$ e di $\overline{G}$ insieme sono tutte le $\binom{n}{2}$ coppie, e nessuna coppia è in entrambi. Quindi
$$ \lvert E(G) \rvert + \lvert E(\overline{G}) \rvert = \binom{n}{2} , \qquad \deg_G(v) + \deg_{\overline{G}}(v) = n - 1 $$ {#eq:graph-complement-counts}
per ogni vertice $v$: ciascuno degli altri $n - 1$ vertici è un vicino di $v$ in esattamente uno dei due grafi. Il complementare del complementare è di nuovo $G$. La @fig:complement mostra un grafo con 6 archi e il suo complementare con 4. Il complementare di $K_n$ è il grafo vuoto su $n$ vertici. Una clique di $G$ è un insieme indipendente di $\overline{G}$, e vale anche il viceversa.

::: figure fig:complement {fig=d1-complement width=0.75}
Nel primo riquadro: il grafo $G$ con il ciclo $1, 2, 3, 4, 5$ e la corda $13$. Nel secondo: il suo complementare $\overline{G}$, con i quattro archi $14$, $24$, $25$, $35$ in colore e gli archi di $G$ più chiari. Insieme i due grafi hanno tutte le 10 coppie, e ogni vertice ha 4 vicini nei due grafi messi insieme.
:::

Nella @fig:complement, i gradi in $G$ sono $3, 2, 3, 2, 2$ per i vertici $1, \dots, 5$, e in $\overline{G}$ sono $1, 2, 1, 2, 2$, il che è coerente con l'@eq:graph-complement-counts. Alcuni grafi hanno la stessa forma del loro complementare. Il ciclo $C_5$ è uno di questi: il suo complementare è la stella a cinque punte, che è di nuovo un ciclo di lunghezza 5. Un grafo così è [autocomplementare]{.idx}, e l'@exr:graph-self-complementary trova per quali $n$ è possibile.

::: example ex:graph-complement-bipartite (Il complementare di $K_{p,q}$)
Il complementare di $K_{p,q}$ non ha archi tra le parti, poiché $K_{p,q}$ li ha tutti. Ha ogni arco all'interno di ciascuna parte, poiché $K_{p,q}$ non ne ha nessuno. Quindi è un $K_p$ e un $K_q$ affiancati, senza archi tra loro.
:::

::: pitfall pit:graph-subgraph-not-induced (Un sottografo non è necessariamente indotto)
«Il grafo $G$ contiene un triangolo» significa che $K_3$ è un sottografo. «Il grafo $G$ contiene $C_4$» significa un sottografo, quindi un $K_4$ contiene $C_4$, anche se nessun insieme di 4 vertici di $K_4$ induce un $C_4$. Alcuni libri usano «contiene» per sottografi indotti. Controlla quale dei due significati ha in un enunciato.
:::

::: check chk:graph-subgraphs
1. Sia $G$ il grafo della @fig:subgraph-induced. Trova $G[\{3, 4, 5\}]$ e $G - 3$.
2. Quanti archi ha il complementare di $C_6$, e qual è la sua sequenza dei gradi?
3. Ogni sottografo indotto di un grafo bipartito è bipartito? Ogni sottografo?
:::
