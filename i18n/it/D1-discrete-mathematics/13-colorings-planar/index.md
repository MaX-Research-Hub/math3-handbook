---
title: Colorazioni e grafi planari
source: content/D1-discrete-mathematics/13-colorings-planar/index.md
source_hash: "e7734489"
translator: agent
reviewed_by: ""
---

Prendi una carta di stati e colorala in modo che due stati con un confine comune ricevano colori diversi. Di quanti colori hai bisogno? Nel 1852 F. Guthrie si chiese se quattro colori bastino per ogni carta. La risposta richiese 124 anni e un computer. In questo capitolo dimostriamo che cinque colori bastano.

::: figure fig:map-coloring {fig=d1-map-coloring width=0.95}
Una carta di undici stati e il suo grafo. (a) La carta in quattro colori; due stati con un confine comune hanno colori diversi. (b) Un vertice per ogni stato e un arco per ogni confine comune. Lo stato con colore 4 tocca altri cinque, che formano un ciclo dispari attorno a quello stato, quindi tre colori non bastano.
:::

La @fig:map-coloring mostra il primo passo: una carta diventa un grafo, con un vertice per ogni stato e un arco per ogni confine comune. Una colorazione della carta è allora una colorazione dei vertici in cui i due estremi di ogni arco sono diversi. Le colorazioni hanno senso per ogni grafo e descrivono molti problemi di pianificazione.

## Obiettivi

Dopo questo capitolo potrai:

- trovare il numero cromatico di grafi piccoli, con una colorazione per la stima dall'alto e una clique o un ciclo dispari per la stima dal basso;
- eseguire l'algoritmo di colorazione goloso, dimostrare la stima $\chi(G) \le \Delta(G) + 1$ e spiegare perché l'ordine dei vertici conta;
- dimostrare che un grafo è 2-colorabile esattamente quando non ha cicli dispari, ed enunciare il teorema di Brooks;
- dimostrare la formula di Eulero $v - e + f = 2$ per i grafi piani connessi per induzione sul numero di archi;
- usare la stima $e \le 3v - 6$ per dimostrare che $K_5$ e $K_{3,3}$ non sono planari;
- dimostrare il teorema dei cinque colori con le catene di Kempe, e raccontare la storia del teorema dei quattro colori;
- colorare gli archi di un grafo completo con un numero pari di vertici con un girone all'italiana.

## Prerequisiti

Ti serve il Capitolo 9: [[simple-graph|grafi semplici]] (@def:simple-graph), [[vertex-degree|gradi]] (@def:degree), [[subgraph|sottografi]] (@def:subgraph), [[bipartite-graph|grafi bipartiti]] (@def:bipartite-graph) e il conteggio delle strette di mano del @thm:handshake. Ti serve il Capitolo 10: cammini, cicli e grafi connessi (@def:path, @def:cycle, @def:connected), e il test del ciclo dispari per i grafi bipartiti (@thm:bipartite-odd-cycle). La Sezione 5 usa gli alberi e le loro foglie del Capitolo 11 (@def:tree, @prop:tree-two-leaves). La Sezione 8 usa gli accoppiamenti del Capitolo 12 (@def:matching). Da F1 ti servono le [[function|funzioni]] e le [[proof-by-induction|dimostrazioni per induzione]]. La Sezione 5 enuncia il teorema della curva di Jordan senza dimostrazione.
