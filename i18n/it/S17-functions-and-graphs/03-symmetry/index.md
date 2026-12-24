---
title: "Simmetria: funzioni pari e dispari"
source: content/S17-functions-and-graphs/03-symmetry/index.md
source_hash: "31fe5c34"
translator: agent
reviewed_by: ""
---

Molti grafici hanno una simmetria. La parabola $y = x^2$ ha uno specchio, l'asse $y$. La curva $y = x^3$ ha un centro, l'origine: un mezzo giro attorno all'origine manda la curva in sé stessa. La @fig:eo-opening mostra entrambe. Una simmetria del grafico è un fatto sulla formula. La regola $(-x)^2 = x^2$ dà lo specchio, e la regola $(-x)^3 = -x^3$ dà il centro.

::: figure fig:eo-opening {fig=s17-eo-opening width=1}
(a) La parabola $y = x^2$ e la coppia speculare $(-2, 4)$ e $(2, 4)$. (b) La curva $y = x^3$ e la coppia $(-1.5, -3.375)$ e $(1.5, 3.375)$, simmetriche rispetto all'origine.
:::

Nel Capitolo 2 abbiamo mosso i grafici con lo specchio sull'asse $y$ e con il mezzo giro attorno all'origine. In questo capitolo studiamo i grafici che non cambiano con queste trasformazioni. Le loro funzioni sono le funzioni pari e le funzioni dispari. Una simmetria dimezza il lavoro: disegniamo metà del grafico, e la simmetria dà l'altra metà. Serve anche a scoprire in fretta gli errori.

Scopriamo inoltre che ogni funzione con un dominio simmetrico è la somma di una funzione pari e di una funzione dispari. Alla fine troviamo specchi su altre rette verticali e centri in altri punti. Dimostriamo che ogni cubica ha un centro.

::: note {for=teachers}
La Sezione 1 definisce i domini simmetrici e le funzioni pari e dimostra che essere pari equivale alla simmetria del grafico rispetto all'asse $y$. La Sezione 2 fa lo stesso per le funzioni dispari e il mezzo giro, e dimostra che $f(0) = 0$. La Sezione 3 dà le regole dei segni per somme e prodotti e la parità dei polinomi; il viceversa per i polinomi è rimandato al Capitolo 8. La Sezione 4 dimostra la decomposizione in parte pari e parte dispari con la sua unicità; la ricerca prima del teorema è un buon modello di «trova la risposta, poi dimostrala». La Sezione 5 muove lo specchio e il centro come nel Capitolo 2 e dimostra che ogni cubica ha un centro. Insisti sulle dimostrazioni con un $x$ arbitrario; una sola coppia di punti non dimostra nulla.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. stabilire se una funzione è pari, dispari o nessuna delle due, con una dimostrazione o con un controesempio;
2. spiegare la simmetria del grafico di una funzione pari e di una funzione dispari, e usarla per disegnare grafici;
3. usare le regole per somme, prodotti e quozienti, e la parità degli esponenti di un polinomio;
4. decomporre una funzione con dominio simmetrico in parte pari e parte dispari;
5. trovare uno specchio verticale o un centro di simmetria di un grafico, e il centro di ogni cubica.

## Che cosa ti serve

Dal Capitolo 1 ti servono funzioni, domini e grafici. Dal Capitolo 2 ti servono lo specchio rispetto all'asse $y$ (@thm:tr-mirror-y), il mezzo giro $-f(-x)$, e le traslazioni (@thm:tr-horizontal e @prop:tr-shifts-commute). Da S15 ti servono l'asse di una parabola (@thm:par-vertex) e lo sviluppo di $(a + b)^3$.
