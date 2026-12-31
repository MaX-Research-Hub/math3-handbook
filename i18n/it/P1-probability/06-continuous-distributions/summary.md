---
title: Riepilogo
source: content/P1-probability/06-continuous-distributions/summary.md
source_hash: "55fdd991"
translator: agent
reviewed_by: ""
---

- $\operatorname{Unif}(a, b)$ ha densità $1/(b - a)$ su $[a, b]$, media $(a + b)/2$ e varianza $(b - a)^2/12$ (@def:uniform-law, @prop:cl-uniform-facts).
- $\operatorname{Exp}(\lambda)$ ha coda $e^{-\lambda t}$, media $1/\lambda$ e varianza $1/\lambda^2$ (@def:exponential-law, @prop:cl-exponential-moments). È il limite di leggi geometriche riscalate (@prop:exponential-geometric-limit) ed è l'unica legge su $[0, \infty)$ senza memoria (@thm:exponential-memoryless, @exr:cl-memoryless-characterization).
- $\mathcal{N}(\mu, \sigma^2)$ ha media $\mu$ e varianza $\sigma^2$, e l'immagine affine di una variabile normale è normale (@def:normal-law, @thm:normal-density-integrates, @thm:normal-affine). Perciò ogni probabilità normale è un valore di $\Phi$ (@eq:cl-normal-standardize). La regola di Simpson calcola $\Phi$.
- $\operatorname{Gamma}(\alpha, \lambda)$ ha media $\alpha/\lambda$ e varianza $\alpha/\lambda^2$. Per $\alpha = r$ intero è la legge dell'attesa dell'$r$-esimo evento (@def:gamma-law, @thm:gamma-mean-variance). $\operatorname{Beta}(\alpha, \beta)$ ha valori in $[0, 1]$ e ha media $\alpha/(\alpha + \beta)$ (@def:beta-law, @prop:cl-beta-moments).
- Il quadrato di una variabile normale standard è $\chi^2(1)$, e $\chi^2(k) = \operatorname{Gamma}(\frac k2, \frac12)$ (@def:cl-chi-squared). La legge di Cauchy è la legge di $x_0 + \gamma \tan\Theta$ per un angolo uniforme $\Theta$, e non ha media (@prop:cl-cauchy-tangent).
- Per campionare una legge con funzione di ripartizione $F$, applica $F^{-1}$ a un numero uniforme (@thm:quantile-transform, @sec:cl-sampling).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Unif}(a, b)$ | la distribuzione uniforme | @sec:cl-uniform |
| $\operatorname{Exp}(\lambda)$ | la distribuzione esponenziale | @sec:cl-exponential |
| $\mathcal{N}(\mu, \sigma^2)$ | la distribuzione normale | @sec:cl-normal |
| $\varphi(x)$ | la densità normale standard | @sec:cl-normal |
| $\Phi(x)$ | la funzione di ripartizione normale standard | @sec:cl-normal |
| $\operatorname{Gamma}(\alpha, \lambda)$ | la distribuzione gamma | @sec:cl-gamma-beta |
| $\mathrm{B}(\alpha, \beta)$ | la funzione beta | @sec:cl-gamma-beta |
| $\operatorname{Beta}(\alpha, \beta)$ | la distribuzione beta | @sec:cl-gamma-beta |
| $\chi^2(k)$ | la distribuzione chi-quadrato | @sec:cl-normal-functions |
| $\operatorname{Cauchy}(x_0, \gamma)$ | la distribuzione di Cauchy | @sec:cl-normal-functions |
