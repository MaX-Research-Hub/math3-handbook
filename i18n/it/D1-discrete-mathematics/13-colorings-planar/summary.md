---
title: Riepilogo
source: content/D1-discrete-mathematics/13-colorings-planar/summary.md
source_hash: "148d99bd"
translator: agent
reviewed_by: ""
---

- Una colorazione con $k$ colori assegna ai vertici colori dell'insieme $\{1, \dots, k\}$ in modo che gli estremi di ogni arco siano diversi (@def:coloring). Il numero cromatico $\chi(G)$ è il più piccolo $k$ con questa proprietà (@def:chromatic-number).
- Una clique impone $\chi(G) \ge \omega(G)$, e gli insiemi indipendenti piccoli impongono $\chi(G) \ge n / \alpha(G)$ (@prop:col-lower-bounds).
- L'algoritmo goloso colora i vertici in un ordine fissato, ciascuno con il colore libero più piccolo (@alg:greedy-coloring). Usa al più $\Delta(G) + 1$ colori (@thm:greedy-bound). L'ordine conta (@ex:col-crown).
- Un grafo è 2-colorabile esattamente quando è bipartito, ed esattamente quando non ha cicli di lunghezza dispari (@thm:col-two-colorable). Il ciclo $C_n$ ha $\chi = 2$ per $n$ pari e $\chi = 3$ per $n$ dispari (@prop:odd-cycle-chromatic).
- Teorema di Brooks: un grafo connesso che non è completo né un ciclo di lunghezza dispari ha $\chi(G) \le \Delta(G)$ (@thm:brooks).
- Un grafo piano è un grafo disegnato senza intersezioni, e il suo disegno divide il piano in facce (@def:plane-graph, @def:face).
- Formula di Eulero: un grafo piano connesso soddisfa $v - e + f = 2$ (@thm:euler-formula).
- Un grafo planare connesso con $v \ge 3$ ha $e \le 3v - 6$, ed $e \le 2v - 4$ se non contiene triangoli (@prop:planar-edge-bound). Perciò $K_5$ e $K_{3,3}$ non sono planari (@cor:col-k5-k33), e ogni grafo planare ha un vertice di grado al più 5 (@cor:col-degree-five).
- Ogni grafo planare è 5-colorabile (@thm:five-color), per induzione e con uno scambio di due colori lungo una catena di Kempe (@lem:col-kempe-swap). Anche quattro colori bastano (@thm:four-color), ma tutte le dimostrazioni note usano un computer.
- Una colorazione degli archi assegna colori diversi agli archi adiacenti (@def:edge-coloring). L'indice cromatico soddisfa $\Delta \le \chi'(G) \le \Delta + 1$ (@thm:col-vizing), e $\chi'(K_n) = n - 1$ per $n$ pari, con un girone all'italiana (@prop:col-round-robin).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\chi(G)$ | il numero cromatico di un grafo $G$, il più piccolo $k$ per cui $G$ ammette una colorazione propria con $k$ colori | @sec:vertex-colorings |
| $\alpha(G)$ | il numero di indipendenza di un grafo $G$, la massima dimensione di un insieme indipendente di vertici | @sec:vertex-colorings |
| $\chi'(G)$ | l'indice cromatico di un grafo $G$, il più piccolo $k$ per cui $G$ ammette una colorazione propria degli archi con $k$ colori | @sec:edge-colorings |
