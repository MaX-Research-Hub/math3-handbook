---
title: Riepilogo
source: content/G5-algebraic-topology/02-fundamental-group/summary.md
source_hash: "399b710c"
translator: agent
reviewed_by: ""
---

- Un laccio in $x_0$ è un cammino che parte e arriva in $x_0$, cioè un'applicazione definita sulla circonferenza; i lacci $\omega_n$ girano $n$ volte intorno a $S^1$ (@def:fgrp-loop, @eq:fgrp-omega).
- L'omotopia dei cammini fissa gli estremi. Rispetta i prodotti, e i prodotti di cammini obbediscono alle leggi di un gruppo a meno di omotopia dei cammini, per riparametrizzazione (@def:fgrp-path-homotopy, @lem:fgrp-product-classes, @prop:fgrp-path-laws).
- Le classi dei lacci in $x_0$ formano il gruppo fondamentale $\pi_1(X, x_0)$. Un cammino $h$ da $x_0$ a $x_1$ dà un isomorfismo $\beta_h$, e gli insiemi convessi sono semplicemente connessi (@thm:fgrp-group, @thm:fgrp-basepoint, @ex:fgrp-convex).
- Un'applicazione $f$ induce un omomorfismo $f_*$, con $(g f)_* = g_* f_*$. Un'omotopia cambia $f_*$ solo con un cambio di punto base, quindi un'equivalenza omotopica induce un isomorfismo, e $\pi_1(X \times Y) \cong \pi_1(X) \times \pi_1(Y)$ (@def:fgrp-induced, @thm:fgrp-homotopy-invariance, @prop:fgrp-product).
- I cammini e le omotopie nella circonferenza si sollevano in modo unico alla retta. Il grado di un laccio è la variazione del suo sollevamento, e dà $\pi_1(S^1) \cong \mathbb{Z}$ e $\pi_1(T^2) \cong \mathbb{Z}^2$ (@prop:fgrp-path-lifting, @prop:fgrp-homotopy-lifting, @thm:fgrp-circle, @cor:fgrp-torus).
- Le applicazioni $S^1 \to S^1$ sono omotope esattamente quando hanno lo stesso grado, e il grado di una composizione è il prodotto dei gradi. La figura a otto non è semplicemente connessa e non è omotopicamente equivalente alla circonferenza (@prop:fgrp-circle-classes, @ex:fgrp-figure-eight).
- Il disco non ha retrazione sul bordo, quindi ogni applicazione $D^2 \to D^2$ ha un punto fisso. Ogni polinomio a coefficienti complessi di grado positivo ha una radice, $S^n$ è semplicemente connesso per $n \ge 2$, e $\mathbb{R}^2 \not\cong \mathbb{R}^n$ per $n \ge 3$ (@cor:fgrp-no-retraction, @thm:fgrp-brouwer, @cor:fgrp-algebra, @prop:fgrp-sphere, @cor:fgrp-plane-not-space).
- Il teorema del punto fisso vale per ogni insieme convesso non vuoto e compatto del piano. Dà un autovettore a componenti positive di una matrice $3 \times 3$ a componenti positive, e un campo vettoriale sul disco che punta verso l'esterno sul bordo ha uno zero (@ex:fgrp-positive-matrix, @ex:fgrp-vector-field).
- Ogni applicazione $S^2 \to \mathbb{R}^2$ assume lo stesso valore in due punti antipodali (@thm:fgrp-borsuk-ulam-two).
- Per un laccio poligonale, il grado intorno a $0$ è la somma dei passi angolari divisa per $2\pi$, oppure il conteggio con segno delle intersezioni con un raggio (@alg:fgrp-winding, @alg:fgrp-crossing). La Sezione 2.7 mostra che il grado intorno a $0$ è il numero di avvolgimento di N2.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $c_x$ | il cammino o il laccio costante in $x$ | @sec:fgrp-examples |
| $\omega_n$ | il laccio che gira $n$ volte intorno a $S^1$ | @sec:fgrp-examples |
| $f \simeq_p g$ | i cammini $f$ e $g$ sono omotopi come cammini | @sec:fgrp-path-homotopy |
| $[f]$ | la classe di omotopia di un cammino $f$ | @sec:fgrp-path-homotopy |
| $f \cdot g$ | il prodotto dei cammini: prima $f$, poi $g$ | @sec:fgrp-path-homotopy |
| $\bar{f}$ | il cammino inverso, $\bar{f}(s) = f(1 - s)$ | @sec:fgrp-path-homotopy |
| $\pi_1(X, x_0)$ | il gruppo fondamentale di $X$ in $x_0$ | @sec:fgrp-group |
| $\beta_h$ | il cambio di punto base lungo un cammino $h$ | @sec:fgrp-group |
| $f_*$ | l'omomorfismo indotto da un'applicazione $f$ | @sec:fgrp-functor |
| $p$ | l'applicazione $\mathbb{R} \to S^1$, $p(x) = (\cos 2\pi x, \sin 2\pi x)$ | @sec:fgrp-circle |
| $\tilde{f}$ | un sollevamento di $f$ a $\mathbb{R}$ | @sec:fgrp-circle |
| $\deg(f)$ | il grado di un laccio nella circonferenza, o di un laccio nel piano privato dell'origine | @sec:fgrp-circle |
| $\sigma(u, v)$ | l'angolo con segno da $u$ a $v$ | @sec:fgrp-circle |
