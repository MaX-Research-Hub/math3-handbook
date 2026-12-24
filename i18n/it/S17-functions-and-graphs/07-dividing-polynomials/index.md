---
title: Divisione tra polinomi
source: content/S17-functions-and-graphs/07-dividing-polynomials/index.md
source_hash: "dbd2125c"
translator: agent
reviewed_by: ""
---

Il numero 91 è divisibile per 7, perché $91 = 7 \cdot 13$. Il numero 93 non è divisibile per 7: $93 = 7 \cdot 13 + 2$, e 2 è il resto. I polinomi si comportano allo stesso modo. Il polinomio
$$ p(x) = x^3 - 2x^2 - 5x + 6 $$
è divisibile per $x - 3$? In altre parole, esiste un polinomio $q(x)$ tale che $p(x) = (x - 3)\,q(x)$? E se $p(x)$ non è divisibile per un polinomio come $x - 2$, che cosa resta?

La @fig:pdiv-opening dà le risposte. Divide $p(x)$ per $x - 3$ e per $x - 2$ nello stesso modo in cui dividiamo i numeri interi con carta e penna. La prima divisione non lascia nulla, e la seconda lascia $-4$:
$$ p(x) = (x - 3)\left(x^2 + x - 2\right), \qquad p(x) = (x - 2)\left(x^2 - 5\right) - 4. $$

::: figure fig:pdiv-opening {fig=s17-pdiv-opening width=1}
Divisione tra polinomi di $p(x) = x^3 - 2x^2 - 5x + 6$. (a) Per $x - 3$: il quoziente $x^2 + x - 2$ sta in alto, e l'ultima riga, il resto, è 0. (b) Per $x - 2$: il quoziente è $x^2 - 5$ e il resto è $-4$.
:::

In questo capitolo impariamo questo metodo, la divisione tra polinomi, e dimostriamo che dà sempre un quoziente e un resto. Per un divisore $x - a$, c'è una forma abbreviata che richiede solo i coefficienti. Poi scriviamo una frazione di polinomi come un polinomio più una frazione propria. Alla fine troviamo il massimo comun divisore di due polinomi e le loro radici comuni.

::: note {for=teachers}
Il capitolo estende la divisione con resto dai numeri interi ai polinomi in una sola lettera. Il risultato principale è il teorema della divisione (@thm:pdiv-division): il quoziente e il resto esistono e sono unici. L'esistenza segue dalla divisione tra polinomi della Sezione 1, e l'unicità dai fatti sui gradi di S15, Capitolo 3. La Sezione 3 collega la regola di Ruffini allo schema di Horner e prepara il Capitolo 8. La Sezione 4 prepara gli asintoti obliqui del Capitolo 11. Gli errori tipici sono in @pit:pdiv-zero-terms e @pit:pdiv-synthetic-sign.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. dividere un polinomio per un altro polinomio con la divisione tra polinomi, e verificare il risultato con la moltiplicazione;
2. enunciare il teorema della divisione, e dimostrare che il quoziente e il resto sono unici;
3. dividere per $x - a$ con la regola di Ruffini, e spiegare perché dà gli stessi numeri della divisione tra polinomi;
4. scrivere una frazione di polinomi come un polinomio più una frazione propria, e usare questa forma per valori grandi di $x$;
5. trovare il massimo comun divisore di due polinomi con l'algoritmo di Euclide, e usarlo per trovare le loro radici comuni.

## Che cosa ti serve

Ti serve il linguaggio di S15, Capitolo 3: i [[polynomial|polinomi]] in forma standard, il [[polynomial-degree|grado]] e il [[leading-coefficient|coefficiente direttore]], e i prodotti tra polinomi. Due fatti di quel capitolo sostengono le dimostrazioni di questo capitolo: il grado di una somma è al più il maggiore dei due gradi (@prop:poly-degree-sum), e il grado di un prodotto è la somma dei gradi (@prop:poly-degree-product). La Sezione 3 usa lo schema di Horner (@ex:poly-value). Ti servono anche le [[root-of-polynomial|radici]] di un polinomio di S15, Capitolo 6, e la divisione con resto e il massimo comun divisore dei numeri interi.
