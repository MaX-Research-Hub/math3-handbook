---
title: Colorazione con liste e teorema delle cinque scelte di Thomassen
source: content/D3-graph-theory/07-list-coloring/index.md
source_hash: "f0a11dc8"
translator: agent
reviewed_by: ""
---

Il grafo $K_{3,3}$ è bipartito, quindi due colori bastano per colorarlo. Ora supponi che ogni vertice debba scegliere il suo colore da una lista personale. Nella @fig:lcol-opening ogni vertice ha una lista di due colori, e i sei vertici non possono scegliere tutti contemporaneamente. Avere due colori in ogni lista è meno che avere due colori per tutti.

::: figure fig:lcol-opening {fig=d3-lcol-opening width=0.42}
Il grafo $K_{3,3}$ con una lista di due colori su ogni vertice. Entrambi i lati portano le liste $\{1, 2\}$, $\{1, 3\}$ e $\{2, 3\}$. Nessuna scelta di un colore da ciascuna lista assegna colori diversi agli estremi di ogni arco.
:::

Questo capitolo studia le colorazioni con liste. La dimensione minima di lista che sempre funziona è il numero di scelta $\operatorname{ch}(G)$. È almeno il numero cromatico e può essere molto più grande: ci sono grafi bipartiti che richiedono liste lunghe quanto si vuole. Il risultato principale è il teorema di Thomassen, secondo cui ogni grafo planare ha una colorazione con liste di dimensione cinque. Liste di dimensione quattro non bastano, come mostra un grafo planare di Voigt. Il capitolo si conclude con il teorema di Galvin sulle liste per gli archi di un grafo bipartito, la cui dimostrazione usa gli accoppiamenti stabili di D1.

## Obiettivi

Dopo questo capitolo potrai:

- definire le colorazioni con liste e il numero di scelta e stimarlo con $\chi$ e con $\operatorname{col}$;
- dimostrare che un dato grafo non è $k$-selezionabile costruendo liste, e dimostrare che la distanza tra $\operatorname{ch}$ e $\chi$ può essere grande quanto si vuole;
- dimostrare che i cicli pari sono 2-selezionabili e ridurre un grafo al suo cuore;
- dimostrare la versione per liste del teorema di Brooks per grafi 2-connessi;
- dimostrare il teorema di Thomassen per induzione sulle quasi-triangolazioni ed eseguirlo come algoritmo;
- verificare l'esempio di Voigt di un grafo planare che non è 4-selezionabile;
- colorare un grafo per liste con un'orientazione perfetta rispetto ai nuclei e dimostrare il teorema di Galvin con gli accoppiamenti stabili.

## Prerequisiti

Da D1 ti servono le [[coloring|colorazioni]] e il numero cromatico, e la [[greedy-coloring|colorazione golosa]] (@thm:greedy-bound). Ti servono inoltre i [[plane-graph|grafi piani]] con le loro facce (@def:plane-graph, @def:face), le stime sul numero di archi per i grafi planari (@prop:planar-edge-bound), il teorema dei cinque colori (@thm:five-color), il teorema di Hall (@thm:hall) e gli [[stable-matching|accoppiamenti stabili]] con l'algoritmo di Gale e Shapley (@def:stable-matching, @thm:gale-shapley). Dal Capitolo 1 ti servono i [[graph-block|blocchi]] (@def:kcon-block) e i [[directed-graph|grafi orientati]] con i gradi uscenti (@def:kcon-directed-graph). Dal Capitolo 5 ti serve il numero di colorazione $\operatorname{col}(G)$ (@def:vcol-degenerate) e il teorema di Brooks (@thm:vcol-brooks). Dal Capitolo 6 ti servono il grafo delle linee (@def:ecol-line-graph) e il teorema di Kőnig sulle colorazioni degli archi (@thm:ecol-konig).
