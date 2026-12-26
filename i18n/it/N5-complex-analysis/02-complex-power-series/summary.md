---
title: Riepilogo
source: content/N5-complex-analysis/02-complex-power-series/summary.md
source_hash: "e4b55164"
translator: agent
reviewed_by: ""
---

- Una serie di potenze $\sum a_n (z - c)^n$ converge assolutamente nel suo disco di convergenza $|z - c| < R$, con $1/R = \limsup |a_n|^{1/n}$ (@thm:cps-cauchy-hadamard). Sulla circonferenza può accadere di tutto (@ex:cps-boundary).
- La somma di una serie di potenze è olomorfa nel suo disco, e $a_n = f^{(n)}(c)/n!$ (@thm:cps-holomorphic, @prop:cps-coefficients).
- L'esponenziale soddisfa $e^{z + w} = e^z e^w$ ed $e^{x + iy} = e^x(\cos y + i \sin y)$. I suoi periodi sono $2\pi i \mathbb{Z}$ (@thm:cps-exp-add, @prop:cps-euler-formula, @thm:cps-exp-periodic). L'@alg:cps-exp lo calcola per $|z|$ grande.
- Il seno e il coseno complessi hanno solo zeri reali (@prop:cps-trig-zeros).
- Due rami del logaritmo su una regione differiscono di $2\pi i k$, e $L'(z) = 1/z$ (@thm:cps-branches). Il logaritmo principale vive nel piano tagliato, e nessun ramo esiste su $\mathbb{C} \setminus \{0\}$ (@prop:cps-no-global-log).
- Le potenze sono $z^a = e^{a L(z)}$ per un ramo $L$, e $(1 + z)^a = \sum \binom{a}{n} z^n$ per $|z| < 1$ (@def:cps-power, @prop:cps-binomial).
- Una serie di potenze è analitica nel suo disco (@thm:cps-recentering), e le funzioni analitiche sono olomorfe (@cor:cps-analytic-holomorphic).
