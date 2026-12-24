---
title: "Ogni termine dal precedente: regole ricorsive e numeri di Fibonacci"
source: content/S20-sequences-and-series/07-recursion-fibonacci/index.md
source_hash: "1418b84e"
translator: agent
reviewed_by: ""
---

Un contadino mette una coppia di conigli appena nati in un campo circondato da un muro. Dopo un mese una coppia di conigli è abbastanza grande per avere piccoli. Da quel momento ogni coppia genera ogni mese una nuova coppia e nessun coniglio muore. Quante coppie ci sono nel campo dopo un anno?

::: figure fig:rcs-opening {fig=s20-rcs-opening width=0.85}
Le coppie di conigli nei primi sei mesi. Un punto vuoto è una coppia giovane e un punto pieno è una coppia adulta. Ogni coppia adulta genera una coppia giovane nel mese successivo e ogni coppia giovane diventa adulta. I conteggi sono 1, 1, 2, 3, 5, 8.
:::

Nella @fig:rcs-opening possiamo contare le coppie mese per mese, ma la figura diventa presto troppo grande. C'è un modo migliore. Ogni mese, il numero delle coppie si ricava da quelli dei due mesi precedenti. Con questa regola possiamo andare avanti quanto vogliamo. In questo capitolo studiamo successioni definite in questo modo, da un primo termine e una regola per il termine successivo. La più famosa è la successione dei conigli, quella dei numeri di Fibonacci.

::: note {for=teachers}
La @sec:rcs-rules definisce la regola ricorsiva e la formula esplicita, e dimostra che due successioni con lo stesso inizio e la stessa regola sono uguali. Questo breve ragionamento è il seme delle dimostrazioni per induzione del Capitolo 8. La @sec:rcs-rabbits introduce la successione di Fibonacci a partire dai conigli di Leonardo Pisano. La @sec:rcs-counting conta i modi di salire una scala e di rivestire una striscia, e ritrova i numeri di Fibonacci. La @sec:rcs-patterns dimostra le regole per le somme con le somme telescopiche e studia i termini pari e un rompicapo con un quadretto mancante. La @sec:rcs-golden trova la sezione aurea come limite dei rapporti e dimostra la formula di Binet. Gli errori tipici sono una regola senza inizio, una regola a due passi con un solo termine iniziale e una congettura tratta da cinque termini presa come dimostrazione. Fai calcolare agli studenti i termini a mano o in una colonna di un foglio di calcolo prima di cercare le formule.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. definire una successione con una regola ricorsiva, calcolare i suoi termini e dimostrare una formula esplicita a partire dall'inizio e dalla regola;
2. calcolare i numeri di Fibonacci e ritrovarli in problemi di conteggio con scale, tessere e ritmi;
3. dimostrare regole per le somme di numeri di Fibonacci con le somme telescopiche;
4. spiegare perché i rapporti tra numeri di Fibonacci vicini tendono alla sezione aurea, e usare la formula di Binet.

## Che cosa ti serve

Dal Capitolo 1 ti serve una [[number-sequence|successione]], i suoi [[sequence-term|termini]] e la formula del [[nth-term|$n$-esimo termine]]. Dal Capitolo 2 ti serve una [[arithmetic-sequence|progressione aritmetica]] e la @prop:ari-nth. Dal Capitolo 6 ti serve la [[sigma-notation|notazione di sommatoria]] e le [[telescoping-sum|somme telescopiche]] del @thm:sig-telescope. Da S17 ti servono le [[function-iterate|iterate]] di una funzione, i suoi [[fixed-point-of-function|punti fissi]] e il @thm:fcomp-linear-iterate. Da S15 ti serve la formula risolutiva dell'equazione di secondo grado, il @thm:qf-formula.
