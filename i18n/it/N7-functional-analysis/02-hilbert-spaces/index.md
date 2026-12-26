---
title: 'Spazi di Hilbert e proiezione ortogonale'
source: content/N7-functional-analysis/02-hilbert-spaces/index.md
source_hash: "930bd35c"
translator: agent
reviewed_by: ""
---

Quale polinomio di grado al più $2$ è più vicino a $f(x) = |x|$ su $[-1, 1]$? La risposta dipende dal modo in cui misuriamo la distanza. Se la distanza è il valore massimo di $|f - p|$, il miglior polinomio di secondo grado è $x^2 + \frac18$, con distanza $\frac18$. Se la distanza è la radice quadrata dell'integrale del quadrato, $\big( \int_{-1}^{1} |f - p|^2 \, dx \big)^{1/2}$, il miglior polinomio di secondo grado è $\frac{3}{16} + \frac{15}{16} x^2$, con distanza $1/\sqrt{96} \approx 0.102$. La seconda risposta viene da un sistema lineare, perché la seconda distanza viene da un prodotto scalare. La @fig:hilb-opening mostra entrambe le risposte.

::: figure fig:hilb-opening {fig=n7-hilb-opening width=0.95}
A sinistra: la funzione $f(x) = |x|$ su $[-1, 1]$ (nero) con il suo miglior polinomio di secondo grado $q(x) = x^2 + \frac18$ nella norma del sup e il suo miglior polinomio di secondo grado $p(x) = \frac{3}{16} + \frac{15}{16} x^2$ nella norma di $L^2$. A destra: gli errori $f - q$ e $f - p$. L'errore $f - q$ assume a turno i valori $\pm \frac18$ in cinque punti.
:::

In questo capitolo studiamo gli spazi completi la cui norma viene da un prodotto scalare: gli spazi di Hilbert. In questi spazi ogni punto ha un punto più vicino in ogni sottospazio chiuso, e ogni funzionale lineare limitato è un prodotto scalare con un vettore fisso. Ogni vettore è la somma della sua serie in una base ortonormale. Questi fatti trasformano questioni di approssimazione e di equazioni differenziali in algebra lineare.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se una norma viene da un prodotto scalare, con la legge del parallelogramma;
- decomporre un vettore lungo un sottospazio chiuso e il suo complemento ortogonale, e calcolare una migliore approssimazione con la matrice di Gram;
- determinare il vettore di un funzionale lineare limitato, e la sua norma;
- sviluppare un vettore in un sistema ortonormale completo, e usare l'identità di Parseval per sommare serie;
- risolvere un problema al contorno nella sua forma debole con il teorema di Lax-Milgram e il metodo di Galerkin.

## Prerequisiti

Da A1 e A2 ti servono gli spazi con prodotto scalare (@def:inner-product-space, @def:cip-hermitian-inner-product), la disuguaglianza di Cauchy-Schwarz (@thm:cip-cauchy-schwarz), il processo di Gram-Schmidt (@alg:gram-schmidt, @alg:cip-gram-schmidt), la disuguaglianza di Bessel per un elenco finito (@prop:cip-bessel) e il lemma di Zorn (@thm:fld-zorn). Da N6 ti servono gli spazi $L^p$ con il teorema di Riesz-Fischer (@thm:lsp-riesz-fischer), la densità delle funzioni a gradini e delle funzioni continue (@thm:lsp-dense), e il teorema di proiezione (@thm:lsp-projection). Da N6 ti serve inoltre la rappresentazione di Riesz di un funzionale su $L^2$ (@prop:lsp-l2-functional) e le funzioni assolutamente continue (@def:ldiff-absolutely-continuous, @thm:ldiff-ftc). Da N3 ti servono il teorema di Weierstrass e la sua forma trigonometrica (@thm:sw-weierstrass, @cor:sw-trigonometric), gli spazi metrici separabili (@def:mtop-separable) e il principio di contrazione (@thm:cmap-banach). Vedi anche N4 e C1 per le formule dei polinomi di Legendre (@thm:frob-legendre-orthogonal, @eq:frob-legendre-norm, @eq:bap-legendre). Dal Capitolo 1 ti servono $\ell^p$, $c_{00}$ e $C[0, 1]$ (@sec:bsp-examples).

In questo capitolo il campo scalare $\mathbb{K}$ è $\mathbb{R}$ o $\mathbb{C}$. Un prodotto scalare $\langle x, y \rangle$ è lineare in $y$ e semilineare in $x$, come in A2: $\langle c x, y \rangle = \overline{c} \langle x, y \rangle$. Lo spazio $H_0^1$ della @sec:hilb-examples e il teorema di Lax-Milgram della @sec:hilb-lax-milgram usano solo scalari reali.
