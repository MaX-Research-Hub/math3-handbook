---
title: Riepilogo
source: content/C5-data-analysis/09-spectral-clustering/summary.md
source_hash: "e311b687"
translator: agent
reviewed_by: ""
---

- Un grafo di similarità è una matrice simmetrica $W \ge 0$ a diagonale nulla. I grafi degli $\varepsilon$-intorni, dei $k$ primi vicini e gaussiano lo costruiscono dai dati (@def:spc-similarity-graph, @alg:spc-graph). Il grafo decide cosa possono vedere i passi successivi.
- Il laplaciano $L = D - W$, il laplaciano normalizzato $L_{\mathrm{sym}}$ e il laplaciano della passeggiata aleatoria $L_{\mathrm{rw}}$ hanno la stessa forma quadratica a meno del cambio di variabile $g = D^{-1/2} f$ (@def:spc-normalized-laplacian, @prop:spc-quadratic-forms). Gli ultimi due hanno gli stessi autovalori (@thm:spc-laplacians). La molteplicità di 0 è il numero delle componenti.
- Gli autovalori di $L_{\mathrm{sym}}$ stanno in $[0, 2]$ e quelli di $L$ in $[0, 2 d_{\max}]$ (@prop:spc-spectrum-range).
- Il taglio rapportato e il taglio normalizzato penalizzano le partizioni sbilanciate (@def:spc-ratio-cut, @def:spc-normalized-cut). I loro rilassamenti si risolvono con il secondo autovettore di $L$ e di $L_{\mathrm{rw}}$ (@thm:spc-ratio-cut-relaxation, @thm:spc-ncut-relaxation).
- Il clustering spettrale associa a ogni vertice una riga di $k$ autovettori di $L_{\mathrm{sym}}$, ridotta a lunghezza 1, e vi esegue il k-means (@def:spc-embedding, @alg:spc-njw). Trova esattamente le componenti di un grafo (@thm:spc-ideal).
- Vicino al caso ideale gli autovettori si spostano al più di $\lVert E \rVert / \delta$ nel seno degli angoli canonici, per Davis e Kahan (@thm:spc-perturbation).
- La conduttanza soddisfa $\lambda_2 / 2 \le \varphi(G) \le \sqrt{2 \lambda_2}$, e il taglio a scansione del secondo autovettore trova un insieme con conduttanza al più $\sqrt{2 \lambda_2}$ (@def:spc-conductance, @thm:spc-cheeger, @alg:spc-sweep).
- Il metodo di Lanczos fornisce i pochi autovettori di un grafo grande e sparso al costo di poche centinaia di prodotti con $L_{\mathrm{sym}}$.

## Simboli

| Simbolo | Significato | Sezione |
| ------ | ------ | --- |
| $W$ | la matrice dei pesi $w_{ij}$ di un grafo di similarità | @sec:spc-graphs |
| $d_i$ | il grado del vertice $i$, la somma dei pesi in $i$ | @sec:spc-graphs |
| $D$ | la matrice diagonale dei gradi | @sec:spc-graphs |
| $\operatorname{vol} A$ | il volume di un insieme di vertici $A$, la somma dei gradi dei suoi vertici | @sec:spc-graphs |
| $w(A, B)$ | la somma dei pesi $w_{ij}$ con $i$ in $A$ e $j$ in $B$ | @sec:spc-graphs |
| $L_{\mathrm{sym}}$ | il laplaciano normalizzato $D^{-1/2} L D^{-1/2}$ | @sec:spc-laplacians |
| $L_{\mathrm{rw}}$ | il laplaciano della passeggiata aleatoria $D^{-1} L$ | @sec:spc-laplacians |
| $\lambda_j$ | gli autovalori di un laplaciano, numerati dal più piccolo | @sec:spc-laplacians |
| $R(g)$ | il quoziente di Rayleigh $g^{\mathsf T} L g / g^{\mathsf T} D g$ | @sec:spc-laplacians |
| $\operatorname{RatioCut}(A_1, \dots, A_k)$ | il taglio rapportato, la somma di $w(A_j, \bar A_j) / \lvert A_j \rvert$ | @sec:spc-cuts |
| $\operatorname{Ncut}(A_1, \dots, A_k)$ | il taglio normalizzato, la somma di $w(A_j, \bar A_j) / \operatorname{vol} A_j$ | @sec:spc-cuts |
| $t_i$ | il punto del vertice $i$ nell'immersione spettrale | @sec:spc-algorithm |
| $E$ | il laplaciano dei pesi tra i gruppi | @sec:spc-perturbation |
| $\delta$ | il divario $\lambda_{k + 1}(L_0) - \lambda_k(L)$ | @sec:spc-perturbation |
| $\varphi(S)$ | la conduttanza di un insieme di vertici $S$ | @sec:spc-cheeger |
| $\varphi(G)$ | la conduttanza di un grafo, la conduttanza minima di un insieme | @sec:spc-cheeger |
