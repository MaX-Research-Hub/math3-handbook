---
title: Riepilogo
source: content/G12-lie-groups/12-lattices/summary.md
source_hash: "b9ca83c6"
translator: agent
reviewed_by: ""
---

- Un reticolo in $G$ è un sottogruppo discreto $\Gamma$ per cui $G/\Gamma$ ha una misura invariante finita $\ne 0$ (@def:mahl-lattice). Un gruppo che ha un reticolo è unimodulare (@prop:mahl-unimodular).
- Un insieme di Borel che incontra ogni classe laterale ha volume almeno $\operatorname{covol}(\Gamma)$ (@lem:mahl-count).
- $SL(2, \mathbb{Z})$ è un reticolo in $SL(2, \mathbb{R})$ con il dominio $\mathcal{F}$ di area $\frac\pi3$, e non è cocompatto (@thm:mahl-modular).
- Ogni reticolo in $\mathbb{R}^n$ ha una base nell'insieme di Siegel (@thm:mahl-siegel). L'insieme di Siegel ha volume finito, quindi $SL(n, \mathbb{Z})$ è un reticolo in $SL(n, \mathbb{R})$ (@thm:mahl-finite-volume).
- Un insieme di reticoli unimodulari ha chiusura compatta esattamente quando i loro vettori non nulli hanno un limite inferiore positivo comune per la lunghezza (@thm:mahl-mahler).
- La media di $\sum_{v \ne 0} f(v)$ su tutti i reticoli unimodulari è $\int f$, e per i vettori primitivi è $\int f/\zeta(n)$ (@thm:mahl-siegel-formula). Per $n = 2$ e $r \le 1$ un vettore più corto di $r$ compare con probabilità $3r^2/\pi$ (@eq:mahl-short).
- Se una forma quadratica a coefficienti interi non ha zeri in $\mathbb{Z}^n$ tranne $0$, allora i punti interi del suo gruppo formano un reticolo cocompatto nel gruppo (@thm:mahl-anisotropic).
- $\alpha$ è mal approssimabile esattamente quando l'orbita $g_t\Lambda_\alpha$, $t \ge 0$, è limitata in $X_2$ (@thm:mahl-dani).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{covol}(\Gamma)$ | il covolume di un sottogruppo discreto | @sec:mahl-lattices |
| $K$ | il gruppo $SO(n)$ | @sec:mahl-modular |
| $A$ | le matrici diagonali positive di determinante $1$ | @sec:mahl-modular |
| $N$ | le matrici triangolari superiori con tutti $1$ sulla diagonale | @sec:mahl-modular |
| $a_i$ | gli elementi diagonali di $a$ in $g = kan$ | @sec:mahl-modular |
| $t_i$ | i quozienti $a_i/a_{i + 1}$ | @sec:mahl-modular |
| $\rho(a)$ | la densità $\prod_{i < j} a_i/a_j$ | @sec:mahl-modular |
| $\tau(g)$ | la forma $v_2/v_1 = x + iy$ di una base del piano | @sec:mahl-modular |
| $\mathcal{F}$ | il dominio modulare | @sec:mahl-modular |
| $\mathfrak{S}$ | l'insieme di Siegel | @sec:mahl-siegel |
| $X_n$ | lo spazio $SL(n, \mathbb{R})/SL(n, \mathbb{Z})$ dei reticoli | @sec:mahl-criterion |
| $\ell(\Lambda)$ | la lunghezza del più corto vettore non nullo | @sec:mahl-criterion |
| $\lambda_1$ | la misura di probabilità invariante su $X_n$ | @sec:mahl-criterion |
| $\zeta(n)$ | $\sum_{m \ge 1} m^{-n}$ | @sec:mahl-mean-value |
| $H$ | il gruppo di una forma quadratica $Q$ | @sec:mahl-cocompact |
| $H_{\mathbb{Z}}$ | i punti interi di $H$ | @sec:mahl-cocompact |
| $\lVert x \rVert$, $c(\alpha)$ | la distanza dall'intero più vicino, e $\inf_q q\,\lVert q\alpha \rVert$ | @sec:mahl-dani |
| $\Lambda_\alpha$ | il reticolo dei vettori $(q\alpha - p, q)$ | @sec:mahl-dani |
| $g_t$ | la matrice $\operatorname{diag}(e^t, e^{-t})$ | @sec:mahl-dani |
