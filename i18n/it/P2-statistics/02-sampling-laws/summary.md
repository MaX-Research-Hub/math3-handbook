---
title: Riepilogo
source: content/P2-statistics/02-sampling-laws/summary.md
source_hash: "d01ea9f2"
translator: agent
reviewed_by: ""
---

- Una statistica è una funzione del campione priva di parametri sconosciuti; la sua legge è la sua distribuzione campionaria (@def:sdist-statistic, @def:sdist-sampling-distribution). Per un campione i.i.d. qualsiasi, $\mathbb{E}[\overline{X}_n] = \mu$, $\operatorname{Var}(\overline{X}_n) = \frac{\sigma^2}{n}$ e $\mathbb{E}[S_n^2] = \sigma^2$ (@prop:sdist-mean-of-mean, @prop:sdist-unbiased-s2).
- Un vettore normale è $\boldsymbol\mu + A\mathbf{Z}$; la sua legge $\mathcal{N}_p(\boldsymbol\mu, \Sigma)$ dipende solo da $\boldsymbol\mu$ e $\Sigma = AA^{\mathsf T}$ (@def:sdist-mvn). Le immagini affini di vettori normali sono normali, e i blocchi non correlati sono indipendenti (@thm:sdist-mvn-affine, @thm:sdist-mvn-independence).
- Le applicazioni ortogonali conservano la legge normale standard, quindi le proiezioni su sottospazi ortogonali sono indipendenti (@prop:sdist-orthogonal-invariance, @cor:sdist-independent-projections).
- $\chi^2(k)$ è la legge di $\lVert \mathbf{Z} \rVert^2$ in $\mathbb{R}^k$, con valore atteso $k$ e varianza $2k$, e $\mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(r)$ per una proiezione $P$ di rango $r$ (@prop:sdist-chi-squared-mgf, @thm:sdist-projection-chi-squared). La sua funzione di ripartizione è $P(\frac k2, \frac x2)$ (@alg:sdist-incomplete-gamma).
- Per un campione normale, $\overline{X}_n$ e $S_n^2$ sono indipendenti, $\overline{X}_n \sim \mathcal{N}(\mu, \frac{\sigma^2}{n})$ e $\frac{(n - 1)S_n^2}{\sigma^2} \sim \chi^2(n - 1)$ (@thm:sdist-normal-sample).
- $\frac{Z}{\sqrt{V/k}} \sim t(k)$, e la media studentizzata di un campione normale ha legge $t(n - 1)$ (@def:sdist-t, @cor:sdist-t-normal-sample). $\frac{U/m}{V/n} \sim F(m, n)$, e $T^2 \sim F(1, k)$ (@def:sdist-f, @prop:sdist-t-squared-f). Le loro funzioni di ripartizione sono valori di $I_x(a, b)$ (@alg:sdist-incomplete-beta), e i loro quantili si ottengono dall'@alg:sdist-quantile.
- Il teorema di Slutsky rende la media studentizzata di un campione qualsiasi con varianza finita approssimativamente normale (@thm:sdist-slutsky, @cor:sdist-studentized-mean). Se $\sqrt n(Y_n - \theta) \xrightarrow{d} \mathcal{N}(0, \tau^2)$, il metodo delta dà $\sqrt n(g(Y_n) - g(\theta)) \xrightarrow{d} \mathcal{N}(0, g'(\theta)^2\tau^2)$ (@prop:sdist-delta-method).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{N}_p(\boldsymbol\mu, \Sigma)$ | la legge normale su $\mathbb{R}^p$ | @sec:sdist-mvn |
| $\Sigma$ | la matrice di covarianza di un vettore aleatorio | @sec:sdist-mvn |
| $H$ | la matrice di Helmert | @sec:sdist-orthogonal |
| $z_\alpha$ | il quantile superiore di ordine $\alpha$ di $\mathcal{N}(0, 1)$ | @sec:sdist-chi-squared |
| $\chi^2_{k,\alpha}$ | il quantile superiore di ordine $\alpha$ di $\chi^2(k)$ | @sec:sdist-chi-squared |
| $P(a, x)$, $Q(a, x)$ | le funzioni gamma incomplete regolarizzate | @sec:sdist-chi-squared |
| $t(k)$ | la legge $t$ con $k$ gradi di libertà | @sec:sdist-t |
| $t_{k,\alpha}$ | il quantile superiore di ordine $\alpha$ di $t(k)$ | @sec:sdist-t |
| $F(m, n)$ | la legge $F$ con $m$ e $n$ gradi di libertà | @sec:sdist-f |
| $F_{m,n,\alpha}$ | il quantile superiore di ordine $\alpha$ di $F(m, n)$ | @sec:sdist-f |
| $I_x(a, b)$ | la funzione beta incompleta regolarizzata | @sec:sdist-f |
