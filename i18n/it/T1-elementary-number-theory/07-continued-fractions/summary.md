---
title: Riepilogo
source: content/T1-elementary-number-theory/07-continued-fractions/summary.md
source_hash: "9c120630"
translator: agent
reviewed_by: ""
---

- L'algoritmo di Euclide su $a$ e $b$ dà lo sviluppo $a/b = [a_0; a_1, \dots, a_n]$ (@alg:cfr-expand). I numeri razionali sono esattamente i numeri con uno sviluppo finito, e ognuno ne ha esattamente due (@prop:cfr-rational-finite).
- Le convergenti $p_n/q_n$ seguono la ricorrenza $p_n = a_n p_{n-1} + p_{n-2}$, $q_n = a_n q_{n-1} + q_{n-2}$ (@thm:cfr-recurrence). L'identità $p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$ (@prop:cfr-determinant) dà l'identità di Bézout e le soluzioni di $ax - by = c$.
- Per $x$ irrazionale lo sviluppo è infinito, le convergenti si alternano attorno a $x$ (@prop:cfr-alternating), e vale $1/(q_n(q_n + q_{n+1})) < |x - p_n/q_n| < 1/(q_n q_{n+1})$ (@thm:cfr-error).
- Le convergenti sono le migliori approssimazioni di $x$ (@thm:cfr-best-approximation). Ogni frazione con $|x - p/q| < 1/(2q^2)$ è una convergente (@thm:cfr-legendre-criterion), e $\sqrt 5$ è la costante ottimale in $|x - p/q| < 1/(c q^2)$ (@prop:cfr-hurwitz). La frazione più vicina con denominatore limitato è una convergente o una frazione intermedia (@alg:cfr-best).
- Uno sviluppo è periodico esattamente quando $x$ è un irrazionale quadratico (@prop:cfr-euler-periodic, @thm:cfr-lagrange-periodic), e puramente periodico esattamente quando $x$ è ridotto (@prop:cfr-galois). Quindi $\sqrt d = [a_0; \overline{a_1, \dots, a_{k-1}, 2a_0}]$ con un palindromo prima di $2a_0$, calcolato tra gli interi con la @prop:cfr-sqrt-algorithm.
- Lo sviluppo di $e$ ha lo schema $1, 2k, 1$, quello di $\pi$ non ha nessuno schema noto, e i quozienti parziali di quasi tutti i numeri seguono la legge di Gauss-Kuzmin (@prop:cfr-gauss-kuzmin).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $[a_0; a_1, \dots, a_n]$ | la frazione continua $a_0 + 1/(a_1 + 1/(\dots + 1/a_n))$ | @sec:cfr-finite |
| $x_k$ | il $k$-esimo quoziente completo di $x$, con $x = [a_0; a_1, \dots, a_{k-1}, x_k]$ | @sec:cfr-finite |
| $p_n/q_n$ | la $n$-esima convergente di una frazione continua, ridotta ai minimi termini | @sec:cfr-convergents |
| $x'$ | il coniugato $(P - \sqrt d)/Q$ dell'irrazionale quadratico $x = (P + \sqrt d)/Q$ | @sec:cfr-periodic |
| $\overline{a_m, \dots, a_{m+k-1}}$ | il periodo di una frazione continua periodica | @sec:cfr-periodic |
