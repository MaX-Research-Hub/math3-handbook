---
title: Riepilogo
source: content/G2-classical-geometry/07-spherical-geometry/summary.md
source_hash: "c407b7c1"
translator: agent
reviewed_by: ""
---

- Le rette della sfera sono le circonferenze massime (@def:sph-great-circle) e due di esse si incontrano in due punti antipodali (@def:sph-antipodal, @prop:sph-great-circles-meet). La distanza $d(x, y) = \arccos \langle x, y \rangle$ soddisfa la disuguaglianza triangolare (@def:sph-distance, @thm:sph-triangle-inequality).
- Le isometrie della sfera sono le matrici ortogonali (@def:sph-isometry, @thm:sph-isometries). Ognuna è un prodotto di al massimo tre riflessioni rispetto a circonferenze massime (@def:sph-reflection, @thm:sph-three-reflections).
- Un triangolo sferico ha lati e angoli in $(0, \pi)$ (@def:sph-triangle). Tre leggi li mettono in relazione (@thm:sph-law-cosines, @thm:sph-dual-law-cosines, @thm:sph-law-sines). Il triangolo polare scambia i lati con i supplementi degli angoli (@def:sph-polar-triangle, @prop:sph-polar-duality).
- Un fuso di angolo $\alpha$ ha area $2\alpha$ (@def:sph-lune, @prop:sph-lune-area). Il teorema di Girard afferma che l'area di un triangolo sferico è il suo eccesso sferico $A + B + C - \pi$ (@def:sph-excess, @thm:sph-girard). Quindi due triangoli con angoli uguali sono congruenti (@cor:sph-no-similar) e ne segue la formula di Eulero $V - E + F = 2$ (@thm:sph-legendre-euler).
- La proiezione stereografica (@def:sph-stereographic) manda circonferenze in circonferenze e rette, e conserva gli angoli (@thm:sph-stereographic-circles, @thm:sph-stereographic-conformal).
- Il piano ellittico è la sfera con punti antipodali identificati (@def:sph-elliptic-plane). Due sue rette si incontrano esattamente in un punto (@prop:sph-elliptic-lines).
- L'@alg:sph-solve risolve un triangolo a partire dai suoi vertici usando `atan2`, e l'@alg:sph-area ne calcola l'area in due modi.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S^2$ | la sfera unitaria di $\mathbb{R}^3$, i vettori di lunghezza $1$ | @sec:sph-great-circles |
| $d(x, y)$ | la distanza sferica $\arccos \langle x, y \rangle$ di due punti della sfera unitaria | @sec:sph-great-circles |
| $\sigma_C$ | la riflessione della sfera unitaria rispetto alla circonferenza massima $C$ | @sec:sph-isometries |
