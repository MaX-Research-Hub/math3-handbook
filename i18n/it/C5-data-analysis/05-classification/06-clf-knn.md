---
title: Primi vicini
source: content/C5-data-analysis/05-classification/06-clf-knn.md
source_hash: "77ec6575"
translator: agent
reviewed_by: ""
---

Il terzo modo per stimare il classificatore di Bayes non usa alcun modello. I punti vicini a $x$ dovrebbero avere circa la stessa probabilità a posteriori $p_k(x)$, quindi le classi dei punti di addestramento vicini a $x$ la stimano.

## La regola

::: definition def:clf-knn (Classificatore dei k primi vicini)
Siano $x_1, \dots, x_n$ punti di addestramento con classi $y_1, \dots, y_n$, e sia $1 \le k \le n$. Per un nuovo punto $x$, ordina i punti di addestramento per distanza euclidea da $x$, risolvendo le parità con l'indice, e siano $N_k(x)$ i primi $k$. Il **classificatore dei k primi vicini** (**k-NN**) assegna a $x$ la classe che compare più spesso in $N_k(x)$. In caso di parità nel voto si sceglie, tra le classi in parità, quella del punto più vicino in $N_k(x)$.
:::

::: lean def:clf-knn
:::

Con due classi, la frazione $\hat p(x)$ della classe 1 in $N_k(x)$ stima $p(x)$, e la regola assegna la classe 1 quando $\hat p(x) > 1/2$, a parte i casi di parità. Con $k = 1$ la regola copia la classe del punto di addestramento più vicino.

::: algorithm alg:clf-knn (Il classificatore dei k primi vicini)
Input: punti di addestramento $x_i \in \mathbb{R}^p$ con classi $y_i$, un numero $k \le n$, un nuovo punto $x$.
1. Per ogni $i$, calcola $d_i = |x - x_i|^2$.
2. Ordina gli indici per $d_i$, a parità per indice, e conserva i primi $k$.
3. Conta i voti per ciascuna classe tra i $k$ punti conservati.
4. Restituisci la classe con più voti. Se più classi sono a pari voto, restituisci quella il cui primo punto compare prima nell'ordine del passo 2.
:::

Non c'è nulla da adattare, ma ogni nuovo punto costa $O(n p)$ operazioni per le distanze e $O(n \log n)$ per l'ordinamento. La funzione `KNN` del pacchetto `classify` segue questi passi.

## La scelta di k

La @fig:clf-knn mostra l'effetto di $k$. Con $k = 1$ il confine avvolge ogni punto di addestramento e l'errore di addestramento è 0. Al crescere di $k$ il confine diventa più liscio e più vicino al confine di Bayes. Su 2000 nuovi punti dalla stessa legge (seme 20260604), gli errori di prova sono 407 per $k = 1$, 326 per $k = 5$ e 304 per $k = 25$, e gli errori di addestramento sono 0, 21 e 24. L'errore di Bayes di questa legge è $\Phi(-1.5/\sqrt 2) = 0.1444$, circa 289 errori su 2000.

::: figure fig:clf-knn {fig=c5-clf-knn width=0.95}
Le regioni k-NN per $k = 1$, 5 e 25, nell'ordine, su dati simulati (seme 20260504). La classe 0 ha 100 punti (pieni), normale con media $(0, 0)$ e covarianza $I$, e la classe 1 ne ha 100 (vuoti), normale con media $(1.5, 1.5)$ e covarianza $I$. Nella parte in ombra la regola sceglie la classe 1. La linea tratteggiata è il confine di Bayes $x_1 + x_2 = 1.5$.
:::

Un $k$ piccolo segue il rumore dell'insieme di addestramento, e un $k$ grande fa la media su regioni dove $p(x)$ varia. Al limite $k = n$ la regola assegna a ogni punto la classe maggioritaria. Anche $k = 1$ non è senza speranza, come mostrarono Cover e Hart.

::: proposition prop:clf-cover-hart (Cover e Hart) {lean="none: Mathlib has no convergence of the nearest neighbour in a sample to the query point, on which the limit of the 1-NN error rests"}
Siano le coppie di addestramento copie indipendenti di $(X, Y)$, con due classi, probabilità a posteriori $p(x)$ e qualsiasi legge di $X$ su $\mathbb{R}^p$. Per $n \to \infty$, il tasso di errore atteso del classificatore 1-NN tende a $R_{\mathrm{NN}} = E[2 p(X) (1 - p(X))]$, e
$$ R^* \le R_{\mathrm{NN}} \le 2 R^* (1 - R^*) \le 2 R^* . $$
:::

Cover e Hart dimostrarono il limite per densità di classe continue quasi ovunque, e il caso generale è in [@devroye1996, Capitolo 5]. Non lo dimostriamo qui; l'@exr:clf-cover-hart ne ricava le stime. Il nuovo punto e il suo primo vicino hanno quasi la stessa probabilità a posteriori, e la regola sbaglia quando le loro due classi, estratte indipendentemente, differiscono. Ciò ha probabilità $2 p (1 - p)$. Nella simulazione l'errore di prova 1-NN 0.2035 è compreso tra $R^* = 0.1444$ e $2 R^* (1 - R^*) = 0.2471$.

## Scala e dimensione

Le distanze dipendono dalle unità. Sulle 10 misurazioni medie dei tumori nelle loro unità grezze, l'area varia da 143.5 a 2501 e la levigatezza da 0.05 a 0.16. Quindi l'area decide quasi ogni distanza. Sui tumori di prova, k-NN produce questi errori:

| $k$ | 1 | 3 | 5 | 9 | 15 | 25 | 51 |
|---|---|---|---|---|---|---|---|
| standardizzato | 14 | 13 | 12 | 10 | 10 | 9 | 7 |
| unità grezze | 26 |  | 17 |  | 17 |  |  |

Standardizzare con le medie e le deviazioni standard dell'addestramento (@def:dmx-standardized) riduce gli errori del 1-NN da 26 a 14. La tabella non andrebbe usata per scegliere $k$: un $k$ scelto sull'insieme di prova rende il suo errore di prova troppo ottimistico. Scegliere $k$ onestamente è il compito della validazione incrociata nel prossimo capitolo.

Le cifre hanno 64 pixel, e la @sec:dmx-dimension aveva avvertito che in alta dimensione le distanze possono sembrare tutte uguali. Per le cifre non è così: il rapporto mediano tra la distanza massima e la minima è 4.12, contro circa 1.61 per coordinate uniformi indipendenti. Quindi i primi vicini dovrebbero funzionare, e funzionano. Con la suddivisione della @sec:clf-irls, il 1-NN commette 7 errori sulle 597 cifre di prova, tre delle quali sono otto chiamati uno. Il 3-NN e il 5-NN ne commettono ciascuno 9. La regola semplice batte il modello logistico multinomiale, con i suoi 23 errori, perché i confini tra le cifre sono lontani dall'essere lineari nei pixel.

::: check chk:clf-knn
1. Perché l'errore di addestramento del 1-NN è sempre 0 quando i punti di addestramento sono tutti diversi?
2. Cosa predice il k-NN con $k = n$?
3. Se $R^* = 0.05$, quale intervallo consente la @prop:clf-cover-hart per $R_{\mathrm{NN}}$?
:::
