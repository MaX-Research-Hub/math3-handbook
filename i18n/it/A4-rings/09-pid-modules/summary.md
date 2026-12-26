---
title: Riepilogo
source: content/A4-rings/09-pid-modules/summary.md
source_hash: "d58459b8"
translator: agent
reviewed_by: ""
---

- Due matrici su $R$ sono equivalenti quando $B = PAQ$ con $P$ e $Q$ invertibili (@def:snf-equivalent). Matrici equivalenti presentano moduli isomorfi. La matrice caratteristica $xI - A$ su $F[x]$ e una matrice a coefficienti interi sono due casi di un'unica teoria.
- Su un dominio a ideali principali ogni sottomodulo di $R^n$ è libero di rango al più $n$ (@thm:snf-submodule-free), e ogni modulo finitamente generato ha una matrice di presentazione a colonne linearmente indipendenti (@prop:snf-presentation-exists). Su $\mathbb{Z}[x]$ l'ideale $(2, x)$ non è libero (@pit:snf-not-pid).
- Il passo di Bézout sostituisce due elementi $a, b$ con un massimo comune divisore e $0$ mediante una matrice di determinante $1$ (@lem:snf-bezout-step). Grazie a esso ogni matrice su un dominio a ideali principali è equivalente a una matrice diagonale $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ con $d_1 \mid d_2 \mid \dots \mid d_r$ (@thm:snf-smith). I prodotti $d_1 \cdots d_k$ sono i massimi comuni divisori $\Delta_k(A)$ dei minori $k \times k$, quindi la forma è unica a meno di elementi invertibili (@prop:snf-minors). Su un dominio euclideo la divisione con resto permette di calcolarla (@alg:snf-smith).
- Un sottomodulo $N$ di $R^n$ ha basi adattate: una base $e_1, \dots, e_n$ di $R^n$ e $d_1 \mid \dots \mid d_r$ con $d_1 e_1, \dots, d_r e_r$ base di $N$ (@prop:snf-stacked). Allora $R^n / N \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r}$ (@cor:snf-quotient-of-stacked).
- Teorema di struttura: un modulo finitamente generato su un dominio a ideali principali è $R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$ con elementi non invertibili $d_1 \mid \dots \mid d_t$ (@thm:snf-structure), e anche $R^s$ più moduli ciclici $R/(p^e)$ con $p$ irriducibile (@thm:snf-elementary). L'annullatore della parte di torsione è $(d_t)$ (@prop:snf-annihilator).
- Il rango, i fattori invarianti e i divisori elementari sono determinati da $M$ (@thm:snf-uniqueness). La dimostrazione conta le dimensioni $c_k(p)$ di $p^{k-1}T / p^kT$ sul campo $R/(p)$.
- Conseguenze. Un modulo finitamente generato privo di torsione è libero (@cor:snf-torsion-free). La parte di torsione si stacca come addendo diretto, con un complemento non unico (@cor:snf-torsion-split); $M$ richiede esattamente $s + t$ generatori (@prop:snf-generators); e $\mathbb{Z}/m \oplus \mathbb{Z}/n$ è ciclico esattamente quando $\gcd(m, n) = 1$ (@cor:snf-cyclic-test).
- Per $R = \mathbb{Z}$ il capitolo dà la struttura dei gruppi abeliani finitamente generati di A3 (@cor:snf-abelian-groups). Il piano $\mathbb{Z}^2$ ha $\sigma(n)$ sottogruppi di indice $n$ (@prop:snf-sublattice-count).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $a \sim b$ | $a$ e $b$ sono associati | @sec:snf-smith |
| $\ell(a)$ | il numero di fattori irriducibili di $a \neq 0$, contati con la loro molteplicità | @sec:snf-smith |
| $\Delta_k(A)$ | un massimo comune divisore dei minori $k \times k$ di $A$ | @sec:snf-smith |
| $\operatorname{diag}(d_1, \dots, d_r)$ | la matrice diagonale con gli elementi $d_1, \dots, d_r$ | @sec:snf-smith |
| $M_{\mathrm{tors}}$ | il sottomodulo di torsione di $M$ | @sec:snf-uniqueness |
| $c_k(p)$ | la dimensione di $p^{k-1}T / p^k T$ su $R/(p)$ | @sec:snf-uniqueness |
| $\sigma(n)$ | la somma dei divisori positivi di $n$ | @sec:snf-abelian |
