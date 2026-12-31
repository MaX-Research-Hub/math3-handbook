---
title: Riepilogo
source: content/P2-statistics/10-least-squares-regression/summary.md
source_hash: "1e3911d7"
translator: agent
reviewed_by: ""
---

- La retta dei minimi quadrati minimizza la somma dei quadrati degli errori verticali. La sua pendenza è $\frac{S_{xy}}{S_{xx}} = r\frac{s_y}{s_x}$, quindi la $y$ prevista si muove di meno deviazioni standard rispetto a $x$: è l'effetto di regressione (@eq:ols-line, @pit:ols-regression-fallacy).
- Il modello di regressione lineare è $\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$ con una matrice del disegno nota di rango $p$ e errori non correlati di varianza $\sigma^2$ (@def:ols-linear-model, @def:ols-design-matrix).
- Lo stimatore dei minimi quadrati è $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y}$ e i valori previsti $H\mathbf{Y}$ sono la proiezione ortogonale dei dati sullo spazio delle colonne (@thm:ols-estimator-formula, @prop:ols-hat-properties).
- $\hat{\boldsymbol{\beta}}$ è non distorto con covarianza $\sigma^2(X^{\mathsf T}X)^{-1}$ e $s^2 = \frac{\operatorname{RSS}}{n - p}$ è non distorto per $\sigma^2$ (@thm:ols-moments, @prop:ols-rss-expectation).
- Con errori normali, $\frac{\hat\beta_j - \beta_j}{\operatorname{se}_j}$ ha legge $t(n - p)$. Questo dà intervalli per i coefficienti, per la risposta media e per una nuova risposta (@thm:ols-normal-inference, @prop:ols-mean-response, @prop:ols-prediction-interval). Gli intervalli presuppongono il modello (@pit:ols-extrapolation).
- Il valore di leva $h_{ii}$ appartiene a $[0, 1]$ e misura quanto la riga $i$ è lontana dalle altre. La distanza di Cook lo combina con il residuo ed è uguale allo spostamento dell'adattamento quando si elimina il punto (@def:ols-hat-value, @def:ols-cooks-distance, @lem:ols-delete-one).
- Colonne quasi dipendenti gonfiano le varianze di un fattore $\operatorname{VIF}_j = \frac{1}{1 - R_j^2}$ (@prop:ols-vif). La regressione ridge riduce la stima, aggiunge distorsione e, per un $\lambda$ opportuno, ha un errore quadratico medio minore dei minimi quadrati (@def:ols-ridge, @thm:ols-ridge-mse).
- L'errore di addestramento cala sempre quando si aggiungono colonne. La validazione incrociata leave-one-out stima l'errore di previsione, al costo di un adattamento, con la scorciatoia $\frac1n\sum_i\big(\frac{e_i}{1 - h_{ii}}\big)^2$ (@def:ols-loocv, @thm:ols-loocv-shortcut).
- Calcola l'adattamento con la QR di Householder, non con le equazioni normali, poiché $\kappa(X^{\mathsf T}X) = \kappa(X)^2$ (@alg:ols-qr, @ex:ols-ill-conditioned).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S_{xx}$ | la somma dei quadrati degli scarti dei valori di $x$ dalla loro media | @sec:ols-line |
| $\hat{\boldsymbol{\beta}}$ | lo stimatore dei minimi quadrati del vettore dei coefficienti di un modello di regressione lineare | @sec:ols-estimator |
| $H$ | la matrice cappello $X(X^{\mathsf T} X)^{-1}X^{\mathsf T}$ | @sec:ols-estimator |
| $\operatorname{RSS}$ | la somma dei quadrati dei residui | @sec:ols-estimator |
| $s^2$ | la varianza residua $\operatorname{RSS}/(n - p)$, uno stimatore non distorto della varianza degli errori | @sec:ols-moments |
| $h_{ii}$ | il valore di leva dell'osservazione $i$, l'elemento diagonale $(i, i)$ della matrice cappello | @sec:ols-diagnostics |
| $r_i$ | il residuo standardizzato dell'osservazione $i$ | @sec:ols-diagnostics |
| $\hat{\boldsymbol{\beta}}_{(i)}$ | la stima dei minimi quadrati dai dati senza l'osservazione $i$ | @sec:ols-diagnostics |
| $D_i$ | la distanza di Cook dell'osservazione $i$ | @sec:ols-diagnostics |
| $\operatorname{TSS}$ | la somma totale dei quadrati, la somma dei quadrati degli scarti delle risposte dalla loro media | @sec:ols-diagnostics |
| $R^2$ | il coefficiente di determinazione $1 - \operatorname{RSS}/\operatorname{TSS}$ | @sec:ols-diagnostics |
| $\operatorname{VIF}_j$ | il fattore di inflazione della varianza del regressore $j$ | @sec:ols-ridge |
| $\hat{\boldsymbol{\beta}}_\lambda$ | lo stimatore di regressione ridge con la penalizzazione $\lambda$ | @sec:ols-ridge |
| $\bar R^2$ | l'$R$ quadro aggiustato, $1 - \frac{\operatorname{RSS}/(n - p)}{\operatorname{TSS}/(n - 1)}$ | @sec:ols-model-choice |
| $\operatorname{CV}$ | l'errore di validazione incrociata leave-one-out di un modello | @sec:ols-model-choice |
