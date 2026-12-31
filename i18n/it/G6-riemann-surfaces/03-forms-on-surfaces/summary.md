---
title: Riepilogo
source: content/G6-riemann-surfaces/03-forms-on-surfaces/summary.md
source_hash: "a9fde773"
translator: agent
reviewed_by: ""
---

- Ogni $1$-forma complessa su una superficie di Riemann è la somma di una forma di tipo $(1, 0)$, localmente $f \, dz$, e di una di tipo $(0, 1)$, localmente $f \, d\bar{z}$. Una funzione liscia è olomorfa esattamente quando $\bar{\partial} f = 0$ (@def:sdf-type, @def:sdf-dolbeault, @prop:sdf-holomorphic-dbar).
- Un differenziale olomorfo o meromorfo è localmente $f \, dz$ con $f$ olomorfa o meromorfa. Il suo ordine in un punto non dipende dalla carta (@def:sdf-holomorphic-differential, @def:sdf-meromorphic-differential, @def:sdf-order).
- Su $y^2 = h(x)$ di genere $g \geq 1$ le forme $x^j \, dx/y$ con $0 \leq j \leq g - 1$ sono olomorfe e linearmente indipendenti. Su una curva piana liscia di grado $d \geq 3$ le forme $P \, dx/f_y$ con $\deg P \leq d - 3$ formano uno spazio di dimensione $(d - 1)(d - 2)/2$ (@prop:sdf-hyperelliptic-differentials, @thm:sdf-plane-curve-differentials).
- Su una superficie compatta di genere $g$ con una funzione meromorfa non costante, ogni differenziale meromorfo non nullo ha grado $2g - 2$ (@thm:sdf-degree).
- Una forma di tipo $(1, 0)$ è chiusa esattamente quando è olomorfa. Il periodo di una forma chiusa dipende solo dalla classe di omologia, e la forma è $dF$ su $X$ esattamente quando tutti i periodi sono $0$ (@thm:sdf-closed, @thm:sdf-period-map, @def:sdf-period).
- I periodi di $dz$ su $\mathbb{C}/\Lambda$ sono $\Lambda$. Un periodo reale di $dx/y$ su una cubica con tre radici reali è $2 \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})$ (@ex:sdf-torus-periods, @eq:sdf-agm-period, @alg:sdf-agm, @alg:sdf-loop-integral).
- Il residuo di un differenziale non dipende dalla carta e, su una superficie compatta, i residui hanno somma $0$ (@def:sdf-residue, @prop:sdf-residue-chart, @thm:sdf-residue-theorem).
- L'operatore stella ruota i covettori di un angolo retto e dipende solo dalla struttura complessa. Il prodotto scalare $\int \omega \wedge \star \bar{\eta}$ è definito sulle $1$-forme lisce a supporto compatto. I due tipi sono ortogonali e $i \int \omega \wedge \bar{\omega} > 0$ per un $\omega$ olomorfo non nullo su una superficie compatta (@def:sdf-star, @prop:sdf-star-conformal, @def:sdf-inner-product, @thm:sdf-positivity, @prop:sdf-orthogonal).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\omega^{1,0}$ | la parte di tipo $(1, 0)$ di una $1$-forma $\omega$; la parte di tipo $(0, 1)$ è $\omega^{0,1}$ | @sec:sdf-forms |
| $\partial \omega$ | per una funzione $f$, $\partial f$ è la parte di tipo $(1, 0)$ di $df$; per una $1$-forma, $\partial \omega = d(\omega^{0,1})$ | @sec:sdf-forms |
| $\bar{\partial} \omega$ | l'operatore di Dolbeault: per una funzione $f$, $\bar{\partial} f$ è la parte di tipo $(0, 1)$ di $df$; per una $1$-forma, $\bar{\partial} \omega = d(\omega^{1,0})$ | @sec:sdf-forms |
| $\Omega(X)$ | lo spazio vettoriale dei differenziali olomorfi su $X$ | @sec:sdf-holomorphic |
| $\operatorname{ord}_p \omega$ | l'ordine di un differenziale meromorfo $\omega$ in $p$ | @sec:sdf-holomorphic |
| $\deg(\omega)$ | la somma degli ordini di $\omega$ | @sec:sdf-degree |
| $\operatorname{per}_\omega$ | l'applicazione dei periodi $H_1(X, \mathbb{Z}) \to \mathbb{C}$ di una forma chiusa $\omega$ | @sec:sdf-integration |
| $\operatorname{Res}_p \omega$ | il residuo di $\omega$ in $p$ | @sec:sdf-residues |
| $\star \omega$ | l'operatore stella sulle $1$-forme, $\star (P \, dx + Q \, dy) = - Q \, dx + P \, dy$ | @sec:sdf-star |
| $\langle \omega, \eta \rangle$ | il prodotto scalare $\int_X \omega \wedge \star \bar{\eta}$ di $1$-forme a supporto compatto | @sec:sdf-star |
