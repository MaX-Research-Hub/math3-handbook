---
title: "Serie di Fourier di funzioni periodiche"
source: content/N8-fourier-analysis/01-fourier-series/index.md
source_hash: "4af799db"
translator: agent
reviewed_by: ""
---

Una funzione con un salto può essere una somma di seni? L'onda quadra vale $-1$ su $(-\pi, 0)$ e $1$ su $(0, \pi)$, e si ripete con periodo $2\pi$. Ogni seno è regolare, eppure le somme
$$ S_N(\theta) = \frac{4}{\pi} \Big( \sin \theta + \frac{\sin 3\theta}{3} + \dots + \frac{\sin N\theta}{N} \Big) \qquad (N \text{ dispari}) $$
si avvicinano ai gradini al crescere di $N$, come mostra la @fig:fser-opening.

::: figure fig:fser-opening {fig=n8-fser-opening width=0.95}
A sinistra: l'onda quadra su $[-\pi, \pi]$ (nera) e le somme parziali $S_1$, $S_3$ e $S_5$ della sua serie di Fourier. Ogni somma vale $0$ nel salto $\theta = 0$. A destra: il dente di sega $\theta$ su $(-\pi, \pi)$ e la somma parziale $S_5$ della sua serie, che torna a $0$ in $\pm \pi$.
:::

## Obiettivi

Dopo questo capitolo potrai:

- calcolare i coefficienti di Fourier dell'onda quadra, dell'onda triangolare, del dente di sega e del nucleo di Poisson, e usare le regole per traslazione, modulazione, coniugazione e riflessione;
- leggere la regolarità di una funzione dal decadimento dei suoi coefficienti e limitare i coefficienti di una funzione a variazione limitata;
- dimostrare il lemma di Riemann-Lebesgue per densità e usarlo per dimostrare che i coefficienti di una funzione integrabile tendono a $0$;
- convolare funzioni sulla circonferenza e usare la regola del prodotto per i coefficienti di una convoluzione;
- dimostrare che i coefficienti determinano una funzione integrabile e che coefficienti sommabili danno una serie uniformemente convergente;
- sommare serie come $\sum 1/k^2$ su $k$ dispari e $\sum \cos(k x)/k^2$ a partire dalle serie di funzioni semplici.

## Prerequisiti

Da A1 ti servono i coefficienti di Fourier di una funzione rispetto a un sistema ortonormale, e da A2 la trasformata discreta di Fourier (@alg:cip-dft). Da N1 ti servono l'integrazione per parti (@thm:integration-by-parts) e il criterio di Weierstrass (@thm:weierstrass-m-test). Da N3 ti servono la convergenza uniforme (@thm:nsp-uniform-limit), la forma trigonometrica del teorema di Weierstrass (@cor:sw-trigonometric) e le funzioni a variazione limitata (@def:bv-bounded-variation, @thm:bv-jordan). Da N6 ti servono gli spazi $L^p$ e la densità delle funzioni a gradini (@thm:lsp-dense), la continuità della traslazione (@prop:lsp-translation), la convoluzione su $\mathbb{R}^n$ (@def:fub-convolution) e il teorema di Tonelli (@thm:fub-tonelli). Da N7 servono la disuguaglianza di Bessel e l'identità di Parseval (@prop:hilb-bessel, @thm:hilb-parseval) e la completezza del sistema trigonometrico (@thm:hilb-trig-complete).

In questo volume, una funzione sulla circonferenza è una funzione di $\theta$ con periodo $2\pi$, e i coefficienti portano il fattore $\frac{1}{2\pi}$:
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta . $$
Il Capitolo 5 usa l'altra normalizzazione comune su $\mathbb{R}^n$, $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$, e la mette in relazione con questa.
