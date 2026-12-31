---
title: Riepilogo
source: content/G8-riemannian-geometry/05-jacobi-fields/summary.md
source_hash: "6e155e0d"
translator: agent
reviewed_by: ""
---

- Le famiglie di geodetiche hanno campi di variazione con $J'' + R(J, \gamma')\gamma' = 0$, e ogni soluzione viene da una famiglia (@thm:jac-equation). Le soluzioni formano uno spazio di dimensione $2n$. Per due soluzioni $\langle J', V \rangle - \langle J, V' \rangle$ è costante (@lem:jac-wronskian).
- $d(\exp_p)_{tv}(tw)$ è il campo di Jacobi con $J(0) = 0$ e $J'(0) = w$ (@prop:jac-dexp). Per curvatura costante è $\mathrm{sn}_k(t) E(t)$ (@prop:jac-constant).
- I punti coniugati a $p$ sono i valori critici di $\exp_p$. La molteplicità è al più $n - 1$, e su una geodetica compatta ce n'è un numero finito (@thm:jac-conjugate-critical).
- $|J|^2 = t^2 - \frac{1}{3} K t^4 + O(t^5)$ (@prop:jac-taylor). Se $K \le 0$, non ci sono punti coniugati e $|J| \ge t|w|$ (@prop:jac-nonpositive).
- $U = A'A^{-1}$ soddisfa $U' + U^2 + R_\gamma = 0$ (@prop:jac-radial). Quindi $\theta^{1/(n-1)}$ è concava fino al primo punto coniugato se $\operatorname{Ric} \ge 0$ (@prop:jac-volume-density).
- Se il trasporto parallelo lungo le semirette porta $R$ in $\bar{R}$, allora $\exp_{\bar{p}} \circ \, L \circ (\exp_p)^{-1}$ è un'isometria tra palle normali (@thm:jac-cartan). Basta avere la stessa curvatura costante (@thm:jac-local-isometry).
- I campi di Killing sono campi di Jacobi (@prop:jac-killing). In $\mathbb{C}P^n$ i punti coniugati sono a $\frac{\pi}{2}$ con molteplicità $1$ e a $\pi$ con molteplicità $2n - 1$ (@ex:jac-cpn).
- I punti focali di un'ipersuperficie di $\mathbb{R}^n$ sono i suoi centri di curvatura (@ex:jac-centres).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $J$ | un campo di Jacobi lungo una geodetica | @sec:jac-equation |
| $R_\gamma$ | l'applicazione simmetrica $X \mapsto R(X, \gamma')\gamma'$ | @sec:jac-equation |
| $A'A^{-1}$ | la matrice $U$ dell'equazione radiale di curvatura | @sec:jac-volume |
| $\theta$ | la densità di volume $\det A$ | @sec:jac-volume |
