---
title: Riepilogo
source: content/C8-classical-mechanics/08-canonical-transformations/summary.md
source_hash: "28f24a94"
translator: agent
reviewed_by: ""
---

- Un'applicazione canonica conserva la forma simplettica (@def:cano-canonical-transformation). Equivalentemente, trasporta $X_{H \circ \Phi}$ in $X_H$ per ogni $H$ (@prop:cano-fields). Una sola $H$ non basta.
- Quattro verifiche concordano: $\Phi^*\bar\omega = \omega$, tutte le parentesi vengono conservati, $D^{\mathsf T}JD = J$ e $DJD^{\mathsf T} = J$ (@thm:cano-characterization, @prop:cano-linear).
- La parentesi è $\{f, g\} = \omega(X_f, X_g) = X_gf$ (@def:cano-poisson-bracket). Soddisfa l'identità di Jacobi (@thm:cano-jacobi-identity) e $[X_f, X_g] = -X_{\{f, g\}}$ (@prop:cano-bracket-fields).
- Lungo il moto $f' = \partial f/\partial t + \{f, H\}$ (@prop:cano-first-integral). La parentesi di due integrali è un integrale, ma può essere uno noto (@thm:cano-poisson-theorem).
- $\{M_1, M_2\} = M_3$ e le sue forme cicliche valgono (@prop:cano-angular-brackets). Per $H < 0$ gli integrali di Keplero $\mathbf{M}$ e $\mathbf{D}$ generano una copia di $\mathfrak{so}(4)$ (@prop:cano-kepler-algebra).
- I flussi hamiltoniani e i sollevamento cotangenti sono canonici (@prop:cano-cotangent-lift). Una simmetria sollevata ha la funzione $\langle p, \xi_Q \rangle$ (@prop:cano-momentum-map).
- Vicino a ogni punto ogni forma simplettica è $\sum dq^i \wedge dp_i$ in una qualche carta (@thm:cano-darboux). Nel piano un integrale dà la carta (@prop:cano-darboux-planar).
- Eulero simplettico e Störmer-Verlet hanno passi canonici (@prop:cano-euler-canonical, @prop:cano-verlet-canonical). Nelle nostre simulazioni l'errore di energia di questi metodi resta su livelli costanti per tempi lunghi, ma l'errore sulla posizione cresce.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Phi$, $\Phi^*\bar\omega$ | un'applicazione canonica e il pullback di una forma | @sec:cano-opening |
| $J$, $P$ | la matrice della forma e un'applicazione canonica lineare | @sec:cano-opening |
| $K_a$, $L_a$ | un colpo e una deriva | @sec:cano-opening |
| $\{f, g\}$ | la parentesi di Poisson | @sec:cano-poisson |
| $\mathbf{M}$, $\mathbf{A}$, $\mathbf{D}$ | il momento angolare, il vettore di Runge-Lenz e la sua forma riscalata | @sec:cano-integrals |
| $D$ | la matrice delle derivate parziali di un'applicazione | @sec:cano-tests |
| $\hat{h}$, $M_\xi$ | il sollevamento cotangente e una componente dell'applicazione momento | @sec:cano-tests |
| $S_h$ | un passo di Störmer-Verlet | @sec:cano-integrators |
| $\tilde{H}$, $\tilde{H}_h$ | l'hamiltoniana modificata e la sua prima parte | @sec:cano-link-c1 |
