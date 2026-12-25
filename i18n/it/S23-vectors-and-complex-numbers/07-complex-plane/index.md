---
title: Il piano complesso
source: content/S23-vectors-and-complex-numbers/07-complex-plane/index.md
source_hash: "49c04643"
translator: agent
reviewed_by: ""
---

Sulla retta dei numeri, la moltiplicazione per $-1$ porta 2 in $-2$, 3 in $-3$ e ogni numero nella sua immagine simmetrica rispetto a 0. Possiamo vederla anche come un mezzo giro della retta attorno a 0 (@fig:plane-opening (a)). Cerca ora un numero $i$ tale che $i \cdot i = -1$. Moltiplicare per $i$, fatto due volte, deve dare mezzo giro. Metà di un mezzo giro è un quarto di giro, e un quarto di giro porta 2 fuori dalla retta, in un punto sopra 0 (@fig:plane-opening (b)). Quindi il posto di $i$ non è sulla retta dei numeri ma nel piano.

::: figure fig:plane-opening {fig=s23-plane-opening width=0.8}
(a) Moltiplicare per $-1$ porta 2 in $-2$: un mezzo giro attorno a 0. (b) Se moltiplicare per $i$ è un quarto di giro, due quarti di giro fanno mezzo giro, e $i \cdot i = -1$. Il numero $2i$ sta fuori dalla retta.
:::

In questo capitolo rappresentiamo ogni numero complesso $a + bi$ come il punto $(a, b)$. Allora la somma di due numeri complessi è la somma di due vettori, il modulo $|z|$ è una distanza e il coniugato è un'immagine simmetrica. Le circonferenze e altri insiemi di punti hanno equazioni brevi in $z$. Alla fine dimostriamo l'idea della figura qui sopra: moltiplicare per $i$ è un quarto di giro.

## Obiettivi

Dopo questo capitolo saprai:

1. rappresentare i numeri complessi come punti e come frecce, e sommarli e sottrarli con la regola del parallelogramma;
2. calcolare il modulo di un numero complesso e la distanza tra due punti, e usare le regole $|zw| = |z|\,|w|$ e $|z + w| \le |z| + |w|$;
3. descrivere circonferenze, dischi e altre regioni con equazioni e disuguaglianze in $z$;
4. interpretare il coniugato come una riflessione e l'opposto come un mezzo giro, e la moltiplicazione per $i$ come un quarto di giro.

## Che cosa ti serve

Serve il Capitolo 6: numeri complessi, loro aritmetica e coniugato. Dai Capitoli da 1 a 3 servono la regola del parallelogramma, i vettori in componenti, la formula della distanza e la rotazione $(a, b) \mapsto (-b, a)$ di $90^\circ$. Dai volumi precedenti serve l'equazione di una circonferenza, $(x - p)^2 + (y - q)^2 = r^2$.

::: note {for=teachers}
Il capitolo unisce le due metà del volume. In gran parte è una traduzione: una somma di numeri complessi è una somma di vettori, e il modulo è la lunghezza di un vettore. Per gli studenti che se ne accorgono presto resta meno lavoro nuovo. Gli errori tipici sono $|3 + 4i| = \sqrt{9 - 16}$ (@pit:plane-modulus-i), il segno sbagliato del centro di una circonferenza come $|z + 1 - 2i| = 1$ (@pit:plane-centre-sign) e un prodotto di numeri complessi calcolato parte per parte (@pit:plane-product). La proposizione sulla moltiplicazione per $i$ nella Sezione 4 prepara il Capitolo 8, dove ogni moltiplicazione diventa una rotazione e una dilatazione.
:::
