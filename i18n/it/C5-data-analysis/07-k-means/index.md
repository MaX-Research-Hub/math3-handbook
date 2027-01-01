---
title: k-means e clustering gerarchico
source: content/C5-data-analysis/07-k-means/index.md
source_hash: "3f9fce72"
translator: agent
reviewed_by: ""
---

La @fig:kmc-opening mostra i 342 pinguini del Capitolo 1 in base alla lunghezza e alla profondità del becco, prima con le specie nascoste e poi in tre gruppi. Un programma ha trovato i gruppi a partire dalle quattro misure standardizzate, e non ha mai visto le specie.

::: figure fig:kmc-opening {fig=c5-kmc-opening width=0.95}
I 342 pinguini in base alla lunghezza e alla profondità del becco in mm. Nel primo riquadro: le specie nascoste. Nel secondo riquadro: i tre cluster del k-means sulle quattro misure standardizzate, ciascuno con il segno della specie a cui corrisponde meglio: Adelie un punto pieno, Chinstrap un punto vuoto, Gentoo una croce. Un anello contrassegna ciascuno dei 29 uccelli il cui cluster non corrisponde alla loro specie. I cluster contengono 132, 87 e 123 uccelli.
:::

I tre gruppi corrispondono alle tre specie per 313 dei 342 uccelli. Il programma ha cercato tre gruppi di punti che si trovano vicino al proprio centro, e le specie formano proprio gruppi di questo tipo. Questo capitolo studia programmi di questo genere.

Il capitolo presenta due famiglie di metodi. Il problema del k-means chiede $k$ centri con la somma minima dei quadrati delle distanze, e l'algoritmo di Lloyd lo affronta. Il clustering gerarchico unisce i cluster più vicini due alla volta, e il collegamento singolo è l'albero ricoprente minimo di D1 sotto un'altra forma.

I programmi si trovano in `examples/C5/cluster/`.

## Obiettivi

Dopo questo capitolo potrai:

- esporre il problema del k-means, dimostrare che le medie e la partizione di Voronoi risolvono le sue due metà, e spiegare perché il problema completo è difficile;
- eseguire l'algoritmo di Lloyd, dimostrare che si ferma in un minimo locale, e usare le ripartenze e l'inizializzazione k-means++;
- raggruppare con il collegamento singolo, completo, medio e di Ward con l'aggiornamento di Lance-Williams, leggere un dendrogramma e ottenere il collegamento singolo dall'albero ricoprente minimo;
- scegliere il numero di cluster con il metodo del gomito, la silhouette e la statistica gap, e confrontare un clustering con classi note con l'indice di Rand aggiustato;
- esporre il teorema di impossibilità di Kleinberg, e indicare le forme di cluster che il k-means non riesce a trovare.

## Prerequisiti

Dal Capitolo 1 di questo volume servono i [[standardized-data|dati standardizzati]] (@def:dmx-standardized) e le distanze al quadrato dalla matrice di Gram (@def:dmx-gram, @thm:dmx-gram-distance). Da A1 servono i [[centred-data|dati centrati]] e la [[sample-covariance|covarianza campionaria]] (@def:centred-data, @def:sample-covariance). Da D1 servono i [[stirling-second-kind|numeri di Stirling di seconda specie]] (@def:stirling-second), l'[[minimum-spanning-tree|albero ricoprente minimo]] (@def:minimum-spanning-tree) e l'algoritmo di Kruskal (@alg:kruskal, @thm:kruskal-correct). Servono inoltre la [[euclidean-distance|distanza euclidea]] di N2, un [[local-minimum|minimo locale]] (@def:local-minimum), qui di una funzione di più centri, e il [[expected-value|valore atteso]] di una variabile aleatoria.
