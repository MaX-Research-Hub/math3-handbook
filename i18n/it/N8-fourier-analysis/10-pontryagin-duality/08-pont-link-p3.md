---
title: Il teorema di Bochner in probabilità
source: content/N8-fourier-analysis/10-pontryagin-duality/08-pont-link-p3.md
source_hash: "d32f4875"
translator: agent
reviewed_by: ""
---

Confrontiamo la Sezione 10.5 con le funzioni caratteristiche di P3, *Teoria della probabilità*.

## Funzioni definite positive e leggi {#sec:pont-p3-link link=P3}

P3 studia la legge $\mu$ di una variabile casuale $X$ con la sua funzione caratteristica $g(t) = \int e^{itx} \, d\mu(x)$ (@def:chf-characteristic). Con le nostre parole $\mu$ è una misura di probabilità sul duale di $\mathbb{R}$, con i caratteri scritti come $e^{itx}$. Se $\nu$ è la legge di $\frac{X}{2\pi}$, allora $g(t) = \int e^{2\pi i t \xi} \, d\nu(\xi)$. Per la @prop:pont-positive-measure $g$ è continua e definita positiva con $g(0) = 1$, e P3 lo dimostra nello stesso modo.

P3 enuncia anche il viceversa (@prop:chf-bochner). È il @thm:pont-bochner per $n = 1$ e $\varphi(0) = 1$, quindi la Sezione 10.5 completa quella dimostrazione.

Il triangolo $\max(0, 1 - |t|)$ della @prop:chf-polya è la funzione a tenda dell'@ex:pont-positive. La sua misura ha densità $\big( \frac{\sin \pi\xi}{\pi\xi} \big)^2$ in $\xi$, e con $x = 2\pi \xi$ ottieni la densità $\frac{1 - \cos x}{\pi x^2}$ di P3. Una mistura $\int \max\big( 0, 1 - \frac{|t|}{s} \big) \, d\rho(s)$ su $s > 0$ con una misura di probabilità $\rho$ è ancora definita positiva e continua, quindi è una funzione caratteristica. Per esempio, $\int_0^\infty \max\big( 0, 1 - \frac{|t|}{s} \big) \, s e^{-s} \, ds = e^{-|t|}$ mostra di nuovo che $e^{-|t|}$ è definita positiva. La sua legge è la legge di Cauchy.

::: check chk:pont-link-p3
1. Quale misura finita su $\mathbb{R}$ rappresenta $\cos t$ nella forma $\int e^{itx} \, d\mu(x)$, e qual è la variabile casuale?
2. Perché $\max(0, 1 - t^2)$ non è la funzione caratteristica di una legge? Usa i punti $0, \frac12, 1$.
3. Controlla la formula precedente per $e^{-|t|}$.
:::
