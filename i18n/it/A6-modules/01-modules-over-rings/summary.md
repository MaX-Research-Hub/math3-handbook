---
title: Riepilogo
source: content/A6-modules/01-modules-over-rings/summary.md
source_hash: "a198e671"
translator: agent
reviewed_by: ""
---

- Un $\mathbb{Z}/n$-modulo è un gruppo abeliano annullato da $n$ (@prop:lmod-zn-modules). Un $k[x]$-modulo è uno spazio con una matrice, e un $k[x, y]$-modulo è uno spazio con due matrici che commutano, a meno di coniugio simultaneo (@prop:lmod-commuting-pairs). Su $\mathbb{F}_2^2$ ci sono $88$ coppie di matrici che commutano in $28$ classi.
- Un modulo sinistro su un anello qualsiasi soddisfa $(rs)m = r(sm)$ (@def:lmod-left-module). Gli esempi sono le colonne su $M_n(k)$, che non hanno sottomoduli diversi da $0$ e $k^n$, e i moduli su $k[G]$, che sono rappresentazioni di $G$ (@prop:lmod-group-action). I quaternioni formano un modulo, e così $k[x]$ sull'algebra di Weyl, che non ha alcun modulo di dimensione finita non nullo in caratteristica $0$ (@prop:lmod-weyl-no-finite).
- Un modulo destro soddisfa $m(rs) = (mr)s$ ed è un modulo sinistro sull'anello opposto $R^{\mathrm{op}}$ (@prop:lmod-right-is-left). Un bimodulo porta un'azione sinistra e un'azione destra che commutano (@def:lmod-bimodule).
- Sottomoduli, quozienti, i teoremi di isomorfismo e somme dirette funzionano su un anello qualsiasi. Ma $\operatorname{Hom}_R(M, N)$ è solo un gruppo abeliano, e $m \mapsto rm$ è un omomorfismo solo per $r$ nel centro.
- $\operatorname{End}_R(R) \cong R^{\mathrm{op}}$ (@thm:lmod-end-of-r) e $\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$ (@thm:lmod-end-free). Gli idempotenti di $\operatorname{End}_R(M)$ corrispondono alle scomposizioni $M = N \oplus K$ (@thm:lmod-summands-idempotents). L'@alg:lmod-commutant calcola il commutante di un elenco di matrici, e l'@alg:lmod-submodules elenca i sottomoduli di un modulo finito.
- Una rappresentazione di un quiver è un modulo sulla sua algebra dei cammini (@prop:lmod-quiver-modules). Le rappresentazioni di una freccia sono somme di tre indecomponibili, contate dal rango (@prop:lmod-two-vertex).
- Un anello con un omomorfismo in un anello a divisione ha numero di base invariante (@thm:lmod-ibn-division), così come ogni anello commutativo non nullo. L'anello degli endomorfismi di uno spazio di dimensione numerabile ha $R \cong R^2$ (@prop:lmod-no-ibn).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| ${}_RM$ | un $R$-modulo sinistro $M$ | @sec:lmod-left |
| $M_R$ | un $R$-modulo destro $M$ | @sec:lmod-right |
| ${}_RM_S$ | un $(R, S)$-bimodulo $M$ | @sec:lmod-right |
| $V_A$ | il $k[x]$-modulo della matrice $A$ | @sec:lmod-concrete |
| $k[G]$ | l'algebra di gruppo di un gruppo $G$ su $k$ | @sec:lmod-left |
| $\mathbb{H}$ | i quaternioni | @sec:lmod-left |
| $A_1(k)$ | l'algebra di Weyl su $k$ | @sec:lmod-left |
| $T_2(k)$ | le matrici $2 \times 2$ triangolari superiori | @sec:lmod-left |
| $R^{\mathrm{op}}$ | l'anello opposto di $R$, con il prodotto $r * s = sr$ | @sec:lmod-right |
| $\operatorname{End}_R(M)$ | l'anello degli endomorfismi di $M$ | @sec:lmod-endomorphisms |
| $\rho_a$ | moltiplicazione a destra per $a$ | @sec:lmod-endomorphisms |
| $S'$, $S''$ | il commutante e il doppio commutante di un insieme di matrici | @sec:lmod-endomorphisms |
| $kQ$ | l'algebra dei cammini di un quiver $Q$ su $k$ | @sec:lmod-quivers |
