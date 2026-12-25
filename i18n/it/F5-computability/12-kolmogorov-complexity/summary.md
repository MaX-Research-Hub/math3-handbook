---
title: Riepilogo
source: content/F5-computability/12-kolmogorov-complexity/summary.md
source_hash: "f6669acd"
translator: agent
reviewed_by: ""
---

- $C(x)$ è la lunghezza del più breve programma di $U$ per $x$. Il teorema di invarianza la rende indipendente da $U$ a meno di una costante (@def:kolm-complexity, @thm:kolm-invariance, @prop:kolm-upper).
- Esistono $2^n - 1$ programmi più corti di $n$, quindi esistono stringhe incomprimibili e la maggior parte delle stringhe è vicina a essere incomprimibile (@def:kolm-incompressible, @thm:kolm-incompressible, @alg:kolm-count).
- Il paradosso di Berry mostra che ogni limite inferiore calcolabile di $C$ è limitato. $C$ è calcolabile dall'alto (@thm:kolm-uncomputable, @prop:kolm-from-above).
- Una teoria r.e. coerente $T \supseteq \mathsf{Q}$ dimostra $C(x) > L$ solo per $L < L_T$ (@thm:kolm-chaitin).
- Le macchine senza prefissi soddisfano la disuguaglianza di Kraft. I primi $n$ bit di $\Omega$ decidono l'arresto per i programmi di lunghezza al massimo $n$ (@def:kolm-prefix-free, @prop:kolm-kraft, @def:kolm-omega, @thm:kolm-omega-halting).
- Le stringhe incomprimibili dimostrano che ci sono infiniti primi e che un nastro richiede $n^2$ passi per i palindromi (@prop:kolm-primes, @thm:kolm-palindromes).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathrm{str}(n)$, $\mathrm{num}(x)$ | la stringa numero $n$, il numero della stringa $x$ | @sec:kolm-descriptions |
| $\hat{s}$ | il codice $1^{\lvert s \rvert} 0 s$ | @sec:kolm-descriptions |
| $C_M(x)$, $C(x)$ | la complessità per $M$ e per $U$ | @sec:kolm-descriptions |
| $C_s(x)$ | l'approssimazione di $C(x)$ nella fase $s$ | @sec:kolm-uncomputable |
| $L_T$ | il limite del teorema di Chaitin per $T$ | @sec:kolm-chaitin |
| $K_M(x)$, $K(x)$ | la complessità prefissa | @sec:kolm-prefix |
| $\Omega_M$, $\Omega$ | la probabilità di arresto | @sec:kolm-prefix |
