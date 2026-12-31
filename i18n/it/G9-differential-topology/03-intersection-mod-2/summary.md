---
title: Riepilogo
source: content/G9-differential-topology/03-intersection-mod-2/summary.md
source_hash: "4345dd5c"
translator: agent
reviewed_by: ""
---

- Sia $X$ compatta e $Z \subseteq N$ un sottoinsieme chiuso, con $\dim X + \dim Z = \dim N$. La parità di $\# g^{-1}(Z)$ è la stessa per ogni $g$ trasversale omotopa a $f$. È il numero $I_2(f, Z)$ (@def:mint-intersection-number, @thm:mint-homotopy).
- Se $X = \partial W$ con $W$ compatta e $f$ si prolunga a $W$, allora $I_2(f, Z) = 0$ (@thm:mint-boundary). Se $\dim X \geq 1$ e $f$ è omotopa a un'applicazione costante, il numero è $0$ anche (@lem:mint-constant).
- Sul toro, i lacci delle classi $(a, b)$ e $(c, d)$ hanno numero $ad - bc$ modulo $2$, per ogni intero (@prop:mint-torus-loops).
- Per un punto $Z = \{y\}$ il numero è $\deg_2 f$. L'identità ha grado $1$, quindi una varietà compatta di dimensione positiva senza bordo non è contraibile (@prop:mint-degree, @prop:mint-contractible).
- Il numero $S \cdot S$ conta gli zeri di una sezione del fibrato normale. Una curva chiusa in una superficie è a un lato esattamente quando $C \cdot C = 1$ (@lem:mint-sections, @prop:mint-one-sided).
- In $\mathbb{R}P^n$ gli spazi lineari di dimensioni complementari hanno numero $1$, e $n$ polinomi con zeri comuni non degeneri ne hanno $d_1 \cdots d_n$ modulo $2$ (@prop:mint-projective, @prop:mint-bezout).
- $W_2(f, \mathbf{y})$ è la parità delle intersezioni con un raggio da $\mathbf{y}$ in quasi ogni direzione (@prop:mint-winding).
- Un'ipersuperficie connessa che è un sottoinsieme chiuso di una varietà semplicemente connessa la divide in esattamente due parti, ed è orientabile (@thm:mint-separation).
- Un'applicazione dispari $S^n \to S^n$ ha $\deg_2 f = 1$. Quindi $n$ funzioni dispari su $S^n$ hanno uno zero comune, e un iperpiano dimezza $n$ insiemi limitati di $\mathbb{R}^n$ (@thm:mint-odd-map, @cor:mint-common-zero, @cor:mint-ham-sandwich).
- Una spinta con $(1, \varepsilon, \varepsilon^2)$ rende esatto il test del raggio per coordinate intere (@alg:mint-ray-parity).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $I_2(f, Z)$ | il numero di intersezione modulo 2 di un'applicazione $f$ con una sottovarietà $Z$ | @sec:mint-number |
| $S \cdot Z$ | lo stesso numero per l'inclusione di una sottovarietà compatta $S$ | @sec:mint-number |
| $\deg_2 f$ | il grado modulo 2 di un'applicazione continua | @sec:mint-degree |
| $W_2(f, \mathbf{y})$ | il numero di avvolgimento modulo 2 di $f$ attorno a un punto | @sec:mint-separation |
