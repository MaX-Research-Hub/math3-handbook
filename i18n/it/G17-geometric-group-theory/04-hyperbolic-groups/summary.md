---
title: Riepilogo
source: content/G17-geometric-group-theory/04-hyperbolic-groups/summary.md
source_hash: "a2d5c4be"
translator: agent
reviewed_by: ""
---

- In uno spazio $\delta$-iperbolico ogni lato di un triangolo è entro $\delta$ dagli altri due (@def:hypg-hyperbolic). Un albero ha $\delta = 0$ e $\mathbb{H}^2$ ha $\delta = \log(1 + \sqrt2)$ (@prop:hypg-plane).
- Negli spazi geodetici l'@eq:hypg-four-points per quattro punti dice la stessa cosa, con un'altra costante (@prop:hypg-four-points).
- Una quasi-geodetica resta vicina a una geodetica (@thm:hypg-morse). Quindi l'iperbolicità è un invariante per quasi-isometria (@cor:hypg-invariant). Un cammino che è geodetico su tratti più lunghi di $8\delta$ è una quasi-geodetica (@thm:hypg-local-geodesic).
- Ogni gruppo iperbolico ammette una presentazione di Dehn (@thm:hypg-dehn). Quindi è finitamente presentato, la sua funzione di Dehn è al più lineare e l'algoritmo di Dehn risolve il suo problema della parola. Per un gruppo di superficie basta un solo relatore (@lem:hypg-surface-dehn).
- Un gruppo iperbolico ha un numero finito di classi di coniugio di sottogruppi finiti (@thm:hypg-finite-subgroups), e uno infinito contiene un elemento di ordine infinito (@prop:hypg-infinite-order).
- Le potenze di un elemento così, $g$, formano una quasi-geodetica, e $\langle g \rangle$ ha indice finito nel centralizzatore di $g$ (@thm:hypg-centralizer). Quindi $\mathbb{Z}^2$ non è un sottogruppo (@cor:hypg-no-plane).
- Un gruppo iperbolico è finito, oppure ha un sottogruppo $\mathbb{Z}$ di indice finito, oppure contiene un gruppo libero di rango $2$ (@thm:hypg-free-subgroup).
- Il bordo è compatto e metrizzabile, e una quasi-isometria induce un omeomorfismo tra i bordi (@prop:hypg-boundary-compact, @thm:hypg-boundary-map). È una circonferenza per un gruppo di superficie e un insieme di Cantor per un gruppo libero (@ex:hypg-boundaries).
- Per un raggio sufficientemente grande il complesso di Rips è contraibile (@thm:hypg-rips).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $N_r(A)$ | i punti a distanza al più $r$ da $A$ | @sec:hypg-slim |
| $(y \mid z)_o$ | il prodotto di Gromov di $y$ e $z$ in $o$ | @sec:hypg-slim |
| $E(g)$ | il gruppo di tutti gli $x$ tali che $xg^mx^{-1} = g^n$ per alcuni interi $m, n$ non nulli | @sec:hypg-subgroups |
| $\partial X$, $\partial G$ | il bordo di uno spazio o di un gruppo iperbolico | @sec:hypg-boundary |
| $P_r(Y)$ | il complesso di Rips con insieme dei vertici $Y$ | @sec:hypg-common |
