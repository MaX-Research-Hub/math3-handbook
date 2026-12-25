---
title: Riepilogo
source: content/F5-computability/14-time/summary.md
source_hash: "caf86a08"
translator: agent
reviewed_by: ""
---

- $t_M(n)$ è il caso peggiore; i programmi a registri hanno costo unitario e logaritmico (@def:pnp-time).
- P non dipende dal modello, ma il costo unitario con $\mathrm{mul}$ non è polinomiale (@thm:pnp-multitape, @thm:pnp-register-cost, @prop:pnp-unit-cost).
- L'arresto limitato sta in P in unario e non in binario, e l'aritmetica di Presburger richiede tempo doppiamente esponenziale (@prop:pnp-bounded-halting-decidable, @thm:pnp-fischer-rabin).
- NP è la classe degli insiemi $\Sigma_1$ con un limite polinomiale (@prop:pnp-np-sigma-one).
- Un'esecuzione di $T$ passi è una formula CNF con $O(T^2)$ clausole, e questo dimostra il teorema di Cook e Levin (@thm:pnp-bounded-tableau).
- La diagonalizzazione relativizza, ed esistono oracoli a favore di entrambe le risposte su P e NP (@thm:pnp-baker-gill-solovay).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $t_M(n)$ | il numero massimo di passi di $M$ su un ingresso di lunghezza $n$ | @sec:pnp-time |
| $\ell(x)$ | il numero di cifre binarie di $x$ | @sec:pnp-time |
| $\mathrm{TIME}(t)$ | gli insiemi decidibili in tempo $O(t(n))$ su un nastro | @sec:pnp-invariance |
| $\mathrm{BH}$, $\mathrm{BH}_2$ | arresto limitato, il limite in unario e in binario | @sec:pnp-feasible |
| $z_{t, x, \sigma}$ | la cella $x$ contiene $\sigma$ dopo $t$ passi | @sec:pnp-cook-levin |
| $\mathrm{P}^A$, $\mathrm{NP}^A$ | $\mathrm{P}$ e $\mathrm{NP}$ con l'oracolo $A$ | @sec:pnp-relativize |
