---
title: Interpolazione trigonometrica e trasformata rapida di Fourier
source: content/C1-numerical-analysis/05-trigonometric-fft/index.md
source_hash: "c7d1ca78"
translator: agent
reviewed_by: ""
---

I Capitoli 3 e 4 approssimavano funzioni su un intervallo mediante polinomi. Molte funzioni nelle scienze sono periodiche, come un'onda sonora o la temperatura nel corso di un anno. Per queste la base naturale non è $1, x, x^2, \dots$ ma le onde $e^{ikx}$, e i punti naturali sono equispaziati. La @fig:tgi-opening mostra la funzione periodica $e^{\sin 2x}$ e gli interpolanti che passano per 8 e per 16 suoi campioni.

::: figure fig:tgi-opening {fig=c1-tgi-opening width=0.95}
La funzione $f(x) = e^{\sin 2x}$ (in grigio) su $[0, 2\pi]$ e il suo interpolante trigonometrico (in colore) per $N$ campioni equispaziati (punti). (a) $N = 8$: l'errore massimo è $0.0785$. (b) $N = 16$: l'errore massimo è $0.00107$ e le due curve non si distinguono.
:::

Raddoppiando il numero di punti l'errore è diventato 73 volte più piccolo. Per i polinomi in punti equispaziati nel Capitolo 3 succedeva il contrario, ma qui sia la funzione sia la base sono periodiche.

I coefficienti dell'interpolante sono una trasformata discreta di Fourier dei campioni, quindi il costo del metodo è il costo di quella trasformata. La somma diretta richiede $N^2$ moltiplicazioni, mentre la trasformata rapida di Fourier, o FFT, richiede circa $\frac{N}{2} \log_2 N$ operazioni. Con essa, le convoluzioni, i prodotti tra polinomi lunghi e tra interi lunghi, le derivate di dati periodici e i coefficienti di Chebyshev del Capitolo 4 richiedono tutti $O(N \log N)$ operazioni.

I programmi si trovano in `examples/C1/fourier/`, e ogni figura è tracciata da un programma in `figs/C1/` che ne verifica i numeri.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare l'interpolante trigonometrico di $N$ campioni periodici, per $N$ pari e dispari, mediante una trasformata discreta di Fourier;
- spiegare l'aliasing con la formula dell'aliasing e stimare l'errore dell'interpolante di una funzione periodica analitica;
- ricavare la FFT in base 2, contarne le operazioni e scriverla in forma iterativa con la permutazione di inversione dei bit;
- calcolare convoluzioni circolari e lineari con la FFT e usarle per moltiplicare polinomi e interi lunghi;
- derivare dati periodici in modo spettrale e confrontare l'accuratezza con le differenze finite;
- calcolare coefficienti di Chebyshev con una sola FFT e stimare l'errore di arrotondamento della FFT.

## Prerequisiti

Da A2 servono la [[discrete-fourier-transform|trasformata discreta di Fourier]] (@def:cip-dft), l'ortonormalità della base di Fourier (@prop:cip-dft-unitary) e i coefficienti di Fourier di una funzione periodica (@eq:cip-fourier-coefficient). Da N1 servono la [[trapezoidal-rule|regola dei trapezi]] e il suo errore (@thm:trapezoidal-error) e la [[geometric-series|serie geometrica]]. Il Capitolo 1 dà l'[[unit-roundoff|unità di arrotondamento]] $u$ (@def:flp-unit-roundoff) e l'errore di somma (@thm:flp-recursive-sum). Il Capitolo 4 dà i polinomi di Chebyshev (@def:bap-chebyshev-t) e i coefficienti dell'interpolante di Chebyshev (@eq:bap-coeff-sum). Un passaggio della @sec:tgi-aliasing usa il teorema di Cauchy dell'analisi complessa.
