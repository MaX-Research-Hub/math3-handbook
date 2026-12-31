---
title: Monovarianti
source: content/D11-olympiad-combinatorics/03-monovariants/index.md
source_hash: "74417ea8"
translator: agent
reviewed_by: ""
---

Cinque interi si trovano agli angoli di un pentagono e la loro somma è positiva. Finché uno di essi, diciamo $y$, è negativo, possiamo aggiungere $y$ ai suoi due vicini e sostituire $y$ con $-y$. Questo è il Problema 3 delle Olimpiadi Internazionali di Matematica del 1986, e chiede: il processo termina per forza? La @fig:mono-opening mostra una successione di quattro passi che termina senza alcun numero negativo.

::: figure fig:mono-opening {fig=d11-mono-opening}
Il processo del pentagono dell'IMO 1986, Problema 3, da $2, -3, 4, -1, 1$. Ogni passo agisce sul numero negativo ombreggiato. Sotto ogni pentagono è indicato il valore di una quantità $f$ che diminuisce a ogni passo: 42, 24, 18, 12 e 6.
:::

Provare alcuni valori iniziali non dimostra niente, poiché non possiamo provarli tutti. I numeri sotto i pentagoni suggeriscono una dimostrazione. Vengono da una quantità $f$ che è un numero intero, non è mai negativa e diminuisce a ogni passo. Un numero intero che diminuisce a ogni passo non può diminuire all'infinito, quindi il processo termina. Una quantità che cambia in una sola direzione è un monovariante, e questo capitolo riguarda i monovarianti.

Un invariante del Capitolo 2 ci dice dove un processo non può arrivare. Un monovariante ci dice che un processo non può continuare all'infinito, e può anche dirci quanto dura il processo e dove termina. La Sezione 1 dà la definizione e un primo esempio, una tabella di numeri i cui segni cambiamo. La Sezione 2 dimostra che un numero intero che diminuisce deve terminare, e risolve il problema del pentagono. La Sezione 3 usa un peso sulle caselle di una scacchiera, costruito a partire dal rapporto aureo, per fermare un esercito di soldati. La Sezione 4 permette al monovariante di essere una lista di numeri, confrontata come in un dizionario. Le Sezioni 5 e 6 chiedono quanti passi richiede un processo e dove termina, con due problemi olimpici sulle monete, del 2019 e del 2022.

## Obiettivi

Dopo questo capitolo potrai:

- riconoscere un monovariante e distinguerlo da un invariante;
- dimostrare che un processo termina, con un monovariante i cui valori sono numeri naturali;
- costruire un peso sulle posizioni di un gioco che nessuna mossa può aumentare, come per i soldati di Conway;
- confrontare liste di numeri nell'ordine lessicografico e usare una lista come monovariante;
- limitare il numero di passi di un processo con l'intervallo di un monovariante, e trovare il numero medio di passi nel problema delle monete dell'IMO 2019;
- determinare gli stati in cui un processo termina, come nel problema delle monete dell'IMO 2022.

## Prerequisiti

Ti servono il [[well-ordering-principle|principio del buon ordinamento]] e la [[proof-by-induction|dimostrazione per induzione]] dal Capitolo 7 di F1, e gli [[total-order|ordinamenti totali]] dal Capitolo 6 di F1. Da D1 ti serve il [[golden-ratio|rapporto aureo]] del Capitolo 6 e, per un esercizio, le [[integer-partition|partizioni di un intero]] del Capitolo 7. Dal Capitolo 2 di questo libro ti servono il [[state-graph|grafo degli stati]] di un processo e gli [[process-invariant|invarianti di un processo]], con il test dell'invariante, la @prop:ivt-unreachable.
