---
title: Riepilogo
source: content/C8-classical-mechanics/05-symmetry-noether/summary.md
source_hash: "bd58a18b"
translator: agent
reviewed_by: ""
---

- Una coordinata che non compare in $L$ è ciclica e il suo momento è costante (@prop:symn-cyclic).
- Una simmetria è un diffeomorfismo di $Q$ il cui sollevamento tangente lascia invariata $L$ (@def:symn-symmetry). Trasforma moti in moti.
- Un gruppo a un parametro di simmetrie con generatore $X$ dà l'integrale $\langle\partial L/\partial v, X\rangle$ (@thm:symn-noether).
- Per un gruppo di Lie gli integrali sono le componenti dell'applicazione momento $J$ (@thm:symn-momentum-map). Segue l'azione del gruppo (@prop:symn-equivariance). Per $SO(3)$ è $\mathbf{M}$ (@prop:symn-so3).
- $N$ punti con un potenziale e la simmetria galileiana hanno dieci integrali: $\mathbf{P}$, $\mathbf{M}$, $E$ e $m\mathbf{X} - t\mathbf{P}$ (@prop:symn-ten-integrals).
- Con il tempo come coordinata, $-E$ è il momento coniugato a $t$ (@prop:symn-energy). Se $L$ varia di $df/dt$, l'integrale è $I_X - f$ (@prop:symn-up-to-derivative).
- La funzione di Routh $R = L - cv^1$ elimina una coordinata ciclica (@prop:symn-routh).
- Se $U$ è omogenea di grado $k$, le lunghezze crescono di un fattore $c$ e i tempi di un fattore $c^{1 - k/2}$ (@prop:symn-similarity). Sui moti limitati $2\langle T\rangle = k\langle U\rangle$ per $k \ne -2$ (@prop:symn-virial).
- Nessun campo vettoriale su $Q$ dà il vettore di Runge-Lenz (@prop:symn-not-from-space).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $p_i$ | la momento coniugato $\partial L/\partial v^i$ | @sec:symn-opening |
| $Th$ | il sollevamento tangente di $h$ | @sec:symn-actions |
| $h_s$, $X$ | un gruppo a un parametro e il suo generatore | @sec:symn-actions |
| $I_X$ | la funzione $\langle\partial L/\partial v, X\rangle$ su $TQ$ | @sec:symn-noether |
| $\xi_Q$, $J$ | il campo vettoriale di $\xi \in \mathfrak{g}$ e l'applicazione momento | @sec:symn-momentum-map |
| $\mathbf{P}$, $\mathbf{M}$, $\mathbf{K}$ | la quantità di moto, il momento angolare e $m\mathbf{X} - t\mathbf{P}$ | @sec:symn-momentum-map |
| $\hat{L}$, $(w, u)$ | la lagrangiana su $Q \times \mathbb{R}$ e le sue velocità | @sec:symn-time |
| $c$, $\psi$, $R$ | il momento fissato, la velocità risolta e la funzione di Routh | @sec:symn-routh |
| $\langle f\rangle_\tau$, $\langle f\rangle$ | la media fino a $\tau$ e il suo limite | @sec:symn-similarity |
