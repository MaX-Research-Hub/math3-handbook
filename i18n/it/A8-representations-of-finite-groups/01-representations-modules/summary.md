---
title: Riepilogo
source: content/A8-representations-of-finite-groups/01-representations-modules/summary.md
source_hash: "823eb0d5"
translator: agent
reviewed_by: ""
---

- Una rappresentazione di $G$ su $k$ è un omomorfismo $\rho: G \to \mathrm{GL}(V)$, e il suo grado è $\dim V$ (@def:rgal-representation). Il triangolo ne dà due a $S_3$, di gradi $2$ e $3$, e un cambio di base lascia invariate le tracce.
- Le rappresentazioni banale, segno, di permutazione (@def:rgal-permutation) e regolare (@def:rgal-regular) esistono per molti gruppi. La traccia di una matrice di permutazione conta i punti fissi. $C_n$ agisce tramite radici dell'unità, $D_4$ e $Q_8$ tramite matrici $2 \times 2$, $S_n$ sui vettori di somma $0$, e $A_4$ e $S_4$ tramite rotazioni.
- Le applicazioni equivarianti confrontano le rappresentazioni (@def:rgal-intertwining), e i loro nuclei e immagini sono sottorappresentazioni (@prop:rgal-kernel-image). Il piano del triangolo è irriducibile (@prop:rgal-s3-irreducible), e l'irriducibilità dipende dal campo.
- Le rappresentazioni di $G$ su $k$ sono $k[G]$-moduli, con le applicazioni equivarianti come omomorfismi e le rappresentazioni irriducibili come moduli semplici (@thm:rgal-modules). Per il lemma di Schur, le rappresentazioni irriducibili di un gruppo abeliano finito su $\mathbb{C}$ hanno grado $1$ (@thm:rgal-abelian-degree-one), e il centro agisce tramite scalari.
- La duale agisce tramite $\rho(g^{-1})^{\mathsf{T}}$ (@def:rgal-dual), il prodotto tensoriale tramite prodotti di Kronecker (@def:rgal-tensor), e $\operatorname{Hom}(V, W) \cong V^{*} \otimes W$ (@prop:rgal-dual-tensor-hom).
- $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$ (@thm:rgal-hom-invariants). I caratteri lineari si fattorizzano attraverso $G/G'$ (@prop:rgal-linear-abelianization), e $S_n$ ha esattamente la rappresentazione banale e quella di segno (@prop:rgal-sign-standard).
- $S_3$ ha rappresentazioni irriducibili di gradi $1, 1, 2$ e $D_4$ di gradi $1, 1, 1, 1, 2$. Su $\mathbb{F}_2$ lo scorrimento di $C_2$ ha una retta invariante senza complemento invariante.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\rho(g)$ | una rappresentazione di un gruppo $G$ su uno spazio vettoriale $V$ | @sec:rgal-opening |
| $\mathrm{GL}(V)$ | il gruppo delle applicazioni lineari invertibili di uno spazio vettoriale $V$ | @sec:rgal-opening |
| $\operatorname{Hom}_G(V, W)$ | le applicazioni equivarianti da $V$ a $W$ | @sec:rgal-intertwiners |
| $V^{*}$ | lo spazio duale di $V$, con la rappresentazione duale | @sec:rgal-constructions |
| $V^G$ | i vettori invarianti di una rappresentazione $V$ di $G$ | @sec:rgal-invariants |
| $\chi(g)$ | un carattere di $G$; in questo capitolo un carattere lineare | @sec:rgal-invariants |
