---
title: Riepilogo
source: content/A9-lie-algebras/05-semisimple-weyl/summary.md
source_hash: "3c4b6799"
translator: agent
reviewed_by: ""
---

- Le due parti di una derivazione sono derivazioni (@lem:ssla-derivation-parts). Quindi in un'algebra $L$ semisemplice su $\mathbb{C}$ ogni $x$ è $x_s + x_n$ con $\operatorname{ad} x_s$ diagonalizzabile, $\operatorname{ad} x_n$ nilpotente e $[x_s, x_n] = 0$ (@thm:ssla-abstract-jordan).
- La forma di traccia $\beta_V$ di un modulo fedele di un'algebra semisemplice su $\mathbb{C}$ è non degenere (@prop:ssla-trace-nondegenerate). Quindi una base $x_i$ ha una base duale $y_i$.
- L'elemento di Casimir $\sum_i x_iy_i$ commuta con $L$ (@prop:ssla-casimir-commutes). Per un modulo $V$ irriducibile e fedele su $\mathbb{C}$, $c_V = \dim L/\dim V$ (@prop:ssla-casimir-scalar).
- Per $\mathfrak{sl}_2$ con $\operatorname{tr}(xy)$ su $\mathbb{C}^2$, $c = ef + \tfrac12h^2 + fe$ è $\tfrac12m(m + 2)$ su $V(m)$. Per $\mathfrak{sl}_3$ con $\operatorname{tr}(xy)$ su $\mathbb{C}^3$, è $\tfrac83$ su $\mathbb{C}^3$ e $6$ sul modulo aggiunto.
- Teorema di Weyl: su $\mathbb{C}$, ogni sottomodulo di dimensione finita di un modulo di un'algebra semisemplice ha un complemento (@thm:ssla-weyl). Il caso di codimensione $1$ usa il nucleo dell'elemento di Casimir (@lem:ssla-codim-one). Il caso generale usa $\operatorname{Hom}(V, W)$.
- Se $L \subseteq \mathfrak{gl}(V)$ è semisemplice su $\mathbb{C}$, contiene le parti dei suoi elementi (@prop:ssla-parts-in-l). Ogni rappresentazione conserva $x_s$ e $x_n$ (@thm:ssla-preserve-jordan).
- In ogni modulo di dimensione finita su $\mathbb{C}$, l'elemento $h$ di una terna $e, h, f$ ha autovalori interi (@cor:ssla-integer-eigenvalues).
- Ogni derivazione da un'algebra $L$ semisemplice a un modulo di dimensione finita su $\mathbb{C}$ è $x \mapsto xv$ per un vettore $v$ (@prop:ssla-whitehead).
- Il teorema di Weyl non vale per algebre che non sono semisemplici, in caratteristica $p$, e in dimensione infinita (@ex:ssla-no-complement, @ex:ssla-char-p, @ex:ssla-infinite).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $x_s$ | la parte semisemplice di un elemento $x$ di un'algebra di Lie semisemplice | @sec:ssla-jordan |
| $x_n$ | la parte nilpotente di un elemento $x$ di un'algebra di Lie semisemplice | @sec:ssla-jordan |
| $c_\beta$ | l'elemento di Casimir di una forma invariante simmetrica non degenere $\beta$ su un'algebra di Lie, la somma di $x_i y_i$ lungo basi duali | @sec:ssla-casimir |
| $c_V$ | l'elemento di Casimir della forma di traccia di un modulo fedele $V$ | @sec:ssla-casimir |
