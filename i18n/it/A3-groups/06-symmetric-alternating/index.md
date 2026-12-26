---
title: Gruppi simmetrici e gruppi alternati
source: content/A3-groups/06-symmetric-alternating/index.md
source_hash: "0932ffaa"
translator: agent
reviewed_by: ""
---

Il quindici è un rompicapo con quindici tessere numerate in una scatola 4 per 4 e una casella vuota. Una mossa fa scorrere una tessera nella casella vuota. La disposizione a sinistra della @fig:alt-opening si può raggiungere dalla disposizione in ordine. La disposizione a destra differisce da quella in ordine solo per lo scambio tra 14 e 15, e nessuna sequenza di mosse la raggiunge. Il motivo è il segno di una permutazione: ogni sequenza di mosse che riporta la casella vuota al suo posto produce una permutazione pari delle tessere, mentre lo scambio di due tessere è dispari.

::: figure fig:alt-opening {fig=a3-alt-opening width=0.8}
Due disposizioni del quindici con la casella vuota al suo posto. La disposizione a sinistra si può raggiungere dall'ordine. La disposizione a destra, con le tessere 14 e 15 scambiate, non si può raggiungere.
:::

Le permutazioni pari di $n$ punti formano il gruppo alternato $A_n$, un sottogruppo di indice 2 in $S_n$. Questo capitolo studia $S_n$ e $A_n$ attraverso i cicli dei loro elementi. I cicli determinano le classi di coniugio, il segno e l'ordine, e forniscono una dimostrazione che $A_n$ non ha sottogruppi normali tranne $\{e\}$ e sé stesso per $n \geq 5$. Questi gruppi semplici sono la prima famiglia infinita di mattoni dei gruppi finiti. Il capitolo si conclude con l'algoritmo di Schreier-Sims, che calcola l'ordine di un gruppo di permutazioni a partire dai suoi generatori. Un breve programma trova l'ordine del gruppo del cubo di Rubik, circa $4{,}3 \cdot 10^{19}$, in un secondo.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere una permutazione come prodotto di cicli disgiunti e ricavarne ordine e segno;
- decidere se due permutazioni sono coniugate e contare gli elementi di una classe di $S_n$;
- scrivere una permutazione come prodotto di trasposizioni o di trasposizioni adiacenti;
- trovare le classi di $A_n$ e decidere quali classi di $S_n$ si spezzano;
- usare il segno per dimostrare che una posizione di un rompicapo non è raggiungibile;
- dimostrare che $A_5$ e $A_n$ per $n \geq 5$ sono semplici e trovare i sottogruppi normali di $S_n$;
- costruire una catena di stabilizzatori con l'algoritmo di Schreier-Sims e usarla per trovare l'ordine di un gruppo e verificare l'appartenenza.

## Prerequisiti

Da A1 ti servono il [[permutation-sign|segno di una permutazione]] e le sue inversioni (Capitolo 7). Dai Capitoli 1-4 ti servono i [[symmetric-group|gruppi simmetrici]], l'[[order-of-element|ordine di un elemento]], i [[normal-subgroup|sottogruppi normali]], i [[group-kernel|nuclei]], il primo teorema di isomorfismo, il [[conjugate-element|coniugio]] e i [[centralizer|centralizzatori]], le [[orbit|orbite]] e gli [[stabilizer|stabilizzatori]], e il teorema orbita-stabilizzatore.
