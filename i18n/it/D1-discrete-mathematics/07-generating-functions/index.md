---
title: Funzioni generatrici
source: content/D1-discrete-mathematics/07-generating-functions/index.md
source_hash: "f57f251e"
translator: agent
reviewed_by: ""
---

Un albero binario è vuoto oppure ha una radice con sotto un albero binario a sinistra e uno a destra. Quanti alberi binari hanno $n$ nodi? Ce n'è uno senza nodi e uno con un nodo. Ce ne sono due con due nodi, cinque con tre nodi, come in figura, e 14 con quattro nodi. I conteggi seguono una regola: un albero con $n + 1$ nodi è una radice, un albero sinistro con $k$ nodi e un albero destro con $n - k$ nodi. Il Capitolo 6 ha incontrato questa regola e non ha potuto risolverla, perché non è lineare.

::: figure fig:gf-binary-trees {fig=d1-binary-trees width=0.85}
I cinque alberi binari con tre nodi. Ogni nodo si trova all'altezza della propria profondità, e un figlio sinistro sta a sinistra del proprio genitore. Da sinistra, gli alberi sono: destra e destra, destra e poi sinistra, da entrambe le parti, sinistra e poi destra, sinistra e sinistra.
:::

Questo capitolo raccoglie tutti i termini di una successione in un unico oggetto, una serie di potenze $a_0 + a_1 x + a_2 x^2 + \dots$, e calcola con quell'oggetto. Il prodotto di due serie raccoglie esattamente le somme di cui la regola degli alberi ha bisogno. Così la regola diventa una sola equazione di grado 2 per una serie, e l'equazione dà la formula $\frac{1}{n+1}\binom{2n}{n}$. Lo stesso strumento risolve di nuovo le ricorrenze lineari del Capitolo 6, conta i modi di pagare con le monete e dimostra un teorema di Eulero sulle somme di interi. Una variante con $n!$ ai denominatori conta le strutture su insiemi etichettati, come le dismutazioni. Trattiamo le serie come oggetti formali: $x$ è un simbolo, non un numero, e non si pone nessuna questione di convergenza. L'ultima sezione, un collegamento con N1, dice quando una serie è anche una funzione.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare con serie formali di potenze: sommarle, moltiplicarle come convoluzioni, invertirle e derivarle;
- trovare la funzione generatrice di una successione a partire da una ricorrenza o da una regola di conteggio, e leggere i coefficienti con la serie geometrica e la scomposizione in fratti semplici;
- contare alberi binari, cammini di Dyck, triangolazioni e disposizioni di parentesi con i numeri di Catalan, e dimostrare la loro formula in due modi;
- contare le partizioni di interi con il prodotto di Eulero, e dimostrare che le partizioni in parti dispari e quelle in parti distinte sono in numero uguale, con l'algebra e con una biiezione;
- usare funzioni generatrici esponenziali per strutture etichettate, e trovare di nuovo i conteggi di dismutazioni e suriezioni;
- calcolare i numeri di partizione $p(n)$ per $n$ fino a 1000 con un breve programma.

## Prerequisiti

Ti servono le [[sequence|successioni]] e i [[fibonacci-number|numeri di Fibonacci]] di F1. Dai capitoli precedenti ti servono i [[binomial-coefficient|coefficienti binomiali]] con il teorema binomiale (@prop:bin-expansion) e il metodo delle stelle e barre (@thm:stars-and-bars) dei Capitoli 2 e 3. La Sezione 4 usa i [[lattice-path|cammini reticolari]] del Capitolo 3, e la Sezione 6 usa le [[derangement|dismutazioni]] e i [[surjection-count|numeri di suriezioni]] del Capitolo 5. La Sezione 3 riprende il metodo del Capitolo 6 con le [[linear-recurrence|ricorrenze lineari]] e i loro [[recurrence-characteristic-polynomial|polinomi caratteristici]]. Dall'algebra scolastica ti servono la divisione tra polinomi e la scomposizione in fratti semplici. Il collegamento della Sezione 7 usa le serie di potenze di N1, Capitolo 15; puoi saltarlo.
