---
title: Separazione delle variabili
source: content/N8-fourier-analysis/12-applications-to-differential-equations/07-fpde-n4-link.md
source_hash: "edc9b0c8"
translator: agent
reviewed_by: ""
---

## Lo stesso metodo su un intervallo {#sec:fpde-link-n4 link=N4}

Su $[0, 1]$ con $u = 0$ a entrambi gli estremi N4, *Equazioni differenziali*, cerca soluzioni $X(x) \, T(t)$ di $u_t = u_{xx}$. Sono $e^{-k^2 \pi^2 t} \sin k\pi x$ con $k = 1, 2, \dots$, e i dati si sviluppano in serie di seni (@eq:bvp-sine-coefficient):
$$ u(x, t) = \sum_{k \ge 1} b_k \, e^{-k^2 \pi^2 t} \sin k\pi x , \qquad f(x) = \sum_{k \ge 1} b_k \sin k\pi x . $$
Per le onde il fattore di $\sin k\pi x$ è $\cos k\pi t$. Per un operatore a coefficienti variabili i seni lasciano il posto alle sue autofunzioni (@thm:strm-expansion).

La retta ha la stessa struttura. La funzione $e^{2\pi i x \xi}$ è un'autofunzione di $\frac{d^2}{dx^2}$ con autovalore $-4\pi^2 \xi^2$, e il @thm:ftr-inversion scrive $f$ come un integrale di queste funzioni invece di una somma. Queste funzioni non appartengono a $L^2(\mathbb{R})$, quindi per la convergenza servono teoremi propri.

Se prolunghi $f$ a una funzione dispari di periodo $2$, la serie di seni è la sua serie di Fourier. N4 dimostra nella parte 3 del @thm:strm-expansion che converge uniformemente se $f$ è di classe $C^2$ su $[0, 1]$ e $f(0) = f(1) = 0$. Per altre $f$, vedi le Sezioni 2.3 (in un punto), 2.5 (per le medie) e 3.3 (in $L^2$), e la Sezione 2.9 per le serie di seni. La Sezione 4.5 risolve l'equazione del calore sulla circonferenza con il nucleo $H_t$, e la formula di somma di Poisson mette in relazione i due nuclei: $H_t(\theta) = 2\pi \sum_{k \in \mathbb{Z}} K_t(\theta + 2\pi k)$. Il calore su una circonferenza è il calore sulla retta che si avvolge su se stesso, ed è anche l'errore dell'@alg:fpde-heat.

N9 continua da qui con i domini, le sorgenti e i metodi dell'energia.

::: check chk:fpde-link-n4
1. Una corda su $[0, 1]$ con estremi fissi ha $u_{tt} = u_{xx}$. Dimostra che ogni soluzione della forma di una serie di seni ha periodo $2$ in $t$.
2. Quale moltiplicatore sulla retta corrisponde al fattore $e^{-k^2\pi^2 t}$? In quali frequenze $\xi$ si legge?
:::
