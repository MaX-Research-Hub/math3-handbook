---
title: Riepilogo
source: content/D3-graph-theory/10-graphs-and-matrices/summary.md
source_hash: "c01d3607"
translator: agent
reviewed_by: ""
---

- Lo spettro di un grafo dà $n$, $m$ e il numero di triangoli, ma non determina il grafo: $K_{1,4}$ e $C_4 + K_1$ sono cospettrali.
- Cauchy-Binet: $\det(MN) = \sum_S \det M_S \det N^S$. Con $L_v = B_v^{\mathsf T}B_v$ dimostra il teorema matrice-albero: $\tau(G)$ è ogni cofattore di $L$, e $\tau(G) = \mu_2 \cdots \mu_n/n$. Questo dà $\tau(K_n) = n^{n-2}$ e $\tau(Q_3) = 384$.
- Per un grafo orientato, $\tau_r(D) = \det L^{+}_r$. BEST: $\operatorname{ec}(D) = \tau_r(D)\prod_v(\deg^{+}(v) - 1)!$ per $D$ connesso e con gradi entranti e uscenti uguali. Esistono $(k!)^{k^{n-1}}/k^n$ successioni di de Bruijn.
- Tutte: $\det T(G) \ne 0$ se e solo se $G$ ha un accoppiamento perfetto. Con Schwartz-Zippel, valori casuali modulo un primo $q$ verificano l'esistenza di un accoppiamento perfetto con errore al più $n/q$. Il rango di $T(G)$ è $2\nu(G)$. Kasteleyn contò le tassellazioni a domino di un rettangolo.
- $\bar d \le \lambda_1 \le \Delta$. Per $G$ connesso il vettore di Perron è positivo e $\lambda_1$ è semplice. I grafi bipartiti hanno spettri simmetrici. Gli autovalori distinti sono più del diametro. Gli autovalori di un sottografo indotto si interlacciano con quelli del grafo.
- Wilf: $\chi \le 1 + \lambda_1$. Hoffman: $\chi \ge 1 - \lambda_1/\lambda_n$. Stima del rapporto: $\alpha \le n(-\lambda_n)/(k - \lambda_n)$ per $G$ $k$-regolare. Per il grafo di Petersen, $\alpha = 4$ e $\chi = 3$.
- La connettività algebrica $\mu_2$ è positiva esattamente per i grafi connessi, e $\mu_2 \le \kappa$ per i grafi che non sono completi. Un autovettore di Fiedler dà un taglio spettrale, e la disuguaglianza di Cheeger lega $\mu_2$ ai colli di bottiglia.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lambda_i$ | l'$i$-esimo autovalore, in ordine decrescente, della matrice di adiacenza di un grafo | @sec:gmx-matrices |
| $\mu_i$ | l'$i$-esimo autovalore, in ordine crescente, della matrice laplaciana di un grafo | @sec:gmx-matrices |
| $\tau(G)$ | il numero di alberi ricoprenti di un grafo | @sec:gmx-matrix-tree |
| $\tau_r(D)$ | il numero di arborescenze di $D$ convergenti a $r$ | @sec:gmx-best |
| $\operatorname{ec}(D)$ | il numero di circuiti euleriani di un grafo orientato | @sec:gmx-best |
| $T(G)$ | la matrice di Tutte di un grafo $G$, con la variabile $x_{ij}$ in $(i, j)$ e $-x_{ij}$ in $(j, i)$ per ogni arco $ij$ | @sec:gmx-tutte-matrix |
