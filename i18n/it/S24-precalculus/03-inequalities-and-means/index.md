---
title: "Disequazioni: valori assoluti e disuguaglianza tra le medie"
source: content/S24-precalculus/03-inequalities-and-means/index.md
source_hash: "9f7be742"
translator: agent
reviewed_by: ""
---

Una corda di 20 metri delimita un rettangolo sul terreno. Se i lati sono 1 e 9, l'area è 9 metri quadrati. Con i lati 2 e 8 è 16, con 3 e 7 è 21, con 4 e 6 è 24, con 5 e 5 è 25. Le aree crescono verso il quadrato. Ma i lati non devono essere numeri interi. E se i lati 4.9 e 5.1, o altri che nessuno ha ancora provato, dessero più di 25? Una tabella non può stabilirlo, perché i rettangoli sono infiniti. Serve una dimostrazione che valga per tutti insieme.

::: figure fig:ieq-opening {fig=s24-ieq-opening width=0.95}
Rettangoli di perimetro 20. A sinistra: i rettangoli 2 per 8, 5 per 5 e 8 per 2 disegnati a partire dallo stesso vertice. I loro vertici opposti stanno sulla retta $x + y = 10$, e il quadrato (evidenziato) ha area 25. A destra: l'area $A = x(10 - x)$ in funzione del lato $x$. I punti sono i rettangoli con lati interi, e il massimo della curva è in $(5, 25)$.
:::

La @fig:ieq-opening mostra il problema in due modi. Questo capitolo dimostra che nessun rettangolo di perimetro 20 batte il quadrato, e dimostra molto di più. Una disuguaglianza parla spesso di infiniti numeri insieme, e questo capitolo raccoglie gli strumenti che dimostrano enunciati di questo tipo: le regole dell'ordine, i valori assoluti, la disuguaglianza triangolare e la disuguaglianza tra le medie. Nei Capitoli 8-12 questi strumenti dicono quanto un numero è vicino al suo traguardo, ed è il linguaggio dell'analisi.

::: note {for=teachers}
La @sec:ieq-rules dimostra le regole dell'ordine a partire da un'unica idea, che $a < b$ significa $b - a > 0$, e le usa per stimare somme, differenze, prodotti e quozienti. La @sec:ieq-absolute legge $|x - a| < r$ come una distanza e risolve le disequazioni con uno o due valori assoluti. La @sec:ieq-triangle dimostra $|a + b| \le |a| + |b|$ e la usa per limitare $|x^2 - 4|$ quando $x$ è vicino a 2, la prima stima del tipo che serve per i limiti. La @sec:ieq-am-gm dimostra la disuguaglianza tra le medie per due, tre e quattro numeri, con due figure. La @sec:ieq-optimize trova la scatola di volume massimo, la lattina più economica e la recinzione più corta senza un grafico. Gli errori tipici sono sottrarre due disuguaglianze e moltiplicare per un'espressione di segno ignoto. Gli studenti scrivono anche $-2 > x + 1 > 2$ per una disequazione che si divide in due parti, e usano la disuguaglianza tra le medie quando il prodotto non è costante. Chiedete ogni volta agli studenti il caso di uguaglianza: mostra se il valore può essere raggiunto.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare le regole per sommare, moltiplicare, elevare al quadrato e invertire le disuguaglianze, e usarle per stimare un'espressione;
2. risolvere disequazioni con uno o due valori assoluti, e scrivere un intervallo come $|x - c| \le r$;
3. dimostrare la disuguaglianza triangolare $|a + b| \le |a| + |b|$ e la sua forma inversa, e usarle per limitare un'espressione vicino a un punto;
4. dimostrare la disuguaglianza tra le medie per due, tre e quattro numeri, e dire quando vale l'uguaglianza;
5. trovare il valore massimo o il valore minimo di una quantità con la disuguaglianza tra le medie, senza un grafico.

## Che cosa ti serve

Da S11 servono le [[inequality|disequazioni]], le [[linear-inequality|disequazioni lineari]] e le [[double-inequality|disequazioni doppie]]. Da S10 serve il [[absolute-value-as-distance|valore assoluto]] come distanza, e da S12 la [[square-root|radice quadrata]] e la [[triangle-inequality|disuguaglianza triangolare]] per i lati di un triangolo. Da S15 servono i problemi sulle recinzioni della @sec:mm-fences. Da S17 servono la [[absolute-value-function|funzione valore assoluto]], gli [[interval-of-numbers|intervalli]], i [[sign-chart|diagrammi dei segni]], le [[equivalent-inequalities|disequazioni equivalenti]] e la [[geometric-mean|media geometrica]]. Dalla @sec:new-from-old serve la somma $x + \frac{1}{x}$ della @sec:nfo-sums-products.
