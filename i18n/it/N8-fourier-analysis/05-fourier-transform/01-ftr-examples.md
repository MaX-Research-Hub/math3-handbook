---
title: Dalle serie agli integrali
source: content/N8-fourier-analysis/05-fourier-transform/01-ftr-examples.md
source_hash: "28151866"
translator: agent
reviewed_by: ""
---

Sia $f$ integrabile su $\mathbb{R}$ e $L > 0$. Su $[-\frac{L}{2}, \frac{L}{2}]$ la serie di periodo $L$ di $f$ ha coefficienti
$$ c_n = \frac{1}{L} \int_{-L/2}^{L/2} f(x) \, e^{-2\pi i n x / L} \, dx , \qquad n \in \mathbb{Z} . $$
Per $L = 2\pi$ questi sono i coefficienti $\hat f(n)$ della @def:fser-fourier-coefficient. Scrivi $F_L(\xi) = \int_{-L/2}^{L/2} f(x) e^{-2\pi i x \xi} \, dx$ per $\xi$ reale. Allora $L c_n = F_L(\frac{n}{L})$ e, formalmente, per $|x| < \frac{L}{2}$, la serie diventa
$$ f(x) = \sum_{n \in \mathbb{Z}} F_L\Big(\frac{n}{L}\Big) \, e^{2\pi i (n/L) x} \, \frac{1}{L} . $$ {#eq:ftr-riemann-sum}

Il secondo membro è una somma di Riemann con passo $\frac{1}{L}$. Per $L \to \infty$, $F_L$ tende all'integrale di $f(x) e^{-2\pi i x \xi}$ su tutta la retta, e la somma suggerisce l'integrale di quella funzione moltiplicata per $e^{2\pi i x \xi}$ su tutti i $\xi$. Per $f(x) = e^{-|x|}$ entrambi sono espliciti. Il calcolo della parte 2 dell'@ex:ftr-four, su $[0, \frac{L}{2}]$ al posto di $[0, \infty)$, dà
$$ L c_n = \big( 1 - (-1)^n e^{-L/2} \big) \, \frac{2}{1 + 4\pi^2 \xi^2} , \qquad \xi = \frac{n}{L} , $$
che è la curva della @fig:ftr-opening a meno del fattore $1 - (-1)^n e^{-L/2}$. Fourier giunse all'integrale con un passaggio analogo tra somme e integrali. La Sezione 5.6 trasforma il limite dell'@eq:ftr-riemann-sum in un teorema.

::: definition def:ftr-fourier-transform (Trasformata di Fourier)
Sia $f \in L^1(\mathbb{R}^n)$. La **trasformata di Fourier** di $f$ è la funzione su $\mathbb{R}^n$
$$ \hat f(\xi) = \int_{\mathbb{R}^n} f(x) \, e^{-2\pi i x \cdot \xi} \, dx , \qquad \xi \in \mathbb{R}^n , $$ {#eq:ftr-transform}
dove $x \cdot \xi = x_1 \xi_1 + \dots + x_n \xi_n$.
:::

::: lean def:ftr-fourier-transform
:::

L'integrale converge assolutamente per ogni $\xi$, poiché $|e^{-2\pi i x \cdot \xi}| = 1$. La variabile $\xi$ è la frequenza e $\hat f(\xi)$ misura quanta parte dell'onda $e^{2\pi i x \cdot \xi}$ è contenuta in $f$. Funzioni uguali quasi ovunque hanno la stessa trasformata. Indica con $\mathbf{1}_A$ l'indicatrice di un insieme $A$.

::: example ex:ftr-four (Trasformate di Fourier)
1. Sia $f = \mathbf{1}_{[-1/2, 1/2]}$. Allora $\hat f(0) = 1$ e, per $\xi \ne 0$,
$$ \hat f(\xi) = \int_{-1/2}^{1/2} e^{-2\pi i x \xi} \, dx = \frac{e^{\pi i \xi} - e^{-\pi i \xi}}{2\pi i \xi} = \frac{\sin \pi \xi}{\pi \xi} . $$
2. Sia $f(x) = e^{-|x|}$. Le due semirette danno integrali coniugati, quindi
$$ \hat f(\xi) = 2 \operatorname{Re} \int_0^\infty e^{-(1 + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{1 + 2\pi i \xi} = \frac{2}{1 + 4\pi^2 \xi^2} . $$
3. Sia $f(x) = e^{-\pi x^2}$. Allora $\hat f(\xi) = e^{-\pi \xi^2}$, quindi $f$ è la propria trasformata. La Sezione 5.4 dimostra questo fatto.
4. Sia $f(x) = \frac{1}{\pi (1 + x^2)}$, la densità di Cauchy. Per l'@ex:res-cauchy-fourier con $a = -2\pi \xi$,
$$ \hat f(\xi) = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{e^{-2\pi i x \xi}}{1 + x^2} \, dx = e^{-2\pi |\xi|} . $$
:::

La @fig:ftr-pairs mostra le quattro coppie. Ogni trasformata in $0$ è l'integrale della funzione: $1$, $2$, $1$ e $1$. Le trasformate delle parti 2 e 4 sono le funzioni delle parti 4 e 2 a meno di un fattore di scala, un primo indizio della simmetria dimostrata nella Sezione 5.6.

::: figure fig:ftr-pairs {fig=n8-ftr-pairs width=0.95}
Quattro funzioni $f$ (linea continua) e le loro trasformate $\hat f$ (linea tratteggiata), su $[-3, 3]$. (a) L'indicatrice di $[-\frac12, \frac12]$ e $\frac{\sin \pi \xi}{\pi \xi}$. (b) $e^{-|x|}$ e $\frac{2}{1 + 4\pi^2 \xi^2}$. (c) $e^{-\pi x^2}$, che è la propria trasformata, quindi le due curve coincidono. (d) La densità di Cauchy $\frac{1}{\pi (1 + x^2)}$ e $e^{-2\pi |\xi|}$.
:::

Il salto dell'indicatrice si vede nel decadimento lento della sua trasformata, come $\frac{1}{|\xi|}$. Il punto angoloso di $e^{-|x|}$ dà il decadimento $\frac{1}{\xi^2}$, e la gaussiana liscia dà una trasformata che decade più in fretta di ogni potenza. Sulla circonferenza questa è la regola della Sezione 1.4, e la Sezione 5.3 la dimostra su $\mathbb{R}^n$.

La costante $2\pi$ nell'esponente è una scelta. N5, *Analisi complessa*, calcola integrali della forma $\int f(x) e^{-i \xi x} \, dx$, che è $\hat f(\frac{\xi}{2\pi})$ nella notazione dell'@eq:ftr-transform. Per esempio, la @prop:res-gaussian-fourier dà $\int e^{-x^2} e^{-i \xi x} \, dx = \sqrt{\pi} \, e^{-\xi^2/4}$. Con $g(x) = e^{-x^2}$ questo significa $\hat g(\eta) = \sqrt{\pi} \, e^{-\pi^2 \eta^2}$, dove $\eta = \frac{\xi}{2\pi}$. La probabilità usa $\int e^{itx} f(x) \, dx = \hat f(-\frac{t}{2\pi})$, e la Sezione 5.8 mette in relazione le due notazioni. La scelta dell'@eq:ftr-transform è quella di Stein e Shakarchi e di Mathlib. Così non c'è nessuna costante davanti alla formula di inversione, e $e^{-\pi x^2}$ è la propria trasformata.

N5 ha annunciato che i suoi integrali di Fourier sarebbero tornati qui, dove studiamo la trasformata in generale. Le parti 3 e 4 dell'@ex:ftr-four ne sono due esempi, e la Sezione 5.7 usa l'integrale di Dirichlet per invertire la trasformata del rettangolo.

::: check chk:ftr-examples
1. Calcola la trasformata di $\mathbf{1}_{[0, 1]}$ e controlla il suo valore in $0$.
2. Usa la @prop:res-gaussian-fourier per scrivere la trasformata di $e^{-x^2}$ nella notazione dell'@eq:ftr-transform, e confronta il suo valore in $0$ con il @thm:gaussian-integral.
3. Con $L = 4$ il fattore $1 - (-1)^n e^{-L/2}$ vale $0.8647$ per $n$ pari. Quanto vale per $n$ dispari, e perché i punti della @fig:ftr-opening si dispongono alternativamente sotto e sopra la curva?
:::
