---
title: Grafi e matrici
source: content/D3-graph-theory/10-graphs-and-matrices/index.md
source_hash: "c4e796eb"
translator: agent
reviewed_by: ""
---

Quanti alberi ricoprenti ha il grafo completo $K_4$? La @fig:gmx-opening li elenca: ce ne sono 16. Per un grafo con venti vertici un elenco è impossibile, ma un determinante di ordine 19 dà subito il numero. G. Kirchhoff lo scoprì nel 1847, quando risolse le equazioni di una rete elettrica [@kirchhoff1847].

::: figure fig:gmx-opening {fig=d3-gmx-opening width=0.7}
I 16 alberi ricoprenti di $K_4$. Ogni quadratino mostra i quattro vertici di $K_4$, i tre archi di un albero a colori e gli altri tre archi in grigio chiaro. Quattro alberi sono stelle. Dei dodici cammini, quattro seguono tre lati del quadrato, quattro usano una diagonale e quattro usano entrambe le diagonali.
:::

In A1 abbiamo usato le matrici di un grafo per contare le passeggiate e per trovare le componenti. In questo capitolo le usiamo in due modi. Primo, i determinanti contano gli alberi ricoprenti e i circuiti euleriani, e scoprono gli accoppiamenti perfetti. Secondo, gli autovalori danno stime per il numero cromatico, il numero di indipendenza, il diametro e la connettività.

## Obiettivi

Dopo questo capitolo potrai:

- trovare gli spettri dei grafi più comuni;
- dimostrare il teorema matrice-albero con la formula di Cauchy-Binet, e contare gli alberi ricoprenti con un determinante o con gli autovalori;
- contare le arborescenze di un grafo orientato, e i suoi circuiti euleriani con il teorema BEST;
- verificare se un grafo ha un accoppiamento perfetto con una matrice di Tutte casuale, e stimare l'errore con il lemma di Schwartz-Zippel;
- stimare l'autovalore massimo, riconoscere i grafi bipartiti dal loro spettro, e usare l'interlacciamento;
- stimare il numero cromatico e il numero di indipendenza con gli autovalori, e la connettività con la connettività algebrica.

## Prerequisiti

Da A1 servono i [[determinant|determinanti]] (@thm:det-formula), i [[minor|minori]] e i [[cofactor|cofattori]] (@prop:adjugate), il polinomio caratteristico (@prop:eig-charpoly-coefficients), gli [[eigenvalue|autovalori]] delle [[symmetric-matrix|matrici simmetriche]] (@thm:spectral-real) e il [[rayleigh-quotient|quoziente di Rayleigh]] (@thm:rayleigh). Serve anche la [[adjacency-matrix|matrice di adiacenza]] con le passeggiate (@thm:walks). Servono la [[incidence-matrix|matrice di incidenza]] e la [[graph-laplacian|matrice laplaciana]] (@prop:lap-incidence, @prop:laplacian-form, @thm:laplacian-components). Da D1 servono gli [[spanning-tree|alberi ricoprenti]] (@thm:tree-characterizations), i grafi bipartiti (@thm:bipartite-odd-cycle) e gli [[finite-probability-space|spazi di probabilità finiti]]. Da questo volume servono la connettività $\kappa(G)$ (@def:kcon-connectivity), la stima di Szekeres e Wilf (@thm:vcol-szekeres-wilf) e i grafi di de Bruijn (@def:dig-de-bruijn-graph).

In questo capitolo un grafo $G$ ha i vertici $1, \dots, n$ e $m$ archi, e non ha lacci né archi multipli, salvo diversa indicazione. Scriviamo gli autovalori della sua matrice di adiacenza $A$ come $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$, e gli autovalori della sua matrice laplaciana $L$ come $\mu_1 \le \mu_2 \le \dots \le \mu_n$. In A1 usavamo $\lambda$ per entrambi; qui le due lettere li distinguono.
