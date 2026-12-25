---
title: "Problemi al contorno e funzioni di Green"
source: content/N4-ordinary-differential-equations/07-boundary-value/index.md
source_hash: "c2bb2da6"
translator: agent
reviewed_by: ""
---

Un artigliere conosce il bersaglio ma non l'angolo giusto, e lo trova per tentativi: spara, guarda dove cade il proiettile e corregge. La @fig:bvp-opening fa lo stesso per un'equazione differenziale. Ogni curva parte dallo stesso punto con una pendenza diversa, e due di queste pendenze colpiscono il punto bersaglio. Il problema fissa la soluzione in due punti, e ha due soluzioni.

::: figure fig:bvp-opening {fig=n4-bvp-opening width=1.0}
Tiro al bersaglio per $y'' = \frac32 y^2$ su $[0, 1]$ con $y(0) = 4$ e $y(1) = 1$. Ogni curva grigia risolve il problema di Cauchy con $y(0) = 4$ e una pendenza $y'(0) = m$. Le pendenze $m = -44$, $-40$ e $-4$ finiscono sopra il bersaglio, e le pendenze $-30$, $-20$ e $-12$ finiscono sotto. La pendenza $m = -8$ dà la soluzione $4/(1 + t)^2$ (linea continua), e la pendenza $m = -35.86$ dà una seconda soluzione (tratteggiata) che scende fino a $-10.69$ prima di risalire verso il bersaglio.
:::

Questo capitolo tratta equazioni del secondo ordine con una condizione a ciascun estremo di un intervallo $[a, b]$. Problemi di questo tipo vengono dagli stati stazionari: la temperatura in una barra, la forma di una corda o di un cavo sotto carico, i modi di una corda vibrante. A differenza di un problema di Cauchy, un problema così può non avere soluzioni, averne una oppure molte, e la risposta dipende dalla lunghezza dell'intervallo.

Per le equazioni lineari il problema ha una e una sola soluzione per ogni dato quando il problema omogeneo ha solo la soluzione nulla, e allora la soluzione è un integrale con un nucleo, la funzione di Green. Un principio di massimo dà il segno di questo nucleo, e il problema agli autovalori porta alle serie di Fourier. Per le equazioni non lineari la funzione di Green dà un problema di punto fisso. Il metodo di tiro e le differenze finite chiudono il capitolo.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un problema al contorno a due punti e le sue condizioni, e decidere con un determinante $2 \times 2$ se un problema lineare ha esattamente una soluzione;
- enunciare e dimostrare l'alternativa, e trovare la condizione sul secondo membro quando il problema omogeneo ha una soluzione non nulla;
- costruire la funzione di Green a partire da due soluzioni, dimostrare che dà la soluzione, e mostrare che è simmetrica per un'equazione in forma autoaggiunta;
- dimostrare il principio di massimo e usarlo per determinare il segno della funzione di Green e per confrontare soluzioni;
- trovare gli autovalori e le autofunzioni di $y'' + \lambda y = 0$ con condizioni di Dirichlet, di Neumann e periodiche, e sviluppare una funzione in autofunzioni;
- dimostrare che un problema non lineare $y'' = f(t, y)$ ha esattamente una soluzione quando $L(b - a)^2 < 8$, e risolvere problemi al contorno con il metodo di tiro e con le differenze finite, con una stima dell'errore.

## Prerequisiti

Dal Capitolo 5 servono le soluzioni globali delle equazioni lineari (@thm:lvar-global), il wronskiano (@def:lvar-wronskian) e la variazione delle costanti con il suo nucleo @eq:lvar-green. Dal Capitolo 3 serve l'unicità per i problemi di Cauchy (@thm:exu-picard-lindelof), dal Capitolo 4 serve la derivata di una soluzione rispetto al dato iniziale (@thm:dep-differentiable), e dal Capitolo 1 serve il metodo di Runge-Kutta (@alg:foe-rk4). Da N3 servono il teorema del punto fisso di Banach (@thm:cmap-banach) e gli operatori integrali compatti (@thm:asc-integral-operator). Da A1 e A2 servono gli autovalori, i prodotti scalari e l'eliminazione di Gauss.
