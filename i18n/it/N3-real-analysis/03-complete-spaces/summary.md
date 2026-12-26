---
title: Riepilogo
source: content/N3-real-analysis/03-complete-spaces/summary.md
source_hash: "91376b41"
translator: agent
reviewed_by: ""
---

- Una successione di uno spazio metrico è una successione di Cauchy quando i suoi termini si avvicinano tra loro: $d(x_m, x_n) < \varepsilon$ per ogni $m, n \ge N$ (@def:cmpl-cauchy). Ogni successione convergente è una successione di Cauchy, e ogni successione di Cauchy è limitata (@prop:cmpl-cauchy-bounded). I passi che decrescono come una successione geometrica danno una successione di Cauchy (@prop:cmpl-geometric-steps).
- Che una successione sia di Cauchy dipende dalla metrica e non soltanto dai suoi insiemi aperti. La metrica dell'arcotangente su $\mathbb{R}$ è equivalente alla metrica usuale, ma ha la successione di Cauchy $x_n = n$ priva di limite.
- Uno spazio metrico è completo quando ciascuna delle sue successioni di Cauchy converge (@def:cmpl-complete). Gli spazi $\mathbb{R}$ e $\mathbb{R}^m$ sono completi, mentre $\mathbb{Q}$ e $(0, 1)$ non lo sono. Un sottoinsieme di uno spazio completo è completo esattamente quando è chiuso (@thm:cmpl-closed-subspace).
- Lo spazio $B(X)$ delle funzioni limitate con la distanza uniforme è completo (@thm:cmpl-bounded-functions), così come $C[a, b]$, $\ell^\infty$ e $\ell^2$. Lo spazio $C[0, 1]$ con la distanza $L^1$ non è completo (@prop:cmpl-l1-incomplete).
- In uno spazio completo, gli insiemi chiusi non vuoti e incapsulati con diametri che tendono a $0$ hanno esattamente un punto in comune (@thm:cmpl-cantor-intersection). Ognuna delle condizioni è necessaria.
- Un completamento di $X$ è uno spazio completo $\widehat{X}$ dotato di un'immersione isometrica di $X$ in un sottoinsieme denso (@def:cmpl-completion). Ogni spazio metrico ne possiede uno, costruito a partire dalle classi di successioni di Cauchy (@thm:cmpl-completion-exists), ed è unico a meno di un'isometria che fissa $X$.
- Un'applicazione uniformemente continua da un sottoinsieme denso in uno spazio completo si estende in modo unico a un'applicazione continua dell'intero spazio (@thm:cmpl-extension). Questo consente di estendere $2^q$ dai razionali a $2^x$ su $\mathbb{R}$.
- Il completamento di $\mathbb{Q}$ rispetto alla distanza usuale è $\mathbb{R}$, mentre rispetto alla distanza $p$-adica è il campo $\mathbb{Q}_p$ dei numeri $p$-adici (@def:cmpl-p-adic-numbers). In $\mathbb{Q}_5$ il numero $-1$ ha una radice quadrata (@prop:cmpl-hensel-five), le cui cifre l'@alg:cmpl-hensel calcola una alla volta.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\widehat{X}$ | il completamento di uno spazio metrico $X$, uno spazio completo in cui $X$ è denso | @sec:cmpl-completion |
| $[x_n]$ | la classe di una successione di Cauchy $(x_n)$, cioè le successioni la cui distanza da essa tende a 0 | @sec:cmpl-completion |
| $\mathbb{Q}_p$ | il campo dei numeri $p$-adici, il completamento di $\mathbb{Q}$ rispetto alla distanza $p$-adica | @sec:cmpl-reals-padics |
| $\mathbb{Z}_p$ | l'anello dei numeri interi $p$-adici, la palla unitaria chiusa di $\mathbb{Q}_p$ | @sec:cmpl-reals-padics |
