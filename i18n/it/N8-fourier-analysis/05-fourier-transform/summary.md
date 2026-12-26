---
title: Riepilogo
source: content/N8-fourier-analysis/05-fourier-transform/summary.md
source_hash: "441f6b12"
translator: agent
reviewed_by: ""
---

- La trasformata di Fourier $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$ di $f \in L^1(\mathbb{R}^n)$ (@def:ftr-fourier-transform) è il limite dei coefficienti di Fourier di $f$ per periodi sempre più lunghi. Il rettangolo, $e^{-|x|}$, la gaussiana e la densità di Cauchy hanno rispettivamente come trasformate $\frac{\sin \pi\xi}{\pi\xi}$, $\frac{2}{1 + 4\pi^2\xi^2}$, $e^{-\pi\xi^2}$ e $e^{-2\pi|\xi|}$ (@ex:ftr-four).
- La trasformata è limitata da $\lVert f \rVert_1$, uniformemente continua e tende a $0$ all'infinito (@thm:ftr-riemann-lebesgue). Trasforma le traslazioni in modulazioni e una dilatazione per $\delta$ in una per $\frac1\delta$ (@prop:ftr-rules), e manda funzioni radiali in funzioni radiali (@prop:ftr-radial).
- La trasformata trasforma la convoluzione in un prodotto (@thm:ftr-convolution), le derivate in moltiplicazioni per $2\pi i \xi_j$ e la moltiplicazione per $x_j$ in derivate (@prop:ftr-derivative). La regolarità di $f$ diventa decadimento di $\hat f$.
- La gaussiana $e^{-\pi|x|^2}$ è la propria trasformata, e $e^{-\pi\delta|x|^2}$ ha come trasformata $\delta^{-n/2} e^{-\pi|\xi|^2/\delta}$ (@thm:ftr-gaussian).
- Lo spazio di Schwartz $\mathcal{S}(\mathbb{R}^n)$ delle funzioni a rapido decadimento (@def:ftr-schwartz) è mandato in sé dalla trasformata, in modo continuo, (@thm:ftr-schwartz-invariant) ed è denso in $L^1$ (@prop:ftr-schwartz-dense).
- La formula di moltiplicazione $\int \hat f g = \int f \hat g$ (@thm:ftr-multiplication) e i nuclei gaussiani danno la formula di inversione di Fourier $f(x) = \int \hat f(\xi) e^{2\pi i x\cdot\xi} \, d\xi$ su $\mathcal{S}(\mathbb{R}^n)$, e quasi ovunque quando $f, \hat f \in L^1$ (@def:ftr-inverse, @thm:ftr-inversion). Quindi $\hat f$ determina $f$ (@cor:ftr-injective).
- L'inversione trasforma la riga di $e^{-|x|}$ in quella di Cauchy, ricostruisce il rettangolo in ogni punto come integrale improprio (@prop:ftr-dirichlet-integral) e dà $\int (\frac{\sin \pi\xi}{\pi\xi})^2 \, d\xi = 1$ (@eq:ftr-sinc-square). In $\mathbb{R}^n$, $e^{-|x|}$ ha la trasformata dell'@eq:ftr-exp-rn e la palla quella dell'@eq:ftr-ball, con una funzione di Bessel.
- La formula dei trapezi calcola trasformate e trasformate inverse (@alg:ftr-quadrature, @alg:ftr-inverse, @alg:ftr-table); per $e^{-|x|}$ con passo $h$ il suo errore è vicino a $\frac{h^2}{6}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\hat f(\xi)$ | la trasformata di Fourier di $f$ in $L^1(\mathbb{R}^n)$, l'integrale di $f(x) e^{-2\pi i x \cdot \xi} \, dx$ | @sec:ftr-examples |
| $\mathcal{S}(\mathbb{R}^n)$ | lo spazio di Schwartz delle funzioni lisce a rapido decadimento su $\mathbb{R}^n$ | @sec:ftr-schwartz |
| $\check{f}$ | la trasformata inversa di Fourier di $f$, l'integrale di $f(\xi) e^{2\pi i x \cdot \xi} \, d\xi$ | @sec:ftr-inversion |
