---
title: Riepilogo
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/summary.md
source_hash: "777add57"
translator: agent
reviewed_by: ""
---

- La distanza da un insieme chiuso risolve l'equazione iconale $|\nabla u| = 1$ dove è differenziabile (@prop:phj-distance). In un disco non esiste nessuna soluzione di classe $C^1$ con $u = 0$ sul bordo.
- Il sistema caratteristico di $F(\nabla u, u, x) = 0$ è $x' = D_pF$, $z' = p \cdot D_pF$, $p' = -D_xF - pF_z$ (@prop:phj-characteristics). Se i dati non sono caratteristici per la pendenza scelta, esiste una e una sola soluzione di classe $C^2$ vicino al punto (@thm:phj-local).
- Un inviluppo di una famiglia di soluzioni è una soluzione (@prop:phj-envelope).
- La distanza da una curva liscia è la lunghezza lungo le normali, al più fino al punto focale a distanza $\frac1\kappa$ (@prop:phj-eikonal). Per $x_2 = x_1^2$ il primo punto focale è $(0, \frac12)$.
- Per $u_t + H(\nabla u) = 0$ le caratteristiche sono rette con pendenza costante $\nabla u$. La soluzione liscia può finire in un tempo finito (@prop:phj-smooth).
- Per una $H$ convessa e superlineare la funzione $L(q) = \max_p (p \cdot q - H(p))$ è convessa e superlineare, e $H(p) = \max_q (p \cdot q - L(q))$ (@prop:phj-duality).
- La formula di Hopf-Lax $u(x, t) = \min_y \{ tL(\frac{x - y}{t}) + g(y) \}$ dà una funzione lipschitziana che risolve l'equazione dove è differenziabile, e quindi quasi ovunque (@thm:phj-hopf-lax, @prop:phj-rademacher).
- L'equazione quasi ovunque non determina $u$. Se $H$ è di classe $C^2$ e uniformemente convessa, la soluzione di Hopf-Lax è semiconcava con costante $\frac{1}{\theta t}$ (@prop:phj-semiconcave), ed è l'unica soluzione di questo tipo (@thm:phj-unique).
- Su una griglia della retta il minimo si calcola in tempo lineare con un inviluppo inferiore di parabole. Passate in quattro ordini calcolano una distanza nel piano.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $d_K$ | la distanza da un punto all'insieme chiuso $K$ | @sec:phj-opening |
| $H$ | l'hamiltoniana, funzione della pendenza $p$ | @sec:phj-hamilton |
| $L$ | la lagrangiana di un'hamiltoniana $H$, il suo coniugato convesso | @sec:phj-duality |
| $\theta$ | la costante di convessità uniforme dell'hamiltoniana $H$ | @sec:phj-uniqueness |
