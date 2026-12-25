---
title: Numeri primi e congruenze
source: content/F1-proofs/09-primes-congruences/index.md
source_hash: "dc22ddff"
translator: agent
reviewed_by: ""
---

Scrivi i numeri da 1 a 100 su dieci righe. Cerchia il 2 e poi cancella un numero ogni due: 4, 6, 8, e così via. Il primo numero non cancellato dopo il 2 è 3. Cerchialo e cancella un numero ogni tre. Continua in questo modo con 5 e con 7. I numeri che restano sono i primi fino a 100, e la @fig:sieve-100 li mostra. Sono 25 e non seguono uno schema semplice: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, e così via.

::: figure fig:sieve-100 {fig=f1-sieve-100 width=0.62}
Il crivello di Eratostene da 1 a 100. I 25 primi sono in colore. Ogni altro numero da 4 in poi ha un tratto che mostra il suo fattore primo minimo. C'è un tratto ascendente per 2, un tratto discendente per 3, un tratto orizzontale per 5 e un tratto verticale per 7. Nessun numero fino a 100 ha bisogno di un fattore più grande, poiché $11 \cdot 11 = 121$.
:::

I numeri primi sono gli atomi della moltiplicazione. Ogni numero naturale da 2 in poi è un prodotto di primi, e in un solo modo. Questo capitolo dimostra tale fatto, il teorema fondamentale dell'aritmetica, a partire dagli strumenti del Capitolo 8. Poi si passa all'aritmetica con i resti. Su un orologio, 9 ore dopo le 7 sono le 4, e un'aritmetica di questo genere ha le proprie regole, che risalgono a Fermat ed Eulero. Il capitolo si conclude con RSA, un metodo di scrittura segreta che si fonda su tali regole e che protegge ogni giorno i messaggi su internet.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un numero è primo, e trovare i primi fino a $n$ con il crivello di Eratostene;
- dimostrare il lemma di Euclide e il teorema di Euclide sull'infinità dei numeri primi;
- dimostrare che la scomposizione in primi esiste ed è unica, e usarla per trovare divisori, MCD e mcm;
- calcolare con le congruenze, trovare inversi modulo $n$ e sapere quando esistono;
- dimostrare il piccolo teorema di Fermat e il teorema di Eulero, e calcolare potenze grandi modulo $n$;
- risolvere due congruenze con moduli coprimi mediante il teorema cinese del resto;
- spiegare perché funziona RSA, con numeri piccoli.

## Prerequisiti

Questo capitolo si basa sul Capitolo 8: divisibilità (@def:divides), algoritmo della divisione (@thm:division-algorithm), MCD, identità di Bézout (@thm:bezout) e il lemma per cui un fattore coprimo può essere eliminato (@lem:div-coprime-divides). Dal Capitolo 7 servono l'induzione forte (@thm:strong-induction) e il fatto che ogni $n \geq 2$ è un prodotto di primi (@prop:ind-prime-product). Dal Capitolo 6 servono la congruenza modulo $n$ (@ex:rel-congruence) e le classi $\mathbb{Z}_n$ (@ex:rel-integers-mod-n).
