---
title: "Distribuzioni campionarie: chi-quadrato, t e F"
source: content/P2-statistics/02-sampling-laws/index.md
source_hash: "b05e13d3"
translator: agent
reviewed_by: ""
---

Prendi cinque numeri da una legge normale e calcola due sintesi: la media $\overline{X}$ e la varianza campionaria $S^2$. Ripeti questa operazione 1000 volte e disegna i 1000 punti $(\overline{X}, S^2)$. Poi fai lo stesso con cinque numeri da una legge esponenziale. La @fig:sdist-opening mostra le due nuvole di punti. Nel riquadro sinistro, una media grande non dice niente sulla dispersione. Nel riquadro destro, i punti con una media grande tendono ad avere anche una varianza grande.

::: figure fig:sdist-opening {fig=p2-sdist-opening width=1}
Ogni punto è un campione di dimensione 5: la sua media $\overline{X}$ sull'asse orizzontale e la sua varianza campionaria $S^2$ sull'asse verticale, per 1000 campioni. A sinistra: campioni da $\mathcal{N}(1, 1)$. La correlazione delle 1000 coppie è 0.00 e la nube non ha inclinazione. A destra: campioni dalla legge esponenziale con media 1, che ha anche varianza 1. La correlazione è 0.70 e la nube si estende verso l'alto a destra.
:::

Il riquadro sinistro è un teorema. Per un campione normale, $\overline{X}$ e $S^2$ sono variabili aleatorie indipendenti e la legge di ognuna è nota esattamente: $\overline{X}$ è normale e $S^2$ è un multiplo di una variabile chi-quadrato. Il riquadro destro mostra che il teorema richiede la legge normale. Per la legge esponenziale, un campione con un valore grande ha una media grande e una dispersione grande allo stesso tempo.

Questa indipendenza è alla base dei metodi statistici per campioni piccoli. Nel 1908 W. S. Gosset, birraio alla Guinness di Dublino, aveva bisogno della legge di $\frac{\overline{X} - \mu}{S}$ per campioni di quattro o dieci numeri. Se $\overline{X}$ e $S$ sono indipendenti, questa legge non dipende dal parametro sconosciuto $\sigma$: è la legge $t$ di Student. Lo stesso schema dà ogni test esatto e ogni intervallo del modello normale in questo libro.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare la media e la varianza di $\overline{X}$ e $S^2$ per una legge qualsiasi, e distinguere una statistica da un parametro;
- lavorare con la legge normale multivariata: immagini affini, densità, indipendenza di blocchi non correlati, rotazioni;
- dimostrare che la lunghezza al quadrato di un vettore normale standard proiettato ha legge chi-quadrato, e che $\overline{X}$ e $S^2$ di un campione normale sono indipendenti;
- ricavare le leggi $t$ e $F$ e calcolare i loro quantili in Go;
- usare il teorema di Slutsky e il metodo delta per campioni grandi.

## Prerequisiti

Da P1 servono le leggi normale, gamma, beta, chi-quadrato e di Cauchy (@def:normal-law, @def:gamma-law, @def:beta-law, @def:cl-chi-squared, @def:cauchy-law). Servono anche il cambio di variabili (@thm:jd-change-of-variables), la covarianza (@def:covariance, @thm:variance-of-sum) e le funzioni generatrici dei momenti (@def:mgf, @thm:mgf-sum-independent, @thm:mgf-uniqueness). I teoremi limite sono il @thm:weak-law e il @thm:clt, con la @def:convergence-in-distribution e la @def:convergence-in-probability. Da A1 servono le matrici ortogonali e di proiezione (@def:orthogonal-matrix, @prop:orth-projection-matrix), la traccia (@def:trace), le matrici semidefinite positive (@def:positive-semidefinite) e la fattorizzazione di Cholesky (@thm:cholesky). Da N2 serve il cambio di variabili in $\mathbb{R}^n$ (@thm:change-of-variables). Il Capitolo 1 ha definito i campioni i.i.d. (@def:desc-iid-sample), la media campionaria $\overline{X}$ e la varianza campionaria $S^2$ con divisore $n - 1$ (@def:desc-sample-variance).
