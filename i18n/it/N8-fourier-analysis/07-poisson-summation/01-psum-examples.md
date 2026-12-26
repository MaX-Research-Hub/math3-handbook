---
title: Una somma con un integrale
source: content/N8-fourier-analysis/07-poisson-summation/01-psum-examples.md
source_hash: "83e12c01"
translator: agent
reviewed_by: ""
---

Comincia da una funzione la cui trasformata è nota. Per l'@ex:ftr-four, la densità di Cauchy $\frac{1}{\pi(1 + x^2)}$ ha trasformata $e^{-2\pi|\xi|}$. Quindi $f(x) = \frac{1}{1 + x^2}$ ha trasformata $\hat f(\xi) = \pi e^{-2\pi|\xi|}$. Confronta le somme di $f$ e di $\hat f$ sugli interi.

| $N$ | $\sum_{\lvert n \rvert \le N} f(n)$ | $K$ | $\sum_{\lvert k \rvert \le K} \hat f(k)$ |
| --- | --- | --- | --- |
| 10 | 2.9635856 | 0 | 3.1415927 |
| 100 | 3.1334484 | 1 | 3.1533261 |
| 1000 | 3.1513491 | 2 | 3.1533481 |

La colonna di sinistra cresce lentamente, con un errore vicino a $\frac2N$. La colonna di destra è una serie geometrica, la cui somma è
$$ \pi \Big( 1 + 2 \sum_{k=1}^{\infty} e^{-2\pi k} \Big) = \pi \, \frac{1 + e^{-2\pi}}{1 - e^{-2\pi}} = \pi \coth \pi = 3.1533481 . $$
La Sezione 7.3 dimostra che la colonna di destra tende allo stesso numero.

Il secondo esempio è la gaussiana $f(x) = e^{-x^2}$. Si tratta di $e^{-\pi \delta x^2}$ con $\delta = \frac1\pi$, quindi il @thm:ftr-gaussian dà $\hat f(\xi) = \sqrt\pi \, e^{-\pi^2 \xi^2}$. Le due somme sono
$$ \sum_{n \in \mathbb{Z}} e^{-n^2} = 1.7726372, \qquad \sqrt\pi \sum_{k \in \mathbb{Z}} e^{-\pi^2 k^2} = \sqrt\pi \, \big( 1 + 2 e^{-\pi^2} + \cdots \big) = 1.7726372 . $$
Il termine $k = 0$ a destra è $\sqrt\pi = 1.7724539$. Da solo dà già il valore con un errore di circa una parte su $9000$, poiché i due termini $k = \pm 1$ aggiungono, in proporzione, $2 e^{-\pi^2} = 0.000103$ e gli altri aggiungono meno di $10^{-16}$.

## Perché le due somme potrebbero coincidere

Il termine $k = 0$ a destra è $\hat f(0) = \int_{-\infty}^{\infty} f(x) \, dx$. A sinistra, $\sum_n f(n)$ è la somma delle aree di rettangoli di larghezza $1$ e altezze $f(n)$, una somma di Riemann con passo $1$ per lo stesso integrale. Quindi i termini con $k \ne 0$ costituiscono l'errore della somma di Riemann.

Un termine con $k \ne 0$ è $\hat f(k) = \int f(x) e^{-2\pi i k x} \, dx$, la parte di $f$ che oscilla con un numero intero di periodi tra due interi. I punti $n \in \mathbb{Z}$ non possono vedere questa oscillazione, poiché $e^{-2\pi i k n} = 1$ per ogni $n$. Per loro l'onda di frequenza $k$ è uguale alla costante $1$.

La Sezione 7.2 costruisce a partire da $f$ la funzione $\sum_n f(x + n)$ di periodo $1$, e la Sezione 7.3 valuta la sua serie di Fourier in $x = 0$. Le Sezioni 7.4 e 7.5 applicano la formula alle gaussiane: la funzione theta, la funzione zeta e le somme di Gauss. La Sezione 7.6 scambia i ruoli di $f$ e $\hat f$ e dimostra il teorema del campionamento. La Sezione 7.7 presenta la forma discreta della formula.

::: check chk:psum-examples
1. Trova $\hat f$ per $f(x) = e^{-2\pi|x|}$ e scrivi le due somme che dovrebbero coincidere.
2. Per $f(x) = e^{-\pi x^2}$ le due somme sono la stessa serie. Calcolala con sei cifre decimali.
3. Sia $f$ l'indicatrice di $(-\frac12, \frac12)$. Calcola $\sum_n f(n)$ e $\sum_k \hat f(k)$.
:::
