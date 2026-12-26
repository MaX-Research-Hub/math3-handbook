---
title: Esercizi
source: content/A2-advanced-linear-algebra/06-jordan-form/exercises.md
source_hash: "0bcaef29"
translator: agent
reviewed_by: ""
---

::: exercise exr:jor-small {level=1}
Trova la forma di Jordan di ciascuna matrice su $\mathbb{R}$ e una base di Jordan per la prima.
$$ \begin{bmatrix} 1 & 1 \\ -1 & 3 \end{bmatrix}, \quad \begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}. $$
:::

::: exercise exr:jor-three-by-three {level=1}
Trova la forma di Jordan di ogni matrice a partire dai ranghi delle potenze di $A - \lambda I$.
$$ \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & -3 & 3 \end{bmatrix}. $$
:::

::: exercise exr:jor-chain-basis {level=1}
Sia $N = \begin{bmatrix} 0 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$. Trova un vettore $v$ tale che $N^2 v \neq 0$, scrivi la catena $N^2 v, Nv, v$ e verifica che la matrice $S$ con queste colonne soddisfa $S^{-1} N S = J_3(0)$.
:::

::: exercise exr:jor-rank-data {level=2}
1. Una matrice nilpotente $8 \times 8$ ha $\operatorname{rank} N = 5$, $\operatorname{rank} N^2 = 2$ e $N^3 = 0$. Trova le dimensioni dei blocchi e il suo diagramma a punti.
2. Quante classi di similitudine di matrici complesse $6 \times 6$ hanno $\chi = (x - 1)^4 (x + 1)^2$?
3. Quante di esse hanno $m = (x - 1)^2 (x + 1)$?
:::

::: exercise exr:jor-exp {level=2}
Sia $A = \begin{bmatrix} 1 & 1 \\ -1 & 3 \end{bmatrix}$. Scrivi $A = 2I + N$, calcola $e^{tA}$ con il @thm:jor-exp-block e risolvi $x' = Ax$ con $x(0) = (1, 0)$.
:::

::: exercise exr:jor-similar-pairs {level=2}
1. Le matrici $\begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{bmatrix}$ e $\begin{bmatrix} 2 & 1 & 1 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$ sono simili?
2. Dimostra che ogni matrice quadrata complessa $A$ è simile ad $A^{\mathsf{T}}$. Usa i ranghi di $(A - \lambda I)^k$, oppure inverti l'ordine di una base di Jordan in un blocco.
:::

::: exercise exr:jor-commuting-block {level=2}
Sia $J = J_n(\lambda)$. Dimostra che le matrici $B$ tali che $BJ = JB$ sono i polinomi in $J$: le matrici triangolari superiori che sono costanti lungo ogni diagonale. Parti da $BN = NB$ con $N = J - \lambda I$ e confronta gli elementi.
:::

::: exercise exr:jor-power-limit {level=2}
Sia $J = J_2(0.9)$. Dimostra che $J^m \to 0$ e che l'elemento $(1, 2)$ di $J^m$ è $m (0.9)^{m-1}$. Trova il valore massimo di questo elemento per $m \geq 1$ e i valori di $m$ che lo raggiungono.
:::

::: exercise exr:jor-compute-structure {level=2 compute=true}
Sia
$$ A = \begin{bmatrix} 0 & 1 & 4 & 2 & -1 & 3 \\ 11 & -4 & 6 & 0 & -4 & 4 \\ 13 & -7 & -1 & -4 & -2 & -2 \\ -13 & 7 & 2 & 5 & 2 & 2 \\ -3 & 2 & 3 & 2 & 0 & 3 \\ -7 & 4 & -1 & 1 & 2 & 0 \end{bmatrix}. $$

1. Trova $\chi_A$ con la funzione `CharPoly` di `examples/A2/minpoly` e le sue radici razionali.
2. Usa l'@alg:jor-structure, oppure la funzione `Structure` di `examples/A2/jordan`, per trovare la forma di Jordan di $A$. Scrivi le successioni dei ranghi.
3. Trova $m_A$ dalle dimensioni dei blocchi e verificalo con `MinPoly`.
:::

