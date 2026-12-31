---
title: Grafi fortemente regolari e teorema dell'amicizia
source: content/D3-graph-theory/11-strongly-regular/index.md
source_hash: "2634a786"
translator: agent
reviewed_by: ""
---

A una festa, due invitati qualsiasi hanno sempre esattamente un amico in comune. Allora un invitato è amico di tutti gli altri. Questo è il teorema dell'amicizia di P. Erdős, A. Rényi e V. T. Sós [@erdos1966]. La sua dimostrazione usa gli autovalori della matrice di adiacenza. I grafi nella dimostrazione sono fortemente regolari: il numero di vicini comuni di due vertici dipende solo dal fatto che i due vertici siano adiacenti o no. La @fig:srg-opening lo mostra per il grafo di Petersen.

::: figure fig:srg-opening {fig=d3-srg-opening width=0.45}
Il grafo di Petersen. I vertici adiacenti $u$ e $v$ non hanno un vicino comune. I vertici non adiacenti $x$ e $y$ ne hanno esattamente uno, il vertice $w$. Ogni coppia di vertici si comporta come una di queste due coppie.
:::

Gli autovalori di un grafo fortemente regolare dipendono da quattro parametri, e le loro molteplicità devono essere numeri interi. Questa condizione esclude molti insiemi di parametri. In questo capitolo la usiamo tre volte: per i grafi di Paley, per i grafi di Moore di diametro 2 e per il teorema dell'amicizia.

## Obiettivi

Dopo questo capitolo potrai:

- verificare se un grafo è fortemente regolare e usare la relazione tra i suoi parametri;
- determinare gli autovalori di un grafo fortemente regolare e le loro molteplicità a partire dai parametri;
- escludere insiemi di parametri con la condizione di integralità;
- costruire i grafi di Paley e dimostrare che sono fortemente regolari;
- dimostrare il teorema di Hoffman e Singleton sui grafi di Moore di diametro 2;
- dimostrare il teorema dell'amicizia.

## Prerequisiti

Da F1 ti servono le [[congruence|congruenze]] modulo un [[prime|numero primo]] (@def:congruence), il lemma di Euclide (@thm:euclid-lemma) e gli inversi (@prop:inverse-mod-n). Da A1 ti servono la [[adjacency-matrix|matrice di adiacenza]] con le passeggiate (@thm:walks) e gli [[eigenvalue|autovalori]] delle matrici simmetriche (@thm:spectral-real). Da D1 ti servono i [[regular-graph|grafi regolari]], i [[complement-graph|complementi]], il [[petersen-graph|grafo di Petersen]] (@def:graph-petersen) e le [[graph-distance|distanze]] (@def:graph-distance). Da questo volume ti servono il calibro (la @def:vcol-girth), i grafi delle linee (la @def:ecol-line-graph) e il Capitolo 10 sugli spettri (la @def:gmx-spectrum, la @prop:gmx-perron-graph).

Le lettere $\lambda$ e $\mu$ mantengono il significato del Capitolo 10, quindi scriviamo i parametri di un grafo fortemente regolare come $(n, k, a, c)$. $J$ è la matrice con tutti gli elementi uguali a 1 e $\mathbf 1$ è il vettore con tutte le componenti uguali a 1.
