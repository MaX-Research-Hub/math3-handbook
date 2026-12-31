---
title: Riepilogo
source: content/D11-olympiad-combinatorics/02-invariants/summary.md
source_hash: "efd03382"
translator: agent
reviewed_by: ""
---

- Un processo ha stati e mosse. Il suo [[state-graph|grafo degli stati]] ha un arco da ogni stato a ogni stato raggiungibile con una sola mossa (@def:ivt-state-graph). Possiamo raggiungere uno stato esattamente quando una passeggiata vi conduce. Quando ogni mossa è invertibile, le componenti sono le classi di una relazione di equivalenza.
- Un invariante di un processo è una quantità che nessuna mossa modifica (@def:ivt-invariant). Se assume valori diversi all'inizio e nell'obiettivo, nessuna sequenza di mosse raggiunge l'obiettivo (@prop:ivt-unreachable). Un invariante non dimostra mai che possiamo raggiungere uno stato.
- La parità è il primo posto dove cercare. La somma sulla lavagna con le mosse $\lvert a - b \rvert$, le tazze in piedi, i gradi dispari di un grafo e le lampade in fila (@prop:ivt-lamps) richiedono tutte una parità, o una coppia di parità.
- I resti e le somme pesate vanno oltre. I camaleonti mantengono le loro differenze modulo 3, il gioco del pentagono mantiene una somma pesata modulo 5 (@prop:ivt-pentagon-unique), e il rompicapo MIU mantiene il numero di lettere I lontano da 0 modulo 3 (@prop:ivt-miu).
- Su una lavagna di numeri un invariante è un'espressione simmetrica. Cerca $g$ tale che $g(a) + g(b) = g(c)$ oppure $g(a) g(b) = g(c)$. La mossa $a + b + ab$ mantiene il prodotto di $1 + x$ (@prop:ivt-product-board), e una rotazione mantiene la somma dei quadrati.
- Uno scambio cambia il numero di inversioni di una permutazione di un numero dispari (@thm:ivt-swap-parity), quindi la parità del numero di scambi che realizzano una permutazione è fissa (@cor:ivt-swap-count).
- Nel gioco del 15, la parità delle inversioni più la distanza del vuoto dal suo angolo è un invariante, quindi nessuno può risolvere la posizione con 14 e 15 scambiati (@thm:ivt-fifteen).
- Un invariante è completo quando valori uguali significano la stessa componente. Per dimostrarlo, servono delle mosse: una passata per le lampade (@prop:ivt-lamps-complete), una visita in ampiezza per il gioco dell'8 (@alg:ivt-bfs-states), e una quantità decrescente per i sassi dell'USAMO 2015 (@ex:ivt-stones).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{inv}(p)$ | il numero di inversioni di una permutazione $p$ | @sec:ivt-permutations |
