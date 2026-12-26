---
title: Riepilogo
source: content/A6-modules/08-tensor-algebras/summary.md
source_hash: "86567c7b"
translator: agent
reviewed_by: ""
---

- L'algebra tensoriale $T(M) = \bigoplus_k T^k(M)$ moltiplica i tensori scrivendone uno dopo l'altro (@def:talg-tensor-algebra). Ogni applicazione lineare da $M$ a un'$R$-algebra si estende ad essa (@thm:talg-universal), e $T(R^n)$ è l'algebra libera $R\langle x_1, \dots, x_n \rangle$ (@def:talg-free-algebra).
- L'algebra simmetrica $S(M)$ rende $M$ commutativa. $S(R^n) \cong R[x_1, \dots, x_n]$ (@thm:talg-polynomials), e $S(\mathbb{Z}/2) \cong \mathbb{Z}[x]/(2x)$ (@ex:talg-sym-z2).
- L'algebra esterna $\Lambda(M)$ impone $x \wedge x = 0$. Su ogni anello commutativo, $\Lambda^k(R^n)$ è libero di rango $\binom{n}{k}$ con base $e_S$ (@thm:talg-exterior-basis).
- La potenza superiore dà il determinante su un anello (@prop:talg-det-top), l'identità dell'aggiunta (@prop:talg-adjugate), il teorema di Cayley-Hamilton (@thm:talg-cayley-hamilton) e il fatto che gli endomorfismi suriettivi di moduli finitamente generati sono iniettivi (@prop:talg-surjective-injective).
- Gli ideali di Fitting, gli ideali dei minori di una matrice di presentazione, non dipendono dalla presentazione (@thm:talg-fitting-invariant), e $\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$ (@prop:talg-fitting-annihilator).
- Nell'algebra di Clifford $\operatorname{Cl}(V, q)$, $v^2 = q(v)$ (@def:talg-clifford-algebra). Ha dimensione $2^{\dim V}$ (@thm:talg-clifford-dimension), e $\operatorname{Cl}(\mathbb{R}^2, -x^2 - y^2) \cong \mathbb{H}$ (@prop:talg-clifford-quaternions).
