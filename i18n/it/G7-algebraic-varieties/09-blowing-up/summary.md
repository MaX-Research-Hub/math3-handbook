---
title: Riepilogo
source: content/G7-algebraic-varieties/09-blowing-up/summary.md
source_hash: "c826639a"
translator: agent
reviewed_by: ""
---

- Lo scoppiamento di un punto sostituisce il punto con l'insieme delle sue direzioni. Per il piano ha due carte, $(x, y_1) \mapsto (x, xy_1)$ e $(x_1, y) \mapsto (x_1y, y)$ (@def:blw-plane, @def:blw-variety).
- In un punto liscio di una superficie lo scoppiamento è di nuovo liscio, ed $E$ è isomorfa a $\mathbb{P}^1$ (@prop:blw-local).
- La trasformata stretta di $f$ è $f_1 = f(x, xy_1)/x^m$. Incontra $E$ nelle direzioni delle rette tangenti (@prop:blw-strict).
- Per $X \subseteq \mathbb{A}^n$ l'insieme eccezionale è formato dalle rette del cono tangente. Il cono usa le parti più basse di tutti gli elementi di $I(X)$ (@thm:blw-tangent-cone).
- Un numero finito di scoppiamenti rende liscia una curva piana senza fattori ripetuti, in ogni caratteristica. Ogni passo abbassa $\delta$ di $m(m - 1)/2$ (@thm:blw-resolution). Se $\operatorname{char} k \ne 2$, il tipo $A_n$ diventa $A_{n - 2}$ (@prop:blw-double).
- Se $F$ e $G$ non hanno una componente comune per $p$, allora $i_p(F, G) = \sum_q m_q(F)m_q(G)$ su $p$ e i suoi punti infinitamente vicini (@thm:blw-noether).
- In caratteristica $0$ una curva irriducibile di grado $d$ ha genere geometrico $(d - 1)(d - 2)/2 - \sum_q m_q(m_q - 1)/2$ (@thm:blw-genus).
- La trasformazione di Cremona quadratica è composta da tre scoppiamenti seguiti da tre contrazioni (@prop:blw-cremona). Una quadrica con un punto scoppiato è un piano con due punti scoppiati (@prop:blw-quadric).
- Su un piano con $r$ punti scoppiati due curve senza componenti comuni hanno $dd' - \sum_i m_im_i'$ punti in comune, contati con molteplicità (@thm:blw-classes).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\widetilde{X}$, $\sigma$ | lo scoppiamento di una varietà $X$ in un punto, e la sua applicazione su $X$ | @sec:blw-point |
| $E$, $E_i$ | la curva eccezionale di uno scoppiamento, e quella sopra $p_i$ | @sec:blw-point |
| $\widetilde{C}$ | la trasformata stretta di una curva $C$ | @sec:blw-strict |
| $C_0X$ | il cono tangente di $X$ in $0$ | @sec:blw-strict |
| $f_*$ | la parte più bassa di $f$ nell'origine | @sec:blw-strict |
| $\delta(p)$ | la dimensione di $\mathcal{O}'/\mathcal{O}$ per l'anello locale $\mathcal{O}$ di una curva in $p$ e la sua chiusura integrale $\mathcal{O}'$ | @sec:blw-resolution |
| $m_q(F)$ | la molteplicità di $F$ in un punto infinitamente vicino $q$ | @sec:blw-noether |
| $(d; m_1, \dots, m_r)$ | la classe di una curva sul piano con $r$ punti scoppiati | @sec:blw-classes |
