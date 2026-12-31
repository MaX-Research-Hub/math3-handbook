---
title: Riepilogo
source: content/D3-graph-theory/01-graph-connectivity/summary.md
source_hash: "86ab7abf"
translator: agent
reviewed_by: ""
---

- La connettività $\kappa(G)$ è la dimensione minima di un insieme separante, oppure $n - 1$ per $K_n$. La connettività per archi $\kappa'(G)$ è la dimensione minima di un taglio per archi. La disuguaglianza di Whitney afferma $\kappa \le \kappa' \le \delta$.
- Un blocco è un sottografo connesso massimale senza vertici di taglio. I blocchi e i vertici di taglio di un grafo connesso formano un albero e una sola visita in profondità li trova.
- Un grafo con almeno tre vertici è 2-connesso se e solo se ogni coppia di vertici appartiene a un ciclo comune, e se e solo se ha una decomposizione in orecchie. Le orecchie chiuse descrivono i grafi 2-connessi per archi.
- Ogni grafo 3-connesso diverso da $K_4$ ha un arco $e$ tale che $G/e$ è 3-connesso.
- Teorema di Menger: la dimensione minima di un insieme che separa $A$ da $B$ è uguale al numero massimo di cammini $A$-$B$ disgiunti.
- I cammini aumentanti nel grafo residuo determinano il numero massimo di cammini orientati disgiunti sugli archi e un taglio della stessa dimensione.
- Un grafo con grado medio almeno $4k$ ha un sottografo $(k + 1)$-connesso.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\kappa(G)$ | la connettività di un grafo $G$, il numero minimo di vertici la cui eliminazione disconnette $G$ o lo riduce a un solo vertice | @sec:kcon-separators |
| $\kappa'(G)$ | la connettività per archi di un grafo $G$, il numero minimo di archi la cui eliminazione disconnette $G$ | @sec:kcon-separators |
| $G/e$ | il grafo $G/e$ ottenuto dalla contrazione dell'arco $e$ di $G$ | @sec:kcon-three-connected |
| $\deg^{+}(v)$ | il grado uscente di un vertice $v$ di un grafo orientato, il numero di archi che escono da $v$ | @sec:kcon-directed |
| $\deg^{-}(v)$ | il grado entrante di un vertice $v$ di un grafo orientato, il numero di archi che entrano in $v$ | @sec:kcon-directed |
