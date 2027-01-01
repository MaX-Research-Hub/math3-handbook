---
title: Una tabella di pinguini
source: content/C5-data-analysis/01-data-as-matrices/01-dmx-opening.md
source_hash: "f081eaa7"
translator: agent
reviewed_by: ""
---

K. B. Gorman e i suoi colleghi misurarono i pinguini di tre specie su tre isole vicino alla base Palmer in Antartide, dal 2007 al 2009 [@gorman2014]. Il file contiene 344 uccelli. Per ogni uccello fornisce la specie, l'isola, la lunghezza e la profondità del becco, la lunghezza della pinna in millimetri, la massa corporea in grammi, il sesso e l'anno. Due uccelli non hanno nessuna delle quattro misure, quindi restano 342 uccelli con quattro numeri ciascuno.

## La matrice dei dati

Metti i quattro numeri dell'uccello $i$ nella riga $i$. Il risultato è una matrice $342 \times 4$, e la @fig:dmx-table mostra le sue prime righe. Una riga è un uccello, una colonna è una variabile.

::: figure fig:dmx-table {fig=c5-dmx-table width=0.85}
Le prime cinque righe della matrice dei pinguini $342 \times 4$. La riga in ombra $x_2^{\mathsf T}$ contiene le quattro misure di un uccello. La colonna in ombra contiene una variabile, la lunghezza della pinna, per tutti gli uccelli. Il quarto uccello del file non ha le misure, quindi queste righe sono gli uccelli 1, 2, 3, 5 e 6 del file.
:::

In questo libro una [[data-matrix|matrice dei dati]] ha $n$ righe e $p$ colonne, quindi $X \in \mathbb{R}^{n \times p}$ e $x_{ij}$ è la variabile $j$ dell'elemento $i$. La riga $i$ è $x_i^{\mathsf T}$, con $x_i \in \mathbb{R}^{p}$. A1 scriveva $N$ e $d$; la statistica scrive $n$ e $p$, e così fa questo libro. Per i pinguini $n = 342$ e $p = 4$.

La media dei dati è $\bar{x} = \frac1n \sum_{i} x_i$. I [[centred-data|dati centrati]] sono $X_c = X - \mathbf{1} \bar{x}^{\mathsf T}$, e la [[sample-covariance|matrice di covarianza campionaria]] è
$$ S = \frac{1}{n - 1} X_c^{\mathsf T} X_c , \qquad s_{jk} = \frac{1}{n - 1} \sum_{i = 1}^{n} (x_{ij} - \bar{x}_j)(x_{ik} - \bar{x}_k) . $$ {#eq:dmx-covariance}
A1 dimostrò che $S$ è semidefinita positiva (@thm:covariance-psd), e che i suoi autovettori sono le direzioni di varianza massima (@thm:pca-variance). Per i pinguini,
$$ \bar{x} = (43.92,\ 17.15,\ 200.92,\ 4201.75), \qquad \operatorname{diag}(S) = (29.81,\ 3.90,\ 197.73,\ 643131) . $$
La varianza della massa corporea è più di 3000 volte quella di qualsiasi altra colonna, perché i grammi sono unità piccole. La @sec:dmx-scaling tornerà su questo punto.

Un elemento positiva $s_{34} = 9824$ dice che gli uccelli con pinne lunghe tendono a essere pesanti.

## I nove insiemi di dati

Nove insiemi di dati pubblici attraversano il libro, e la tabella seguente li elenca. Ciascuno è un file CSV in `examples/C5/data/`, il cui README registra la fonte, la licenza, la data della copia, le modifiche apportate e una somma di controllo di ogni file. Il pacchetto Go `examples/C5/dataset` carica tutti e nove.

| dati | righe | variabili | fonte | licenza |
| --- | --- | --- | --- | --- |
| iris | 150 fiori | 4 misure, specie | [@fisher1936; @anderson1935] | CC BY 4.0 |
| pinguini | 344 uccelli | 4 misure, specie, isola, sesso, anno | [@gorman2014] | CC0 |
| Old Faithful | 299 eruzioni | l'attesa e la durata | [@azzalini1990] | GPL-2 o GPL-3 |
| vini rossi | 1599 vini | 11 misure chimiche, qualità | [@cortez2009] | CC BY 4.0 |
| tumori al seno | 569 tumori | 30 misure dei nuclei, diagnosi | [@street1993] | CC BY 4.0 |
| cifre | 1797 immagini | 64 pixel, e 1024 pixel come bitmap | [@alpaydin1998] | CC BY 4.0 |
| Auto MPG | 398 automobili | 7 numeri e un nome | [@quinlan1993] | CC BY 4.0 |
| club di karate | 34 membri | 78 legami | [@zachary1977] | BSD |
| città | 20 città | latitudine, longitudine | [@geonames] | CC BY 4.0 |

Alcuni fatti sulle righe contano più avanti.

- Il file iris è la copia corretta della tabella di Fisher nel repository UCI, il file del Capitolo 14 di A1 [@bezdek1999].
- Dei 344 pinguini, 342 hanno tutte e quattro le misure corporee e 333 hanno anche il sesso.
- Old Faithful proviene dal pacchetto R MASS. Di notte gli osservatori registrarono alcune durate solo come corte, medie o lunghe, e il file le codifica come 2, 3 e 4 minuti. Ogni uso delle durate mantiene le 221 eruzioni con una durata misurata.
- I dati sul tumore al seno hanno 212 tumori maligni e 357 benigni. Le loro 30 colonne sono la media, l'errore standard e la media dei tre valori più grandi di 10 quantità.
- Le cifre sono le 1797 immagini di prova di Alpaydin e Kaynak, come conteggi di blocchi 8 per 8 e come bitmap binarie di 32 per 32 pixel.
- Sei delle 398 automobili di Auto MPG non hanno la potenza del motore (@sec:dmx-missing).
- Il club di karate è la rete di Zachary di 34 membri e 78 legami, così come la distribuisce NetworkX. Non ha pesi.

Un insieme di dati è un campione di una qualche popolazione, e la stessa tabella può servire molte domande. I Capitoli da 2 a 12 le pongono: come la percorrenza dipende dal peso, quali direzioni portano la varianza, quali tumori sono maligni, come si raggruppano le cifre, e come pochi elementi determinano una matrice intera.

::: check chk:dmx-opening
1. Quali sono $n$, $p$ e il significato di $x_{23}$ per la matrice dei pinguini?
2. Perché ogni colonna di $X_c$ somma a 0?
3. In quale unità è misurato $s_{44} = 643131$?
:::
