---
title: "La trasformata di Fourier su $\\mathbb{R}^n$"
source: content/N8-fourier-analysis/05-fourier-transform/index.md
source_hash: "cd573d4e"
translator: agent
reviewed_by: ""
---

Che cosa succede a una serie di Fourier quando il periodo cresce senza limite? Restringi $e^{-|x|}$ a $[-\frac{L}{2}, \frac{L}{2}]$ e sviluppala in serie di periodo $L$. Il coefficiente $n$-esimo, moltiplicato per $L$, si trova alla frequenza $\frac{n}{L}$. Al crescere di $L$ le frequenze si addensano, e la @fig:ftr-opening mostra i coefficienti riscalati che si dispongono lungo una curva, $\frac{2}{1 + 4\pi^2 \xi^2}$. Quella curva è la trasformata di Fourier di $e^{-|x|}$.

::: figure fig:ftr-opening {fig=n8-ftr-opening width=0.95}
I numeri $L c_n$ della serie di periodo $L$ di $e^{-|x|}$ su $[-\frac{L}{2}, \frac{L}{2}]$, tracciati in $\xi = \frac{n}{L}$, con la curva $\frac{2}{1 + 4\pi^2 \xi^2}$. (a) $L = 4$: undici punti, con $L c_0 = 1.7293$. (b) $L = 16$: i punti sono quattro volte più fitti, con $L c_0 = 1.9993$, vicino al valore $2$ della curva.
:::

La serie diventa un integrale su tutte le frequenze, e i coefficienti diventano una funzione su $\mathbb{R}^n$. Questo capitolo costruisce la teoria per le funzioni integrabili e poi per lo spazio di Schwartz, dove la trasformata ha un'inversa della stessa forma. La gaussiana ha il ruolo che il nucleo di Fejér aveva sulla circonferenza.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare le trasformate dell'indicatrice di un intervallo, di $e^{-|x|}$, della gaussiana e della densità di Cauchy, e passare da una convenzione all'altra: quella di N5, quella di questo volume e quella della probabilità;
- dimostrare che la trasformata di una funzione integrabile è limitata, uniformemente continua e tende a $0$ all'infinito;
- usare le regole per traslazione, modulazione, dilatazione, applicazioni lineari, convoluzione e derivate, e leggere il decadimento di $\hat f$ dalla regolarità di $f$;
- dimostrare che $e^{-\pi |x|^2}$ è la propria trasformata in tre modi;
- dimostrare che la trasformata di Fourier manda lo spazio di Schwartz in sé in modo continuo;
- dimostrare la formula di moltiplicazione e la formula di inversione di Fourier, e dedurre che una funzione integrabile è determinata dalla sua trasformata;
- invertire la trasformata dell'indicatrice di un intervallo con l'integrale di Dirichlet, ed enunciare la trasformata di una palla.

## Prerequisiti

Dai Capitoli 1 e 2 servono i coefficienti di Fourier e il loro decadimento (@def:fser-fourier-coefficient, @prop:fser-decay), il lemma di Riemann-Lebesgue sulla circonferenza (@thm:fser-riemann-lebesgue) e i buoni nuclei (@def:fejr-good-kernel, @thm:fejr-good-kernel). Da N6 servono il teorema di Fubini (@thm:fub-fubini), la convoluzione in $L^1(\mathbb{R}^n)$ (@def:fub-convolution), gli insiemi densi in $L^p$ (@thm:lsp-dense), la derivazione sotto il segno di integrale (@thm:mct-parameter-derivative) e i cambi di variabili lineari (@thm:cvar-linear). Da N1, N2 e N6 servono gli integrali gaussiani (@thm:gaussian-integral, @prop:gaussian-integral-rn, @prop:cvar-gaussian). Da N5 servono il teorema di Cauchy e gli integrali di Fourier della @sec:res-fourier.
