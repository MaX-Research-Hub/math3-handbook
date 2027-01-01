---
title: Riepilogo
source: content/C1-numerical-analysis/01-floating-point/summary.md
source_hash: "298b2a92"
translator: agent
reviewed_by: ""
---

- Un sistema in virgola mobile $F(\beta, p, e_{\min}, e_{\max})$ contiene numeri normali e subnormali (@def:flp-system). La doppia precisione IEEE ha $\beta = 2$ e $p = 53$ (@ex:flp-ieee). La distanza $\operatorname{ulp}(x)$ tra numeri vicini è circa $\varepsilon_{\mathrm{mach}} \lvert x \rvert$, e $u = \frac{1}{2} \beta^{1 - p}$ (@def:flp-ulp, @def:flp-unit-roundoff).
- Nell'intervallo dei numeri normali $\operatorname{fl}(x) = x(1 + \delta)$ con $\lvert \delta \rvert \le u$ (@thm:flp-rounding), e il modello standard richiede lo stesso per ogni operazione (@def:flp-standard-model). La differenza di due numeri entro un fattore 2 è esatta (@lem:flp-sterbenz).
- La somma ricorsiva, quella a coppie e quella compensata hanno errori $\gamma_{n - 1}$, $\gamma_{\lceil \log_2 n \rceil}$ e $2u + O(nu^2)$ volte $\sum \lvert x_i \rvert$ (@thm:flp-recursive-sum, @prop:flp-pairwise, @thm:flp-kahan).
- La sottrazione amplifica gli errori relativi precedenti di un fattore $(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$ (@eq:flp-cancel); una formula riscritta spesso la evita (@prop:flp-quadratic-stable).
- Il numero di condizionamento relativo $\kappa_f(x) = \lvert x f'(x)/f(x) \rvert$ misura il problema (@prop:flp-kappa-derivative), l'errore all'indietro misura il metodo (@def:flp-forward-backward), e l'errore in avanti è circa il loro prodotto (@thm:flp-forward-backward).
- Il metodo di Horner è stabile all'indietro con $\gamma_{2n}$ (@thm:flp-horner-backward), e un limite d'errore in esecuzione si ottiene insieme al valore (@alg:flp-horner-running).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{fl}(x)$ | il numero in virgola mobile più vicino a un numero reale $x$ | @sec:flp-rounding |
| $u$ | l'unità di arrotondamento, $\frac{1}{2} \beta^{1 - p}$; $2^{-53}$ in doppia precisione IEEE | @sec:flp-numbers |
| $\operatorname{ulp}(x)$ | l'unità nell'ultima cifra di $x$, la distanza tra i numeri vicini a $x$ | @sec:flp-numbers |
| $\gamma_{n}$ | la costante $nu/(1 - nu)$ che limita il prodotto di $n$ fattori di arrotondamento | @sec:flp-rounding |
| $\kappa_{f}(x)$ | il numero di condizionamento relativo di $f$ in $x$ | @sec:flp-conditioning |
