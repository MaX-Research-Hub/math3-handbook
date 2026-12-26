---
title: "L'equazione di Laplace: valori medi e principio del massimo"
source: content/N9-partial-differential-equations/03-laplace-equation/index.md
source_hash: "672a0a2e"
translator: agent
reviewed_by: ""
---

Una piastra metallica quadrata ha un lato mantenuto alla temperatura $1$ e gli altri tre lati alla temperatura $0$. Dopo molto tempo la temperatura non cambia più. Quanto vale al centro della piastra? Non serve alcun calcolo con serie: è $\frac14$. La @fig:plp-opening mostra la piastra intera.

::: figure fig:plp-opening {fig=n9-plp-opening width=0.55}
La temperatura stazionaria di un quadrato con il lato superiore a $1$ e gli altri lati a $0$. Le curve uniscono punti di uguale temperatura. Al centro la temperatura è $\frac14$ e nessun punto interno è più caldo del lato superiore o più freddo degli altri lati.
:::

La temperatura stazionaria risolve l'equazione di Laplace. Le sue soluzioni, le funzioni armoniche, hanno una proprietà dalla quale seguono quasi tutte le altre: il valore in un punto è la media dei valori su ogni sfera centrata in esso. Una funzione armonica quindi non ha punti caldi interni. È determinata dai suoi valori al bordo. Ha derivate di ogni ordine e non può oscillare rapidamente.

In N5 abbiamo dimostrato gran parte di questi fatti nel piano con le funzioni olomorfe. In $\mathbb{R}^n$ la proprietà del valor medio prende il loro posto. La maggior parte delle dimostrazioni usa solo medie e insiemi connessi, quindi funziona anche su una griglia.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare la proprietà del valor medio in $\mathbb{R}^n$ e usarla in entrambi i sensi;
- applicare il principio del massimo su insiemi connessi e su insiemi non connessi;
- dimostrare che il problema di Dirichlet ha al più una soluzione e stimare la soluzione con funzioni quadratiche;
- dimostrare il lemma di Hopf e usarlo per il problema di Neumann;
- stimare le derivate di una funzione armonica a partire dalla sua grandezza;
- confrontare i valori di una funzione armonica positiva con la disuguaglianza di Harnack;
- riconoscere una funzione armonica da un'identità integrale;
- lavorare con funzioni subarmoniche e con i loro sollevamenti;
- risolvere l'equazione di Laplace su una griglia, con una stima dell'errore.

## Prerequisiti

Da N2 ti servono la formula di Taylor, il volume $\omega_n$ della palla unitaria e il teorema della divergenza (@thm:taylor-higher-order-rn, @thm:volume-ball, @thm:gauss-general). Da N3 ti servono gli insiemi compatti e connessi in $\mathbb{R}^n$ (@thm:mcon-open-path-connected). Da N6 ti servono le coordinate polari, la convergenza dominata e i mollificatori (@thm:cvar-polar, @thm:mct-dominated, @prop:lsp-mollify). N5 contiene i risultati nel piano (@thm:harm-mean-value, @thm:harm-dirichlet-disc). Servono come esempi e nessuna dimostrazione li usa, salvo diversa indicazione nel testo.

$U$ è un aperto in $\mathbb{R}^n$ con $n \ge 2$, $\partial U$ è il suo bordo e $\nu$ è il versore normale esterno. $B(x, r)$ è la palla aperta e $\bar B(x, r)$ è la palla chiusa. Le funzioni sono reali, salvo diversa indicazione nel testo.
