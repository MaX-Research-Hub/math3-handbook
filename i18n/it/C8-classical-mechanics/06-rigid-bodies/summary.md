---
title: Riepilogo
source: content/C8-classical-mechanics/06-rigid-bodies/summary.md
source_hash: "da289518"
translator: agent
reviewed_by: ""
---

- Le posizioni di un corpo rigido con un punto fisso formano $SO(3)$ (@def:rigb-rigid-body). Gli angoli di Eulero sono coordinate fuori da due circonferenze (@prop:rigb-euler-chart).
- La velocità $R'$ è un unico vettore con due terne di componenti, $\boldsymbol{\Omega}$ nel corpo e $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$ nello spazio (@prop:rigb-angular-velocity).
- Il tensore d'inerzia dà $T = \frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$ e $\mathbf{M} = \mathbb{I}\boldsymbol{\Omega}$. I suoi autovalori soddisfano le disuguaglianze triangolari (@prop:rigb-triangle).
- Per un corpo libero $\mathbf{M}_s$ è costante nello spazio, quindi $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$ nel corpo (@thm:rigb-euler-equations). $E$ e $\lvert\mathbf{M}\rvert^2$ sono costanti (@prop:rigb-integrals).
- Le rotazioni attorno agli assi di momento minimo o massimo sono stabili nel corpo se i tre momenti sono distinti, mentre quelle attorno all'asse intermedio non lo sono (@thm:rigb-stability). Il tempo tra due ribaltamenti è un integrale ellittico (@prop:rigb-quadrature).
- L'ellissoide d'inerzia rotola senza strisciare su un piano fisso (@prop:rigb-poinsot).
- La trottola di Lagrange ha tre integrali (@prop:rigb-top-integrals). Il suo asse nuta tra due circonferenze e precede (@prop:rigb-top-reduction).
- Una trottola può restare addormentata esattamente quando $I_3^2\Omega_3^2 \ge 4I_1mgl$ (@prop:rigb-sleeping-top).
- Un prodotto di rotazioni resta in $SO(3)$, mentre una somma in generale non ci resta (@alg:rigb-lie-step).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R$, $\mathbf{b}$, $\mathbf{x} = R\mathbf{b}$ | la posizione del corpo, un punto nel corpo e nello spazio | @sec:rigb-opening |
| $\varphi, \theta, \psi$ | gli angoli di Eulero | @sec:rigb-opening |
| $\boldsymbol{\Omega}$, $\boldsymbol{\Omega}_s$ | la velocità angolare nel corpo e nello spazio | @sec:rigb-angular-velocity |
| $\mathbb{I}$, $I_1, I_2, I_3$ | il tensore d'inerzia e i momenti principali | @sec:rigb-inertia |
| $\mathbf{M}$, $\mathbf{M}_s$ | il momento angolare nel corpo e nello spazio | @sec:rigb-inertia |
| $\sigma$ | il tasso di crescita sull'asse intermedio per $\lvert\boldsymbol{\Omega}\rvert = 1$ | @sec:rigb-euler-poinsot |
| $T_f$ | il tempo tra due ribaltamenti | @sec:rigb-quadrature |
| $\boldsymbol{\gamma}$, $l$ | la direzione verso l'alto nel corpo, la distanza del centro di massa | @sec:rigb-top |
| $M_3$, $M_z$, $E_*$ | le costanti della trottola di Lagrange | @sec:rigb-top |
