---
title: Riepilogo
source: content/A2-advanced-linear-algebra/03-duality/summary.md
source_hash: "e47f3c58"
translator: agent
reviewed_by: ""
---

- Un funzionale lineare su $V$ è un'applicazione lineare $V \to F$. I funzionali formano lo spazio duale $V^{*} = \operatorname{Hom}(V, F)$. Su $F^n$ un funzionale è una riga, e la valutazione in un punto, l'integrale e la traccia sono funzionali. Un funzionale non nullo ha nucleo di codimensione 1.
- Una base $b_1, \dots, b_n$ di $V$ ammette una base duale $\varphi_1, \dots, \varphi_n$ con $\varphi_i(b_j) = \delta_{ij}$, quindi $\dim V^{*} = \dim V$ (@thm:dual-basis). I $\varphi_i$ estraggono le coordinate, e in $F^n$ sono le righe di $B^{-1}$ (@alg:dual-basis). Ciascuno $\varphi_i$ dipende dall'intera base.
- La traccia è, a meno di un fattore, l'unico funzionale sulle matrici con $f(XY) = f(YX)$ (@prop:dual-trace-unique).
- L'applicazione di valutazione $E(v) = \operatorname{ev}_v$ da $V$ al doppio duale $V^{**}$ è iniettiva in qualsiasi dimensione. Non richiede una base e in dimensione finita è un isomorfismo (@thm:dual-double-dual). In dimensione infinita non è suriettiva.
- L'annullatore $W^0$ di un sottospazio $W$ è l'insieme dei funzionali nulli su $W$. È il duale di $V/W$, e $\dim W + \dim W^0 = \dim V$ (@thm:dual-annihilator-dimension). L'applicazione $W \mapsto W^0$ mette in corrispondenza i sottospazi di $V$ con quelli di $V^{*}$ e inverte l'inclusione.
- L'applicazione duale di $T \colon V \to W$ è $T'(\psi) = \psi \circ T$, da $W^{*}$ a $V^{*}$. La sua matrice nelle basi duali è la trasposta (@thm:dual-map-matrix), e $(ST)' = T'S'$.
- $\ker T' = (\operatorname{im} T)^0$ e $\operatorname{im} T' = (\ker T)^0$. Quindi $\operatorname{rank} T' = \operatorname{rank} T$, che è l'uguaglianza tra rango per righe e rango per colonne (@thm:dual-map-rank).
- I sottospazi di codimensione 1 sono i nuclei dei funzionali non nulli. L'insieme delle soluzioni di $m$ equazioni omogenee indipendenti ha dimensione $n - m$.
- Per nodi distinti $t_0, \dots, t_n$ la base di Lagrange di $\mathcal{P}_n$ ha come base duale le valutazioni $\operatorname{ev}_{t_i}$ (@prop:dual-lagrange). Quindi $p = \sum_i p(t_i) l_i$, e ogni funzionale, come l'integrale, è $\sum_i \Lambda(l_i) \operatorname{ev}_{t_i}$. Questo fornisce i pesi delle formule di quadratura, come $\frac16, \frac23, \frac16$ per la regola di Simpson.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V^{*}$ | lo spazio duale di uno spazio vettoriale | @sec:dual-functionals |
| $\operatorname{ev}_{t}$ | la valutazione in un punto o in un vettore, come funzionale | @sec:dual-functionals |
| $V^{**}$ | il doppio duale di uno spazio vettoriale | @sec:dual-double-dual |
| $W^0$ | l'annullatore di un sottospazio | @sec:dual-annihilators |
| $T'$ | l'applicazione duale di un'applicazione lineare | @sec:dual-map |
