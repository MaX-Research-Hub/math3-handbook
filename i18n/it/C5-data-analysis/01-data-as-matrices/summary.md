---
title: Riepilogo
source: content/C5-data-analysis/01-data-as-matrices/summary.md
source_hash: "5727a1d1"
translator: agent
reviewed_by: ""
---

- Una matrice dei dati $X \in \mathbb{R}^{n \times p}$ ha un elemento in ogni riga e una variabile in ogni colonna. I 342 pinguini completi danno una matrice $342 \times 4$.
- Una variabile categorica entra in $X$ con codifica one-hot. Con un'intercetta, un insieme completo di $k$ indicatori ha rango $k$ e non $k + 1$ (@prop:dmx-one-hot-rank).
- I dati standardizzati $Z = X_c D_s^{-1}$ hanno come matrice di covarianza la matrice di correlazione $R = D_s^{-1} S D_s^{-1}$, e $R$ non cambia al variare delle unità (@prop:dmx-correlation-scaling). Le componenti principali invece cambiano: la massa grezza del pinguino prende il 99.99 per cento della varianza, la prima componente standardizzata il 68.84 per cento.
- La distanza di Mahalanobis usa $S^{-1}$ ed è invariante per applicazioni affini invertibili (@thm:dmx-mahalanobis-invariance). Lo sbiancamento con il fattore di Cholesky di $S$ la trasforma in distanza euclidea (@prop:dmx-whitening).
- Le distanze al quadrato si ricavano dalla matrice di Gram, $D = g \mathbf{1}^{\mathsf T} + \mathbf{1} g^{\mathsf T} - 2G$ (@thm:dmx-gram-distance). Alcune matrici di dissimilarità, come le lunghezze di cammino di una stella, non provengono da nessun insieme di punti.
- I valori possono mancare completamente a caso, a caso o non a caso (@def:dmx-missing-mechanisms). L'imputazione con la media riduce la varianza del fattore $(m - 1)/(n - 1)$ (@prop:dmx-mean-imputation).
- La palla riempie una frazione che tende a zero del cubo (@prop:dmx-ball-volume), e per coordinate indipendenti tutte le distanze da un punto diventano quasi uguali al crescere di $d$ (@thm:dmx-distance-concentration). Dati reali come le cifre si concentrano molto meno.
- Le matrici di grafici a dispersione, le coordinate parallele e le mappe di calore di $R$ mostrano più di due colonne, e ogni grafico è una proiezione che può nascondere struttura.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\bar{x}$ | la media delle righe | @sec:dmx-opening |
| $X_c$ | i dati centrati $X - \mathbf{1} \bar{x}^{\mathsf T}$ | @sec:dmx-opening |
| $S$ | la matrice di covarianza campionaria | @sec:dmx-opening |
| $E$ | una codifica one-hot | @sec:dmx-variables |
| $D_s$ | la matrice diagonale delle deviazioni standard | @sec:dmx-scaling |
| $Z$ | i dati standardizzati | @sec:dmx-scaling |
| $R$ | la matrice di correlazione campionaria | @sec:dmx-scaling |
| $d_M(x, y)$ | la distanza di Mahalanobis | @sec:dmx-distances |
| $G$ | la matrice di Gram $X X^{\mathsf T}$ | @sec:dmx-distances |
| $D$ | la matrice delle distanze al quadrato | @sec:dmx-distances |
| $J$ | la matrice di centratura $I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$ | @sec:dmx-distances |
| $V_d$ | il volume della palla unitaria in $\mathbb{R}^d$ | @sec:dmx-dimension |
