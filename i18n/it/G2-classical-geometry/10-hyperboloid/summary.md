---
title: Riepilogo
source: content/G2-classical-geometry/10-hyperboloid/summary.md
source_hash: "7fd5b241"
translator: agent
reviewed_by: ""
---

- La forma di Lorentz $\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3$ divide i vettori in vettori di tipo tempo, di tipo spazio e di tipo luce (@def:hyb-lorentz-form, @def:hyb-timelike). Per i vettori di tipo tempo la disuguaglianza di Cauchy-Schwarz si inverte (@thm:hyb-reverse-cauchy-schwarz).
- Il modello dell'iperboloide è la falda superiore $\langle x, x \rangle = -1$, con $\cosh d(x, y) = -\langle x, y \rangle$ (@def:hyb-hyperboloid). Le sue rette sono intersezioni con piani $n^{\perp}$ di normale di tipo spazio (@prop:hyb-line-normal), e la retta per $x$ e $y$ ha come normale $J(x \times y)$ (@prop:hyb-unique-line).
- Le isometrie sono le matrici di $\mathrm{O}^+(2,1)$ (@thm:hyb-isometries), e ciascuna è prodotto di al massimo tre riflessioni (@thm:hyb-three-reflections, @lem:hyb-swap).
- Un'isometria con determinante $1$ è ellittica, parabolica o una traslazione a seconda che la sua traccia sia minore, uguale o maggiore di $3$ (@thm:hyb-classification).
- I teoremi del coseno e dei seni valgono con $\cosh$ e $\sinh$ (@thm:hyb-law-cosines, @thm:hyb-law-sines), gli angoli determinano i lati (@thm:hyb-dual-law-cosines) e la somma degli angoli è minore di $\pi$ (@thm:hyb-angle-sum).
- Due rette si incontrano, sono parallele limite o ultraparallele a seconda che $|\langle m, n \rangle|$ sia minore, uguale o maggiore di $1$ (@prop:hyb-two-reflections). L'angolo di parallelismo soddisfa $\tan(\Pi(d)/2) = e^{-d}$ (@thm:hyb-angle-of-parallelism).
- $\mathbf{H}^2$ è un piano di Hilbert in cui l'assioma di Playfair non vale, quindi il postulato delle parallele è indipendente (@thm:hyb-independence). L'@alg:hyb-decompose e l'@alg:hyb-classify calcolano con le isometrie.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\langle x, y \rangle$ | la forma di Lorentz | @sec:hyb-lorentz |
| $\mathbf{H}^2$ | il modello dell'iperboloide del piano iperbolico | @sec:hyb-model |
| $L_n$ | la retta di normale unitaria $n$ | @sec:hyb-model |
| $\mathrm{O}(2,1)$ | il gruppo di Lorentz | @sec:hyb-lorentz-group |
| $\mathrm{O}^+(2,1)$ | il sottogruppo del gruppo di Lorentz che manda in sé la falda superiore | @sec:hyb-lorentz-group |
| $r_n$ | la riflessione rispetto a $L_n$ | @sec:hyb-lorentz-group |
| $R_\theta$, $B_t$, $P_s$ | la rotazione, la traslazione e l'applicazione parabolica del modello | @sec:hyb-classification |
| $\Pi(d)$ | l'angolo di parallelismo | @sec:hyb-parallels |
