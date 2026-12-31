---
title: Riepilogo
source: content/C8-classical-mechanics/02-lagrangian-mechanics/summary.md
source_hash: "49125b18"
translator: agent
reviewed_by: ""
---

- Un vincolo olonomo è un'equazione $\mathbf{g}(\mathbf{x}) = \mathbf{c}$ a un valore regolare. Le posizioni formano una varietà $Q$, e le coordinate generalizzate sono le sue carte (@def:lagm-configuration-space, @def:lagm-generalized-coordinates).
- Un vincolo ideale compie lavoro nullo sugli spostamenti virtuali. Questo vale esattamente quando $m\mathbf{x}'' - \mathbf{F}$ è normale a $Q$ (@thm:lagm-dalembert). I moltiplicatori danno la forza (@prop:lagm-constraint-force).
- Con $L = T - U$ il principio diventa le equazioni di Lagrange @eq:lagm-lagrange, una per ogni coordinata (@prop:lagm-lagrange-equations).
- Una lagrangiana è una funzione su $TQ$. Le equazioni hanno la stessa forma in ogni carta (@thm:lagm-coordinate-free). Se $W$ è invertibile, definiscono un campo vettoriale su $TQ$ (@prop:lagm-second-order-field).
- La funzione energia è costante quando $L$ non dipende da $t$ (@thm:lagm-energy). Per un sistema naturale vale $T + U$.
- Un sistema di riferimento rotante aggiunge la forza di Coriolis e la forza centrifuga (@prop:lagm-rotating-frame). La perlina su un anello lascia il punto più basso quando $\Omega^2 > g/R$ (@prop:lagm-hoop).
- Un termine $e\,\mathbf{A} \cdot \mathbf{v}$ dà la forza magnetica (@prop:lagm-lorentz). Un termine $df/dt$ non produce alcuna forza (@prop:lagm-gauge).
- L'energia e il residuo verificano un moto calcolato (@alg:lagm-double-pendulum, @alg:lagm-residual). Non eliminano la dipendenza sensibile del pendolo doppio.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $Q$, $q = (q^i)$ | lo spazio delle configurazioni e le sue coordinate | @sec:lagm-opening |
| $\mathbf{X}$ | la posizione come funzione delle coordinate | @sec:lagm-opening |
| $\mathbf{F}$, $\mathbf{R}$ | la forza nota e la reazione vincolare | @sec:lagm-dalembert |
| $T$, $U(q)$, $L$ | l'energia cinetica, l'energia potenziale e la lagrangiana | @sec:lagm-equations |
| $W$, $Z$ | la matrice delle derivate seconde in $v$, e il campo su $TQ$ | @sec:lagm-tq |
| $E$ | la funzione energia | @sec:lagm-energy |
| $\Omega$, $\boldsymbol{\Omega}$ | la velocità angolare di rotazione, e il suo vettore | @sec:lagm-rotating |
| $\mathbf{A}$, $\phi$, $e$ | il potenziale vettore, il potenziale elettrico e la carica | @sec:lagm-magnetic |
