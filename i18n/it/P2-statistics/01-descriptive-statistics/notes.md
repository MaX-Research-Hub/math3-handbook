---
title: Note
source: content/P2-statistics/01-descriptive-statistics/notes.md
source_hash: "8291ec55"
translator: agent
reviewed_by: ""
---

## Storia

I due insiemi di dati di questo capitolo sono anteriori alla teoria. Ladislaus von Bortkiewicz pubblicò nel 1898 i decessi per calci di cavallo nell'esercito prussiano, in un libro sulla legge dei piccoli numeri [@bortkiewicz1898]. W. S. Gosset pubblicò i dati sul sonno nel 1908, nell'articolo che scoprì la legge della statistica $t$ [@student1908]. Il Capitolo 2 di questo volume riprende la sua domanda.

La funzione di ripartizione empirica ha i suoi teoremi in un volume di una rivista. Nel 1933 il Giornale dell'Istituto Italiano degli Attuari pubblicò tre articoli con quasi lo stesso titolo. Andrey Kolmogorov trovò la legge limite di $\sqrt{n} D_n$ per una $F$ continua [@kolmogorov1933b]. Valery Glivenko dimostrò che $D_n \to 0$ quasi certamente per una $F$ continua [@glivenko1933]. Francesco Paolo Cantelli estese il risultato a ogni $F$ [@cantelli1933].

## Dove porta questo capitolo

Il Capitolo 2 trova la legge esatta della media campionaria e di $S_n^2$ per un campione normale. Il Capitolo 3 si chiede quali sintesi siano buoni stimatori di un parametro e perché $S_n^2$ divida per $n - 1$. Il Capitolo 8 costruisce test a partire dai ranghi, che sono le statistiche d'ordine private dei loro valori. Il Capitolo 9 sostituisce $F$ con $F_n$ in ogni formula, secondo il principio di sostituzione della @prop:desc-ecdf-quantile, e ricampiona da $F_n$. Il Capitolo 10 adatta una retta a un diagramma di dispersione.

P7, *Statistica matematica* tratta il processo empirico $\sqrt{n}(F_n - F)$ e il suo limite, e dà le forme generali dei teoremi di questo volume. P17, *Statistica bayesiana non parametrica* pone una legge a priori su $F$ stessa. La teoria degli stimatori resistenti studia il punto di rottura e l'influenza di un valore in generale, e l'@exr:desc-breakdown è il suo primo esercizio [@huber1981].

## Letture consigliate

Il libro di John Tukey del 1977 è un lungo corso sul disegno dei dati a mano, con diagrammi a ramo e foglie, diagrammi a scatola e curve lisciate [@tukey1977]. Il libro di Bernard Silverman è ancora il miglior testo breve sugli stimatori a nucleo [@silverman1986]. Quello di Peter Huber è il testo classico sugli stimatori resistenti ai valori anomali [@huber1981].

## Lean

In Mathlib, la funzione di ripartizione di una misura di probabilità su $\mathbb{R}$ è `ProbabilityTheory.cdf`, con `ProbabilityTheory.monotone_cdf`, `ProbabilityTheory.tendsto_cdf_atBot` e `ProbabilityTheory.tendsto_cdf_atTop`. `MeasureTheory.Measure.eq_of_cdf` afferma che la funzione di ripartizione determina la legge. Il @thm:desc-ecdf-pointwise è `ProbabilityTheory.strong_law_ae_real` applicato agli indicatori $\mathbf{1}\{X_i \le x\}$, che sono i.i.d. e limitati. Il conteggio nella @prop:desc-order-statistic-cdf è binomiale, e Mathlib ha la legge binomiale come `PMF.binomial` e come misura `ProbabilityTheory.binomial`. Mathlib non ha una funzione di ripartizione empirica di un campione: `MeasureTheory.empiricalMeasure` in `Mathlib/Dynamics/Ergodic/EmpiricalMeasure.lean` è la misura empirica di un'orbita di un'applicazione. Chi usa Lean può definire $F_n$ come la media degli indicatori, e deve dimostrare il @thm:desc-glivenko-cantelli, la @prop:desc-mean-minimizes e la @prop:desc-order-statistic-cdf come risultati nuovi.
