---
title: "Collegamento: funzioni caratteristiche in P3"
source: content/N8-fourier-analysis/05-fourier-transform/08-ftr-link-p3.md
source_hash: "ae363cd0"
translator: agent
reviewed_by: ""
---

Questa sezione mette a confronto il capitolo con le funzioni caratteristiche di P3. I capitoli successivi non ne dipendono.

## Funzioni caratteristiche e densità {#sec:ftr-p3-link link=P3}

P3, *Teoria della probabilità*, associa a una legge $\mu$ su $\mathbb{R}$ la sua funzione caratteristica $\varphi(t) = \int e^{itx} \, d\mu(x)$ (@def:chf-characteristic). Se $\mu$ ha densità $f$, allora $\varphi(t) = \int f(x) e^{itx} \, dx$, e il confronto con l'@eq:ftr-transform dà
$$ \varphi(t) = \hat f\Big( {-\frac{t}{2\pi}} \Big) , \qquad \hat f(\xi) = \varphi(-2\pi \xi) . $$ {#eq:ftr-chf}
Quindi la trasformata di Fourier di N8 è la funzione caratteristica di una densità, a meno del segno di $t$ e di un fattore $2\pi$, e la @prop:chf-density è il suo teorema di inversione. La sostituzione $t = -2\pi \xi$ trasforma la formula $f(x) = \frac{1}{2\pi} \int e^{-itx} \varphi(t) \, dt$ della @prop:chf-density in $f(x) = \int \hat f(\xi) e^{2\pi i x \xi} \, d\xi$, che è la parte 2 del @thm:ftr-inversion.

I due risultati partono da punti diversi. La @prop:chf-density suppone solo che $\mu$ sia una probabilità con $\varphi \in L^1$, e dimostra che $\mu$ ha una densità continua. La parte 2 del @thm:ftr-inversion suppone una densità $f \in L^1$, eventualmente complessa, con $\hat f \in L^1$, su $\mathbb{R}^n$ per ogni $n$. Anche le dimostrazioni sono diverse. P3 deduce la @prop:chf-density dal @thm:chf-inversion, la cui dimostrazione si basa sull'integrale di Dirichlet. Questo capitolo fa la convoluzione di $f$ con le gaussiane $G_\delta$ e usa la formula di moltiplicazione.

Gli altri risultati corrispondono nello stesso modo.

- Unicità. Il @thm:chf-uniqueness dice che $\varphi$ determina $\mu$, per ogni legge. Il @cor:ftr-injective dice che $\hat f$ determina $f$, ma solo per leggi con densità. La dimostrazione in P3 passa per il @thm:chf-inversion, che ricostruisce $\mu$ di un intervallo.
- Intervalli. Il nucleo del @thm:chf-inversion è $\frac{e^{-ita} - e^{-itb}}{it} = \int_a^b e^{-itu} \, du$, la funzione caratteristica di $\mathbf{1}_{[a,b]}$ a meno del segno di $t$. Per $[a, b] = [-\frac12, \frac12]$ e $\mu$ una massa puntiforme in $x$, il @thm:chf-inversion è la @prop:ftr-dirichlet-integral. Le metà $\frac12 \mu(\{a\})$ e $\frac12 \mu(\{b\})$ sono i valori $\frac12$ nei salti del rettangolo.
- Somme. La densità di $X + Y$ per $X$ e $Y$ indipendenti con densità è $f * g$. La regola $\varphi_{X+Y} = \varphi_X \varphi_Y$ della @prop:chf-sum è allora il @thm:ftr-convolution.
- Laplace e Cauchy. L'@ex:chf-laplace-cauchy inverte $\frac{1}{1 + t^2}$, la funzione caratteristica della densità $\frac12 e^{-|x|}$, ottenendo la riga di Cauchy. Questa è l'@eq:ftr-exp-inverted dopo la sostituzione della Sezione 5.7.
- Triangolo. Invertendo $\hat \Lambda = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$ con $\xi = \frac{x}{2\pi}$ ottieni $\Lambda(t) = \int \frac{1 - \cos x}{\pi x^2} e^{itx} \, dx$. Questa è la parte 1 della @prop:chf-polya.

Anche la riga della gaussiana corrisponde: il @thm:ftr-gaussian con una dilatazione e l'@eq:ftr-chf danno la funzione caratteristica $e^{-t^2/2}$ della densità normale standard.

::: check chk:ftr-link-p3
1. Trova la funzione caratteristica della legge uniforme su $[-\frac12, \frac12]$ dalla riga del rettangolo.
2. Perché il @cor:ftr-injective non dimostra il @thm:chf-uniqueness?
3. La legge esponenziale ha densità $e^{-x}$ per $x > 0$. Trova $\hat f$ e $\varphi$, e spiega perché $\varphi$ non è integrabile.
:::
