---
title: Riepilogo
source: content/N1-calculus/15-power-series/summary.md
source_hash: "7ca13101"
translator: agent
reviewed_by: ""
---

- Una serie di potenze $\sum c_n (x - a)^n$ converge assolutamente dentro un raggio $R$ e fuori diverge (@def:radius-of-convergence, @prop:ps-radius). Ogni estremo va controllato a parte.
- Il raggio è $R = 1/\limsup \sqrt[n]{|c_n|}$ (@thm:cauchy-hadamard), e $R = \lim |c_n/c_{n+1}|$ quando questo limite esiste (@prop:ps-ratio-radius).
- Su ogni intervallo chiuso $[a - r, a + r]$ con $r < R$ la serie converge uniformemente, quindi la sua somma è continua nell'intervallo aperto di convergenza (@thm:ps-uniform).
- Una serie di potenze si può derivare e integrare termine a termine dentro il suo raggio, e le nuove serie hanno lo stesso raggio (@thm:power-series-differentiable, @prop:ps-integrate). La somma è liscia e $c_n = f^{(n)}(a)/n!$ (@cor:ps-smooth), quindi i coefficienti sono unici.
- La serie di Taylor di una funzione liscia $f$ in $a$ è $\sum f^{(n)}(a)(x - a)^n/n!$ (@def:taylor-series). Converge a $f$ quando le derivate crescono al massimo come $M K^n$ (@thm:taylor-series-converges). Una funzione liscia può non essere analitica: $e^{-1/x^2}$ ha serie di Taylor 0 in 0 (@ex:ps-flat).
- Per un $\alpha$ razionale e $|x| < 1$, $(1 + x)^\alpha = \sum \binom{\alpha}{n} x^n$ (@thm:binomial-series). Permette di calcolare le radici in fretta, come $\sqrt 2 = \frac75 \sqrt{1 + 1/49}$.
- Se $\sum c_n$ converge, allora $\sum c_n x^n \to \sum c_n$ per $x \to 1^-$ (@thm:abel). Quindi $1 - \frac12 + \frac13 - \cdots = \ln 2$ e $1 - \frac13 + \frac15 - \cdots = \frac{\pi}{4}$. Il viceversa è falso.
- La formula di Machin e l'aritmetica con interi, con una stima dell'errore dimostrata, danno 1000 cifre di $\pi$ con 934 termini (@alg:machin, @prop:ps-machin-correct).
- Dentro il raggio minore, il prodotto di due serie di potenze è la serie di potenze con i coefficienti del prodotto di Cauchy (@prop:ps-product), e i coefficienti di $1/g$ si ricavano dall'@eq:ps-reciprocal.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\binom{\alpha}{n}$ | il coefficiente binomiale di un numero reale $\alpha$ e di un intero $n \ge 0$ | @sec:ps-binomial |
