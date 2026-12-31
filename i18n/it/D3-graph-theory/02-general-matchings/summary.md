---
title: Riepilogo
source: content/D3-graph-theory/02-general-matchings/summary.md
source_hash: "ea6f4bf0"
translator: agent
reviewed_by: ""
---

- Il difetto $\operatorname{def}(G)$ è il valore massimo di $\operatorname{odd}(G - S) - \lvert S \rvert$. Un accoppiamento massimo lascia esattamente $\operatorname{def}(G)$ vertici liberi (formula di Tutte-Berge) e il teorema di Tutte è il caso $\operatorname{def}(G) = 0$.
- Una barriera è un insieme $S$ che realizza il difetto. Dimostra che un accoppiamento è massimo, e ogni accoppiamento massimo la copre.
- Un grafo è fattor-critico se $G - v$ ha un accoppiamento perfetto per ogni $v$. I grafi fattor-critici sono quelli con una decomposizione in orecchie dispari.
- Gli insiemi di Gallai-Edmonds $D$, $A$ e $C$ descrivono tutti gli accoppiamenti massimi: le componenti di $G[D]$ sono fattor-critiche, $G[C]$ ha un accoppiamento perfetto e i vertici di $A$ sono accoppiati in componenti diverse di $G[D]$.
- L'algoritmo dei fiori di Edmonds fa crescere alberi alternati, riduce i cicli dispari e trova un accoppiamento massimo e una barriera in tempo proporzionale a $n^3$.
- Identità di Gallai: $\alpha + \beta = n$ e $\nu + \beta' = n$. Un accoppiamento massimo si estende a una copertura di archi minima.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{def}(G)$ | il difetto di un grafo $G$, il valore massimo di $\operatorname{odd}(G - S) - \lvert S \rvert$ su tutti gli insiemi $S$ di vertici | @sec:gmat-odd-components |
| $\beta'(G)$ | il numero di copertura di archi di un grafo $G$, la dimensione minima di una copertura di archi | @sec:gmat-gallai-identities |
