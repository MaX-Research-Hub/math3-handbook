---
title: Riepilogo
source: content/G2-classical-geometry/09-projective-maps/summary.md
source_hash: "17feee60"
translator: agent
reviewed_by: ""
---

- Una trasformazione proiettiva è l'applicazione $[v] \mapsto [Av]$ di una matrice invertibile (@def:pmap-projective-transformation). Due matrici danno la stessa applicazione esattamente quando una è un multiplo dell'altra (@prop:pmap-pgl-kernel), quindi le applicazioni formano $\mathrm{PGL}_3(F)$ (@def:pmap-pgl). Le trasformazioni affini sono le trasformazioni proiettive che mandano in sé la retta all'infinito (@prop:pmap-affine-maps).
- Quattro punti, a tre a tre non allineati, formano un riferimento, ed esiste esattamente una trasformazione proiettiva che manda un riferimento in un altro (@thm:pmap-frame). Su $\mathbb{R}$ ogni collineazione è proiettiva (@thm:pmap-fundamental). Su altri campi può comparire un automorfismo del campo (@rem:pmap-semilinear).
- Il birapporto $(A, B; C, D)$ di quattro punti di una retta non cambia con le trasformazioni proiettive (@def:pmap-cross-ratio, @thm:pmap-cross-ratio-invariant). I $24$ ordini danno sei valori (@thm:pmap-six-values). Il valore $-1$ definisce le quaterne armoniche (@def:pmap-harmonic), che si costruiscono con un quadrangolo completo (@prop:pmap-complete-quadrilateral).
- Le prospettività sono proiettive (@prop:pmap-perspectivity-projective). Tre punti fissano una trasformazione proiettiva tra rette (@thm:pmap-three-points), e ognuna di queste è prodotto di due o tre prospettività (@thm:pmap-perspectivity-product).
- Una conica proiettiva è l'insieme dei punti annullati da una matrice simmetrica invertibile (@def:pmap-projective-conic). Tutte le coniche sono proiettivamente la stessa (@thm:pmap-conic-normal-form), e $[s : t] \mapsto [s^2 : st : t^2]$ ne dà una parametrizzazione (@prop:pmap-conic-parametrization). Due fasci proiettivi generano una conica (@thm:pmap-steiner).
- La polare di $[p]$ è $[Sp]$ e sulla conica è la retta tangente (@def:pmap-polar, @prop:pmap-polar-symmetry). Il teorema di Pascal vale per sei punti di una conica (@thm:pmap-pascal) e il suo duale è il teorema di Brianchon (@thm:pmap-brianchon).
- L'@alg:pmap-four-points e l'@alg:pmap-cross-ratio calcolano su $\mathbb{F}_p$, e i test verificano il teorema di Pascal per ogni esagono inscritto nella conica con $p = 7$ e $11$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathrm{PGL}_n(F)$ | il gruppo lineare proiettivo, $\mathrm{GL}_n(F)$ modulo gli scalari | @sec:pmap-transformations |
| $(A, B; C, D)$ | il birapporto di quattro punti di una retta | @sec:pmap-cross-ratio |
| $\lvert x\, y \rvert$ | il determinante di due vettori di un piano in una base | @sec:pmap-cross-ratio |
| $C_S$ | la conica $x^{\mathsf T} S x = 0$ | @sec:pmap-conics |
| $\operatorname{adj}(P)$ | la matrice aggiunta, con $P \operatorname{adj}(P) = (\det P) I$ | @sec:pmap-compute |
