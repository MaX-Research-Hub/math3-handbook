---
title: Riepilogo
source: content/N1-calculus/14-function-series/summary.md
source_hash: "446f839b"
translator: agent
reviewed_by: ""
---

- $f_n \to f$ puntualmente su $D$ quando $f_n(x) \to f(x)$ per ogni $x \in D$ (@def:pointwise-convergence). I limiti puntuali preservano somme, prodotti e disuguaglianze (@prop:fs-pointwise-keeps), ma non la continuità ($x^n$), gli integrali (le tende $g_n$) né le derivate ($x^n/n$).
- $f_n \to f$ uniformemente su $D$ quando un unico $N$ va bene per tutti gli $x \in D$ (@def:uniform-convergence), cioè quando $\lVert f_n - f \rVert_D \to 0$ rispetto alla norma uniforme $\lVert g \rVert_D = \sup_D |g|$ (@def:uniform-norm, @prop:fs-uniform-norm). Per escluderla, trova punti $x_n$ con $|f_n(x_n) - f(x_n)| \ge \varepsilon$.
- Criterio di Cauchy: $(f_n)$ converge uniformemente se e solo se $|f_n(x) - f_m(x)| < \varepsilon$ per tutti $m, n \ge N$ e per tutti $x$ (@prop:uniform-cauchy).
- Un limite uniforme di funzioni continue è continuo (@thm:uniform-limit-continuous). Dini: una successione monotona di funzioni continue con limite puntuale continuo su $[a, b]$ converge uniformemente (@prop:fs-dini).
- Integrali: $\big|\int_a^b f_n - \int_a^b f\big| \le (b - a)\lVert f_n - f \rVert$ per $f_n$ continue (@thm:uniform-limit-integral). Derivate: se $f_n' \to g$ uniformemente e $(f_n(c))$ converge, allora $f_n \to f$ uniformemente con $f' = g$ (@thm:uniform-limit-derivative). La convergenza uniforme di $f_n$ da sola non dice nulla sulle $f_n'$.
- criterio M: $|u_k| \le M_k$ su $D$ con $\sum M_k$ convergente dà la convergenza uniforme di $\sum u_k$, con errore di $s_n$ al massimo $\sum_{k > n} M_k$ (@thm:weierstrass-m-test). La somma si può poi integrare e, con una stima anche per $u_k'$, derivare termine a termine (@cor:fs-termwise).
- La funzione di Takagi $T(x) = \sum s(2^k x)/2^k$ è continua e non ha derivata in nessun punto (@thm:fs-takagi-nowhere): le sue pendenze sugli intervalli diadici cambiano di un intero dispari a ogni passo.
- I polinomi di Bernstein $B_n f$ (@def:bernstein-polynomial) convergono uniformemente a ogni $f$ continua su $[0, 1]$, grazie alle tre somme del @lem:fs-bernstein-moments. Quindi ogni funzione continua su $[a, b]$ è limite uniforme di polinomi (@thm:weierstrass-approximation). L'algoritmo di de Casteljau calcola $B_n f(x)$ con medie ponderate ripetute (@alg:bernstein).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lVert g \rVert_D$ | la norma uniforme $\sup_{x \in D} \lvert g(x) \rvert$ di una funzione limitata $g$ | @sec:fs-uniform |
| $B_n f$ | il polinomio di Bernstein di grado $n$ di $f$ | @sec:fs-approximation |
| $b_{n,k}$ | il polinomio della base di Bernstein $\binom nk x^k (1 - x)^{n-k}$ | @sec:fs-approximation |
