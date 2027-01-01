---
title: Riepilogo
source: content/C5-data-analysis/07-k-means/summary.md
source_hash: "e0a102c8"
translator: agent
reviewed_by: ""
---

- Il problema k-means consiste nel trovare la minima somma dei quadrati entro i cluster $W_k$ tra le partizioni in al più $k$ cluster (@def:kmc-objective). La media è il centro ottimale (@prop:kmc-mean), e $T = W + B$ (@eq:kmc-total).
- Dati i centri, la partizione di Voronoi è quella ottimale, e $\min_M \varphi(M) = W_k$ (@prop:kmc-voronoi). Il problema è NP-difficile.
- L'algoritmo di Lloyd non aumenta mai il costo e termina. In assenza di parità esatte termina in un minimo locale di $\varphi$ (@alg:kmc-lloyd, @thm:kmc-lloyd-terminates). Il minimo locale può essere cattivo.
- k-means++ sceglie i semi con campionamento $D^2$, con $E \, \varphi(M) \le 8 (\ln k + 2) W_k$ (@alg:kmc-plusplus, @thm:kmc-plusplus).
- Il clustering agglomerativo unisce i due cluster più vicini secondo un criterio di collegamento, con l'aggiornamento di Lance-Williams (@def:kmc-linkage, @thm:kmc-lance-williams, @prop:kmc-ward). Il collegamento singolo è il taglio dell'albero ricoprente minimo (@thm:kmc-single-mst).
- La silhouette e la statistica gap scelgono $k$, e l'indice di Rand aggiustato confronta due partizioni (@def:kmc-silhouette, @eq:kmc-gap, @def:kmc-ari).
- Nessuna funzione di clustering è insieme invariante di scala, ricca e coerente (@thm:kmc-kleinberg). k-means preferisce cluster tondi di dispersione simile.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $W(\mathcal{C})$ | la somma dei quadrati entro i cluster di una partizione o di un cluster | @sec:kmc-problem |
| $W_k$ | la minima somma dei quadrati entro i cluster tra le partizioni in al più $k$ cluster | @sec:kmc-problem |
| $V_j$ | la cella di Voronoi del centro $m_j$, i punti che non hanno un centro più vicino | @sec:kmc-problem |
| $\varphi(M)$ | il costo k-means dei centri $M$, la somma dei quadrati delle distanze dei punti ai rispettivi centri più vicini | @sec:kmc-problem |
| $D(x)$ | la distanza di un punto $x$ dal centro più vicino scelto finora | @sec:kmc-plusplus |
| $d(A, B)$ | la dissimilarità di collegamento tra due cluster disgiunti $A$ e $B$ | @sec:kmc-hierarchical |
| $s(i)$ | la silhouette del punto $x_i$ in una partizione | @sec:kmc-validity |
| $\operatorname{Gap}(k)$ | la statistica gap, la media dei $\log W_k$ di insiemi di riferimento uniformi meno il $\log W_k$ dei dati | @sec:kmc-validity |
| $\operatorname{ARI}(\mathcal{U}, \mathcal{V})$ | l'indice di Rand aggiustato tra due partizioni degli stessi punti | @sec:kmc-validity |
