---
title: Riepilogo
source: content/C8-classical-mechanics/03-variational-principles/summary.md
source_hash: "506b7ee2"
translator: agent
reviewed_by: ""
---

- La prima variazione di $S(q) = \int L(q, q', t) \, dt$ è $\int (L_q \cdot h + L_v \cdot h') \, dt$ (@thm:varp-first-variation). Una curva è stazionaria quando questa espressione si annulla per ogni $h$ che vale $0$ agli estremi.
- Le curve stazionarie sono le soluzioni di $\frac{d}{dt}L_v = L_q$ (@thm:varp-euler-lagrange). Quando $L$ non dipende da $t$, $q' \cdot L_v - L$ è costante (@prop:varp-beltrami).
- La cicloide è il grafico della discesa più rapida, con tempo $\theta_1\sqrt{r/g}$ (@prop:varp-brachistochrone). Il tempo lungo un filo si calcola con l'@alg:varp-descent-time.
- I moti di un sistema lagrangiano sono le curve stazionarie dell'azione, a estremi e tempi fissi (@thm:varp-hamilton-principle). Per l'oscillatore l'azione è minima quando $T < \pi$, e non quando $T > \pi$ (@prop:varp-short-minimum). Il metodo di Newton trova i punti stazionari dell'azione discreta (@alg:varp-discrete-action).
- Sotto un vincolo $G(q) = c$ l'equazione è quella di $L - \lambda K$, se $q$ non è stazionaria per $G$ (@prop:varp-isoperimetric). Il semicerchio racchiude la massima area sopra una retta (@prop:varp-semicircle).
- I moti liberi sono le curve stazionarie della lunghezza, percorse a velocità costante (@prop:varp-free-motion). I moti di energia $E$ sono quelli della lunghezza per $g_E = 2(E - U)g$, dove $U < E$ (@thm:varp-jacobi-metric).
- A estremi ed energia fissi, i moti rendono stazionario $\int \sum_i p_i \, dq^i$ (@thm:varp-maupertuis). Questo integrale è la lunghezza per $g_E$ (@cor:varp-maupertuis-jacobi). La luce che impiega il tempo minimo obbedisce alla legge della rifrazione (@prop:varp-snell).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S$ | un funzionale, l'azione | @sec:varp-first-variation, @sec:varp-hamilton |
| $h$, $\delta S(q)[h]$ | un campo di variazione e la prima variazione | @sec:varp-first-variation |
| $I(h)$ | la seconda variazione dell'oscillatore | @sec:varp-hamilton |
| $S_h$ | l'azione discreta | @sec:varp-hamilton |
| $\lambda$ | il moltiplicatore di un vincolo | @sec:varp-constraints |
| $g_E$, $Q_E$ | la metrica di Jacobi e il suo dominio | @sec:varp-geodesics |
| $S_0$ | l'azione ridotta | @sec:varp-maupertuis
