---
title: Permutazioni e combinazioni
source: content/D1-discrete-mathematics/02-permutations-combinations/index.md
source_hash: "f56461b5"
translator: agent
reviewed_by: ""
---

Otto corridori iniziano una gara, e le medaglie vanno ai primi tre. Quanti risultati può mostrare il podio? La medaglia d'oro ha 8 possibili vincitori, poi l'argento ne ha 7, poi il bronzo 6, quindi ci sono $8 \cdot 7 \cdot 6 = 336$ podi. Ora poni una seconda domanda: quanti gruppi di tre corridori possono salire sul podio, se dimentichiamo chi ha vinto quale medaglia? Ogni gruppo di tre compare in $3 \cdot 2 \cdot 1 = 6$ podi, uno per ogni ordine dei suoi tre corridori, quindi ci sono $336 / 6 = 56$ gruppi. Il primo conteggio riguarda disposizioni, dove l'ordine conta; il secondo selezioni, dove non conta.

::: figure fig:permutations-tree {fig=d1-permutations-tree width=0.85}
L'albero delle disposizioni delle tre lettere $a$, $b$, $c$. La prima lettera ha 3 opzioni, la seconda 2 e la terza 1, quindi l'albero ha $3 \cdot 2 \cdot 1 = 6$ foglie. Lette dall'alto in basso, le foglie sono in ordine lessicografico.
:::

Questo capitolo conta le disposizioni e le selezioni, con e senza ripetizione. La regola del prodotto del Capitolo 1 conta le disposizioni, come nella @fig:permutations-tree. La divisione per il numero di ordini trasforma le disposizioni in selezioni. Altre due idee completano i conteggi fondamentali: stelle e barre per le selezioni con ripetizione, e i coefficienti multinomiali per le parole con lettere ripetute. Il capitolo conta poi i posti a un tavolo rotondo, dove due disposizioni che differiscono per una rotazione sono la stessa, e si conclude con una tabella di dodici conteggi fondamentali che mette in ordine tutta la materia.

## Obiettivi

Dopo questo capitolo potrai:

- contare le disposizioni di $k$ oggetti tra $n$ con il fattoriale decrescente, e le permutazioni di $n$ oggetti con $n!$;
- contare i sottoinsiemi di dimensione $k$ di un insieme di $n$ elementi, e dimostrare la formula dalla regola del prodotto;
- contare le selezioni con ripetizione con stelle e barre, e le soluzioni di $x_1 + \dots + x_m = k$ in interi non negativi;
- contare le parole con un dato numero di ciascuna lettera mediante coefficienti multinomiali;
- contare le disposizioni a meno di rotazioni quando nessuna rotazione ne lascia fissa una, e capire perché la divisione non funziona altrimenti;
- collocare un problema di conteggio nella tabella di palline e scatole, ed elencare permutazioni e sottoinsiemi con un programma.

## Prerequisiti

Ti serve il Capitolo 1: la [[sum-rule|regola della somma]], la [[product-rule|regola del prodotto]], le [[word|parole]], le [[bijective-proof|dimostrazioni biiettive]] e il [[double-counting|doppio conteggio]]. Da F1 ti servono le funzioni [[bijective|biiettive]] e [[injective|iniettive]] e il fattoriale $n!$ di F1, Capitolo 7, con $0! = 1$. F1, Capitolo 7 definisce anche i coefficienti binomiali mediante la regola di Tartaglia; questo capitolo li incontra di nuovo come conteggi, e il Capitolo 3 confronta le due prospettive.
