---
title: Riepilogo
source: content/N9-partial-differential-equations/10-conservation-laws/summary.md
source_hash: "5aad1203"
translator: agent
reviewed_by: ""
---

- Una legge di conservazione $u_t + f(u)_x = 0$ dice che la quantità in un intervallo cambia solo per il flusso attraverso i suoi estremi. Le soluzioni regolari possono finire in un tempo finito.
- In una soluzione integrale un salto deve avere velocità $s = \frac{[f(u)]}{[u]}$ (@thm:pcs-rankine-hugoniot).
- Le soluzioni integrali non sono uniche. Per $f$ strettamente convessa un salto deve decrescere, e per $f$ strettamente concava crescere. Dati che saltano nel verso opposto producono un ventaglio (@prop:pcs-fan).
- Una soluzione entropica soddisfa le disuguaglianze dell'@eq:pcs-entropy per ogni costante $k$ e assume i dati in media. In un salto questa è una condizione sulla corda di $f$ (@prop:pcs-entropy-jump).
- Due soluzioni entropiche non si allontanano mai in media, quindi ce n'è al più una (@thm:pcs-kruzkov).
- Per $f$ uniformemente convessa la soluzione entropica è $u = (f')^{-1}(\frac{x - y}{t})$, dove $y$ minimizza $tL(\frac{x - y}{t}) + G(y)$ (@thm:pcs-lax-oleinik).
- Il problema di Riemann ha un urto o un ventaglio come soluzione (@thm:pcs-riemann). Per $f$ uniformemente convessa e dati limitati e integrabili la soluzione decade almeno come $\frac{1}{\sqrt t}$ (@prop:pcs-decay).
- La trasformazione di Cole-Hopf dà l'equazione del calore. Per $\varepsilon \to 0$ le soluzioni con viscosità tendono alla soluzione entropica in quasi ogni punto (@thm:pcs-vanishing).
- Uno schema conservativo produce urti con la velocità corretta. Lo schema di Godunov è monotono e non aumenta la variazione totale (@prop:pcs-godunov).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f$ | il flusso di una legge di conservazione, funzione del valore $u$ | @sec:pcs-opening |
| $u_-$ | il limite di $u$ a sinistra in un salto | @sec:pcs-integral |
| $u_+$ | il limite di $u$ a destra in un salto | @sec:pcs-integral |
| $[q]$ | il salto di $q$ attraverso una curva, limite a destra meno limite a sinistra | @sec:pcs-integral |
| $Q(u, k)$ | il flusso dell'entropia di Kružkov con la costante $k$ | @sec:pcs-entropy |
| $A(y; x, t)$ | la funzione il cui minimo rispetto a $y$ dà la soluzione in $(x, t)$ | @sec:pcs-lax-oleinik |
| $N_t$ | l'insieme numerabile di punti $x$ con più di un punto di minimo al tempo $t$ | @sec:pcs-lax-oleinik |
| $u^\varepsilon$ | la soluzione con viscosità $\varepsilon$ | @sec:pcs-burgers |
| $F(a, b)$ | il flusso tra due celle con valori $a$ e $b$ | @sec:pcs-godunov |
| $U_j^k$ | la media calcolata sulla cella numero $j$ al tempo $k \tau$ | @sec:pcs-godunov |
