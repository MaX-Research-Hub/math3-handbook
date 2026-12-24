---
title: "Il più alto e il più basso: problemi di massimo e minimo"
source: content/S15-polynomials-and-quadratic-equations/10-max-min/index.md
source_hash: "8f503d23"
translator: agent
reviewed_by: ""
---

Un agricoltore ha 40 m di recinzione. Vuole un recinto rettangolare per le sue capre lungo il muro di un fienile. Il muro forma un lato del recinto, quindi la recinzione costituisce gli altri tre lati (@fig:mm-opening). Quale forma dà più spazio alle capre?

::: figure fig:mm-opening {fig=s15-mm-opening width=0.8}
Un recinto rettangolare contro un muro lungo. La recinzione di 40 m forma due lati di larghezza $x$ e un lato di lunghezza $40 - 2x$.
:::

Supponiamo che i due lati perpendicolari al muro abbiano larghezza $x$ metri. Allora il lato parallelo al muro ha lunghezza $40 - 2x$ metri e l'area è $x(40 - 2x)$ metri quadrati. Alcuni tentativi:

| larghezza $x$ (m) | 5 | 8 | 10 | 12 | 15 |
|---|---|---|---|---|---|
| lunghezza $40 - 2x$ (m) | 30 | 24 | 20 | 16 | 10 |
| area (m$^2$) | 150 | 192 | 200 | 192 | 150 |

L'area cresce e poi decresce di nuovo, e la tabella è simmetrica rispetto a $x = 10$. La larghezza migliore sembra essere 10 m. Ma una tabella non può mostrare che nessun'altra larghezza, come 9.9 m o 10.3 m, dà di più. In questo capitolo dimostriamo risultati di questo tipo. L'area è una funzione quadratica di $x$ e il suo valore massimo si trova nel vertice della parabola.

::: note {for=teachers}
La Sezione 1 definisce il valore massimo e il valore minimo di una funzione e li determina per ogni funzione quadratica a partire dalla forma del vertice. Le Sezioni 2-4 applicano questi risultati a recinzioni e aree, a una palla lanciata e a un prezzo ottimale. La Sezione 5 limita $x$ a un intervallo, nel quale il vertice può cadere fuori dai valori ammissibili. Ogni problema segue gli stessi tre passaggi: scegliere la variabile e i suoi valori ammissibili, scrivere la quantità come funzione quadratica e leggere la risposta dal vertice. Gli studenti spesso indicano l'ascissa del massimo quando la domanda chiede il valore, oppure il valore quando chiede l'ascissa. Chiedi sempre entrambe le risposte.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. determinare il valore massimo o il valore minimo di una funzione quadratica e il valore di $x$ in cui si ottiene;
2. dimostrare che tra tutti i rettangoli con un dato perimetro il quadrato ha l'area maggiore, e che la media di due numeri positivi è almeno la radice quadrata del loro prodotto;
3. determinare il punto più alto e il tempo di volo di una palla lanciata;
4. determinare il prezzo ottimale quando le vendite dipendono dal prezzo;
5. determinare il valore massimo e il valore minimo di una funzione quadratica su un intervallo.

## Che cosa ti serve

Dal Capitolo 7 ti servono la forma del quadrato completo $a(x - h)^2 + k$ e il valore minimo di un quadrato (@prop:cs-least). Dal Capitolo 8 ti serve la formula risolutiva. Dal Capitolo 9 ti serve il vertice $\left(-\frac{b}{2a}, -\frac{D}{4a}\right)$ di una parabola (@thm:par-vertex) e l'asse a metà tra le radici (@prop:par-factored-axis).
