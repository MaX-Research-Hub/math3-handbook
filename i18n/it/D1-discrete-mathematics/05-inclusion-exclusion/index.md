---
title: Principio di inclusione-esclusione
source: content/D1-discrete-mathematics/05-inclusion-exclusion/index.md
source_hash: "a634c198"
translator: agent
reviewed_by: ""
---

Una classe ha 30 studenti. Di essi, 18 studiano francese e 15 studiano tedesco. Quanti non studiano nessuna delle due lingue? La somma $18 + 15 = 33$ supera il numero degli studenti della classe, quindi deve contare due volte alcuni studenti: quelli che studiano entrambe le lingue. Se 8 studenti studiano entrambe le lingue, allora $33 - 8 = 25$ studenti studiano almeno una lingua, e $30 - 25 = 5$ non studiano nessuna delle due.

::: figure fig:ie-venn-two {fig=d1-venn-two width=0.75}
La classe di 30 studenti come rettangolo, con gli insiemi $F$ (francese) e $G$ (tedesco) come cerchi. La somma $\lvert F \rvert + \lvert G \rvert = 18 + 15$ conta due volte gli 8 studenti nell'intersezione, una volta in ogni cerchio.
:::

La @fig:ie-venn-two mostra il conteggio. Prima includiamo ogni insieme, poi escludiamo ciò che abbiamo contato due volte. Con tre o più insiemi l'idea si estende: includi, escludi, includi di nuovo, con segni che si alternano. In questo capitolo trasformiamo l'idea in un principio, lo dimostriamo con un breve conteggio e lo usiamo per rispondere a quattro domande classiche. In quanti modi $n$ cappelli possono tornare ai loro $n$ proprietari in modo che nessuno riceva il proprio cappello? Quante funzioni da un insieme di $n$ elementi su un insieme di $k$ elementi esistono? Quanti numeri fino a $n$ non hanno fattori comuni con $n$? E quanto è buona la risposta quando si interrompe la somma alternata in anticipo?

## Obiettivi

Dopo questo capitolo potrai:

- contare gli elementi di un'unione di due o tre insiemi, e della parte di un insieme esterna a essi;
- enunciare il principio di inclusione-esclusione per $n$ insiemi e dimostrarlo contando quante volte ogni elemento viene contato;
- contare le dismutazioni, e vedere perché la loro proporzione tra tutte le permutazioni è vicina a $1/e$;
- contare le suriezioni da un insieme di $n$ elementi su un insieme di $k$ elementi, e ricavare così una formula per i numeri di Stirling di seconda specie;
- dimostrare la formula del prodotto per la funzione phi di Eulero, e calcolare i suoi valori fino a $n$ con un crivello;
- stimare un conteggio dall'alto e dal basso con i primi termini della somma alternata.

## Prerequisiti

Sono necessari i Capitoli 1 e 2: la [[sum-rule|regola della somma]], il [[double-counting|doppio conteggio]], il conteggio $n^k$ delle funzioni, il conteggio $n!$ delle [[permutation|permutazioni]] e il conteggio delle [[combination|$k$-sottoinsiemi]] di un insieme di $n$ elementi. Da F1 sono necessarie le [[union|unioni]], le [[intersection|intersezioni]] e i [[complement|complementi]] di insiemi, le funzioni [[surjective|suriettive]], i [[binomial-coefficient|coefficienti binomiali]] e il teorema binomiale di F1, Capitolo 7. Sono inoltre necessarie la nozione di [[greatest-common-divisor|massimo comun divisore]] di F1, Capitolo 8, e quella di [[prime|primi]] e [[euler-phi|funzione phi di Eulero]] di F1, Capitolo 9. La Sezione 3 termina con una sezione di Collegamento a N1 che utilizza il numero $e$; il resto del capitolo non la richiede.
