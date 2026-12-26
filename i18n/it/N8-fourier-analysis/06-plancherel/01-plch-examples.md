---
title: Due integrali
source: content/N8-fourier-analysis/06-plancherel/01-plch-examples.md
source_hash: "c955325e"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha calcolato le trasformate del rettangolo $\chi = \mathbf{1}_{[-1/2, 1/2]}$ e di $e^{-|x|}$ (@ex:ftr-four).

Il rettangolo ha $\hat \chi(\xi) = \frac{\sin \pi \xi}{\pi \xi}$. La @sec:ftr-table ha scritto il triangolo $\max(1 - |x|, 0)$ come $\chi * \chi$ e ha applicato l'inversione di Fourier in $x = 0$. Il risultato è l'@eq:ftr-sinc-square, cioè
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 d\xi = 1 = \int_{-\infty}^{\infty} \chi(x)^2 \, dx . $$ {#eq:plch-box}

La funzione $e^{-|x|}$ ha trasformata $\frac{2}{1 + 4\pi^2 \xi^2}$, e $\int e^{-2|x|} \, dx = 1$. La sostituzione $t = 2\pi \xi$, poi $t = \tan u$, dà
$$ \int_{-\infty}^{\infty} \frac{4 \, d\xi}{(1 + 4\pi^2 \xi^2)^2} = \frac{2}{\pi} \int_{-\infty}^{\infty} \frac{dt}{(1 + t^2)^2} = \frac{2}{\pi} \int_{-\pi/2}^{\pi/2} \cos^2 u \, du = 1 . $$ {#eq:plch-exp}
Quindi $\int \frac{d\xi}{(1 + 4\pi^2 \xi^2)^2} = \frac14$. In entrambi gli esempi $\lVert \hat f \rVert_2 = \lVert f \rVert_2$. Per le serie di Fourier questa è l'identità di Parseval del Capitolo 3 (@thm:ltwo-parseval-fejer). La Sezione 6.2 la dimostra sulla retta per ogni funzione di Schwartz.

## Una funzione in $L^2$ ma non in $L^1$

Sia $s(x) = \frac{\sin \pi x}{\pi x}$, con $s(0) = 1$. Poiché $s(x)^2 \le \min(1, \frac{1}{\pi^2 x^2})$, la funzione $s$ appartiene a $L^2(\mathbb{R})$, e $\int s^2 = 1$ per l'@eq:plch-box. Non è integrabile. Per $k \ge 1$ e $x \in [k, k+1]$ si ha $|s(x)| \ge \frac{|\sin \pi x|}{\pi (k + 1)}$, e $\int_k^{k+1} |\sin \pi x| \, dx = \frac{2}{\pi}$. Quindi
$$ \int_0^N |s(x)| \, dx \ge \frac{2}{\pi^2} \sum_{k=1}^{N-1} \frac{1}{k + 1} , $$
e la serie armonica diverge. Numericamente, $\int_{-R}^{R} |s| = 2.1057$, $3.0389$ e $3.9721$ per $R = 10$, $100$ e $1000$. Ogni volta che $R$ diventa $10$ volte più grande, l'integrale cresce di circa $\frac{4}{\pi^2} \ln 10 = 0.9332$.

Quindi l'integrale $\int s(x) e^{-2\pi i x \xi} \, dx$ non converge assolutamente per nessun $\xi$, e la @def:ftr-fourier-transform non definisce la trasformata di $s$. Ciononostante, la @prop:ftr-dirichlet-integral ha invertito il rettangolo: gli integrali di $s(x) e^{2\pi i x \xi}$ su $[-R, R]$ tendono a $\chi(\xi)$ per $|\xi| \ne \frac12$. Poiché $s$ è pari, lo stesso vale per $e^{-2\pi i x \xi}$. La trasformata di $s$ dovrebbe essere $\chi$.

Sia $s_R = s \, \mathbf{1}_{[-R, R]}$, che è integrabile. La parte dispari di $s(x) e^{-2\pi i x \xi}$ ha integrale nullo, e $\sin \pi x \cos 2\pi x \xi = \frac12 \big( \sin \pi (1 + 2\xi) x + \sin \pi (1 - 2\xi) x \big)$. Con $\int_{-R}^{R} \frac{\sin \pi a x}{\pi x} \, dx = \frac{2}{\pi} \operatorname{Si}(\pi a R)$ per $a$ reale, dove $\operatorname{Si}(y) = \int_0^y \frac{\sin t}{t} \, dt$ è dispari, ottieni
$$ \hat s_R(\xi) = \frac{1}{\pi} \Big( \operatorname{Si}\big(\pi R (1 + 2\xi)\big) + \operatorname{Si}\big(\pi R (1 - 2\xi)\big) \Big) . $$ {#eq:plch-truncated}

Per $R \to \infty$, $\operatorname{Si}(\pi R (1 \pm 2\xi))$ tende a $\pm\frac{\pi}{2}$ oppure a $0$ per l'integrale di Dirichlet, e $\hat s_R \to \chi$ in ogni $\xi \ne \pm\frac12$. La convergenza non è uniforme, come mostra la @fig:plch-truncation: come per le serie di Fourier nel Capitolo 2 (@thm:fejr-gibbs), il picco vicino al salto tende a $\frac12 + \frac{1}{\pi} \operatorname{Si}(\pi) = 1.0895$, non a $1$. La distanza in $L^2$ si comporta meglio. Calcolata dall'@eq:plch-truncated, $\lVert \hat s_R - \chi \rVert_2 = 0.2237$, $0.1125$ e $0.0563$ per $R = 2$, $8$ e $32$. La Sezione 6.3 dimostra che questa distanza è uguale a $\lVert s - s_R \rVert_2$, che tende a $0$.

::: figure fig:plch-truncation {fig=n8-plch-truncation width=0.95}
Le trasformate $\hat s_R$ delle restrizioni di $\frac{\sin \pi x}{\pi x}$ a $[-R, R]$, per $R = 2$ e $R = 8$, con il rettangolo $\chi$ (linea tratteggiata). Vicino a $\xi = \pm \frac12$ c'è un eccesso; per $R = 8$ il picco è $1.0962$, in $\xi = 0.4375$.
:::

## Il piano del capitolo

La Sezione 6.2 dimostra $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ per le funzioni di Schwartz. La Sezione 6.3 estende la trasformata a $L^2(\mathbb{R}^n)$, dove $s$ ha trasformata $\chi$. Le Sezioni da 6.4 a 6.7 trattano le funzioni di Hermite, i prodotti, la trasformata di Hilbert e gli spazi $L^p$ per $p \ne 2$.

::: check chk:plch-examples
1. $e^{-|x|}$ sta in $L^1(\mathbb{R})$ e in $L^2(\mathbb{R})$? E $\frac{1}{1 + |x|}$?
2. Dall'@eq:plch-truncated, trova $\hat s_R(0)$ e il suo limite per $R \to \infty$.
3. Perché $\lVert \hat s_R - \chi \rVert_2$ per $R = 32$ è vicino alla metà del suo valore per $R = 8$?
:::
