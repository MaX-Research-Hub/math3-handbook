---
title: Riepilogo
source: content/G8-riemannian-geometry/04-curvature/summary.md
source_hash: "95553702"
translator: agent
reviewed_by: ""
---

- Le derivate seconde di $g$ in un punto lasciano $\frac{1}{12} n^2(n^2-1)$ numeri che nessuna scelta di coordinate elimina. Sono le componenti di $R$ (@prop:rcur-dimension), con le simmetrie della @prop:rcur-symmetries.
- $R = 0$ esattamente quando $M$ è localmente isometrica a $\mathbb{R}^n$ (@thm:rcur-flat).
- Le curvature sezionali determinano $R$ (@prop:rcur-sectional-determines). Gli spazi $S^n$, $\mathbb{R}^n$ e $\mathbb{H}^n$ hanno $K = 1$, $0$ e $-1$ (@ex:rcur-models).
- $\operatorname{Ric}$ e $\operatorname{scal}$ sono tracce di $R$, e $\operatorname{div} \operatorname{Ric} = \frac{1}{2} d \operatorname{scal}$ (@thm:rcur-bianchi). Per $n \ge 3$ una curvatura che dipende solo dal punto è costante (@thm:rcur-schur). $R = P \odot g + W$ (@prop:rcur-decomposition).
- In coordinate normali $g_{ij} = \delta_{ij} - \frac{1}{3} R_{iklj} x^k x^l + O(|x|^3)$ (@thm:rcur-normal-expansion). Le palle piccole hanno rapporto di volumi $1 - \frac{\operatorname{scal}}{6(n+2)} r^2 + O(r^4)$ (@cor:rcur-small-balls).
- $K_M = K_N + \langle \mathrm{II}(u, u), \mathrm{II}(v, v) \rangle - |\mathrm{II}(u, v)|^2$ (@thm:rcur-gauss-codazzi). $K(\sigma)$ è la curvatura gaussiana di $\exp_p(\sigma)$ in $p$ (@cor:rcur-riemann-meaning).
- $\Omega = d\omega + \omega \wedge \omega$ calcola $K$ in un riferimento (@thm:rcur-cartan-second), per esempio per $dr^2 + f^2 g_N$ (@prop:rcur-warped). Per $e^{2u} g$ vedi la @prop:rcur-conformal.
- Le metriche biinvarianti hanno $K = \frac{1}{4} |[X, Y]|^2$ (@prop:rcur-biinvariant). Una submersione riemanniana non abbassa la curvatura dei piani orizzontali (@thm:rcur-oneill). $\mathbb{C}P^n$ ha $K$ che va da $1$ a $4$ (@cor:rcur-cpn).
- $\int_M K \, dA = 2\pi \chi(M)$ per ogni metrica su una superficie compatta (@thm:rcur-gauss-bonnet).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R(X, Y, Z, W)$ | il tensore di curvatura come forma $4$-lineare | @sec:rcur-tensor |
| $R_{ijkl}$ | le sue componenti in una carta | @sec:rcur-tensor |
| $K(\sigma)$ | la curvatura sezionale del piano $\sigma$ | @sec:rcur-sectional |
| $\operatorname{Ric}$ | la curvatura di Ricci | @sec:rcur-ricci |
| $\operatorname{scal}$ | la curvatura scalare | @sec:rcur-ricci |
| $h \odot k$ | la forma @eq:rcur-odot da due forme simmetriche | @sec:rcur-ricci |
| $W$ | il tensore di curvatura di Weyl | @sec:rcur-ricci |
| $\mathrm{II}(X, Y)$ | la seconda forma fondamentale | @sec:rcur-submanifolds |
| $\vec{H}$ | il vettore curvatura media | @sec:rcur-submanifolds |
