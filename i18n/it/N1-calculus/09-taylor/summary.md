---
title: Riepilogo
source: content/N1-calculus/09-taylor/summary.md
source_hash: "4e5ed6fb"
translator: agent
reviewed_by: ""
---

- Il polinomio di Taylor $T_n(x) = \sum_{k \le n} f^{(k)}(a)(x - a)^k/k!$ è l'unico polinomio di grado al massimo $n$ con le stesse derivate di $f$ in $a$ fino all'ordine $n$ (@def:taylor-polynomial). Il resto è $R_n = f - T_n$ (@def:taylor-remainder).
- Se $f$ è derivabile $n + 1$ volte, allora $R_n(x) = f^{(n+1)}(\xi)(x - a)^{n+1}/(n+1)!$ per un opportuno $\xi$ compreso tra $a$ e $x$ (@thm:taylor-lagrange). La forma di Cauchy è $R_n(x) = f^{(n+1)}(\xi)(x - \xi)^n (x - a)/n!$ (@thm:taylor-cauchy).
- Se $|f^{(n+1)}| \le M$ tra $a$ e $x$, allora $|R_n(x)| \le M |x - a|^{n+1}/(n+1)!$ (@cor:tay-bound). Questo fornisce $e$, le radici quadrate e i valori di $\sin$ con un errore dimostrato.
- Se $f'(c) = 0$ e $f''(c) > 0$, allora $c$ è un minimo locale stretto; se $f''(c) < 0$, è un massimo locale stretto (@thm:second-derivative-test). Se $f''(c) = 0$, il criterio non dice nulla.
- $f(x) = o(g(x))$ per $x \to a$ significa che $f$ è piccolo rispetto a $g$ vicino ad $a$ (@def:little-o-at-point). Se esiste $f^{(n)}(a)$, allora $f(x) = T_n(x) + o\big((x - a)^n\big)$ (@thm:taylor-peano), e $T_n$ è l'unico polinomio di grado al massimo $n$ con questa proprietà (@prop:taylor-uniqueness).
- La funzione $\exp(-1/x^2)$ è liscia e tutte le sue derivate in 0 valgono 0 (@ex:tay-flat). La sua serie di Taylor in 0 converge, ma non alla funzione.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T_{n}$ | il polinomio di Taylor di grado $n$ di $f$ in $a$ | @sec:tay-polynomial |
| $R_{n}$ | il resto $f - T_n$ | @sec:tay-polynomial |
| $o(g)$ | una funzione trascurabile rispetto a $g$ in un punto | @sec:tay-little-o |
| $O(g)$ | una funzione limitata da una costante per $g$ in un punto | @sec:tay-little-o |
