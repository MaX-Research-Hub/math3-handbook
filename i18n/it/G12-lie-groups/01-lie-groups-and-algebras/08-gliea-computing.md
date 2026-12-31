---
title: Calcolare un'algebra di Lie
source: content/G12-lie-groups/01-lie-groups-and-algebras/08-gliea-computing.md
source_hash: "911f0a07"
translator: agent
reviewed_by: ""
---

A9 calcola con un'algebra di Lie che è data con una base (@alg:lalg-structure-constants). Qui è nuovo il passo che viene prima: un programma trova la base dalle equazioni del gruppo.

Siano $S_1, \dots, S_r$ matrici reali $n \times n$ e sia $G$ il gruppo di tutte le $A \in GL(n, \mathbb{R})$ tali che $A^{\mathsf{T}} S_i A = S_i$ per ogni $i$. Le $S_i$ non sono per forza per forza invertibili. $G$ è un sottogruppo chiuso, quindi è un gruppo di Lie di matrici (@thm:lgp-closed-subgroup).

::: proposition prop:gliea-null-space (L'algebra di Lie è un nucleo) {lean="none: the statement uses the Lie algebra of a matrix group, which this library has not defined yet"}
L'algebra di Lie di $G$ è $\mathfrak{g} = \{ X \in M(n, \mathbb{R}) : X^{\mathsf{T}} S_i + S_i X = 0 \text{ per } i = 1, \dots, r \}$.
:::

::: proof
Per il @thm:lgp-closed-subgroup, $X \in \mathfrak{g}$ esattamente quando $e^{tX^{\mathsf{T}}} S_i \, e^{tX} = S_i$ per ogni $i$ e $t$. La derivata in $t = 0$ è $X^{\mathsf{T}} S_i + S_i X = 0$. Viceversa, sia $X^{\mathsf{T}} S_i = -S_i X$. Allora $(X^{\mathsf{T}})^k S_i = S_i(-X)^k$ per ogni $k$, quindi $e^{tX^{\mathsf{T}}} S_i = S_i e^{-tX}$ e $X \in \mathfrak{g}$.
:::

Queste sono equazioni lineari nelle $n^2$ componenti di $X$, a coefficienti razionali se le $S_i$ sono razionali.

::: algorithm alg:gliea-lie-algebra (L'algebra di Lie del gruppo delle forme date)
In ingresso: matrici razionali $n \times n$ $S_1, \dots, S_r$.
In uscita: una base di $\mathfrak{g}$, le sue costanti strutturali, il suo centro e la sua forma di Killing con la segnatura.

1. Per ogni $i$ e ogni posizione $(j, l)$ scrivi l'equazione $\sum_k (S_i)_{kl} X_{kj} + \sum_k (S_i)_{jk} X_{kl} = 0$.
2. Trova una base $B_1, \dots, B_d$ del nucleo con la riduzione per righe su $\mathbb{Q}$.
3. Calcola le costanti strutturali $c_{ij}^k$ con l'@alg:lalg-structure-constants.
4. Il centro è formato dalle $\sum_i x_iB_i$ con $\sum_i x_i c_{ij}^k = 0$ per ogni $j$ e $k$. Trovalo come nucleo.
5. Calcola la matrice della forma di Killing con l'@alg:kill-gram e la sua segnatura con l'@alg:kill-signature.
:::

Il passo 3 riesce sempre, poiché $\mathfrak{g}$ è chiusa rispetto alla parentesi di Lie. Il lavoro sta nel passo 2: una riduzione per righe con $n^2$ incognite richiede circa $n^6$ operazioni. Il pacchetto costruisce le equazioni e le passa al calcolo del nucleo.

```go file=examples/G12/liealgebra/liealgebra.go region=algebra
func Algebra(n int, equations ...Matrix) []Matrix {
    all := Matrix{}
    for _, e := range equations {
        all = append(all, e...)
    }
    basis := []Matrix{}
    for _, v := range NullSpace(all, n*n) {
        x := New(n, n)
        for i := range v {
            x[i/n][i%n].Set(v[i])
        }
        basis = append(basis, x)
    }
    return basis
}
```

Sono ammesse anche altre equazioni lineari, per esempio $\operatorname{tr} X = 0$ per $SL$. Una forma complessa su $\mathbb{C}^n = \mathbb{R}^{2n}$ è una coppia di forme reali, la sua parte reale e la sua parte immaginaria. Insieme, le due impongono che $A$ sia lineare su $\mathbb{C}$, se la forma è non degenere. Per esempio, $h(Av, Aw) = h(v, w)$ per una forma hermitiana $h$ dà $h(iAv - A(iv), Aw) = 0$ per ogni $w$. Quindi $U(n)$, $O(n, \mathbb{C})$ e $Sp(2n, \mathbb{C})$ sono gruppi di due forme reali, e $Sp(n)$ di quattro. I test confermano le dimensioni della @prop:gliea-classical-dimensions per tutti gli ordini fino a $5$. La tabella mostra un altri risultati. Nelle ultime quattro righe è data una base di matrici, e il programma comincia dal passo 3.

| gruppo | dimensione | dimensione del centro | segnatura di $\kappa$ |
| --- | --- | --- | --- |
| $SU(2)$, $SO(3)$ | $3$ | $0$ | $(0, 3)$ |
| $SL(2, \mathbb{R})$ | $3$ | $0$ | $(2, 1)$ |
| $U(2)$ | $4$ | $1$ | $(0, 3)$ |
| $SO(1, 3)$ | $6$ | $0$ | $(3, 3)$ |
| $ax + b$ | $2$ | $0$ | $(1, 0)$ |
| $\mathrm{Heis}$ | $3$ | $1$ | $(0, 0)$ |
| $E(2)$ | $3$ | $0$ | $(0, 1)$ |
| gruppo di Poincaré | $10$ | $0$ | $(3, 3)$ |

L'algebra di $E(2)$ e quella di $SO(3)$ hanno la stessa dimensione, e la segnatura le distingue. Il risultato non dice niente sulle componenti di $G$ né sulla sua forma.

::: check chk:gliea-computing
1. Quale gruppo ha la forma $S = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ su $\mathbb{R}^2$, e qual è la dimensione della sua algebra di Lie?
2. Quante incognite e quante equazioni ha il passo 1 per $Sp(5)$ come gruppo di matrici reali?
3. Due gruppi hanno la stessa riga in una tabella di questo tipo. Le loro algebre di Lie devono essere isomorfe?
:::
