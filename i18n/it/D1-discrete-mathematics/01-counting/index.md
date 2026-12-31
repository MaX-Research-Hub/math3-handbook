---
title: Principi di conteggio
source: content/D1-discrete-mathematics/01-counting/index.md
source_hash: "c01f49a4"
translator: agent
reviewed_by: ""
---

Hai tre camicie e due pantaloni. Quanti completi puoi comporre? Disegna le scelte come un albero, come nella @fig:product-tree. Il primo passo sceglie una camicia, quindi tre rami escono dalla radice. Il secondo passo sceglie i pantaloni, quindi due rami escono da ogni camicia. Ogni completo è un cammino dalla radice a una foglia, e le foglie si dispongono in tre gruppi di due. Ci sono quindi $3 \cdot 2 = 6$ completi, e lo sai senza elencarli.

::: figure fig:product-tree {fig=d1-product-tree width=0.8}
L'albero delle scelte per un completo: tre camicie, poi due pantaloni. Ogni cammino dalla radice a una foglia è un completo. Ogni camicia ha lo stesso numero di rami, quindi le sei foglie formano tre gruppi uguali.
:::

Questo capitolo trasforma quella figura in regole affidabili. Il conteggio comincia da una biiezione: dire che un insieme ha 12 elementi significa associare i suoi elementi con i numeri da 1 a 12. Da questa unica idea nascono la regola della somma per insiemi senza elementi in comune e la regola del prodotto per scelte fatte una dopo l'altra. Con esse conti funzioni, sottoinsiemi e parole, gli oggetti che nel resto del volume tornano di continuo. Le ultime due sezioni presentano due metodi di dimostrazione che userai in ogni capitolo di questa parte. Il primo è una biiezione che sposta il conteggio da un insieme difficile a uno facile. Il secondo è il doppio conteggio, che conta un insieme in due modi e uguaglia le due risposte. Il conteggio delle strette di mano alla fine è il primo teorema sui grafi, in anticipo sul Capitolo 9.

## Obiettivi

Dopo questo capitolo potrai:

- contare un insieme con una biiezione con $\{1, \dots, n\}$ ed evitare l'errore di uno nel conteggio di numeri consecutivi;
- dividere un conteggio in casi e sommare i casi con la regola della somma;
- contare liste di scelte con la regola del prodotto, e verificare che il numero di scelte a ogni passo non dipenda dalle scelte precedenti;
- contare le funzioni tra due insiemi finiti, i sottoinsiemi di un insieme e le parole su un alfabeto, ed elencarle con un programma;
- dimostrare che due insiemi hanno la stessa cardinalità con una biiezione, e dimostrare un'identità contando un insieme in due modi;
- usare il conteggio delle strette di mano per stabilire se può esistere una festa, una rete o un poliedro con dei numeri dati.

## Prerequisiti

Ti servono gli insiemi di F1, Capitolo 4: unioni, insiemi [[disjoint|disgiunti]], il [[cartesian-product|prodotto cartesiano]] e l'[[power-set|insieme delle parti]]. Da F1, Capitolo 5, ti servono le [[function|funzioni]], e soprattutto le funzioni [[bijective|biiettive]] e le loro inverse, e le [[sequence|successioni]] come funzioni su $\{1, \dots, n\}$. Da F1, Capitolo 6, ti servono le [[relation|relazioni]] come sottoinsiemi di $A \times B$. Ti serve inoltre la dimostrazione per induzione su $n$, che F1, Capitolo 7 tratta in modo completo. In questo capitolo non si usa l'analisi.
