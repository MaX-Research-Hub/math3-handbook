---
title: "La somma e il prodotto delle radici"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/index.md
source_hash: "ce2b33a6"
translator: agent
reviewed_by: ""
---

Trova due numeri la cui somma sia 10 e il cui prodotto sia 21. Andando per tentativi si trova la risposta: $1 \cdot 9 = 9$, $2 \cdot 8 = 16$, $3 \cdot 7 = 21$. I numeri sono 3 e 7. Ma i tentativi non sempre funzionano. Quali due numeri hanno somma 10 e prodotto 20? Quali hanno somma 10 e prodotto 26?

C'è un metodo che non richiede tentativi. Prendi la metà della somma, cioè $5$, ed eleva al quadrato: $25$. Sottrai il prodotto: $25 - 21 = 4$. La radice quadrata di $4$ è $2$. I numeri sono $5 + 2 = 7$ e $5 - 2 = 3$. La @fig:vieta-opening mostra perché il metodo funziona. Taglia il rettangolo di lati 7 e 3 a distanza 5, metà del semiperimetro, e sposta la striscia. Il risultato è un quadrato di lato 5 a cui manca un quadratino di lato 2.

::: figure fig:vieta-opening {fig=s15-vieta-opening width=1}
(a) Un rettangolo di lati 7 e 3, quindi con semiperimetro 10 e area 21. La linea tratteggiata stacca una striscia di 2 per 3. (b) La striscia si sposta in alto. La figura è un quadrato di lato 5 senza un quadratino di lato 2: $25 - 4 = 21$.
:::

Gli scribi babilonesi risolvevano problemi di questo tipo circa 4000 anni fa, con gli stessi passaggi: dimezzare, elevare al quadrato ed estrarre la radice [@oconnor2000z]. In questo capitolo colleghiamo questi problemi alle equazioni di secondo grado. I numeri 3 e 7 sono le radici di $x^2 - 10x + 21 = 0$. La loro somma $10$ e il loro prodotto $21$ si vedono nei coefficienti. Questo vale per ogni equazione di secondo grado e porta a molti risultati senza risolvere l'equazione.

::: note {for=teachers}
La Sezione 1 dimostra le formule di Viète in due modi e la forma scomposta $a(x - r)(x - s)$. La Sezione 2 inverte le formule: due numeri con una data somma e un dato prodotto sono le radici di un'equazione. La Sezione 3 calcola espressioni simmetriche come $r^2 + s^2$ a partire dai coefficienti. La Sezione 4 ricava i segni delle radici dai coefficienti e dà verifiche rapide di una soluzione. La Sezione 5 tratta le equazioni con un parametro. Le formule sono facili da enunciare e agli studenti piace il calcolo a mente della Sezione 2. L'errore tipico è dimenticare che le formule richiedono radici reali: calcola sempre prima il discriminante. Scegli che cosa proporre della Sezione 5 in base alla classe.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. enunciare e dimostrare le formule di Viète e scrivere un polinomio di secondo grado come $a(x - r)(x - s)$;
2. trovare due numeri a partire dalla loro somma e dal loro prodotto e risolvere a mente equazioni semplici;
3. calcolare espressioni come $r^2 + s^2$ e $\frac1r + \frac1s$ a partire dai coefficienti, senza conoscere le radici;
4. determinare i segni delle radici senza risolvere l'equazione e verificare rapidamente una soluzione;
5. risolvere problemi in cui una condizione sulle radici determina un parametro.

## Che cosa ti serve

Dal Capitolo 4 ti serve il quadrato di un binomio (@thm:sp-square-sum). Dal Capitolo 6 ti serve l'equazione con radici assegnate (@prop:zp-given-roots). Dal Capitolo 8 ti servono la formula risolutiva (@thm:qf-formula), il discriminante e il numero di radici (@thm:qf-discriminant), la radice doppia (@def:qf-double-root) e il discriminante ridotto (@def:qf-reduced). Dal Capitolo 10 ti serve il prodotto massimo di due numeri a somma assegnata (@prop:mm-square-largest).
