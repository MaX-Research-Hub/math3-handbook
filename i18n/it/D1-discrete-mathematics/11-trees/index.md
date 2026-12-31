---
title: Alberi
source: content/D1-discrete-mathematics/11-trees/index.md
source_hash: "24211877"
translator: agent
reviewed_by: ""
---

Un'azienda vuole collegare dieci città con cavi in modo che un segnale possa passare da ogni città a tutte le altre. Ogni cavo ha un prezzo. Un cavo che chiude un anello non è mai necessario: il segnale può percorrere l'anello dall'altra parte. Quindi la rete più economica non ha cicli ed è connessa. Un grafo di questo tipo è un albero. Gli alberi sono i grafi connessi con il minor numero di archi. Si incontrano come alberi genealogici, come le cartelle di un computer, come gli alberi di ricerca del Capitolo 10 e come strutture che memorizzano dati in un programma.

In questo capitolo dimostriamo che diverse definizioni di albero sono equivalenti e mostriamo come ragionare per induzione sugli alberi, usando le foglie come strumento. Ogni grafo connesso contiene un albero che raggiunge tutti i vertici. Quando gli archi hanno prezzi, due algoritmi golosi trovano l'albero più economico: l'algoritmo di Kruskal con la struttura union-find e l'algoritmo di Prim. Poi il capitolo conta gli alberi. Un albero con una radice porta agli alberi binari e ai numeri di Catalan, e il codice di Prüfer dimostra la formula di Cayley: esistono $n^{n-2}$ alberi su $n$ vertici etichettati. La @fig:trees-six mostra gli alberi con sei vertici, a meno di isomorfismo.

::: figure fig:trees-six {fig=d1-trees-six width=0.85}
I sei alberi con sei vertici, a meno di isomorfismo, con il numero di foglie di ciascuno. Il primo è il cammino $P_6$ e l'ultimo è la stella $K_{1,5}$.
:::

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che le definizioni abituali di albero sono equivalenti e usare quella più adatta al problema;
- dimostrare enunciati sugli alberi per induzione, con una foglia come passo;
- trovare un albero ricoprente di un grafo connesso e un albero ricoprente di peso minimo di un grafo pesato con gli algoritmi di Kruskal e Prim;
- dimostrare la proprietà del taglio e la correttezza dell'algoritmo di Kruskal;
- spiegare union-find con unione per dimensione e compressione dei cammini;
- contare gli alberi binari e calcolare il codice di Prüfer di un albero etichettato e l'albero di un codice;
- dimostrare la formula di Cayley.

## Prerequisiti

Serve il Capitolo 10: passeggiate, cammini, cicli, componenti connesse, ponti (@prop:conn-bridge-cycle) e gli alberi di ricerca della visita in ampiezza. Dal Capitolo 3 servono i cammini reticolari del @cor:bin-paths-below, e dal Capitolo 7 i numeri di Catalan (@def:catalan-number). Da F1 servono l'[[strong-induction|induzione forte]] e le [[bijective|biiezioni]]. L'ultima sezione usa i determinanti e la matrice laplaciana di A1, e nient'altro nel capitolo dipende da essa.
