---
title: Riepilogo
source: content/G8-riemannian-geometry/07-second-variation/summary.md
source_hash: "b9b9153a"
translator: agent
reviewed_by: ""
---

- Per una geodetica di velocità $\ell$, la variazione seconda dell'energia è $I(V, V) + \langle Z, \gamma' \rangle |_a^b$. Per la lunghezza conta solo $V^\perp$, con il fattore $\frac{1}{\ell}$ (@thm:svar-second-variation). Se $I(V, V) < 0$ per un campo con $V(a) = 0$ e $V(b) = 0$, esistono curve più corte vicino a $\gamma$ (@cor:svar-minimum).
- Se non ci sono punti coniugati, i campi di Jacobi rendono minima $I$ con valori dati agli estremi (@lem:svar-index-lemma). Dopo il primo punto coniugato una geodetica non è più minima tra le curve vicine (@thm:svar-jacobi). Prima, lo è (@prop:svar-near).
- L'indice di una geodetica è il numero dei punti coniugati interni, con la loro molteplicità (@thm:svar-morse-index).
- Un punto di taglio è un primo punto coniugato o l'estremo di due geodetiche minime (@thm:svar-cut-characterization). L'insieme $M \setminus \operatorname{Cut}(p)$ è diffeomorfo a $\mathbb{R}^n$ e $\operatorname{Cut}(p)$ ha misura $0$ (@thm:svar-cut-domain). Due geodetiche minime verso un punto di taglio più vicino che non è coniugato si incontrano frontalmente (@lem:svar-klingenberg).
- Se $M$ è completa con $\operatorname{Ric} \ge (n-1)k > 0$, allora $M$ è compatta, $\operatorname{diam} M \le \pi/\sqrt{k}$ e $\pi_1(M)$ è finito (@thm:svar-bonnet-myers, @cor:svar-finite-group). Quindi $S^1 \times S^{n-1}$ e $T^n$ non hanno metriche con $\operatorname{Ric} > 0$.
- Sia $M$ compatta con $K > 0$. Se $n$ è pari e $M$ è orientabile, è semplicemente connessa. Se $n$ è dispari, è orientabile (@thm:svar-synge). Le sottovarietà regolari compatte totalmente geodetiche con $\dim A + \dim B \ge n$ si incontrano (@thm:svar-frankel).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $I(V, W)$ | la forma indice di una geodetica | @sec:svar-second |
| $\mathcal{V}$ | i campi normali lungo $\gamma$ che sono $0$ agli estremi | @sec:svar-second |
| $i(\gamma)$ | l'indice di una geodetica | @sec:svar-index |
| $c(\xi)$ | la distanza di taglio nella direzione $\xi$ | @sec:svar-cut |
| $\operatorname{Cut}(p)$ | il luogo di taglio di $p$ | @sec:svar-cut |
| $\Omega_p$ | il dominio interno al luogo di taglio in $T_pM$ | @sec:svar-cut |
| $\operatorname{diam} M$ | il diametro | @sec:svar-bonnet-myers |
