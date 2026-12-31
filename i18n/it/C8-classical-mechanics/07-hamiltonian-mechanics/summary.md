---
title: Riepilogo
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/summary.md
source_hash: "0cdcc93c"
translator: agent
reviewed_by: ""
---

- L'applicazione di Legendre manda una velocità $v$ al covettore $p = \partial L/\partial v$ (@def:hmec-legendre-map). È un diffeomorfismo locale quando $L$ è regolare, e un diffeomorfismo $TQ \to T^*Q$ quando $L$ è iperregolare (@def:hmec-hyperregular). Un sistema naturale ha $p = Wv$ ed è iperregolare (@prop:hmec-natural-legendre).
- La trasformata di Legendre di una funzione strettamente convessa che cresce più delle funzioni lineari ha per gradiente l'inversa, e la sua trasformata è la funzione iniziale (@prop:hmec-legendre-involution). Il metodo di Newton ha bisogno di un intervallo che contiene la soluzione per essere sicuro (@alg:hmec-legendre).
- Con $H = p \cdot v - L$, le equazioni di Lagrange diventano $q' = \partial H/\partial p$ e $p' = -\partial H/\partial q$ (@thm:hmec-hamilton-equations). Per un sistema naturale $H = T + U$. La funzione $H$ è costante se non contiene $t$.
- Le equazioni dicono $i_{X_H}\omega = dH$ con $\omega = -d\lambda$, quindi hanno un'unica forma in tutte le carte naturali (@prop:hmec-coordinates). La sfera con la sua forma d'area è anch'essa uno spazio delle fasi (@prop:hmec-sphere).
- I moti conservano $\omega$ e il volume dello spazio delle fasi, anche quando $H$ dipende da $t$ (@thm:hmec-liouville). L'attrito $-cp$ riduce il volume del fattore $e^{-nct}$ (@prop:hmec-damped).
- Se un'applicazione conserva il volume e manda in sé una regione limitata, in ogni insieme aperto della regione ci sono stati che tornano infinite volte (@thm:hmec-poincare-recurrence). Il teorema non dà un tempo utile.
- Il momento coniugato di una carica è $m\mathbf{v} + e\mathbf{A}$. Aggiungere un gradiente ad $\mathbf{A}$ cambia $p$ ma non il moto (@prop:hmec-magnetic).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{F}L$ | l'applicazione di Legendre $TQ \to T^*Q$ | @sec:hmec-opening |
| $p = (p_i)$ | il momento coniugato, un covettore | @sec:hmec-opening |
| $W$ | la matrice delle derivate seconde di $L$ rispetto a $v$ | @sec:hmec-opening |
| $f$, $g$ | una funzione convessa e la sua trasformata di Legendre | @sec:hmec-legendre |
| $H$ | la funzione hamiltoniana | @sec:hmec-equations |
| $J$ | la matrice con $\mathbf{x}' = J\nabla H$ | @sec:hmec-equations |
| $\nu$, $\ell$ | la pulsazione delle piccole oscillazioni, e la lunghezza di un pendolo | @sec:hmec-equations |
| $\lambda$, $\omega$ | la forma tautologica, e $\omega = -d\lambda$ | @sec:hmec-symplectic |
| $X_H$ | il campo vettoriale hamiltoniano | @sec:hmec-symplectic |
| $\Phi_{t,s}$, $P_{t,s}$ | l'applicazione degli stati dal tempo $s$ al tempo $t$, e l'insieme aperto degli stati dove è definita | @sec:hmec-liouville |
| $\Phi_t$ | il flusso, quando $H$ non dipende da $t$ | @sec:hmec-liouville |
| $\operatorname{vol}$ | il volume di Liouville | @sec:hmec-liouville |
| $c$ | la costante di smorzamento | @sec:hmec-liouville |
| $\Phi$, $V$, $K$ | un'applicazione che conserva il volume, il volume di una scatola, di un cubo o di una palla | @sec:hmec-recurrence |
| $U_M$ | l'energia potenziale efficace per il momento angolare $M$ | @sec:hmec-examples |
| $\mathbf{A}$, $\phi$, $e$, $\chi$ | i potenziali, la carica, e la funzione che li modifica | @sec:hmec-examples |
