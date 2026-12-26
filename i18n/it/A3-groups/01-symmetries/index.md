---
title: Simmetrie e gli assiomi di un gruppo
source: content/A3-groups/01-symmetries/index.md
source_hash: "ca19f5dd"
translator: agent
reviewed_by: ""
---

Metti un foglio quadrato in un foro quadrato, sollevalo e rimettilo. Puoi farlo in otto modi: quattro rotazioni e quattro riflessioni rispetto a un asse. La @fig:grp-opening disegna tutti e otto. Fai una mossa e poi un'altra, e il risultato è di nuovo una delle otto. Ogni mossa si può annullare con un'altra mossa, e la mossa che non fa nulla è una di queste. Questi tre fatti, insieme alla regola che l'ordine delle parentesi in una catena di mosse non conta, sono gli assiomi di un gruppo.

::: figure fig:grp-opening {fig=a3-grp-opening width=0.95}
Le otto simmetrie di un quadrato. Le posizioni da 1 a 4 sono fissate, in senso antiorario a partire dall'angolo in alto a destra, e ogni quadrato mostra quale angolo si trova in ogni posizione dopo la mossa. La riga superiore contiene le rotazioni $e$, $r$, $r^2$, $r^3$ di $0$, $90$, $180$ e $270$ gradi. La riga inferiore contiene le quattro riflessioni, ciascuna con il proprio asse tratteggiato. Il prodotto $r^k s$ significa prima $s$, poi $r^k$.
:::

Gli stessi assiomi valgono per gli interi rispetto all'addizione, per gli elementi invertibili modulo $n$ rispetto alla moltiplicazione, per le matrici invertibili di A1, e per le permutazioni di un insieme di $n$ oggetti. Un teorema dimostrato a partire dagli assiomi vale in tutte queste situazioni insieme. Per questo si studiano i gruppi. Le tabelle dei gruppi piccoli sono inoltre una fonte di schemi che puoi calcolare con un breve programma e poi dimostrare.

Il capitolo inizia con le simmetrie di un quadrato, di un triangolo e di un fiocco di neve, ed enuncia gli assiomi. Poi raccoglie i gruppi di numeri e di matrici, i gruppi diedrali dei poligoni regolari e i gruppi simmetrici delle permutazioni. Definisce l'ordine di un elemento, e termina con gli isomorfismi, che dicono quando due gruppi sono lo stesso gruppo con nomi diversi.

## Obiettivi

Dopo questo capitolo saprai:

- trovare le simmetrie di un poligono regolare, comporle e scrivere la loro tabella;
- verificare se un insieme con un'operazione è un gruppo, e usare la cancellazione e la regola $(ab)^{-1} = b^{-1}a^{-1}$;
- calcolare in $\mathbb{Z}/n$, nel gruppo degli elementi invertibili $U(n)$, in $GL_n(F)$ e nel gruppo diedrale $D_n$;
- moltiplicare permutazioni in notazione ciclica da destra a sinistra, e trovare i loro ordini e inversi;
- trovare l'ordine di un elemento e delle sue potenze;
- dimostrare che due gruppi sono isomorfi cambiando i nomi degli elementi, e che non lo sono con un invariante.

## Prerequisiti

Da F1 servono le [[function|funzioni]], le [[composition|composizioni]], le [[bijective|biiezioni]] e le [[inverse-function|funzioni inverse]] (Capitolo 5), le [[equivalence-relation|relazioni di equivalenza]] (Capitolo 6), l'[[strong-induction|induzione forte]] (Capitolo 7), il [[greatest-common-divisor|massimo comun divisore]] e il [[least-common-multiple|minimo comune multiplo]] (Capitolo 8), e le [[residue-class|classi di resto]], gli [[modular-inverse|inversi modulo n]] e la [[euler-phi|funzione di Eulero]] (Capitolo 9). Da A1 servono il [[matrix-product|prodotto tra matrici]] e le [[inverse-matrix|matrici inverse]] (Capitolo 3), il [[determinant|determinante]] (Capitolo 7) e le [[orthogonal-matrix|matrici ortogonali]] (Capitolo 10). La @sec:grp-examples usa numeri complessi e radici dell'unità dal volume scolastico su vettori e numeri complessi (S23, Capitoli 6 e 11).
