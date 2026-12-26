---
title: Riepilogo
source: content/N5-complex-analysis/13-elliptic/summary.md
source_hash: "5614af84"
translator: agent
reviewed_by: ""
---

- Un reticolo è $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ con $\omega_2/\omega_1 \notin \mathbb{R}$. Una funzione ellittica è una funzione meromorfa che ha ogni $\omega \in \Lambda$ come periodo. È una funzione sul toro complesso $\mathbb{C}/\Lambda$, e in un parallelogramma fondamentale c'è un punto di ciascuna classe (@def:ell-lattice, @def:ell-elliptic-function, @def:ell-fundamental-parallelogram, @def:ell-torus).
- I teoremi di Liouville affermano quattro cose. Una funzione ellittica priva di poli è costante; i residui in un parallelogramma hanno somma $0$; zeri e poli hanno lo stesso numero, l'ordine. La somma degli zeri meno la somma dei poli appartiene a $\Lambda$. Non esiste funzione ellittica di ordine $1$ (@thm:ell-liouville-constant, @thm:ell-residue-sum, @thm:ell-zeros-poles, @thm:ell-abel, @cor:ell-no-order-one).
- La serie $\sum' |\omega|^{-s}$ converge per $s > 2$ (@prop:ell-lattice-sum). La funzione $\wp(z) = z^{-2} + \sum' ((z - \omega)^{-2} - \omega^{-2})$ è pari ed ellittica di ordine $2$, con serie di Laurent $z^{-2} + \sum (2n + 1) G_{2n+2} z^{2n}$ (@def:ell-wp, @thm:ell-wp-elliptic, @def:ell-eisenstein, @prop:ell-wp-laurent).
- Vale $\wp'^2 = 4\wp^3 - g_2\wp - g_3$ con $g_2 = 60 G_4$, $g_3 = 140 G_6$ (@thm:ell-differential-equation). I valori $e_1, e_2, e_3$ nei semiperiodi sono le radici distinte del polinomio (@prop:ell-distinct-roots). Ogni funzione ellittica è della forma $R_1(\wp) + \wp' R_2(\wp)$ (@thm:ell-rational-in-wp).
- L'applicazione $z \mapsto (\wp(z), \wp'(z))$ è una biiezione dal toro sulla curva ellittica $y^2 = 4x^3 - g_2 x - g_3$ con un punto all'infinito (@def:ell-elliptic-curve, @prop:ell-torus-curve). Il teorema di addizione fornisce $\wp(z + w)$, e la costruzione con la corda rende la curva un gruppo isomorfo a $\mathbb{C}/\Lambda$ (@thm:ell-addition, @eq:ell-group-law).
- La funzione $\wp$ inverte l'integrale ellittico $\int dt/\sqrt{4t^3 - g_2 t - g_3}$, e i semiperiodi sono integrali completi (@def:ell-elliptic-integral, @eq:ell-inversion). Il periodo di un pendolo è $4\sqrt{L/g} \, K(\sin\frac{\theta_0}{2})$ (@eq:ell-pendulum).
- La media aritmetico-geometrica converge quadraticamente, e $\int_0^{\pi/2} (a^2\cos^2\varphi + b^2\sin^2\varphi)^{-1/2} d\varphi = \pi/(2M(a, b))$. Fornisce $K(k)$ e i periodi reali in pochi passi (@def:ell-agm, @thm:ell-agm-period, @eq:ell-half-period).
- I reticoli a meno di similitudine sono i punti di $\mathbb{H}$ a meno del gruppo modulare $\mathrm{SL}_2(\mathbb{Z})$, con dominio fondamentale $|\operatorname{Re}\tau| \le \frac12$, $|\tau| \ge 1$ (@def:ell-modular-group, @prop:ell-similar-lattices, @prop:ell-fundamental-domain). L'invariante $j$, cioè $1728 g_2^3/(g_2^3 - 27 g_3^2)$ li classifica, e ogni curva ellittica viene da un reticolo (@def:ell-j-invariant, @thm:ell-uniformization).
