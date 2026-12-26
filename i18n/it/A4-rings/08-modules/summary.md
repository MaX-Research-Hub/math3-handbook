---
title: Riepilogo
source: content/A4-rings/08-modules/summary.md
source_hash: "700a3ff7"
translator: agent
reviewed_by: ""
---

- Un modulo su un anello commutativo $R$ è un gruppo abeliano con un prodotto per gli elementi di $R$ che soddisfa le regole di uno spazio vettoriale (@def:modh-module). Gli spazi vettoriali sono i moduli su un campo, i gruppi abeliani sono i moduli su $\mathbb{Z}$, e un operatore $T$ su $V$ rende $V$ un modulo $V_T$ su $F[x]$. Un omomorfismo di moduli conserva le somme e i prodotti per gli scalari (@def:modh-homomorphism).
- Un sottomodulo è un sottogruppo chiuso rispetto agli scalari, e il quoziente $M/N$ è a sua volta un modulo (@def:modh-submodule, @def:modh-quotient). I sottomoduli di $V_T$ sono i sottospazi $T$-invarianti. I teoremi di isomorfismo valgono per i moduli nella stessa forma che hanno per i gruppi e per gli anelli (@thm:modh-isomorphism-theorems).
- $\operatorname{Hom}_R(M, N)$ è un $R$-modulo, e $\operatorname{Hom}_R(R, M) \cong M$ (@prop:modh-hom-from-r). Un omomorfismo ha un nucleo, un'immagine e un conucleo. Su $\mathbb{Z}$, $\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/\gcd(m, n)$ (@prop:modh-hom-cyclic).
- $M = N \oplus K$ esattamente quando $N \cap K = 0$ e $N + K = M$ (@prop:modh-internal). Un sottomodulo $N$ è un addendo diretto esattamente quando un omomorfismo $M \to N$ fissa ogni elemento di $N$ (@prop:modh-summand). Su $\mathbb{Z}$ un sottomodulo può non avere un complemento: $2\mathbb{Z}$ non ne ha in $\mathbb{Z}$.
- Un modulo libero ha una base, e un omomorfismo che parte da esso può mandare gli elementi della base dove si vuole (@thm:modh-free-universal). Ogni modulo è un quoziente di un modulo libero (@prop:modh-quotient-of-free). Su un anello commutativo non nullo, $R^m \cong R^n$ solo quando $m = n$ (@thm:modh-rank). Una matrice su $R$ è invertibile esattamente quando il suo determinante è un elemento invertibile. $\mathbb{Z}/n$ e $\mathbb{Q}$ non sono liberi su $\mathbb{Z}$ (@prop:modh-q-not-free).
- Una successione esatta breve $0 \to N \to M \to P \to 0$ si spezza esattamente quando $M \cong N \oplus P$ in modo compatibile con le applicazioni (@thm:modh-split). Ogni successione esatta breve che termina con un modulo libero si spezza (@prop:modh-free-splits). La successione $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ non si spezza.
- $Rm \cong R/\operatorname{Ann}(m)$ (@prop:modh-cyclic). Su un dominio d'integrità gli elementi di torsione formano un sottomodulo, e $M/M_{\mathrm{tors}}$ è privo di torsione (@prop:modh-torsion-submodule).
- Una matrice $A$ presenta il modulo $R^n / AR^k$ (@def:modh-presentation). Matrici equivalenti presentano moduli isomorfi, e $xI - A$ presenta $V_A$ su $F[x]$. Su $\mathbb{Z}$ una riduzione per colonne a forma a scala dà l'ordine di $\mathbb{Z}^n / A\mathbb{Z}^k$ come prodotto dei pivot, e $|\det A|$ per una matrice quadrata (@alg:modh-quotient-order, @prop:modh-quotient-order).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V_T$ | il modulo su $F[x]$ di un operatore $T$ su $V$ | @sec:modh-modules |
| $\operatorname{Hom}_R(M, N)$ | il modulo degli omomorfismi da $M$ a $N$ | @sec:modh-homomorphisms |
| $\operatorname{coker} \varphi$ | il conucleo di $\varphi$, il quoziente del codominio per l'immagine | @sec:modh-homomorphisms |
| $M \oplus N$ | la somma diretta di due moduli | @sec:modh-direct-sums |
| $\operatorname{Ann}(m)$ | l'annullatore di $m$, gli scalari $r$ tali che $rm = 0$ | @sec:modh-torsion |
| $M_{\mathrm{tors}}$ | il sottomodulo di torsione di un modulo su un dominio d'integrità | @sec:modh-torsion |
