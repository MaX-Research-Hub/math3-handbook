---
title: Colorazione degli archi e teorema di Vizing
source: content/D3-graph-theory/06-edge-coloring/index.md
source_hash: "07793480"
translator: agent
reviewed_by: ""
---

Ogni vertice del grafo di Petersen ha tre archi, quindi una colorazione degli archi richiede almeno tre colori. Tre colori non bastano. La @fig:ecol-opening mostra una colorazione con quattro colori, e il quarto colore compare solo su due archi. Una ricerca mostra che nessuna colorazione con quattro colori fa meglio.

::: figure fig:ecol-opening {fig=d3-ecol-opening width=0.42}
Il grafo di Petersen con una colorazione degli archi con quattro colori. Nessun vertice ha due archi incidenti dello stesso colore. Il quarto colore compare su due archi, e una ricerca mostra che un solo arco non basta.
:::

In D1 abbiamo definito l'[[chromatic-index|indice cromatico]] $\chi'(G)$ e abbiamo enunciato il teorema di Vizing: ogni grafo soddisfa $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$. Quindi ogni grafo appartiene a una di due classi, e la seconda classe è quella difficile. Questo capitolo dimostra il teorema di Vizing con un algoritmo, dimostra il teorema di Kőnig, per cui i grafi bipartiti appartengono alla prima classe, e trova grafi nella seconda classe. I multigrafi richiedono più colori, e la stima di Shannon dice quanti. Il capitolo si conclude con il legame di Tait tra le colorazioni degli archi con tre colori e il teorema dei quattro colori.

## Obiettivi

Dopo questo capitolo potrai:

- passare dalle colorazioni degli archi di $G$ a quelle dei vertici del suo grafo delle linee, e dedurre il teorema di Menger per gli archi dalla versione per i vertici;
- colorare gli archi di un grafo bipartito con $\Delta$ colori mediante cammini alternati;
- dimostrare il teorema di Vizing con ventagli e cammini alternati, ed eseguire l'algoritmo di Misra e Gries;
- dimostrare che un grafo appartiene alla seconda classe contando gli archi o per parità, e dimostrare che il grafo di Petersen vi appartiene;
- dimostrare la stima di Shannon per i multigrafi;
- dimostrare il teorema di Tait, che trasforma il teorema dei quattro colori in un enunciato sulle colorazioni degli archi dei grafi cubici.

## Prerequisiti

Da D1 servono le [[edge-coloring|colorazioni degli archi]] e l'indice cromatico (la @def:edge-coloring), la stima dal basso @eq:col-index-lower, le colorazioni dei grafi completi (la @prop:col-round-robin), la [[greedy-coloring|colorazione golosa]] (il @thm:greedy-bound), le [[kempe-chain|catene di Kempe]] (la @def:col-kempe-chain), i [[plane-graph|grafi piani]] con le loro facce, e il teorema dei quattro colori (il @thm:four-color). Dal Capitolo 1 serve il teorema di Menger (il @thm:kcon-menger). Dal Capitolo 3 servono le [[one-factorization|1-fattorizzazioni]] e il teorema di Kőnig sui grafi bipartiti regolari (il @thm:fctr-regular-bipartite). Dal Capitolo 4 serve il fatto che il grafo di Petersen non è hamiltoniano (il @thm:ham-petersen).
