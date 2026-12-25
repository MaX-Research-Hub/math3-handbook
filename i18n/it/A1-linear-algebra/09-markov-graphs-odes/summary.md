---
title: Riepilogo
source: content/A1-linear-algebra/09-markov-graphs-odes/summary.md
source_hash: "95d35226"
translator: agent
reviewed_by: ""
---

- Una matrice stocastica ha elementi maggiori o uguali a 0 e colonne con somma 1. Trasforma vettori di probabilità in vettori di probabilità, e la catena di Markov $\mathbf{x}_{k+1} = P\mathbf{x}_k$ segue le probabilità di un processo casuale passo dopo passo.
- Ogni matrice stocastica ha l'autovalore 1, e ogni suo autovalore soddisfa $|\lambda| \le 1$. Uno stato stazionario è un vettore di probabilità tale che $P\mathbf{q} = \mathbf{q}$.
- Se qualche potenza di $P$ ha elementi positivi, la catena è regolare. Allora lo stato stazionario è unico e la catena converge a esso da qualsiasi condizione iniziale, con un errore che si riduce come $|\lambda_2|^k$.
- PageRank è lo stato stazionario della matrice $G = \alpha M + \frac{1 - \alpha}{n}J$ di un navigatore casuale che segue i link con probabilità $\alpha$ e salta a caso negli altri casi. I suoi altri autovalori hanno modulo al massimo $\alpha$, quindi il metodo delle potenze converge come $\alpha^k$ su qualsiasi web.
- La matrice di incidenza $B$ di un grafo prende le differenze lungo gli archi. La matrice laplaciana $L = D - A = B^{\mathsf T}B$ è simmetrica e semidefinita positiva, con la forma $\mathbf{x}^{\mathsf T}L\mathbf{x} = \sum (x_i - x_j)^2$ sugli archi.
- La nullità di $L$ è il numero di componenti connesse del grafo. Il secondo autovalore più piccolo misura quanto è ben collegato un grafo connesso, e i segni del suo autovettore suggeriscono un taglio.
- Il sistema $\mathbf{x}' = A\mathbf{x}$ ha soluzioni $e^{\lambda t}\mathbf{v}$ per ogni autocoppia. Per una matrice diagonalizzabile $A$ ogni soluzione è $\sum c_ie^{\lambda_it}\mathbf{v}_i$, e gli autovalori determinano il ritratto di fase: sella, nodo, spirale o centro.
- L'esponenziale di una matrice $e^{tA} = I + tA + t^2A^2/2! + \dots$ converge per ogni matrice, e $\mathbf{x}(t) = e^{tA}\mathbf{x}_0$ è l'unica soluzione con $\mathbf{x}(0) = \mathbf{x}_0$. Se $A = SDS^{-1}$, allora $e^{tA} = Se^{tD}S^{-1}$. In generale $e^{A+B} \ne e^Ae^B$.
- Il sistema $\mathbf{x}' = A\mathbf{x}$ è stabile quando ogni autovalore ha parte reale negativa, e l'iterazione $\mathbf{u}_{k+1} = A\mathbf{u}_k$ è stabile quando ogni autovalore soddisfa $|\lambda| < 1$. Un sistema reale $2 \times 2$ è stabile esattamente quando $\operatorname{tr} A < 0$ e $\det A > 0$.
- Il metodo di Eulero sostituisce $e^{hA}$ con $I + hA$. È stabile solo quando ogni $|1 + h\lambda_i| < 1$, quindi un sistema rigido impone un passo piccolo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbf{1}$ | il vettore i cui elementi sono tutti uguali a 1 | @sec:markov-chains |
| $L$ | la matrice laplaciana di un grafo | @sec:laplacian |
| $e^{tA}$ | l'esponenziale di una matrice quadrata, la somma della serie $I + A + A^2/2! + \dots$ | @sec:matrix-exponential |
