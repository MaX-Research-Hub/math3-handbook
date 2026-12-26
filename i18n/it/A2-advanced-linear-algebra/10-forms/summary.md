---
title: Riepilogo
source: content/A2-advanced-linear-algebra/10-forms/summary.md
source_hash: "9e41cd1c"
translator: agent
reviewed_by: ""
---

- Una forma bilineare ha matrice $A$ con $a_{ij} = B(v_i, v_j)$ e $B(u, v) = x^{\mathsf T}Ay$. Un cambio di base sostituisce $A$ con la matrice congruente $P^{\mathsf T}AP$. Il rango non cambia, e il determinante cambia per un quadrato non nullo.
- Il radicale di $B$ è l'insieme dei vettori ortogonali a tutti gli elementi di $V$. La forma è non degenere quando il suo radicale è 0, il che avviene esattamente quando $\det A \neq 0$.
- Quando $1 + 1 \neq 0$, ogni forma simmetrica ammette una base ortogonale. L'eliminazione simmetrica la trova con $O(n^3)$ operazioni, e su $\mathbb{C}$ il rango è l'unico invariante.
- Una forma quadratica su un campo soddisfa $Q(av) = a^2Q(v)$ e ha una forma bilineare associata $B_Q(u, v) = Q(u + v) - Q(u) - Q(v)$. Quando $1 + 1 \neq 0$, la polarizzazione mette in corrispondenza biunivoca le forme quadratiche e le forme bilineari simmetriche.
- Legge d'inerzia di Sylvester: i numeri $n_+$, $n_-$ e $n_0$ di quadrati positivi, negativi e nulli non dipendono dalla base ortogonale. Due matrici reali simmetriche sono congruenti esattamente quando hanno la stessa segnatura.
- La segnatura si può determinare dai segni degli autovalori, dai segni dei pivot nell'eliminazione simmetrica, oppure dalle variazioni di segno dei minori principali di guida.
- La segnatura classifica le coniche e le superfici quadriche, e la segnatura dell'hessiana classifica un punto critico quando l'hessiana è non degenere.
- Una forma alternante soddisfa $B(v, v) = 0$. Essa possiede una base simplettica, quindi il suo rango è pari e il rango è il suo unico invariante. Il determinante di una matrice alternante è il quadrato del suo Pfaffiano.
- Una forma hermitiana si trasforma tramite $P^*AP$. Essa ammette una base ortogonale con valori $1$, $-1$ e $0$, e la sua segnatura conta i segni degli autovalori della sua matrice.
- La parte reale di una forma hermitiana è una forma simmetrica e la parte immaginaria è una forma alternante. Il determinante di una matrice hermitiana $2 \times 2$ è una forma quadratica reale di segnatura $(1, 3)$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{rad} B$ | il radicale di una forma bilineare | @sec:form-bilinear |
| $(n_+, n_-)$ | la segnatura di una forma quadratica reale | @sec:form-inertia |
| $J_m$ | la matrice della forma alternante standard su $F^{2m}$ | @sec:form-alternating |
| $\operatorname{Pf}(A)$ | il Pfaffiano di una matrice alternante di ordine pari | @sec:form-alternating |
