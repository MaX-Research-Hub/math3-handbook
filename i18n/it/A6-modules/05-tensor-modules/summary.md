---
title: Riepilogo
source: content/A6-modules/05-tensor-modules/summary.md
source_hash: "94f52150"
translator: agent
reviewed_by: ""
---

- Un'applicazione bilanciata $M \times N \to A$, con $M$ modulo destro e $N$ modulo sinistro su $R$, è additiva in ciascuna variabile e sposta gli scalari: $\beta(mr, n) = \beta(m, rn)$ (@def:tnsm-balanced-map). Con due moduli sinistri su un anello non commutativo, tutte queste applicazioni possono essere $0$.
- $M \otimes_R N$ è il gruppo abeliano libero su $M \times N$ modulo le relazioni di un'applicazione bilanciata (@def:tnsm-tensor-product). Ogni applicazione bilanciata si fattorizza attraverso di esso con esattamente un omomorfismo (@thm:tnsm-universal). Su un anello commutativo è un $R$-modulo, e i bimoduli danno moduli (@prop:tnsm-commutative, @prop:tnsm-bimodule). $R \otimes_R N \cong N$ (@prop:tnsm-unit).
- Su $\mathbb{Z}$: $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$, $\mathbb{Q} \otimes T = 0$ per un gruppo di torsione $T$, e $\mathbb{Q} \otimes \mathbb{Q} \cong \mathbb{Q}$. In generale $R/I \otimes_R M \cong M/IM$ (@thm:tnsm-quotient). I fattori invarianti di $A \otimes B$ provengono dai numeri $\gcd(a_i, b_j)$ (@alg:tnsm-groups).
- Il prodotto tensoriale è esatto a destra ma non esatto a sinistra: $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ diventa $0$ dopo il prodotto tensoriale con $\mathbb{Z}/2$ (@thm:tnsm-right-exact). Conserva le somme dirette, e $R^m \otimes R^n \cong R^{mn}$ su un anello commutativo (@prop:tnsm-direct-sums, @thm:tnsm-free).
- L'estensione degli scalari $S \otimes_R M$ porta un modulo a un anello più grande. Sui moduli liberi applica $R \to S$ agli elementi di una matrice, e conserva i conuclei ma non i nuclei (@def:tnsm-extension-of-scalars).
- Il prodotto tensoriale di due $R$-algebre è un'algebra con $(a \otimes b)(a' \otimes b') = aa' \otimes bb'$ (@thm:tnsm-algebra). $k[x] \otimes k[y] \cong k[x, y]$, $M_m(k) \otimes M_n(k) \cong M_{mn}(k)$ e $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$ (@prop:tnsm-matrix-algebras, @prop:tnsm-cc).
- $k[x]/(f) \otimes_k L \cong L[x]/(f)$, un prodotto degli anelli $L[x]/(g_i^{e_i})$ per i fattori di $f$ su $L$ (@thm:tnsm-fields). È un prodotto di campi quando tutti gli $e_i$ sono $1$, e ha elementi nilpotenti altrimenti. Su $\mathbb{Q}$ i fattori provengono da un solo polinomio, il polinomio caratteristico di una somma di Kronecker (@lem:tnsm-kronecker-sum, @alg:tnsm-fields).
