---
title: Riepilogo
source: content/A9-lie-algebras/01-lie-algebras/summary.md
source_hash: "64ec26af"
translator: agent
reviewed_by: ""
---

- Un'algebra di Lie ha una parentesi bilineare con $[x, x] = 0$ e l'identità di Jacobi (@def:lalg-lie-algebra), che una base può verificare (@prop:lalg-jacobi-basis). Le algebre associative danno luogo ad algebre di Lie (@prop:lalg-associative), e in dimensione $2$ ce ne sono due (@prop:lalg-dim-two).
- Le algebre classiche $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$ hanno dimensioni $n^2$, $n^2 - 1$, $n(n - 1)/2$ e $n(2n + 1)$ (@prop:lalg-classical-dimensions). La reale $\mathfrak{so}_3$ è $\mathbb{R}^3$ con il prodotto vettoriale (@prop:lalg-so3-cross).
- $[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$ e $Z(\mathfrak{gl}_n) = kI$ (@prop:lalg-derived-gl). $\mathfrak{sl}_2$ è semplice fuori dalla caratteristica $2$ (@thm:lalg-sl2-simple).
- Valgono i teoremi di isomorfismo (@thm:lalg-isomorphism). Su $\mathbb{C}$, $\mathfrak{so}_3 \cong \mathfrak{sl}_2$ e $\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$ (@prop:lalg-so4).
- Le derivazioni formano un'algebra di Lie (@prop:lalg-der-subalgebra). $\operatorname{ad}$ è una rappresentazione (@prop:lalg-adjoint), e i moduli hanno duali e prodotti tensoriali (@prop:lalg-new-modules).
- Le algebre classiche sono i vettori tangenti dei gruppi di matrici (@prop:lalg-det-exp), e il commutatore di gruppo è $I + t^2 [X, Y]$ a meno di ordine $t^3$ (@prop:lalg-group-commutator).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $[x, y]$ | la parentesi di un'algebra di Lie | @sec:lalg-definition |
| $c_{ij}^{k}$ | le costanti di struttura in una base | @sec:lalg-definition |
| $\mathfrak{gl}(V)$, $\mathfrak{gl}_n$ | l'algebra di Lie lineare generale | @sec:lalg-classical |
| $\mathfrak{sl}_n$ | le matrici di traccia $0$ | @sec:lalg-classical |
| $\mathfrak{so}(V, \beta)$, $\mathfrak{so}_n$ | l'algebra di Lie ortogonale | @sec:lalg-classical |
| $\mathfrak{sp}(V, \beta)$, $\mathfrak{sp}_{2n}$ | l'algebra di Lie simplettica | @sec:lalg-classical |
| $\mathfrak{b}_n$, $\mathfrak{n}_n$ | le matrici triangolari superiori e strettamente triangolari superiori | @sec:lalg-classical |
| $e$, $h$, $f$ | la base standard di $\mathfrak{sl}_2$, con $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$ | @sec:lalg-classical |
| $\hat{\mathbf{v}}$ | la matrice di $\mathfrak{so}_3$ con $\hat{\mathbf{v}} \mathbf{w} = \mathbf{v} \times \mathbf{w}$ | @sec:lalg-classical |
| $L/I$ | l'algebra di Lie quoziente | @sec:lalg-ideals |
| $Z(L)$ | il centro di $L$ | @sec:lalg-ideals |
| $\operatorname{Der} L$ | le derivazioni di $L$ | @sec:lalg-derivations |
| $\operatorname{ad} x$ | l'applicazione $y \mapsto [x, y]$ | @sec:lalg-derivations |
