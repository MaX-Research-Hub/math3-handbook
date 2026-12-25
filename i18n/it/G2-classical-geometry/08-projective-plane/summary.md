---
title: Riepilogo
source: content/G2-classical-geometry/08-projective-plane/summary.md
source_hash: "bff96705"
translator: agent
reviewed_by: ""
---

- Un piano affine diventa un piano più grande quando a ogni classe di rette parallele si aggiunge un punto all'infinito, e questi punti formano la retta all'infinito (@def:rpp-point-at-infinity). Per $\mathbb{R}^2$ questa è l'insieme delle rette per $0$ in $\mathbb{R}^3$.
- Lo spazio proiettivo $\mathbf{P}(V)$ ha come punti i sottospazi di dimensione $1$ di $V$ (@def:rpp-projective-space). In $\mathbf{P}^2(F)$ la congiungente di due punti e l'intersezione di due rette sono prodotti vettoriali (@thm:rpp-join-meet), e tre punti sono allineati quando un determinante è $0$ (@thm:rpp-collinear-det). Le carte affini coprono il piano (@def:rpp-affine-chart).
- Un piano proiettivo soddisfa P1, P2 e P3 (@def:rpp-projective-plane). Uno finito ha un ordine $n$, con $n + 1$ punti su ogni retta e $n^2 + n + 1$ punti in tutto (@thm:rpp-counts, @def:rpp-order). Il piano di Fano è $\mathbf{P}^2(\mathbb{F}_2)$ (@prop:rpp-fano).
- Un piano affine con i suoi punti all'infinito è un piano proiettivo, e un piano proiettivo senza una retta è un piano affine (@thm:rpp-affine-completion).
- Il duale di un piano proiettivo è un piano proiettivo, quindi il duale di ogni teorema è un teorema (@thm:rpp-duality).
- Il teorema di Desargues vale in $\mathbf{P}^2(F)$ (@thm:rpp-desargues), nello spazio con la sola incidenza (@prop:rpp-desargues-space), e vale anche il suo inverso (@cor:rpp-dual-desargues). Il piano di Moulton non è desarguesiano (@thm:rpp-moulton).
- Il teorema di Pappo vale in $\mathbf{P}^2(F)$ (@thm:rpp-pappus) e implica il teorema di Desargues (@thm:rpp-hessenberg). Su un anello a divisione vale esattamente quando l'anello è commutativo (@thm:rpp-pappus-commutative), quindi non vale sui quaternioni.
- $\mathbb{RP}^2$ è un disco con punti opposti del bordo incollati. Una retta non lo separa (@prop:rpp-line-not-separating), e ogni retta ha un nastro di Möbius attorno a sé.
- L'@alg:rpp-join-meet e l'@alg:rpp-enumerate eseguono calcoli in $\mathbf{P}^2(\mathbb{F}_p)$, e i test verificano i due teoremi su ogni configurazione di piani piccoli.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbf{P}(V)$ | lo spazio proiettivo dello spazio vettoriale $V$ | @sec:rpp-homogeneous |
| $\mathbf{P}^2(F)$ | il piano proiettivo sul campo $F$ | @sec:rpp-homogeneous |
| $[x : y : z]$ | il punto di $\mathbf{P}^2(F)$ generato da $(x, y, z)$ | @sec:rpp-homogeneous |
| $\mathbb{RP}^2$ | il piano proiettivo reale $\mathbf{P}^2(\mathbb{R})$ | @sec:rpp-homogeneous |
| $AB \cap A'B'$ | il punto comune delle rette $AB$ e $A'B'$ | @sec:rpp-desargues-pappus |
