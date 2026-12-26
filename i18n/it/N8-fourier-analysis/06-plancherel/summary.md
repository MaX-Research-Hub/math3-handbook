---
title: Riepilogo
source: content/N8-fourier-analysis/06-plancherel/summary.md
source_hash: "52f7745c"
translator: agent
reviewed_by: ""
---

- La trasformata conserva la norma $L^2$ su $\mathcal{S}(\mathbb{R}^n)$ (@thm:plch-schwartz), e il rettangolo e $\frac{\sin \pi \xi}{\pi \xi}$ hanno la stessa energia.
- La trasformata si estende da $\mathcal{S}(\mathbb{R}^n)$ a un operatore unitario di $L^2(\mathbb{R}^n)$, la trasformata di Fourier-Plancherel (@def:plch-transform-l2). Coincide con l'integrale su $L^1 \cap L^2$ ed è il limite in $L^2$ delle trasformate dei troncamenti (@thm:plch-plancherel, @prop:plch-limit).
- Le funzioni di Hermite $h_n$ soddisfano $\hat h_n = (-i)^n h_n$ (@prop:plch-hermite-transform), e le loro forme normalizzate costituiscono un sistema ortonormale completo di $L^2(\mathbb{R})$ (@thm:plch-hermite-basis). La trasformata ha autovalori $1, -i, -1, i$, e $\mathcal{F}^4 = I$ (@cor:plch-eigenvalues).
- La trasformata di un prodotto di due funzioni di $L^2$ è la convoluzione delle loro trasformate (@prop:plch-product), e l'autocorrelazione è la trasformata inversa dello spettro di energia $|\hat f|^2$ (@prop:plch-autocorrelation). Questo dà $\int (\frac{\sin x}{x})^4 \, dx = \frac{2\pi}{3}$.
- La trasformata di Hilbert è il moltiplicatore $-i \operatorname{sgn}(\xi)$. È unitaria con $H^2 = -I$ (@thm:plch-hilbert-unitary), ed è il valore principale della convoluzione con $\frac{1}{\pi x}$ (@prop:plch-principal-value).
- Per $1 \le p \le 2$ la trasformata manda $L^p$ in $L^{p'}$ con norma al più $1$ (@thm:plch-hausdorff-young). Dilatazioni e chirp mostrano che nessun'altra coppia di esponenti va bene.
- Gli algoritmi calcolano le funzioni di Hermite con una ricorrenza stabile (@alg:plch-hermite), confrontano le norme di una funzione e della sua trasformata (@alg:plch-check), e calcolano la trasformata di Hilbert con la trasformata rapida di Fourier (@alg:plch-hilbert).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{F}$ | la trasformata di Fourier-Plancherel su $L^2(\mathbb{R}^n)$ | @sec:plch-extension |
| $H_n$ | il polinomio di Hermite di grado $n$ | @sec:plch-hermite |
| $h_n$ | la funzione di Hermite di grado $n$ | @sec:plch-hermite |
| $e_n$ | la funzione di Hermite normalizzata | @sec:plch-hermite |
| $A_f$ | l'autocorrelazione di $f$ | @sec:plch-convolution |
| $H$ | la trasformata di Hilbert | @sec:plch-hilbert |
| $p'$ | l'esponente coniugato $p/(p - 1)$ | @sec:plch-lp |
