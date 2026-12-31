---
title: Colorazioni e tassellazioni
source: content/D11-olympiad-combinatorics/08-colouring-tiling/index.md
source_hash: "87bf189b"
translator: agent
reviewed_by: ""
---

togli due angoli opposti da una scacchiera, come nella @fig:tile-opening. Trentuno domino, ciascuno grande come due caselle, riescono a coprire le 62 caselle rimaste? Provando a mano non se ne trova nessuna, ma con le prove è difficile dimostrare che non esiste. I colori della scacchiera risolvono la questione in due righe. Ogni domino copre una casella scura e una chiara, quindi 31 domino coprono 31 caselle di ciascun colore. Entrambi gli angoli tolti sono scuri, quindi la scacchiera ha 30 caselle scure e 32 caselle chiare. La tassellazione non esiste.

::: figure fig:tile-opening {fig=d11-tile-opening}
La scacchiera con due angoli opposti tolti. Entrambi gli angoli sono scuri, quindi restano 30 caselle scure e 32 chiare. Ogni domino copre una casella di ciascun colore, quindi nessun insieme di domino copre questa scacchiera.
:::

Questo è lo schema del capitolo. Una colorazione assegna a ogni casella di una scacchiera un'etichetta. Ogni tessera copre le etichette in modo fisso, quindi le etichette sulla scacchiera devono soddisfare una condizione, e una scacchiera che non soddisfa la condizione non può essere ricoperta. Quando la condizione è soddisfatta, di solito è necessaria anche una costruzione. Lo stesso metodo funziona per pezzi che si muovono su una scacchiera, poiché una colorazione che ogni mossa cambia in modo noto è un invariante del Capitolo 2.

La Sezione 1 dimostra che la colorazione è l'unica cosa che conta per la scacchiera privata di due caselle, con il cammino chiuso di Gomory. La Sezione 2 usa più colori, per barre di lunghezza $k$ e per mattoni. La Sezione 3 usa i poliomini: tromini a L su una scacchiera di lato $2^n$, e tetramini a T. La Sezione 4 sostituisce i colori con numeri, tra cui numeri complessi, e dimostra che un rettangolo tagliato in rettangoli con un lato intero ha un lato intero. La Sezione 5 passa ai pezzi mobili: il solitario dell'IMO 1993 e il cavallo su una scacchiera di quattro righe. La Sezione 6 conta le tassellazioni a domino delle scacchiere di due e tre righe e dà un programma per ogni scacchiera.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che una scacchiera non può essere ricoperta confrontando i colori che la scacchiera ha con i colori che ogni tessera copre;
- scegliere una colorazione per una data tessera, con due colori, con $k$ colori lungo le diagonali, o con numeri la cui somma sia 0 su ogni tessera;
- ricoprire una scacchiera con una costruzione quando la colorazione lo permette, come fa il cammino di Gomory per i domino e l'induzione per quarti per gli tromini a L;
- usare una colorazione come invariante di un gioco, come nel solitario dell'IMO 1993, Problema 3, e nei giri del cavallo su una scacchiera di quattro righe;
- contare le tassellazioni a domino delle scacchiere di due e tre righe mediante ricorrenze, e quelle di una scacchiera qualsiasi con un programma che lavora colonna per colonna.

## Prerequisiti

Ti servono gli [[process-invariant|invarianti]] del Capitolo 2 e le [[proof-by-induction|dimostrazioni per induzione]] di F1. La Sezione 1 interpreta una tassellazione a domino come un [[perfect-matching|accoppiamento perfetto]] di un [[bipartite-graph|grafo bipartito]] e usa un [[hamiltonian-cycle|ciclo hamiltoniano]], dai Capitoli 10 e 12 di D1. Le Sezioni 2 e 5 usano le [[congruence|congruenze]] del Capitolo 9 di F1. La Sezione 4 usa le radici dell'unità viste a scuola, e la Sezione 6 usa le [[linear-recurrence|ricorrenze lineari]] e i [[fibonacci-number|numeri di Fibonacci]] del Capitolo 6 di D1.
