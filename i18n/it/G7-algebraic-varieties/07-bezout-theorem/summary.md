---
title: Riepilogo
source: content/G7-algebraic-varieties/07-bezout-theorem/summary.md
source_hash: "4da18f02"
translator: agent
reviewed_by: ""
---

- Il numero d'intersezione $i_p(F, G)$ è la dimensione dell'anello locale del piano in $p$ modulo $F$ e $G$ (@def:bzt-number). È finito esattamente quando nessuna componente comune passa per $p$ (@prop:bzt-finite).
- Sette regole lo determinano e formano un algoritmo (@thm:bzt-rules, @alg:bzt-number).
- In un punto liscio di $F$ è l'ordine di $G$ (@prop:bzt-order). In generale $i_p(F, G) \ge m_p(F)\,m_p(G)$, con uguaglianza esattamente quando non esiste una tangente comune (@prop:bzt-multiplicities).
- Due curve di gradi $d$ ed $e$ senza una componente comune soddisfano $\sum_p i_p(F, G) = de$ (@thm:bzt-bezout). Il risultante raccoglie i numeri sulle rette per un punto (@prop:bzt-resultant).
- Le curve lisce sono irriducibili (@cor:bzt-smooth-irreducible). Una curva irriducibile di grado $d$ soddisfa $\sum_p \frac{1}{2}m_p(m_p - 1) \le \frac{1}{2}(d - 1)(d - 2)$ (@prop:bzt-singular-bound).
- In caratteristica $0$ una curva liscia di grado $d \ge 2$ ha $3d(d - 2)$ flessi, contati con molteplicità (@cor:bzt-flexes).
- Una forma $H$ è della forma $AF + BG$ esattamente quando appartiene all'ideale di $F$ e $G$ in ogni punto comune (@thm:bzt-noether). Per i punti lisci di $F$ questo dà una disuguaglianza tra numeri (@cor:bzt-noether-smooth).
- Se due cubiche si incontrano in nove punti distinti, ogni cubica per otto di essi passa per il nono (@thm:bzt-cayley-bacharach).
- Il polinomio di Hilbert $P_X$ ha grado $\dim X$ e coefficiente direttore $\deg X/(\dim X)!$ (@prop:bzt-hilbert-dimension, @def:bzt-degree).
- Una forma di grado $e$ non nulla su una varietà irriducibile $X$ la taglia in componenti i cui gradi, con molteplicità, sommano a $e \cdot \deg X$ (@thm:bzt-hypersurface). Una sezione lineare generale di dimensione $0$ ha $\deg X$ punti (@prop:bzt-linear-section).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $(F, G)_p$ | l'ideale di $F$ e $G$ nell'anello locale $\mathcal{O}_p$ del piano | @sec:bzt-number |
| $i_p(F, G)$, $i_p(f, g)$ | il numero d'intersezione in $p$ | @sec:bzt-number |
| $S_m$, $A_m$ | le parti di grado $m$ di $S$ e di $S/(F, G)$ | @sec:bzt-theorem |
| $\operatorname{Res}_y(F, G)$ | il risultante rispetto a $y$ | @sec:bzt-theorem |
| $P_X$ | il polinomio di Hilbert di $X$ | @sec:bzt-degree |
| $\deg X$ | il grado di $X$ | @sec:bzt-degree |
| $M(-a)$ | il modulo graduato $M$ con i gradi spostati di $a$ | @sec:bzt-degree |
| $i_Z(X, F)$ | la molteplicità della componente $Z$ di $X \cap V(F)$ | @sec:bzt-degree |
