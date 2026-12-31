---
title: Riepilogo
source: content/G9-differential-topology/04-oriented-intersection/summary.md
source_hash: "58cfe884"
translator: agent
reviewed_by: ""
---

- Lo spazio normale viene prima: $T_xX = H \oplus T_xW$ per $W = f^{-1}(Z)$, dove $H$ ha l'orientazione dello spazio normale di $Z$ (@def:oint-preimage-orientation). Allora $\partial(f^{-1}(Z)) = (-1)^k (\partial f)^{-1}(Z)$ con $k = \operatorname{codim} Z$ (@lem:oint-boundary-sign).
- La somma $I(f, Z)$ dei segni degli incroci è un invariante di omotopia per $X$ compatta senza bordo e un insieme chiuso $Z$ (@def:oint-intersection-number, @thm:oint-homotopy). È $0$ se $f$ si prolunga a una $V$ compatta orientata con $\partial V = X$ (@thm:oint-boundary).
- $I(g, f) = (-1)^{pq} I(f, g)$. Quindi una sottovarietà orientata chiusa di dimensione dispari $p$ in dimensione $2p$ ha $S \cdot S = 0$ (@prop:oint-symmetry). Sul toro le classi $(a, b)$ e $(c, d)$ hanno numero $ad - bc$ (@ex:oint-torus).
- Il grado è il numero di $f$ e di un punto. È il grado di G4 con integrali e quello di G5 con omologia (@lem:oint-degree-homology).
- Sia $M$ chiusa, connessa e orientata di dimensione $n$. Due applicazioni $M \to S^n$ sono omotope esattamente quando i loro gradi sono uguali. Un'applicazione $\partial W \to S^n$ si prolunga a una $W$ compatta, connessa e orientata esattamente quando il suo grado è $0$ (@thm:oint-hopf-degree).
- L'indice di uno zero isolato è il grado della direzione del campo su una sfera piccola. Non richiede un'orientazione e in uno zero non degenere è il segno di $\det dV_p$ (@def:oint-index, @lem:oint-index-diffeo). La somma degli indici dipende solo dal campo su $\partial M$ (@thm:oint-index-sum).
- La forma duale $\eta_S$ è una forma chiusa in un tubo attorno a $S$ con integrale $1$ lungo ogni fibra. Soddisfa $\int_S \omega = \int_M \eta_S \wedge \omega$, e $S \cdot T = \int_M \eta_S \wedge \eta_T$ (@prop:oint-dual-form, @thm:oint-intersection-form).
- Il numero di Eulero $e(E)$ è l'autointersezione della sezione nulla, ed è il numero degli zeri di una sezione con i segni (@def:oint-euler-number). Per la funzione di incollaggio $R_m$ è $m$ (@ex:oint-clutching).
- Per punti fissi non degeneri $\sum \operatorname{sign} \det(1 - df_x) = L(f)$ (@thm:oint-lefschetz-count).
- Su una varietà chiusa gli indici di un campo con un numero finito di zeri hanno somma $\chi(M)$ (@thm:oint-poincare-hopf). Una varietà chiusa e connessa di dimensione positiva ammette un campo senza zeri esattamente quando $\chi(M) = 0$ (@thm:oint-hopf-field).
- Il numero di allacciamento è il grado della direzione da $K$ a $L$. Per le curve conta i passaggi di $L$ attraverso una superficie di bordo $K$. È anche l'integrale di Gauss, e la metà della somma degli incroci segnati di $K$ con $L$ (@def:oint-linking-number, @prop:oint-linking-bound, @prop:oint-crossings).
- Due poligoni con vertici a coordinate intere hanno un numero di allacciamento esatto con i segni dei determinanti (@alg:oint-linking). I coefficienti di Bernstein danno il numero di avvolgimento esatto di un campo polinomiale (@alg:oint-planar-index).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $-M$ | la varietà $M$ con l'orientazione opposta | @sec:oint-orientation |
| $I(f, Z)$ | il numero di intersezione orientato di un'applicazione $f$ con una sottovarietà $Z$ | @sec:oint-number |
| $S \cdot Z$ | lo stesso numero per l'inclusione di una sottovarietà compatta $S$ | @sec:oint-number |
| $\deg(f)$ | il grado di un'applicazione, il numero delle controimmagini di un punto con i segni | @sec:oint-number |
| $\operatorname{ind}_p(V)$ | l'indice di uno zero isolato $p$ di un campo vettoriale $V$ | @sec:oint-index |
| $\eta_S$ | una forma duale di una sottovarietà $S$ | @sec:oint-duality |
| $e(E)$ | il numero di Eulero di un fibrato vettoriale orientato $E$ | @sec:oint-duality |
| $\operatorname{lk}(K, L)$ | il numero di allacciamento di $K$ e $L$ | @sec:oint-linking |
