---
title: Riepilogo
source: content/P2-statistics/01-descriptive-statistics/summary.md
source_hash: "1ca78087"
translator: agent
reviewed_by: ""
---

- I dati $x_1, \ldots, x_n$ sono i valori di un campione i.i.d. $X_1, \ldots, X_n$ da una funzione di ripartizione ignota $F$ (@def:desc-iid-sample). Ogni sintesi dei dati è quindi una variabile aleatoria.
- La media minimizza la somma degli scarti quadratici e la mediana minimizza la somma degli scarti assoluti (@prop:desc-mean-minimizes, @prop:desc-median-minimizes). La media troncata elimina $\lfloor \alpha n \rfloor$ valori a ogni estremo (@def:desc-trimmed-mean). Un valore anomalo può spostare la media quanto si vuole, ma non la mediana né la media troncata.
- La varianza campionaria $S_n^2$ divide la somma degli scarti quadratici per $n - 1$ (@def:desc-sample-variance, @prop:desc-variance-identity). L'aggiornamento di Welford la calcola in un solo passaggio senza la perdita di cifre della formula tradizionale (@alg:desc-welford). La MAD è la mediana delle distanze dalla mediana e $1.4826 \cdot \operatorname{MAD}$ stima $\sigma$ per dati normali (@def:desc-mad).
- Le statistiche d'ordine sono il campione ordinato (@def:desc-order-statistics). La legge di $X_{(k)}$ deriva da un conteggio binomiale: $X_{(k)} \le x$ quando almeno $k$ valori sono minori o uguali a $x$ (@prop:desc-order-statistic-cdf). Per un campione uniforme, $X_{(k)}$ ha legge Beta con parametri $k$ e $n + 1 - k$.
- Il quantile campionario di ordine $p$ è $X_{(\lceil np \rceil)}$ (@def:desc-sample-quantile). I programmi usano altre convenzioni, che differiscono al massimo di circa un intervallo tra valori contigui. Il diagramma a scatola traccia la sintesi a cinque numeri con barriere a $1.5 (Q_3 - Q_1)$.
- La funzione di ripartizione empirica $F_n$ colloca la massa $\frac1n$ su ogni valore (@def:desc-ecdf). $n F_n(x)$ è binomiale, quindi $F_n(x)$ ha media $F(x)$ e varianza $\frac{F(x)(1 - F(x))}{n}$, e converge a $F(x)$ quasi certamente (@prop:desc-ecdf-moments, @thm:desc-ecdf-pointwise).
- Il teorema di Glivenko-Cantelli: $D_n = \sup_x \lvert F_n(x) - F(x) \rvert \to 0$ quasi certamente, per ogni $F$ (@thm:desc-glivenko-cantelli). La disuguaglianza DKW $\mathbb{P}(D_n > \varepsilon) \le 2e^{-2n\varepsilon^2}$ dà una banda di semiampiezza $\sqrt{\ln(2/\alpha)/(2n)}$ che contiene tutta la $F$ con probabilità almeno $1 - \alpha$ (@thm:desc-dkw).
- Un istogramma stima una densità con una distorsione che cresce con l'ampiezza della classe e una varianza che cresce al diminuire dell'ampiezza. La stima a nucleo $\hat{f}_h$ è una media di $n$ gobbe di ampiezza $h$, ed è una densità (@def:desc-kde, @prop:desc-kde-density). L'ampiezza di banda ottimale decresce come $n^{-1/5}$ e la regola di Silverman $0.9 \min(s, \frac{Q_3 - Q_1}{1.34}) \, n^{-1/5}$ è una prima scelta comune (@alg:desc-kde).
- Un grafico quantile-quantile disegna i dati ordinati rispetto ai quantili di una legge modello in $p_k = \frac{k - 1/2}{n}$. Una retta significa che i dati si adattano a una famiglia di posizione e scala, e le curve mostrano asimmetria e code pesanti.
- Per coppie di valori, la covarianza campionaria e il coefficiente di correlazione $r$ misurano solo una tendenza lineare. I quattro insiemi di dati di Anscombe e la parabola $y = x^2$ mostrano che la correlazione va sempre accompagnata da un diagramma di dispersione.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S_n^2$ | la varianza campionaria delle prime $n$ variabili, con divisore $n - 1$ | @sec:desc-summaries |
| $\hat{\sigma}_n^2$ | la varianza del campione con divisore $n$ | @sec:desc-summaries |
| $\operatorname{MAD}$ | la mediana degli scarti assoluti dei dati | @sec:desc-summaries |
| $X_{(k)}$ | la statistica d'ordine numero $k$ di un campione | @sec:desc-order |
| $F_n$ | la funzione di ripartizione empirica dei primi $n$ valori di un campione | @sec:desc-ecdf |
| $D_n$ | la distanza massima $\sup_x \lvert F_n(x) - F(x) \rvert$ tra la funzione di ripartizione empirica e quella vera | @sec:desc-glivenko |
| $\hat{f}_h$ | la stima a nucleo della densità con ampiezza di banda $h$ | @sec:desc-density |
