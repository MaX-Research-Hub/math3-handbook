---
title: Riepilogo
source: content/P2-statistics/05-interval-estimation/summary.md
source_hash: "05c0df81"
translator: agent
reviewed_by: ""
---

- Un insieme di confidenza è un insieme aleatorio $C(X)$, e la sua probabilità di copertura $\gamma(\theta)$ è la probabilità che contenga il valore vero (@def:cint-confidence-set, @def:cint-coverage). Il livello è una proprietà del metodo, non una probabilità per il parametro dopo che i dati sono stati osservati (@pit:cint-probability-of-mu).
- Un pivot è una funzione dei dati e del parametro con una legge che non dipende dal parametro, e i suoi quantili danno intervalli esatti (@def:cint-pivot, @thm:cint-pivot-interval). In un campione normale l'intervallo $t$ copre $\mu$ e l'intervallo chi-quadrato copre $\sigma^2$ (@thm:cint-t-interval, @prop:cint-variance-interval). Tutti e due si basano sulla normalità, l'intervallo sulla varianza più fortemente (@pit:cint-normality).
- Due campioni indipendenti danno l'intervallo combinato per $\mu_1 - \mu_2$ quando le varianze sono uguali, e l'intervallo di Welch quando possono essere diverse (@thm:cint-two-sample-t, @prop:cint-welch). I dati accoppiati richiedono l'intervallo per la differenza media (@prop:cint-paired, @pit:cint-paired-as-independent).
- Per una proporzione l'intervallo di Wald copre male, anche per $n$ grande (@pit:cint-wald-proportion). L'intervallo di Wilson inverte la statistica del punteggio e ha copertura vicina al livello (@def:cint-wilson, @prop:cint-wilson-solves). L'intervallo di Clopper-Pearson inverte le code binomiali e non copre mai meno del livello (@def:cint-clopper-pearson, @thm:cint-clopper-pearson-coverage). La copertura esatta è una somma finita (@alg:cint-coverage).
- In un modello regolare l'MLE dà l'intervallo di Wald $\hat\theta_n \pm z_{\alpha/2} / \sqrt{n I(\hat\theta_n)}$ con livello asintotico $1 - \alpha$ (@thm:cint-wald-asymptotic). Una trasformazione stabilizzatrice della varianza rende l'errore standard indipendente da $\theta$ (@prop:cint-variance-stabilizing).
- L'intervallo di verosimiglianza mantiene i $\theta$ tali che $\ell_n(\theta) \ge \ell_n(\hat\theta_n) - \frac12 \chi^2_{1, \alpha}$. Ha il livello asintotico, segue l'asimmetria della verosimiglianza e rispetta ogni cambio di parametro (@def:cint-likelihood-interval, @prop:cint-likelihood-asymptotic, @pit:cint-wald-boundary).
- Un intervallo di previsione copre un'osservazione nuova, ed è più largo dell'intervallo di confidenza per la media di un fattore vicino a $\sqrt{n+1}$ (@def:cint-prediction-interval, @prop:cint-prediction, @pit:cint-prediction-normality). L'ampiezza di un intervallo determina la dimensione di uno studio (@prop:cint-sample-size).
- Diversi intervalli con livello $1 - \alpha$ ognuno possono sbagliare insieme molto più spesso di $\alpha$. La regola di Bonferroni usa il livello $1 - \frac\alpha k$ per ognuno di $k$ intervalli (@prop:cint-bonferroni), e gli intervalli scelti dopo aver guardato i dati perdono il loro livello (@pit:cint-selected).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $C(X)$ | un insieme di confidenza, un insieme di valori del parametro calcolato dai dati | @sec:cint-meaning |
| $\gamma(\theta)$ | la probabilità di copertura di un insieme di confidenza nel valore del parametro $\theta$ | @sec:cint-meaning |
| $t_{k, \alpha}$ | il quantile superiore di ordine $\alpha$ della legge $t$ con $k$ gradi di libertà | @sec:cint-pivots |
| $\chi^2_{k, \alpha}$ | il quantile superiore di ordine $\alpha$ della legge chi-quadrato con $k$ gradi di libertà | @sec:cint-pivots |
| $S_p^2$ | la varianza combinata di due campioni | @sec:cint-two-samples |
| $F_{m, n, \alpha}$ | il quantile superiore di ordine $\alpha$ della legge $F$ con $m$ e $n$ gradi di libertà | @sec:cint-two-samples |
| $z_\alpha$ | il quantile superiore di ordine $\alpha$ della legge normale standard | @sec:cint-proportion |
| $J_n(\theta)$ | l'informazione osservata di un campione di dimensione $n$ | @sec:cint-wald |
