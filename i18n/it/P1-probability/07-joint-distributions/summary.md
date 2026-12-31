---
title: Riepilogo
source: content/P1-probability/07-joint-distributions/summary.md
source_hash: "316b15da"
translator: agent
reviewed_by: ""
---

- Un vettore aleatorio $(X, Y)$ è una coppia di variabili aleatorie su uno stesso spazio di probabilità. La sua distribuzione congiunta $\mu_{X,Y}$ assegna la probabilità a ogni boreliano del piano, e la funzione di ripartizione congiunta $F_{X,Y}(x, y) = \mathbb{P}(X \le x, Y \le y)$ la determina (la @def:random-vector, la @def:joint-cdf, il @thm:jd-joint-cdf-determines).
- Una coppia discreta ha una funzione di massa congiunta $p_{X,Y}$, e una coppia continua può avere una densità congiunta $f_{X,Y}$. Le marginali si ottengono sommando lungo una riga o integrando lungo una retta (la @def:jd-joint-pmf, la @def:joint-density, la @prop:jd-marginal-pmf, la @prop:jd-marginal-density). Le marginali non determinano la legge congiunta (Attenzione: il @pit:jd-marginals-not-enough).
- $X$ e $Y$ sono indipendenti quando gli eventi $\{X \in A\}$ e $\{Y \in B\}$ sono indipendenti; per una coppia con densità questo accade esattamente quando la densità congiunta è il prodotto delle marginali (la @def:independent-random-variables, il @thm:independence-product-density). Funzioni di variabili indipendenti sono indipendenti (la @prop:jd-functions-independent).
- La legge della somma di variabili indipendenti è la convoluzione delle loro leggi (la @prop:jd-convolution-pmf, il @thm:convolution-density). Le somme di variabili di Poisson indipendenti sono di Poisson, e le somme di variabili normali indipendenti sono normali (il @thm:jd-poisson-sum, l'@ex:jd-normal-sum).
- Per variabili indipendenti vale $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ (il @thm:expectation-product-independent). La covarianza $\operatorname{Cov}(X, Y)$ misura la variazione congiunta; la varianza di una somma è la somma delle covarianze, e per variabili non correlate le varianze si sommano (la @def:covariance, il @thm:variance-of-sum). Così ottieni $\operatorname{Var} \operatorname{NegBin}(r, p) = r(1-p)/p^2$ (l'@ex:jd-negative-binomial-variance).
- La correlazione $\rho(X, Y)$ sta in $[-1, 1]$ per la disuguaglianza di Cauchy-Schwarz, e $|\rho| = 1$ esattamente in caso di relazione lineare (la @def:correlation, il @thm:cauchy-schwarz-expectation, la @prop:correlation-bounds). Variabili non correlate possono essere dipendenti (la @fig:jd-zero-correlation-dependent).
- Un cambio di variabili nel piano moltiplica la densità per il valore assoluto di uno jacobiano. I tre modelli di Bertrand per una corda casuale danno $\frac13$, $\frac12$ e $\frac14$, e la simulazione conferma ogni valore (la @sec:jd-change-of-variables).
- La legge normale bivariata ha marginali normali e correlazione $\rho$, e si ottiene da due variabili normali indipendenti con una funzione lineare. Per questa legge, variabili non correlate sono indipendenti (la @def:bivariate-normal, la @prop:jd-bivariate-normal, il @thm:jd-bivariate-normal-independence). Le sue curve di livello sono ellissi (la @fig:jd-bivariate-normal-contours).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $F_{X,Y}(x, y)$ | la funzione di ripartizione congiunta della coppia $(X, Y)$ | la @sec:jd-random-vectors |
| $\mu_{X,Y}$ | la distribuzione congiunta della coppia $(X, Y)$ | la @sec:jd-random-vectors |
| $p_{X,Y}(x, y)$ | la funzione di massa congiunta di una coppia discreta | la @sec:jd-joint-densities |
| $f_{X,Y}(x, y)$ | la densità congiunta di una coppia | la @sec:jd-joint-densities |
| $p * q$, $f * g$ | la convoluzione di due funzioni di massa o di due densità | la @sec:jd-sums |
| $\operatorname{Cov}(X, Y)$ | la covarianza di $X$ e $Y$ | la @sec:jd-covariance |
| $\rho(X, Y)$ | il coefficiente di correlazione di $X$ e $Y$ | la @sec:jd-covariance |
