---
title: Il crivello di Eratostene
source: content/S4-big-numbers/09-prime-numbers/03-prime-sieve.md
source_hash: "81d043a1"
translator: agent
reviewed_by: ""
---

Provare un numero alla volta richiede tempo. C'è un modo più veloce per trovare tutti i numeri primi fino a 100. Si chiama crivello di Eratostene. Crivello è un'altra parola per setaccio, l'arnese da cucina con tanti fori piccoli: la farina passa e i grumi restano dentro. In questo setaccio i numeri composti cadono fuori e i numeri primi restano.

## Il crivello fino a 30

Comincia con un crivello piccolo, sui numeri da 1 a 30. La @fig:prime-sieve-steps mostra i passaggi.

::: figure fig:prime-sieve-steps {fig=s4-prime-sieve-steps width=1}
Il crivello sui numeri da 1 a 30. (a) Cancella 1, cerchia 2 e cancella gli altri multipli di 2. (b) Cerchia 3 e cancella i suoi multipli. (c) Cerchia 5 e cancella 25. (d) I numeri che restano sono i primi.
:::

1. Cancella 1, perché non è primo.
2. Il primo numero che resta è 2. Cerchialo: è primo. Poi, contando di 2 in 2, cancella gli altri: 4, 6, 8 e così via. Sono i multipli di 2, e non sono primi.
3. Il numero successivo che resta è 3. Cerchialo. Poi, contando di 3 in 3, cancella gli altri: 6, 9, 12 e così via. Alcuni sono già cancellati, come 6 e 12.
4. Il numero successivo che resta è 5, perché 4 è stato cancellato. Cerchialo e cancella gli altri suoi multipli. Solo 25 è nuovo.
5. Il numero successivo che resta è 7. Il suo primo multiplo nuovo è $7 \times 7 = 49$, che supera 30. Quindi puoi fermarti. Tutti i numeri che restano sono primi.

I numeri primi fino a 30 sono 2, 3, 5, 7, 11, 13, 17, 19, 23 e 29. Sono dieci in tutto.

Perché ogni numero cerchiato è per forza primo? Quando lo raggiungi, non è stato cancellato. Quindi non è un multiplo di nessuno dei numeri più piccoli rimasti. Non ha divisori tra 1 e sé stesso, e quindi è primo.

## Il crivello fino a 100

Disegna una tabella del cento e fai lo stesso. Cancella 1. Poi cancella i multipli di 2, di 3, di 5 e di 7. La @fig:prime-sieve mostra il risultato.

::: figure fig:prime-sieve {fig=s4-prime-sieve width=0.8}
Il crivello di Eratostene sui numeri da 1 a 100. I 25 numeri primi sono colorati, e gli altri numeri sono cancellati.
:::

Ci sono 25 numeri primi fino a 100:

$$
2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97.
$$

Guarda le colonne della tabella. Dopo la prima riga, i primi si trovano solo nelle colonne di 1, 3, 7 e 9. Le altre colonne contengono numeri pari o multipli di 5.

## Perché possiamo fermarci dopo 7

Perché basta cancellare i multipli di 2, 3, 5 e 7? E i multipli di 11 o di 13? Guarda la @fig:prime-square-10.

::: figure fig:prime-square-10 {fig=s4-prime-square-10 width=1}
(a) Le 91 tessere di $7 \times 13$: il lato corto è 7. (b) Un quadrato di 10 per 10 ha 100 tessere. Un quadrato di 11 per 11, tratteggiato, ha 121 tessere, più di 100.
:::

::: proposition prop:prime-stop-at-7 (Fermarsi dopo 7)
Ogni numero composto fino a 100 è un multiplo di 2, 3, 5 o 7.
:::

::: proof (Perché funziona)
Prendi un numero composto fino a 100. Le sue tessere formano un rettangolo con 2 righe o più. Guarda il lato corto del rettangolo. Se tutti e due i lati fossero 11 o più, il rettangolo avrebbe almeno $11 \times 11 = 121$ tessere, come nella @fig:prime-square-10 (b). Questo è più di 100. Quindi il lato corto è 10 o meno, ed è almeno 2. Il numero è un multiplo di questo lato corto. Se il lato corto è 2, 3, 5 o 7, abbiamo finito. Per esempio, 91 forma 7 righe di 13, quindi è un multiplo di 7. Se è 4, 6, 8 o 10, il lato corto è 2 volte un numero, quindi il numero intero è un multiplo di 2. Per esempio, $4 \times 13 = 2 \times 2 \times 13$. Se il lato corto è 9, il numero è, allo stesso modo, un multiplo di 3. Quindi il numero è un multiplo di 2, 3, 5 o 7, e il crivello lo cancella.
:::

::: example ex:prime-91 (91 è primo?)
Molti pensano che 91 sia primo. Lo è?

*Risposta.* 91 è dispari, quindi 2 non è un divisore. $91 \div 3 = 30$ resto 1, quindi 3 non è un divisore. Non finisce per 0 o 5, quindi 5 non è un divisore. Ma $91 \div 7 = 13$, senza resto. Quindi $91 = 7 \times 13$, e 91 è composto. Il crivello lo ha cancellato come multiplo di 7.
:::

::: pitfall pit:prime-cross-too-early (Non cancellare il numero cerchiato)
Quando Lan cancella i multipli di 3, cancella anche 3. Ma 3 è primo. Quando cancelli i multipli di un numero primo, comincia dal suo doppio, non dal numero stesso.
:::

::: check chk:prime-sieve
1. Scrivi i numeri primi tra 30 e 50.
2. 77 è primo? Quale passaggio del crivello lo cancella?
3. 97 è un multiplo di 2, 3, 5 o 7? Che cosa ti dice questo?
:::
