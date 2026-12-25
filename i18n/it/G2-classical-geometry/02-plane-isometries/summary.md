---
title: Riepilogo
source: content/G2-classical-geometry/02-plane-isometries/summary.md
source_hash: "3d9fcf20"
translator: agent
reviewed_by: ""
---

- Un'isometria del piano conserva le distanze (@def:ipl-isometry). Trasforma le rette in rette (@lem:ipl-lines-to-lines) ed è determinata dalle immagini di tre punti non allineati (@thm:ipl-three-point).
- La riflessione rispetto a una retta scambia i due lati della retta (@def:ipl-reflection). Ogni isometria è prodotto di al massimo tre riflessioni, quindi è una biiezione (@thm:ipl-three-reflections), e due triangoli con gli stessi lati differiscono esattamente per un'isometria (@cor:ipl-triangles).
- Ogni isometria è un'applicazione $x \mapsto Ax + b$ con $A$ nel gruppo ortogonale $O(2)$ (@thm:ipl-affine, @def:ipl-orthogonal-group). Gli elementi di $O(2)$ sono le matrici di rotazione $R_\theta$ e le matrici di riflessione $S_\varphi$ (@prop:ipl-o2). Il gruppo euclideo $E(2)$ è il prodotto semidiretto $\mathbb{R}^2 \rtimes O(2)$ (@def:ipl-euclidean-group, @prop:ipl-semidirect).
- Un'isometria è diretta quando $\det A = 1$ ed opposta quando $\det A = -1$ (@def:ipl-direct). Un prodotto di un numero pari di riflessioni è diretto, e di un numero dispari è opposto (@cor:ipl-orientation).
- Due riflessioni danno una traslazione o una rotazione (@prop:ipl-two-reflections). Ogni isometria è l'identità, una traslazione, una rotazione, una riflessione o una glissoriflessione (@def:ipl-glide, @thm:ipl-chasles).
- Due rotazioni danno una rotazione o una traslazione (@prop:ipl-rotation-product). Il coniugio sposta il centro, l'asse o il vettore come dice l'applicazione che coniuga (@prop:ipl-conjugation). Un gruppo finito di isometrie è ciclico o diedrale e fissa un punto (@thm:ipl-leonardo).
- Una similitudine moltiplica tutte le distanze per un rapporto $k$, ed è un'applicazione $x \mapsto kAx + b$ (@def:ipl-similarity, @prop:ipl-similarity-form). Per $k \ne 1$ ha un centro unico (@thm:ipl-similarity-fixed-point). Nei numeri complessi le similitudini dirette sono $z \mapsto az + b$ e quelle opposte sono $z \mapsto a\overline{z} + b$ (@prop:ipl-complex-form).
- Con dati razionali esatti un programma determina il tipo di un'isometria (@alg:ipl-classify) e una lista di riflessioni più corta possibile (@alg:ipl-decompose).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\tau_{\mathbf{v}}$ | la traslazione di vettore $\mathbf{v}$ | @sec:ipl-isometries |
| $\rho_{P, \theta}$ | la rotazione di centro $P$ e angolo $\theta$ | @sec:ipl-isometries |
| $\sigma_\ell$ | la riflessione rispetto alla retta $\ell$ | @sec:ipl-reflections |
| $O(2)$ | il gruppo ortogonale delle matrici $2 \times 2$ | @sec:ipl-affine |
| $SO(2)$ | il gruppo ortogonale speciale delle matrici $2 \times 2$ | @sec:ipl-affine |
| $E(2)$ | il gruppo euclideo del piano | @sec:ipl-affine |
| $\delta_{C, k}$ | l'omotetia di centro $C$ e fattore $k$ | @sec:ipl-similarities |
