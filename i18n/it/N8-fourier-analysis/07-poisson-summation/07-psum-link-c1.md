---
title: Interpolazione e trasformata discreta
source: content/N8-fourier-analysis/07-poisson-summation/07-psum-link-c1.md
source_hash: "6eaec33a"
translator: agent
reviewed_by: ""
---

Questa sezione confronta il capitolo con l'interpolazione trigonometrica di C1, *Analisi numerica*.

## La stessa formula sui gruppi finiti {#sec:psum-c1-link link=C1}

Campionare una funzione di periodo $2\pi$ in $N$ punti equidistanti produce $N$ numeri, e la trasformata discreta di Fourier di A2 (@def:cip-dft), divisa per $\sqrt N$, li trasforma in $N$ coefficienti $\tilde c_k$. Con questi coefficienti C1 costruisce l'interpolante trigonometrico $p$, una somma di onde con frequenza fino a circa $\frac N2$ (@def:tgi-interpolant). Passa per tutti i campioni (@thm:tgi-interpolant). Quindi $p$ è per una funzione periodica quello che la serie $Sf$ della Sezione 7.6 è per una funzione sulla retta.

Se $f(x) = \sum_k c_k e^{ikx}$ con $\sum_k |c_k| < \infty$, allora il @thm:tgi-aliasing dice
$$ \tilde c_k = \sum_{m \in \mathbb{Z}} c_{k + mN}, \qquad \lVert f - p \rVert_\infty \le 2 \sum_{|k| \ge N/2} |c_k| . $$
Queste sono l'@eq:psum-folding e l'@eq:psum-aliasing-bound con somme al posto di integrali: i campioni ripiegano le frequenze modulo $N$, e l'errore è al più il doppio della parte esterna alla banda.

Una sola formula copre entrambi i casi: una somma su un sottogruppo è uguale a una somma sulle onde che lì sono costanti. Su $\mathbb{R}$ il sottogruppo è $\mathbb{Z}$, e le onde $e^{2\pi i \xi x}$ che valgono $1$ su $\mathbb{Z}$ sono quelle con $\xi \in \mathbb{Z}$. Per C1 il gruppo è la circonferenza, il sottogruppo è l'insieme dei $N$ punti di campionamento, e le onde sono $e^{imNx}$. Il caso $k = 0$ qui sopra dice che $\frac1N \sum_{j=0}^{N-1} f(\frac{2\pi j}{N}) = \sum_m c_{mN}$. Su un gruppo finito la formula non richiede analisi. Sia $M = ND$, sia $a$ una funzione su $\mathbb{Z}/M$, e sia $\hat a(k) = \sum_{x} a(x) e^{-2\pi i k x/M}$. I multipli di $D$ formano un sottogruppo con $N$ elementi, e
$$ \sum_{j=0}^{N-1} a(jD) = \frac1D \sum_{l=0}^{D-1} \hat a(lN) . $$ {#eq:psum-finite}
Infatti a destra il coefficiente di $a(x)$ è $\frac1D \sum_l e^{-2\pi i l x/D}$, che vale $1$ quando $D$ divide $x$ e $0$ altrimenti. Il Capitolo 9 tratta la trasformata di Fourier su gruppi abeliani finiti in generale.

Fatto con la definizione, il calcolo della trasformata discreta di $N$ campioni costa $N^2$ moltiplicazioni, che sono $1048576$ per $N = 1024$. La trasformata rapida di Fourier ne richiede $\frac N2 \log_2 N = 5120$ (@thm:tgi-fft-count). La Sezione 9.6 conta di nuovo le operazioni, dal punto di vista dei gruppi.

::: check chk:psum-link-c1
1. Prendi $N = 4$ nella formula dell'aliasing e $f(x) = \cos 5x$. Quali $\tilde c_k$ non sono $0$, e quale onda è $p$?
2. Controlla l'@eq:psum-finite per $M = 4$, $N = D = 2$ e $a = (1, 2, 3, 4)$.
:::
