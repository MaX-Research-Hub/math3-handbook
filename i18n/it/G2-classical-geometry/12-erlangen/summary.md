---
title: Riepilogo
source: content/G2-classical-geometry/12-erlangen/summary.md
source_hash: "7e8c3e6a"
translator: agent
reviewed_by: ""
---

- Una geometria di Klein è un insieme con un gruppo transitivo, e i suoi teoremi riguardano gli invarianti del gruppo (@def:erl-klein-geometry, @def:erl-invariant). Più grande è il gruppo, meno invarianti ci sono.
- I gruppi euclideo, delle similitudini, affine e proiettivo formano una catena, e un teorema di un gruppo più grande vale per ciascuno di quelli più piccoli (@thm:erl-hierarchy). Una dimostrazione di una proprietà invariante può partire da una figura per ciascuna orbita (@prop:erl-transfer).
- Uno spazio omogeneo è l'insieme delle classi laterali di uno stabilizzatore (@thm:erl-homogeneous). I tre piani metrici sono $\mathrm{E}(2) / \mathrm{O}(2)$, $\mathrm{O}(3) / \mathrm{O}(2)$ e $\mathrm{O}^+(2,1) / \mathrm{O}(2)$ (@ex:erl-three-quotients), e in ciascuno la distanza è un invariante completo delle coppie (@prop:erl-invariants-pairs).
- Nel modello di Klein il piano iperbolico è l'interno di una conica, i suoi moti sono le trasformazioni proiettive che mandano la conica in sé, e $d_K = \tfrac12 |\log (A, B; P, Q)|$ (@thm:erl-klein-distance, @thm:erl-klein-isometric). Una conica senza punti reali dà la distanza ellittica (@prop:erl-elliptic-cayley-klein), e la distanza euclidea è un limite (@prop:erl-euclidean-limit).
- La riflessione $r_v(x) = x - 2 B(x, v) / B(v, v) \, v$ di una forma porta $x$ in $y$ quando $v = x - y$ (@def:erl-form-reflection, @lem:erl-reflection-moves-vector). Una sola dimostrazione scrive ogni isometria di $S^2$, $\mathrm{E}^2$ e $\mathbf{H}^2$ come prodotto di al massimo tre riflessioni (@thm:erl-three-reflections).
- Ogni elemento di $\mathrm{O}(B)$, per una forma non degenere su $\mathbb{R}^n$, è un prodotto di al massimo $n$ riflessioni, e $-I$ ne richiede $n$ (@thm:erl-cartan-dieudonne). L'@alg:erl-three-reflections scompone un'isometria di ciascuno dei tre piani con una sola formula.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $(X, G)$ | una geometria di Klein | @sec:erl-program |
| $G / H$ | l'insieme delle classi laterali di $H$ in $G$ | @sec:erl-homogeneous |
| $\kappa$ | la proiezione centrale da $\mathbf{H}^2$ al modello di Klein | @sec:erl-cayley-klein |
| $d_K$ | la distanza di Cayley-Klein | @sec:erl-cayley-klein |
| $\mathrm{O}(B)$ | il gruppo delle applicazioni lineari che conservano una forma bilineare simmetrica non degenere $B$ | @sec:erl-three-reflections |
| $r_v$ | la riflessione di una forma bilineare simmetrica $B$ rispetto a un vettore anisotropo $v$ | @sec:erl-three-reflections |
