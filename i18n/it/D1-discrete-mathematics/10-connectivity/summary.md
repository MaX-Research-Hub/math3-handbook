---
title: Riepilogo
source: content/D1-discrete-mathematics/10-connectivity/summary.md
source_hash: "6d74d431"
translator: agent
reviewed_by: ""
---

- Una passeggiata segue archi da vertice a vertice. Un percorso non ripete alcun arco, un cammino non ripete alcun vertice e un ciclo è una passeggiata chiusa di lunghezza almeno 3 che ripete solo il proprio primo vertice (@def:walk, @def:trail, @def:path, @def:cycle). Ogni passeggiata da $u$ a $v$ contiene un cammino da $u$ a $v$ (@prop:walk-contains-path).
- La raggiungibilità è una relazione di equivalenza e le sue classi sono le componenti del grafo (@def:connected, @def:connected-component). Un grafo con $n$ vertici e $m$ archi ha almeno $n - m$ componenti.
- La distanza $d(u, v)$ è la lunghezza di un cammino minimo (@def:graph-distance). La visita in ampiezza usa una coda e trova tutte le distanze da un vertice in tempo proporzionale a $n + m$ (@alg:bfs, @thm:bfs-distance).
- La visita in profondità segue un cammino il più lontano possibile prima di tornare indietro (@alg:dfs). Ogni arco fuori dal suo albero collega un vertice a un antenato, e questa proprietà individua i ponti (@def:bridge).
- Un multigrafo connesso ammette un circuito euleriano esattamente quando tutti i gradi sono pari, e un percorso euleriano esattamente quando al più due gradi sono dispari (@thm:euler-trail). L'algoritmo di Hierholzer incolla percorsi chiusi in un unico circuito (@alg:hierholzer).
- Un ciclo hamiltoniano visita ogni vertice una sola volta (@def:hamiltonian-cycle). Non si conosce alcun test veloce. Un grafo con $n \ge 3$ vertici e tutti i gradi almeno $n/2$ è hamiltoniano (@thm:dirac).
- Un grafo è bipartito esattamente quando non ha cicli dispari (@thm:bipartite-odd-cycle). La visita in ampiezza individua i due lati oppure un ciclo dispari.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $d(u, v)$ | la distanza tra due vertici di un grafo, la lunghezza di un cammino minimo | @sec:breadth-first-search |
