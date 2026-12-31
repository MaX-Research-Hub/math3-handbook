---
title: Coefficienti binomiali
source: content/D1-discrete-mathematics/03-binomial/index.md
source_hash: "e32a697c"
translator: agent
reviewed_by: ""
---

La riga 4 del triangolo di Tartaglia è 1, 4, 6, 4, 1. F1, Capitolo 7, l'ha costruita con la regola di Tartaglia: ogni voce è la somma delle due sopra di essa. Il Capitolo 2 ha incontrato gli stessi numeri come conteggi: ci sono 6 modi di scegliere 2 persone tra 4. Sommando la riga 4 si ottiene 16, il numero di tutti i sottoinsiemi di un insieme di quattro elementi. Sommandola con segni alterni, $1 - 4 + 6 - 4 + 1$, si ottiene 0. Ognuno di questi fatti è un'identità, e ogni identità ha una ragione. Questo capitolo dà le ragioni.

::: figure fig:subset-layers {fig=d1-subset-chain width=0.8}
Gli otto sottoinsiemi di $\{1, 2, 3\}$ come vertici di un cubo, visti lungo la sua diagonale principale e disegnati per cardinalità dal basso verso l'alto. Un arco unisce due sottoinsiemi che differiscono per un elemento. I livelli contengono $1, 3, 3, 1$ sottoinsiemi, che è la riga 3 del triangolo di Tartaglia. I quattro sottoinsiemi senza 3 formano la faccia grigia, i quattro con 3 formano la faccia colorata, e gli archi tratteggiati aggiungono l'elemento 3.
:::

Un coefficiente binomiale ha due significati, una regola e un conteggio, e la Sezione 1 dimostra che coincidono; la @fig:subset-layers mostra l'idea su un cubo. Poi il capitolo dimostra identità in due stili. Una dimostrazione per conteggio trova un insieme che entrambi i membri contano. Una dimostrazione algebrica sviluppa una potenza di $1 + x$ e confronta i coefficienti. Il centro della riga riceve un'attenzione speciale: il coefficiente centrale $\binom{2n}{n}$ è la voce massima della sua riga, e lo stimiamo con potenze di 4. I cammini reticolari che devono restare sotto una retta portano al principio di riflessione e al problema del ballottaggio, una questione su un'elezione. Il capitolo si conclude con il triangolo modulo un primo, dove righe di lunghezza $2^k$ producono un motivo di triangoli dentro triangoli.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che la regola di Tartaglia e il conteggio dei sottoinsiemi di dimensione $k$ definiscono gli stessi numeri $\binom{n}{k}$;
- dimostrare identità binomiali contando un insieme in due modi, tra cui la simmetria, la mazza da hockey e l'identità di Vandermonde;
- dimostrare identità con il teorema binomiale, assegnando valori a $x$ o derivando;
- stimare il coefficiente binomiale centrale $\binom{2n}{n}$ tra $4^n/(2n+1)$ e $4^n$;
- contare i cammini reticolari che evitano una retta mediante il principio di riflessione, e risolvere il problema del ballottaggio;
- calcolare coefficienti binomiali modulo un primo con il teorema di Lucas, e spiegare il motivo del triangolo modulo 2.

## Prerequisiti

Ti serve il Capitolo 2: le [[combination|combinazioni]], la formula $\binom{n}{k} = n!/(k!\,(n-k)!)$ del @thm:count-combinations, e i cammini reticolari della Sezione 2.2. Ti serve il Capitolo 1 per la [[sum-rule|regola della somma]], le [[bijective-proof|dimostrazioni bijective]] e il [[double-counting|doppio conteggio]]. Da F1, Capitolo 7, ti servono i [[binomial-coefficient|coefficienti binomiali]] definiti dalla regola di Tartaglia, il [[pascal-triangle|triangolo di Tartaglia]] e il teorema binomiale. La Sezione 6 usa le congruenze modulo un primo da F1, Capitolo 9.
