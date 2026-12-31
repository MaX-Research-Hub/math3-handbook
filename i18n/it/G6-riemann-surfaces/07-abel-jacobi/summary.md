---
title: Riepilogo
source: content/G6-riemann-surfaces/07-abel-jacobi/summary.md
source_hash: "7bd67943"
translator: agent
reviewed_by: ""
---

- Una base canonica di omologia ha numeri di intersezione $a_i \cdot b_j = \delta_{ij}$ e $a_i \cdot a_j = b_i \cdot b_j = 0$. Ogni superficie compatta ne ha una, e su $y^2 = h(x)$ si ottiene dai cicli sopra i segmenti tra le radici di $h$ (@prop:ajac-intersection, @def:ajac-canonical-basis, @lem:ajac-crossing, @prop:ajac-hyperelliptic-basis).
- Per forme chiuse $\int_X \theta \wedge \eta = \sum_i (A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta))$. Per un differenziale olomorfo $\omega \neq 0$ il numero $\operatorname{Im} \sum_i \overline{A_i(\omega)} B_i(\omega)$ è positivo (@thm:ajac-bilinear).
- I differenziali olomorfi ammettono una base normalizzata con $\int_{a_k} \omega_j = \delta_{kj}$. La matrice dei periodi $Z_{kj} = \int_{b_k} \omega_j$ è simmetrica con parte immaginaria definita positiva (@prop:ajac-normalized, @def:ajac-period-matrix, @prop:ajac-symmetric, @prop:ajac-positive, @alg:ajac-periods).
- I vettori dei periodi formano un reticolo $\Lambda$ in $\mathbb{C}^g$. La jacobiana è il toro complesso $\mathbb{C}^g/\Lambda$ e l'applicazione di Abel-Jacobi integra i differenziali da un punto base (@thm:ajac-lattice, @def:ajac-jacobian, @def:ajac-abel-jacobi, @prop:ajac-torus-period).
- Teorema di Abel: un divisore $D$ di grado $0$ è il divisore di una funzione se e solo se $A(D) = 0$. Per $g \geq 1$ l'applicazione di Abel-Jacobi è un embedding di $X$ nella sua jacobiana (@prop:ajac-trace, @lem:ajac-weak-solution, @thm:ajac-abel, @thm:ajac-embedding).
- Inversione di Jacobi: per $g \geq 1$ ogni punto della jacobiana è $A(p_1) + \dots + A(p_g)$. Quindi le classi di equivalenza dei divisori di grado $0$ formano la jacobiana (@def:ajac-symmetric-power, @prop:ajac-symmetric-power, @thm:ajac-inversion, @prop:ajac-classes).
- Ogni superficie di Riemann compatta di genere $1$ è biolomorfa a un toro $\mathbb{C}/\Lambda$ (@thm:ajac-genus-one).
- La funzione theta di Riemann converge poiché $\operatorname{Im} Z$ è definita positiva. È periodica rispetto a $\mathbb{Z}^g$ e quasiperiodica rispetto a $Z\mathbb{Z}^g$. In genere $1$ ha uno zero semplice modulo il reticolo (@def:ajac-theta, @prop:ajac-theta-converges, @prop:ajac-theta-periodicity, @prop:ajac-theta-zero, @alg:ajac-theta).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $a \cdot b$ | il numero di intersezione di due classi in $H_1(X, \mathbb{Z})$ | @sec:ajac-homology-basis |
| $A_i(\theta)$ | l'integrale di una forma chiusa $\theta$ sul ciclo $a_i$ | @sec:ajac-bilinear |
| $B_i(\theta)$ | l'integrale di una forma chiusa $\theta$ sul ciclo $b_i$ | @sec:ajac-bilinear |
| $Z$ | la matrice dei periodi, con $Z_{kj} = \int_{b_k} \omega_j$ | @sec:ajac-bilinear |
| $\Pi(c)$ | il vettore degli integrali di $\omega_1, \dots, \omega_g$ lungo $c$ | @sec:ajac-jacobian |
| $\Lambda$ | il reticolo dei vettori $\Pi(c)$ in $\mathbb{C}^g$ | @sec:ajac-jacobian |
| $\operatorname{Jac} X$ | la jacobiana $\mathbb{C}^g/\Lambda$ di $X$ | @sec:ajac-jacobian |
| $A(p)$, $A(D)$ | l'applicazione di Abel-Jacobi e la sua estensione ai divisori | @sec:ajac-jacobian |
| $\operatorname{Sym}^d X$ | la potenza simmetrica di ordine $d$, i divisori effettivi di grado $d$ | @sec:ajac-inversion |
| $\theta(z, Z)$ | la funzione theta di Riemann | @sec:ajac-theta |
