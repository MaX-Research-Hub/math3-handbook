---
title: Modelli mistura e algoritmo EM
source: content/C5-data-analysis/08-mixture-models/index.md
source_hash: "4639fe65"
translator: agent
reviewed_by: ""
---

Old Faithful a Yellowstone erutta circa una volta all'ora. La @fig:gmm-opening conta le 299 attese tra le eruzioni che A. Azzalini e A. W. Bowman studiarono a partire dall'agosto 1985. L'istogramma ha due gobbe, una vicino a 54 minuti e una vicino a 80, e nessuna curva normale da sola lo descrive.

::: figure fig:gmm-opening {fig=c5-gmm-opening width=0.95}
Le 299 attese prima delle eruzioni di Old Faithful, in minuti, in classi di 4 minuti. La curva continua è la mistura adattata $0.31 \, \mathcal{N}(54.20, 4.95^2) + 0.69 \, \mathcal{N}(80.36, 7.51^2)$, scalata sui conteggi, e le curve tratteggiate sono le sue due componenti. La singola curva normale con media 72.31 e deviazione standard 13.87 (linea tratteggiata) non coglie nessuna delle due gobbe.
:::

Una storia semplice spiega le gobbe: ogni eruzione è di uno di due tipi nascosti, con un'attesa normale per ciascun tipo. L'algoritmo EM indovina i tipi come probabilità, adatta ogni tipo come se l'ipotesi fosse un dato, e aumenta la verosimiglianza a ogni giro. Con ipotesi rigide è l'algoritmo di Lloyd del Capitolo 7.

I programmi sono in `examples/C5/mixture/`.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere una mistura finita con una variabile latente, e spiegare perché la sua verosimiglianza non è limitata;
- esporre i passi E e M, dimostrare che EM non abbassa la verosimiglianza, e interpretarlo come ascesa per coordinate sul limite inferiore dell'evidenza;
- ricavare ed eseguire EM per una mistura gaussiana, e interpretare le responsabilità come etichette di cluster morbide;
- dimostrare che l'algoritmo di Lloyd è un limite di EM;
- descrivere la velocità di convergenza di EM, e scegliere il numero di componenti con il BIC;
- riempire i valori mancanti di un campione normale con EM.

## Prerequisiti

Dal Capitolo 1 ti servono i [[standardized-data|dati standardizzati]] (@def:dmx-standardized), la [[mahalanobis-distance|distanza di Mahalanobis]] (@def:dmx-mahalanobis) e i [[missing-data|dati mancanti]] (@sec:dmx-missing, @def:dmx-missing-mechanisms). Dal Capitolo 7 ti serve l'[[lloyds-algorithm|algoritmo di Lloyd]] (@def:kmc-lloyd, @alg:kmc-lloyd) e l'inizializzazione k-means++ (@alg:kmc-plusplus). Da P1 ti servono il [[conditional-expectation|valore atteso condizionato]] e la disuguaglianza di Jensen (@thm:jensen). Da P2 ti servono la [[multivariate-normal-distribution|normale multivariata]], la [[log-likelihood|log-verosimiglianza]] e lo [[maximum-likelihood-estimator|stimatore di massima verosimiglianza]]. Ti serve anche la [[kullback-leibler-divergence|divergenza di Kullback-Leibler]] con la disuguaglianza di Gibbs (@def:mle-kl, @thm:mle-gibbs). Da A1 ti servono gli [[eigenvalue|autovalori]], la [[trace|traccia]] e il [[determinant|determinante]] di una matrice simmetrica.
