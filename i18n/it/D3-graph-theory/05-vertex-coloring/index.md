---
title: "Colorazione dei vertici: teorema di Brooks, grafi di Mycielski e grafi critici"
source: content/D3-graph-theory/05-vertex-coloring/index.md
source_hash: "70217657"
translator: agent
reviewed_by: ""
---

Un triangolo richiede tre colori e $K_4$ ne richiede quattro. Un grafo richiede molti colori solo quando contiene una clique grande? La @fig:vcol-opening dice di no. Il suo grafo ha 11 vertici e nessun triangolo, quindi la sua clique più grande ha due vertici. Eppure non esiste nessuna colorazione propria con tre colori, e la figura ne mostra una con quattro.

::: figure fig:vcol-opening {fig=d3-vcol-opening width=0.5}
Il grafo di Grötzsch, con una colorazione propria con quattro colori. Non ha triangoli, e una ricerca su tutte le $3^{11}$ colorazioni con tre colori non ne trova nessuna propria.
:::

In D1 abbiamo dato le prime stime del [[chromatic-number|numero cromatico]] $\chi(G)$ ed enunciato il teorema di Brooks. In questo capitolo lo dimostriamo e ci chiediamo quanto $\chi(G)$ possa essere lontano dalle stime. Mycielski ed Erdős forniscono grafi senza cicli corti e con numero cromatico grande. Vengono poi i grafi critici, il polinomio cromatico, che conta le colorazioni, e i grafi perfetti, per i quali la stima con le clique è esatta.

## Obiettivi

Dopo questo capitolo potrai:

- stimare $\chi(G)$ con il più grande dei gradi minimi dei sottografi, e colorare i grafi di intervalli con il minor numero di colori;
- dimostrare il teorema di Brooks e trovare una colorazione con $\Delta(G)$ colori con un programma;
- costruire grafi privi di triangoli con qualsiasi numero cromatico, e spiegare perché esistono grafi con calibro grande e numero cromatico grande;
- dimostrare che i grafi critici hanno grado minimo grande, nessuna clique separante e alta connettività per archi;
- calcolare polinomi cromatici per eliminazione e contrazione;
- riconoscere i grafi cordali con un ordine di eliminazione perfetta, e colorarli con $\omega(G)$ colori.

## Prerequisiti

Da D1 servono le [[coloring|colorazioni]], il numero cromatico con le sue stime dal basso (@prop:col-lower-bounds), la [[greedy-coloring|colorazione golosa]] (@alg:greedy-coloring, @thm:greedy-bound), il teorema di Brooks come enunciato nel @thm:brooks con il caso @prop:col-brooks-nonregular, e il teorema di Kőnig (@thm:konig). La Sezione 5.4 usa la probabilità finita di D1, Capitolo 15: linearità del valore atteso (@thm:linearity-expectation-finite) e disuguaglianza di Markov (@prop:dp-markov). Dal Capitolo 1 servono i [[cut-vertex|vertici di taglio]], i [[graph-block|blocchi]] e i blocchi foglia, la [[edge-connectivity|connettività per archi]] e la [[edge-contraction|contrazione]] $G/e$.
