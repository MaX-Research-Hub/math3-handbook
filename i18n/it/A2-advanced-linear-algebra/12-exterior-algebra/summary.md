---
title: Riepilogo
source: content/A2-advanced-linear-algebra/12-exterior-algebra/summary.md
source_hash: "0123b991"
translator: agent
reviewed_by: ""
---

- Un'applicazione multilineare è lineare in ciascun argomento quando gli altri sono fissati (@def:wedge-multilinear). È alternante se vale 0 ogni volta che due argomenti sono uguali (@def:wedge-alternating). Allora cambia segno per uno scambio ed è 0 su vettori dipendenti (@prop:wedge-alternating-rules).
- La potenza esterna $\Lambda^k V$ trasforma ogni applicazione $k$-lineare alternante in un'unica applicazione lineare (@def:wedge-exterior-power). È un quoziente di $V^{\otimes k}$ (@prop:wedge-construction).
- Se $e_1, \dots, e_n$ è una base, gli $e_S$ con $S$ sottoinsieme di $k$ elementi formano una base, quindi $\dim \Lambda^k V = \binom{n}{k}$, e i coefficienti di $v_1 \wedge \dots \wedge v_k$ sono i minori $k \times k$ di $[v_1 \; \cdots \; v_k]$ (@thm:wedge-basis).
- Un'applicazione lineare $T$ induce $\Lambda^k T$ (@prop:wedge-induced). Sulla retta $\Lambda^n V$, $T$ agisce come moltiplicazione per $\det T$ (@thm:wedge-det-top), e la regola del prodotto ne consegue (@cor:wedge-det-rules).
- La matrice di $\Lambda^k A$ è la matrice composta $C_k(A)$ dei minori $k \times k$ (@prop:wedge-compound), che dà la formula di Cauchy-Binet (@cor:wedge-cauchy-binet).
- Il prodotto esterno $\Lambda^k V \times \Lambda^l V \to \Lambda^{k+l} V$ (@def:wedge-exterior-product) è associativo e commutativo graduato, $\beta \wedge \alpha = (-1)^{kl} \alpha \wedge \beta$ (@prop:wedge-product-rules). Con esso, $\Lambda V$ è un'algebra di dimensione $2^n$ (@def:wedge-exterior-algebra).
- I vettori sono indipendenti se e solo se il loro prodotto esterno non è 0 (@thm:wedge-independence), e questo consente di verificare l'appartenenza a un sottospazio generato (@cor:wedge-span).
- Un sottospazio di dimensione $k$ determina un prodotto esterno a meno di un fattore (@prop:wedge-subspace), i cui coefficienti sono le coordinate di Plücker (@def:wedge-decomposable).
- Un 2-vettore è decomponibile se e solo se le sue coordinate soddisfano le relazioni di Plücker $p_{ab} p_{cd} - p_{ac} p_{bd} + p_{ad} p_{bc} = 0$, e se $1 + 1 \ne 0$, se e solo se $\omega \wedge \omega = 0$ (@thm:wedge-decomposable).
- Un prodotto scalare su $V$ ne induce uno su $\Lambda^k V$ tramite $\det[\langle u_i, v_j \rangle]$ (@prop:wedge-inner), e $|v_1 \wedge \dots \wedge v_k|^2 = \det G = \sum_S \det(A_S)^2$ è il volume al quadrato del parallelepipedo generato dai $v_i$ (@thm:wedge-gram-volume).
- La stella di Hodge $\star : \Lambda^k V \to \Lambda^{n-k} V$ è determinata da $\alpha \wedge \star \beta = \langle \alpha, \beta \rangle \mathrm{vol}$ (@def:wedge-hodge-star), con $\star e_S = \varepsilon(S) e_{S'}$. In $\mathbb{R}^3$, $\star (u \wedge v) = u \times v$ (@ex:wedge-cross).
- La potenza simmetrica $S^k V$ trasforma le applicazioni $k$-lineari simmetriche in applicazioni lineari (@def:wedge-symmetric-power). È lo spazio dei polinomi omogenei di grado $k$, di dimensione $\binom{n+k-1}{k}$ (@thm:wedge-symmetric-basis).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $u \wedge v$ | il prodotto esterno di due vettori, o di un $k$-vettore e un $l$-vettore | @sec:wedge-powers |
| $\Lambda^{k} V$ | la $k$-esima potenza esterna di uno spazio vettoriale o di un'applicazione lineare, come $\Lambda^k V$ e $\Lambda^k T$ | @sec:wedge-powers |
| $C_{k}(A)$ | la $k$-esima matrice composta di una matrice, la matrice dei suoi minori di ordine $k$ | @sec:wedge-determinant |
| $\mathbb{P}(W)$ | lo spazio proiettivo di uno spazio vettoriale $W$, l'insieme delle rette per 0 in $W$ | @sec:wedge-plucker |
| $\mathrm{Gr}(k, V)$ | la Grassmanniana, l'insieme dei sottospazi di dimensione $k$ di uno spazio vettoriale | @sec:wedge-plucker |
| $\mathrm{vol}$ | l'elemento di volume di uno spazio con prodotto scalare orientato, il prodotto esterno di una base ortonormale positiva | @sec:wedge-volume |
| $\star \alpha$ | la stella di Hodge di un $k$-vettore | @sec:wedge-volume |
| $S^{k} V$ | la $k$-esima potenza simmetrica di uno spazio vettoriale | @sec:wedge-symmetric |
