---
title: Riepilogo
source: content/P2-statistics/12-normal-linear-model/summary.md
source_hash: "565ee7f1"
translator: agent
reviewed_by: ""
---

- Il modello lineare normale è $\mathbf{Y} \sim \mathcal{N}_n(X\boldsymbol{\beta}, \sigma^2 I_n)$. I suoi stimatori di massima verosimiglianza sono $\hat{\boldsymbol{\beta}}$, dato dai minimi quadrati, e $\hat{\sigma}^2 = \frac{\operatorname{RSS}}{n}$, che è distorto verso il basso (@def:nlm-normal-linear-model, @prop:nlm-mle, @pit:nlm-mle-variance).
- Uno stimatore lineare $\mathbf{c}^{\mathsf T}\mathbf{Y}$ è non distorto per $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ quando $X^{\mathsf T}\mathbf{c} = \mathbf{a}$. Una funzione lineare è stimabile quando $\mathbf{a}$ appartiene allo spazio delle righe di $X$ (@def:nlm-linear-unbiased, @eq:nlm-unbiased, @prop:nlm-estimable).
- Gauss-Markov: con errori non correlati di varianza uguale, $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$ ha la varianza più piccola tra tutti gli stimatori lineari non distorti, e $\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}}$ è semidefinita positiva. L'enunciato non dice niente sugli stimatori distorti o non lineari (@thm:nlm-gauss-markov, @pit:nlm-best-in-class).
- Con $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2V$, i minimi quadrati generalizzati $(X^{\mathsf T}V^{-1}X)^{-1}X^{\mathsf T}V^{-1}\mathbf{Y}$ sono il miglior stimatore. Si tratta dei minimi quadrati applicati ai dati «sbiancati» da $V^{-1/2}$, e dei minimi quadrati pesati quando $V$ è diagonale (@def:nlm-gls, @thm:nlm-aitken, @alg:nlm-gls).
- Per una $\mathbf{Z}$ normale standard e una matrice simmetrica $A$, la forma $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ è chi-quadrato esattamente quando $A^2 = A$, con $\operatorname{rank}A$ gradi di libertà. Due forme di questo tipo sono indipendenti quando $AB = 0$ (@thm:nlm-idempotent-chi-squared, @prop:nlm-craig).
- Cochran: se $I_n = \sum_i A_i$ con $A_i$ simmetriche e $\sum_i\operatorname{rank}A_i = n$, le forme $\mathbf{Z}^{\mathsf T}A_i\mathbf{Z}$ sono variabili chi-quadrato indipendenti (@thm:nlm-cochran, @eq:nlm-three-pieces).
- Lungi dall'ipotesi nulla le forme sono non centrali, con media $r + \lambda$ per $\chi^2(r, \lambda)$; la potenza di un test cresce con $\lambda$ (@def:nlm-noncentral-chi-squared, @prop:nlm-noncentral-mean).
- La statistica $F$ per $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ è $\frac{(\operatorname{RSS}_0 - \operatorname{RSS})/q}{\operatorname{RSS}/(n - p)}$. Ha legge $F(q, n - p, \lambda)$, coincide con il test del rapporto di verosimiglianza, e il test $t$ e l'analisi della varianza a una via ne sono casi particolari (@thm:nlm-f-test, @prop:nlm-f-lrt, @cor:nlm-t-test, @cor:nlm-anova-f).
- L'ellissoide di confidenza per $\boldsymbol{\beta}$ deriva dalla stessa legge $F$. Le sue ombre su tutte le direzioni danno gli intervalli di Scheffé, e sulla retta di regressione danno la fascia di Working-Hotelling (@prop:nlm-ellipsoid, @prop:nlm-scheffe-shadows, @prop:nlm-working-hotelling).
- Senza normalità gli stimatori conservano media e covarianze, e il test $F$ è corretto per campioni grandi quando i valori del cappello sono piccoli. Con varianze non uguali, lo stimatore a sandwich dà errori standard consistenti, ma è troppo piccolo per campioni piccoli (@prop:nlm-large-sample, @prop:nlm-sandwich, @pit:nlm-sandwich-small-n).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\hat{\sigma}^2$ | lo stimatore di massima verosimiglianza $\operatorname{RSS}/n$ della varianza degli errori | @sec:nlm-model |
| $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ | lo stimatore dei minimi quadrati generalizzati | @sec:nlm-gls |
| $s_V^2$ | lo stimatore non distorto di $\sigma^2$ ottenuto dai residui dei minimi quadrati generalizzati | @sec:nlm-gls |
| $\operatorname{RSS}_0$ | la somma dei quadrati dei residui del modello ridotto | @sec:nlm-f-test |
| $P_0$ | la matrice cappello del modello ridotto | @sec:nlm-f-test |
| $\hat V$ | lo stimatore a sandwich della covarianza dello stimatore dei minimi quadrati | @sec:nlm-robustness |
