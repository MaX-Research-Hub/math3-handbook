---
title: Riepilogo
source: content/P2-statistics/07-bayesian-inference/summary.md
source_hash: "4b13da71"
translator: agent
reviewed_by: ""
---

- Una legge a priori $\pi(\theta)$ e un modello $f(x \mid \theta)$ determinano una legge congiunta. La legge a posteriori è la legge condizionata di $\theta$ dati i dati: $\pi(\theta \mid x) \propto \pi(\theta)L(\theta)$ (@def:conj-prior, @def:conj-posterior). Un valore con probabilità a priori pari a 0 resta a 0 (@pit:conj-zero-prior).
- Una legge a priori beta e dati binomiali danno una legge a posteriori beta: $\operatorname{Beta}(a + k, b + n - k)$. La media a posteriori è una media pesata della media a priori e di $\frac kn$, e il peso dei dati tende a 1 (@thm:conj-beta-binomial, @prop:conj-posterior-mean-weights).
- Aggiornare un'osservazione alla volta dà la stessa legge a posteriori che aggiornare con tutti i dati (@prop:conj-sequential). Con la legge a priori uniforme, la prova successiva riesce con probabilità $\frac{k+1}{n+2}$ (@prop:conj-rule-of-succession).
- Le leggi a priori gamma sono coniugate per dati di Poisson ed esponenziali, e le leggi a priori normali per dati normali con varianza nota, dove le precisioni si sommano. Ogni famiglia esponenziale ha una famiglia coniugata (@prop:conj-gamma-poisson, @thm:conj-normal-normal, @thm:conj-expfam-conjugate).
- Un intervallo di credibilità contiene $\theta$ con una data probabilità a posteriori. L'intervallo HPD è quello più breve, e l'@alg:conj-hpd lo trova a partire dai quantili. Un intervallo di credibilità non è un intervallo di confidenza (@def:conj-credible, @def:conj-hpd, @pit:conj-credible-confidence).
- La media a posteriori minimizza il rischio di Bayes per la perdita quadratica, e la mediana a posteriori per la perdita assoluta. Gli stimatori di Bayes sono distorti e accettano distorsione in cambio di meno varianza (@thm:conj-posterior-mean-optimal, @prop:conj-posterior-median).
- La legge predittiva è la media del modello rispetto alla legge a posteriori. È più larga della legge di sostituzione; per dati binomiali è la legge beta-binomiale (@def:conj-predictive, @prop:conj-beta-binomial-predictive).
- Una legge a priori impropria può dare una legge a posteriori propria, ma questo va verificato. La legge a priori di Jeffreys $\sqrt{I(\theta)}$ non dipende dalla scelta del parametro (@def:conj-improper, @pit:conj-improper-posterior, @prop:conj-jeffreys-invariant).
- Per dati normali con tutti e due i parametri incogniti, la legge a priori normale-gamma è coniugata e la legge a posteriori marginale di $\mu$ è una legge $t$. La legge a priori $\frac{1}{\sigma^2}$ riproduce l'intervallo $t$ (@thm:conj-normal-gamma, @cor:conj-flat-t).
- La legge a posteriori si concentra sul valore vero e diventa normale. I fattori di Bayes confrontano modelli e possono discordare con i valori p in campioni grandi (@prop:conj-concentration, @def:conj-bayes-factor, @ex:conj-lindley).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\pi(\theta)$ | la densità a priori del parametro; $\pi(\theta \mid x)$ è la densità a posteriori | @sec:conj-posterior |
| $m(x)$ | la densità marginale dei dati, la media a priori della verosimiglianza | @sec:conj-posterior |
| $\operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$ | la legge normale-gamma della media e della precisione di una legge normale | @sec:conj-normal-gamma |
| $L(\theta, a)$ | la perdita della stima $a$ quando il parametro è $\theta$ | @sec:conj-decision |
| $r(\pi, \delta)$ | il rischio di Bayes dello stimatore $\delta$ sotto la legge a priori $\pi$ | @sec:conj-decision |
| $\operatorname{BetaBin}(m, a, b)$ | la legge beta-binomiale con $m$ prove e parametri $a$ e $b$ | @sec:conj-predictive |
| $\pi_J$ | la legge a priori di Jeffreys, proporzionale alla radice quadrata dell'informazione di Fisher | @sec:conj-priors |
| $B_{01}$ | il fattore di Bayes del modello $M_0$ rispetto al modello $M_1$ | @sec:conj-large-samples |
