---
title: Riepilogo
source: content/G8-riemannian-geometry/02-levi-civita-connection/summary.md
source_hash: "ad73cb97"
translator: agent
reviewed_by: ""
---

- Una connessione associa a $X$ e a una sezione $s$ l'espressione $\nabla_X s$. È lineare rispetto alle funzioni in $X$ e obbedisce alla regola del prodotto in $s$ (@def:lcc-connection). La differenza di due connessioni è un tensore e ogni fibrato ha una connessione (@prop:lcc-affine).
- In un riferimento $\nabla_X s_j = \omega^i_j(X) s_i$ e $\nabla s = dy + \omega y$. Con un cambio di riferimento $\omega' = a^{-1} da + a^{-1} \omega a$ (@prop:lcc-connection-matrix).
- Lungo una curva esiste un'unica derivata $D_t$ (@thm:lcc-along-curve). L'equazione $D_t s = 0$ dà isomorfismi lineari $P_c$ tra le fibre (@thm:lcc-parallel-transport), e questi determinano $\nabla$ (@prop:lcc-from-transport).
- Le connessioni si estendono a somme, duali, prodotti tensoriali, omomorfismi e pullback (@prop:lcc-induced). Una connessione è metrica esattamente quando il trasporto conserva i prodotti scalari (@prop:lcc-metric).
- Le forme di curvatura sono $\Omega = d\omega + \omega \wedge \omega$ (@thm:lcc-structure). La curvatura si annulla esattamente quando esistono riferimenti paralleli vicino a ogni punto (@thm:lcc-flat).
- La curvatura è la parte verticale dei commutatori di sollevamenti orizzontali, a meno del segno (@prop:lcc-horizontal). I fibrati piatti corrispondono agli omomorfismi $\pi_1(M, p) \to \mathrm{GL}(r)$ a meno di coniugazione (@thm:lcc-flat-bundles). La forma $\operatorname{tr} \Omega$ è chiusa e la sua classe dipende solo dal fibrato (@prop:lcc-bianchi).
- Una varietà riemanniana ha esattamente una connessione metrica senza torsione (@thm:lcc-levi-civita). La calcolano l'@eq:lcc-koszul e l'@eq:lcc-christoffel. Su una sottovarietà è la parte tangenziale (@prop:lcc-submanifold).
- In un riferimento ortonormale $d\theta^i = -\omega^i_j \wedge \theta^j$ con $\omega$ antisimmetrica la determina (@thm:lcc-cartan-first). Per una metrica biinvariante e campi invarianti a sinistra, $\nabla_X Y = \frac{1}{2} [X, Y]$ (@prop:lcc-biinvariant).
- $\operatorname{Hess} f$ è la derivata del gradiente (@def:lcc-hessian) e $\operatorname{div} X$ è la traccia di $\nabla X$ (@prop:lcc-divergence). $X$ è un campo di Killing esattamente quando $\nabla X$ è antisimmetrico (@prop:lcc-killing).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\nabla_X s$ | la derivata covariante della sezione $s$ lungo $X$ | @sec:lcc-connections |
| $\omega^i_j$ | le forme di connessione in un riferimento | @sec:lcc-connections |
| $\Gamma^k_{ij}$ | i simboli di Christoffel in una carta | @sec:lcc-connections |
| $P_c$ | il trasporto parallelo lungo la curva $c$ | @sec:lcc-curves |
| $R(X, Y)$ | la curvatura di $\nabla$ | @sec:lcc-curvature |
| $\Omega^i_j$ | le forme di curvatura in un riferimento | @sec:lcc-curvature |
| $\operatorname{Hol}_p(\nabla)$ | il gruppo di olonomia in $p$ | @sec:lcc-holonomy |
| $T(X, Y)$ | la torsione di $\nabla$ | @sec:lcc-levi-civita |
| $\operatorname{Hess} f$ | l'hessiana di $f$ | @sec:lcc-frames |
