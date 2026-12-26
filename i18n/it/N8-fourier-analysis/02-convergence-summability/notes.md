---
title: Note
source: content/N8-fourier-analysis/02-convergence-summability/notes.md
source_hash: "0f85aaf3"
translator: agent
reviewed_by: ""
---

## Storia

Dirichlet diede la prima dimostrazione corretta di convergenza nel 1829, per funzioni con un numero finito di salti, massimi e minimi, con il nucleo che ora porta il suo nome [@dirichlet1829]. La memoria di Riemann sulle serie trigonometriche, scritta nel 1854 e pubblicata nel 1867, contiene il principio di localizzazione [@riemann1867]. Dini dimostrò il suo criterio nel suo libro del 1880 [@dini1880], e Jordan introdusse le funzioni a variazione limitata nel 1881 per estendere a esse il teorema di Dirichlet [@jordan1881].

Du Bois-Reymond trovò la prima funzione continua con una serie di Fourier divergente in un punto nel 1876 [@duboisreymond1876]. Fejér diede esempi più semplici nel 1909 e 1910, con i blocchi della Sezione 2.8, e trovò la crescita delle costanti di Lebesgue [@fejer1910]. Kolmogorov trovò una funzione integrabile la cui serie diverge quasi ovunque nel 1923 [@kolmogorov1923]. Lusin aveva chiesto nel 1915 se la serie di una funzione a quadrato integrabile converga quasi ovunque, e Carleson lo dimostrò nel 1966 [@carleson1966].

Fejér dimostrò il suo teorema in una nota del 1900, ancora studente [@fejer1900]. Prima di lui, Cesàro aveva studiato le medie delle serie divergenti nel 1890, e Frobenius aveva dimostrato la @prop:fejr-cesaro-abel nel 1880. Tauber dimostrò il viceversa parziale del teorema di Abel dell'@exr:fejr-tauber nel 1897 [@tauber1897], e Hardy dimostrò il teorema tauberiano dell'@exr:fejr-jordan-tauber nel 1910.

Wilbraham calcolò l'eccesso vicino a un salto nel 1848 [@wilbraham1848]. Il suo articolo non fu letto da nessuno, e l'effetto prese il nome da due lettere di Gibbs a *Nature* nel 1898 e 1899, in una discussione sul dente di sega iniziata da Michelson [@gibbs1899]. La seconda lettera corregge la prima e descrive l'eccesso. Bôcher diede la prima analisi completa nel 1906.

## Dove porta

Il Capitolo 3 di questo volume studia le serie in $L^2(\mathbb{T})$, dove le somme parziali convergono in norma per ogni $f$. Il Capitolo 4 aggiunge il nucleo del calore sulla circonferenza ai buoni nuclei, e usa il nucleo di de la Vallée Poussin dell'@exr:fejr-vallee-poussin per dimostrare che la funzione di Weierstrass non ha derivata. Il Capitolo 5 dimostra la formula di inversione per la trasformata di Fourier con la gaussiana come buon nucleo su $\mathbb{R}^n$. Il Capitolo 6 enuncia il teorema di M. Riesz sulla funzione coniugata, che dà la convergenza in $L^p(\mathbb{T})$ per $1 < p < \infty$.

C1, *Analisi numerica*, studia le costanti di Lebesgue dell'interpolazione polinomiale, che crescono come $\log n$ per i punti di Chebyshev ed esponenzialmente per punti equidistanti. I filtri nell'elaborazione dei segnali sostituiscono i pesi $1$ di $S_N$ con pesi che decrescono a $0$, come le medie di Fejér, e così eliminano l'eccesso di Gibbs.

## Altri libri

[@katznelson2004, Capitoli I e II] dimostra il teorema di Fejér per spazi di Banach omogenei di funzioni sulla circonferenza, e costruisce funzioni continue con serie divergenti e la funzione di Kolmogorov. [@steinshakarchi2003a, Capitoli 2 e 3] introduce i buoni nuclei e dimostra il teorema di Fejér e la convergenza delle medie di Abel al livello di questo capitolo. [@korner1988, Parte I] comincia dal teorema di Fejér e segue il problema della convergenza attraverso la sua storia in brevi capitoli. [@trefethen2019, Capitolo 9] studia il fenomeno di Gibbs per l'interpolazione e l'approssimazione polinomiale.

Mathlib ha i coefficienti di Fourier di una funzione su `AddCircle T` come `fourierCoeff`, la convergenza in $L^2$ come `hasSum_fourier_series_L2`, e la somma puntuale per coefficienti sommabili come `has_pointwise_sum_fourier_series_of_summable` [@mathlib2026]. La convergenza delle medie di Cesàro di una successione convergente è `Filter.Tendsto.cesaro`, e il teorema limite di Abel è `Real.tendsto_tsum_powerSeries_nhdsWithin_lt`. La convoluzione con una famiglia di nuclei positivi di integrale $1$ i cui supporti si restringono a un punto è `convolution_tendsto_right`, che dimostra la parte 1 del @thm:fejr-good-kernel per questi nuclei su un gruppo. Mathlib non ha né il nucleo di Dirichlet né quello di Fejér.