::: exercise exr:jor-lean {level=2 lean=true}
In Lean con Mathlib, sia `N3 : Matrix (Fin 3) (Fin 3) ℚ` il blocco nilpotente $J_3(0)$, scritto come `!![0, 1, 0; 0, 0, 1; 0, 0, 0]`. Dimostra che `N3 ^ 3 = 0 ∧ N3 ^ 2 ≠ 0`. Questo afferma che l'indice di nilpotenza di $J_3(0)$ è $3$.
:::

::: lean exr:jor-lean
:::

::: exercise exr:jor-resonance {level=2}
Sia $A = C_2(0, 1)$, il blocco di Jordan reale della @def:jor-real-form con $a = 0$ e $b = 1$. Trova gli autovalori di $A$ e dimostra che la soluzione di $x' = Ax$ con $x(0) = e_3$ non è limitata. Confronta con la @fig:jor-real-blocks.
:::

::: exercise exr:jor-nilpotent-partitions {level=3}
Trova il numero di classi di similitudine di matrici nilpotenti $N$ di dimensione $6 \times 6$ tali che $N^3 = 0$. Per ciascuna classe, indica il rango di $N$ e di $N^2$.
:::

::: exercise exr:jor-bounded {level=3}
Sia $A$ una matrice quadrata complessa. Dimostra che ogni soluzione di $x' = Ax$ è limitata per $t \geq 0$ esattamente quando ogni autovalore ha $\operatorname{Re} \lambda \leq 0$ e ogni autovalore con $\operatorname{Re} \lambda = 0$ ha solo blocchi di dimensione $1$. Enuncia e dimostra lo stesso risultato per $u_{k+1} = A u_k$.
:::

::: exercise exr:jor-exp-form {level=3}
Dimostra che $e^{J_k(\lambda)}$ è simile a $J_k(e^{\lambda})$. Trova la forma di Jordan di $e^A$ a partire dalla forma di Jordan di $A$.
:::

::: exercise exr:jor-cyclic {level=3}
Supponiamo che $\chi_T$ si spezzi. Dimostra che $m_T = \chi_T$ esattamente quando ogni autovalore di $T$ ha un solo blocco di Jordan. Dimostra che questo avviene anche esattamente quando ogni autospazio di $T$ ha dimensione $1$.
:::

::: exercise exr:jor-square-block {level=3}
1. Dimostra che $J_k(0)^2$ ha due blocchi di Jordan, di dimensioni $\lceil k/2 \rceil$ e $\lfloor k/2 \rfloor$, per $k \geq 2$. Considera la catena $e_k, N e_k, N^2 e_k, \dots$ e dividila in passi pari e dispari.
2. Dimostra che $J_k(\lambda)^2$ è simile a $J_k(\lambda^2)$ per $\lambda \neq 0$.
:::

::: exercise exr:jor-sqrt-nilpotent {level=4 source=hornjohnson1991}
Dimostra che una matrice nilpotente ha una radice quadrata esattamente quando le dimensioni dei suoi blocchi, con l'aggiunta di zeri se servono, si possono dividere in coppie in modo che le due dimensioni di ogni coppia differiscano al massimo di $1$. Usa l'@exr:jor-square-block. Quale tra $J_2(0)$, $J_2(0) \oplus J_1(0)$ e $J_3(0) \oplus J_1(0)$ ha una radice quadrata?
:::

::: exercise exr:jor-dispute {level=4 source=brechenmacher2007}
Per una matrice quadrata $A$ di dimensione $n$, sia $D_j$ il massimo comun divisore monico dei minori $j \times j$ di $xI - A$, con $D_0 = 1$.

1. Per $A = J_k(\lambda)$, dimostra che $D_k = (x - \lambda)^k$ e $D_j = 1$ per $j < k$.
2. Per $A = J_2(\lambda) \oplus J_1(\lambda)$ e $A = \lambda I_3$, trova $D_1, D_2, D_3$.
3. Dimostra che matrici simili hanno gli stessi $D_j$. Allora i quozienti $D_j / D_{j-1}$, i fattori invarianti di Weierstrass, forniscono un criterio di similitudine che non richiede autovalori. Il Capitolo 7 dimostra che il criterio è completo.
:::
