---
title: Sottogruppi, classi laterali e teorema di Lagrange
source: content/A3-groups/02-subgroups-cosets/index.md
source_hash: "fc5632e4"
translator: agent
reviewed_by: ""
---

All'interno delle otto simmetrie di un quadrato si trovano gruppi più piccoli: le quattro rotazioni, i due movimenti che fissano una diagonale, il mezzo giro insieme all'identità. La @fig:cos-opening li disegna tutti e dieci, ciascuno con le sue simmetrie segnate su un quadratino, e li collega a quelli più grandi che li contengono. Ciascuno di essi ha 1, 2, 4 oppure 8 elementi. Nessun gruppo contenuto in $D_4$ ha 3, 5, 6 o 7 elementi, e questo capitolo spiega perché.

::: figure fig:cos-opening {fig=a3-cos-opening width=0.95}
I dieci sottogruppi di $D_4$. Le righe contengono gli ordini 8, 4, 2 e 1. Un quadratino mostra le simmetrie di ciascun sottogruppo. C'è una linea tratteggiata per ogni asse di riflessione, un rombo pieno al centro per il quarto di giro $r$ e una lente piena per il mezzo giro $r^2$ senza $r$. Una linea unisce un sottogruppo a uno più grande che lo contiene senza sottogruppi intermedi.
:::

Un gruppo contenuto in un altro gruppo è un sottogruppo. Un sottogruppo $H$ di un gruppo finito $G$ suddivide $G$ in pezzi di uguale dimensione, le sue classi laterali, e quindi $|H|$ divide $|G|$. Questo è il teorema di Lagrange. Obbliga l'ordine di ogni elemento a dividere $|G|$. Bastano due righe per dedurne il piccolo teorema di Fermat e il teorema di Eulero di F1, e inoltre mostra che un gruppo di ordine primo è ciclico.

Il capitolo definisce prima i sottogruppi e il sottogruppo generato da un insieme. Determina tutti i sottogruppi di un gruppo ciclico e rappresenta i gruppi come grafi di Cayley, prendendo come nuovo esempio il gruppo dei quaternioni. Poi definisce le classi laterali, dimostra il teorema di Lagrange e i suoi corollari, e mostra che il viceversa non vale per le rotazioni di un tetraedro. Si conclude con il reticolo di tutti i sottogruppi, che un breve programma calcola.

## Obiettivi

Dopo questo capitolo sei in grado di:

- verificare se un sottoinsieme di un gruppo è un sottogruppo, e determinare il sottogruppo generato da un insieme;
- elencare i sottogruppi di un gruppo ciclico, uno per ogni divisore del suo ordine;
- disegnare il grafo di Cayley di un gruppo piccolo a partire da un insieme di generatori, e leggerne i prodotti;
- calcolare le classi laterali sinistre e destre di un sottogruppo e il suo indice;
- usare il teorema di Lagrange per limitare gli ordini di elementi e sottogruppi, e per dimostrare i teoremi di Fermat ed Eulero;
- mostrare che $A_4$ non ha alcun sottogruppo di ordine 6;
- calcolare e disegnare il reticolo dei sottogruppi di un gruppo piccolo, e contare $|HK|$ mediante la formula del prodotto.

## Prerequisiti

Da F1 servono le [[equivalence-relation|relazioni di equivalenza]], le loro [[equivalence-class|classi]] e le [[partition|partizioni]], e gli [[partial-order|ordini parziali]] con i loro [[hasse-diagram|diagrammi di Hasse]] (Capitolo 6). Servono inoltre l'algoritmo della divisione, il [[greatest-common-divisor|massimo comun divisore]] e l'[[bezout-identity|identità di Bézout]] (Capitolo 8), e le [[residue-class|classi di resto]], la [[euler-phi|funzione di Eulero]], il [[fermat-little-theorem|piccolo teorema di Fermat]] e il [[euler-theorem|teorema di Eulero]] (Capitolo 9). Da A1 servono i [[subspace|sottospazi]] (Capitolo 4) e il [[determinant|determinante]] (Capitolo 7). Dal Capitolo 1 servono i [[group|gruppi]], l'[[order-of-element|ordine di un elemento]], i [[dihedral-group|gruppi diedrali]] e i [[symmetric-group|gruppi simmetrici]].
