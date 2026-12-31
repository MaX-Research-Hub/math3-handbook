---
title: Note
source: content/P1-probability/07-joint-distributions/notes.md
source_hash: "32c55aaa"
translator: agent
reviewed_by: ""
---

## Storia

Joseph Bertrand mise il suo problema della corda all'inizio del suo libro sulle probabilità nel 1889 [@bertrand1889]. Per lui le tre risposte mostravano che «una corda a caso» non ha significato finché non si stabilisce il modo di sceglierla. Il problema divenne il classico avvertimento contro l'espressione «a caso» per gli insiemi infiniti.

Irénée-Jules Bienaymé dimostrò nel 1853 che la varianza di una somma di errori indipendenti è la somma delle loro varianze [@bienayme1853]. Lo usò per limitare l'errore di una media, come nell'@ex:jd-sample-mean.

Augustin-Louis Cauchy dimostrò la sua disuguaglianza per le somme nel 1821, e Hermann Amandus Schwarz ne dimostrò una forma per gli integrali nel 1888 [@steele2004, Capitolo 1]. La dimostrazione del @thm:cauchy-schwarz-expectation con un polinomio di secondo grado in $t$ segue Schwarz.

## Dove porta

Il Capitolo 8 condiziona una variabile rispetto all'altra. La densità condizionata di $Y$ dato $X = x$ è $f_{X,Y}(x, y) / f_X(x)$, e per la legge normale bivariata è normale con media $\rho x$. Questa è la retta di regressione di Galton. Il Capitolo 9 dà una seconda dimostrazione per le somme della @sec:jd-sums: la funzione generatrice di una somma di variabili indipendenti è il prodotto delle loro funzioni generatrici. Il Capitolo 10 usa il @thm:variance-of-sum per la legge debole dei grandi numeri, e il Capitolo 11 mostra che le somme di molte variabili indipendenti sono quasi normali. Il Capitolo 11 di N2 dimostra il cambio di variabili nel piano che usa la @sec:jd-change-of-variables.

## Altri libri

William Feller (1968) tratta le distribuzioni congiunte di variabili discrete, le somme e la covarianza con molti esempi [@feller1968]. Geoffrey Grimmett e David Stirzaker (2020) trattano densità congiunte, il cambio di variabili e la legge normale bivariata [@grimmett2020]. Joseph Blitzstein e Jessica Hwang (2019) spiegano le leggi congiunte e la legge normale multivariata con esempi raccontati [@blitzstein2019]. Patrick Billingsley (1995) costruisce le misure prodotto e l'indipendenza a partire dalla teoria della misura [@billingsley1995].

## Lean

Mathlib scrive l'indipendenza di due variabili aleatorie come `ProbabilityTheory.IndepFun X Y μ`, con notazione `X ⟂ᵢ[μ] Y`. Il prodotto dei valori attesi è `ProbabilityTheory.IndepFun.integral_mul_eq_mul_integral`. La covarianza è `ProbabilityTheory.covariance X Y μ`, con notazione `cov[X, Y; μ]`. Inoltre `ProbabilityTheory.IndepFun.covariance_eq_zero` è la parte 4 della @prop:jd-covariance-rules, e `ProbabilityTheory.IndepFun.variance_add` è il @thm:variance-of-sum per due variabili. La legge di una somma di variabili indipendenti è la convoluzione di misure `MeasureTheory.Measure.conv`, e `ProbabilityTheory.gaussianReal_conv_gaussianReal` è l'@ex:jd-normal-sum.
