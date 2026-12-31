---
title: Riepilogo
source: content/D3-graph-theory/04-hamiltonicity/summary.md
source_hash: "3bb4bf5e"
translator: agent
reviewed_by: ""
---

- Un cammino hamiltoniano passa per ogni vertice. Un grafo è tracciabile se ha un cammino hamiltoniano, ed è hamiltoniano se ha un ciclo hamiltoniano. Un grafo $G$ è tracciabile se e solo se $G \vee K_1$ è hamiltoniano.
- Il lemma dell'incrocio chiude un cammino hamiltoniano i cui estremi hanno somma dei gradi almeno $n$. Porta al teorema di Ore e alla chiusura: $G$ è hamiltoniano se e solo se lo è $\operatorname{cl}(G)$.
- La condizione di Chvátal sui gradi ordinati, $d_i \le i \implies d_{n-i} \ge n - i$ per $i < n/2$, rende completa la chiusura. Le condizioni di Pósa, di Ore e di Dirac ne sono casi particolari.
- Se $\kappa(G) \ge \alpha(G)$, allora $G$ è hamiltoniano: lo si dimostra con un ciclo di lunghezza massima e un ventaglio. Se $\kappa(G) \ge \alpha(G) - 1$, allora $G$ è tracciabile.
- Un grafo hamiltoniano è 1-tenace. Il grafo di Petersen è $4/3$-tenace e non è hamiltoniano, e i grafi con tenacità vicina a $9/4$ non sono necessariamente hamiltoniani.
- Per dimostrare che non esiste un ciclo hamiltoniano, si contano i lati di un grafo bipartito, si analizzano i casi, oppure si applica la formula di Grinberg $\sum (k - 2)(f'_k - f''_k) = 0$ a un grafo piano.
- Il problema è NP-completo. La programmazione dinamica sui sottoinsiemi lo risolve in tempo $2^n n^2$, e le rotazioni di Pósa trovano cicli rapidamente nei grafi casuali densi.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{cl}(G)$ | la chiusura del grafo $G$ | @sec:ham-closure |
| $t(G)$ | la tenacità del grafo $G$ | @sec:ham-toughness |
