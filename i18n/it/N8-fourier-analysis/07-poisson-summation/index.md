---
title: La formula di somma di Poisson e le funzioni theta
source: content/N8-fourier-analysis/07-poisson-summation/index.md
source_hash: "b9b60b7b"
translator: agent
reviewed_by: ""
---

Quanto vale $\sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2}$? I termini decrescono lentamente. La somma su $|n| \le 1000$ è $3.1513491$, e quello che resta fuori è ancora circa $0.002$. Ora prendi un'altra somma, $\sum_{k \in \mathbb{Z}} \pi e^{-2\pi |k|}$. I suoi termini con $|k| \le 1$ danno $3.1533261$, e quelli con $|k| \le 3$ danno $3.1533481$, con un errore inferiore a $10^{-10}$. Le due serie, disegnate nella @fig:psum-opening, hanno la stessa somma.

::: figure fig:psum-opening {fig=n8-psum-opening width=0.95}
Due serie con somma $\pi \coth \pi = 3.1533481$. (a) I termini $\frac{1}{1 + n^2}$ per $|n| \le 10$, che decrescono come $\frac{1}{n^2}$. (b) I termini $\pi e^{-2\pi |k|}$ per $|k| \le 3$: quello centrale è $\pi$, i due successivi sono ciascuno $0.00587$, e gli altri non si vedono.
:::

I termini a destra sono i valori nei punti interi della trasformata di Fourier di $\frac{1}{1 + x^2}$. Per ogni funzione che decade bene, insieme alla sua trasformata, la somma della funzione sugli interi è uguale alla somma della trasformata sugli interi. La dimostrazione unisce le due metà di questo libro. Avvolge una funzione della retta attorno alla circonferenza e sviluppa il risultato in una serie di Fourier.

La formula dà il nucleo del calore sulla circonferenza come somma di gaussiane e dimostra la legge di trasformazione della funzione theta. Da questa legge seguono l'equazione funzionale della funzione zeta e il valore di una somma di Gauss. La formula spiega anche perché un suono può essere memorizzato come un elenco di numeri.

## Obiettivi

Dopo questo capitolo potrai:

- avvolgere una funzione integrabile attorno alla circonferenza e determinare i coefficienti di Fourier del risultato a partire dalla trasformata di Fourier;
- enunciare e dimostrare la formula di somma di Poisson su $\mathbb{R}$ e per un reticolo in $\mathbb{R}^n$, e dare una funzione per cui non vale;
- calcolare una somma a convergenza lenta a partire da una a convergenza rapida, e spiegare perché la formula dei trapezi è così accurata per una gaussiana;
- dimostrare la legge di trasformazione della funzione theta e calcolare $\vartheta(t)$ con la massima precisione usando al più sette termini per ogni $t > 0$;
- valutare la somma di Gauss quadratica modulo un intero positivo qualsiasi;
- dimostrare il teorema del campionamento, determinare la frequenza di Nyquist di un segnale e maggiorare l'errore di una somma troncata e di una frequenza troppo bassa.

## Prerequisiti

Dal Capitolo 1 ti servono i coefficienti di Fourier (@def:fser-fourier-coefficient), l'unicità (@thm:fser-uniqueness) e il teorema sui coefficienti sommabili (@thm:fser-absolute-convergence). Dai Capitoli 3 e 4 servono l'identità di Parseval (@thm:ltwo-parseval-fejer) e il nucleo del calore (@def:fwrk-heat-kernel). Dal Capitolo 5 ti servono le trasformate dell'@ex:ftr-four, le regole della @prop:ftr-rules, la gaussiana (@thm:ftr-gaussian), lo spazio di Schwartz (@def:ftr-schwartz) e l'inversione (@thm:ftr-inversion). La Sezione 7.6 usa anche la trasformata su $L^2(\mathbb{R})$ (@def:plch-transform-l2, @thm:plch-plancherel). Da N5 servono il teorema d'identità (@thm:cif-identity) e la funzione theta (@def:gz-theta).
