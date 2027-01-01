---
title: Osservare i dati
source: content/C5-data-analysis/01-data-as-matrices/07-dmx-plots.md
source_hash: "8702bc55"
translator: agent
reviewed_by: ""
---

Prima di adattare un modello, osserviamo i dati. Un grafico mostra gruppi, valori anomali, curve ed errori di codifica che un numero riassuntivo nasconde. J. W. Tukey ha trasformato questa osservazione in un metodo a sé stante, l'analisi esplorativa dei dati [@tukey1977]. Uno schermo ha due dimensioni, quindi ogni grafico di una tabella con $p > 2$ colonne ne mostra solo una parte.

## La matrice di grafici a dispersione

Un [[scatter-plot|grafico a dispersione]] mostra due colonne. La matrice di grafici a dispersione mostra tutte le $p(p - 1)/2$ coppie, in una griglia $p \times p$ il cui riquadro nella riga $j$ e colonna $k$ rappresenta la colonna $k$ in orizzontale e la colonna $j$ in verticale. La @fig:dmx-scatter-matrix mostra le quattro misurazioni dei pinguini.

::: figure fig:dmx-scatter-matrix {fig=c5-dmx-scatter-matrix width=0.95}
La matrice di grafici a dispersione delle quattro misurazioni dei 342 pinguini, con gli Adelie come punti, i Chinstrap come triangoli e i Gentoo come quadrati. Sotto la diagonale ogni riquadro rappresenta due variabili, ciascuna scalata al proprio intervallo. La diagonale riporta i nomi delle variabili con i loro intervalli, e sopra la diagonale ogni cella dà la correlazione campionaria della coppia.
:::

Il riquadro della lunghezza del becco e della profondità del becco riserva una sorpresa. Su tutti gli uccelli la correlazione è $-0.235$, quindi i becchi più lunghi sembrano meno profondi. All'interno di ogni specie è positiva: 0.391 per gli Adelie, 0.654 per i Chinstrap e 0.643 per i Gentoo. I pinguini Gentoo hanno becchi lunghi e poco profondi, e tirano verso il basso la correlazione complessiva sotto 0. Una correlazione calcolata su una mistura di gruppi può avere il segno opposto alla correlazione all'interno di ogni gruppo. Questo è il [paradosso di Simpson]{.idx}, e il rimedio è osservare i gruppi. La profondità del becco e la massa corporea mostrano lo stesso effetto, con $-0.472$ complessiva e 0.576, 0.604 e 0.719 all'interno delle specie.

## Il grafico a coordinate parallele

Una matrice di grafici a dispersione richiede $p^2$ riquadri e mostra solo coppie. Un grafico a coordinate parallele disegna $p$ assi verticali affiancati, uno per ogni colonna, ciascuno scalato dal valore minimo al valore massimo. Un elemento diventa una spezzata che attraversa l'asse $j$ all'altezza di $x_{ij}$. La @fig:dmx-parallel mostra i 150 fiori di iris di Fisher [@fisher1936].

::: figure fig:dmx-parallel {fig=c5-dmx-parallel width=0.85}
Il grafico a coordinate parallele dei 150 fiori di iris, con la lunghezza del sepalo, la larghezza del sepalo, la lunghezza del petalo e la larghezza del petalo su quattro assi. Ogni fiore è una spezzata, continua per setosa, tratteggiata per versicolor e punteggiata per virginica. Sui due assi dei petali le linee di setosa si separano dalle altre.
:::

Il grafico mostra che i petali separano i fiori di setosa: la loro lunghezza del petalo arriva al massimo a 1.9 cm, mentre quella delle altre due specie inizia a 3.0 cm. Due colonne con correlazione positiva producono linee che corrono quasi parallele tra i loro assi, come accade per la lunghezza e la larghezza del petalo, con $r = 0.963$. Una correlazione negativa produce linee che si incrociano tra gli assi. L'ordine degli assi è importante, perché solo assi vicini possono essere confrontati, e con molti elementi le linee si fondono in una striscia di inchiostro. Il grafico funziona meglio con decine di colonne e centinaia di elementi.

## La mappa di calore di una matrice di correlazione

Con 11 o più colonne, anche le coppie sono troppe per essere rappresentate. Una mappa di calore di $R$ mostra ogni $r_{jk}$ come il colore di una cella. La @fig:dmx-correlation mostra le 11 misurazioni chimiche dei 1599 vini rossi di Cortez e colleghi [@cortez2009].

::: figure fig:dmx-correlation {fig=c5-dmx-correlation width=0.95}
La matrice di correlazione campionaria delle 11 misurazioni dei vini rossi come mappa di calore. Un colore contrassegna le correlazioni positive e l'altro quelle negative, e l'intensità del colore cresce con $\lvert r_{jk} \rvert$. Le celle con $\lvert r_{jk} \rvert > 0.5$ riportano i loro valori.
:::

Sei coppie hanno $\lvert r \rvert > 0.5$. L'acidità fissa è correlata con l'acido citrico (0.672) e con la densità (0.668), e in modo opposto con il pH ($-0.683$), come prevede la chimica, poiché più acido significa un pH più basso. L'anidride solforosa libera e quella totale sono correlate a 0.668, perché la seconda contiene la prima. L'alcol e la densità hanno correlazione $-0.496$, perché l'alcol è più leggero dell'acqua. Colonne correlate come queste rendono instabili i coefficienti dei minimi quadrati, e il Capitolo 4 parte da questa matrice.

## Un grafico è una proiezione

Ogni riquadro di una matrice di grafici a dispersione è una proiezione degli $n$ punti di $\mathbb{R}^p$ su un piano coordinato. Una proiezione manda punti distinti nello stesso luogo, e due elementi distanti in $\mathbb{R}^p$ possono sovrapporsi in ogni riquadro. I gruppi possono nascondersi in questo modo. Nessun piano mostra tutto quando $p > 2$, ma alcuni piani ne mostrano più di altri. Il Capitolo 3 sceglie il piano che conserva la massima varianza, lo spazio generato dalle prime due direzioni principali (@thm:best-subspace).

Questo capitolo ha omesso molto. Stime robuste di un'intera matrice di covarianza, come il determinante minimo di covarianza, proteggono la distanza di Mahalanobis dai valori anomali. L'imputazione multipla riempie ogni buco più volte e così tiene conto dell'incertezza del riempimento. I dati presentati come un grafo, come il club di karate, richiedono altri strumenti, e il Capitolo 9 li fornisce.

::: check chk:dmx-plots
1. Quanti riquadri sotto la diagonale ha una matrice di grafici a dispersione di 6 colonne?
2. In un grafico a coordinate parallele due colonne hanno correlazione $-1$. Come appaiono le linee tra i loro assi?
3. Due gruppi di punti ben separati in $\mathbb{R}^3$ possono sovrapporsi su tutti e tre i piani coordinati? Fai un esempio.
:::
