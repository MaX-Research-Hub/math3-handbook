---
title: Il teorema matrice-albero
source: content/D1-discrete-mathematics/11-trees/07-matrix-tree-theorem.md
source_hash: "ad15eac9"
translator: agent
reviewed_by: ""
---

La formula di Cayley conta gli alberi ricoprenti del grafo completo. Per altri grafi, un elenco di tutti gli alberi ricoprenti diventa presto troppo lungo: il grafo del cubo $Q_3$ ne ha 384. Nel 1847 Kirchhoff trovò un conteggio con un determinante [@kirchhoff1847]. Studiava le correnti nelle reti di fili, e gli alberi ricoprenti comparvero nella soluzione delle sue equazioni. La parte seguente espone il suo teorema con le matrici di A1.

## Alberi e determinanti {#sec:tree-matrix-tree-link link=A1}

Questa sezione usa i determinanti di A1. Sia $G$ un grafo con vertici $1, \dots, n$. La sua [[graph-laplacian|matrice laplaciana]] è $L = D - A$, dove $A$ è la [[adjacency-matrix|matrice di adiacenza]] e $D$ è la matrice diagonale dei gradi. Quindi $L_{vv} = \deg v$, $L_{uv} = -1$ quando $u$ e $v$ sono adiacenti, e $L_{uv} = 0$ altrimenti. Ogni riga di $L$ ha somma 0, quindi $\det L = 0$. Il conteggio degli alberi si trova in un [[determinant|determinante]] più piccolo.

::: theorem thm:tree-matrix-tree (Il teorema matrice-albero) {lean="none: the matrix-tree theorem is not in Mathlib; Mathlib has the Laplacian `SimpleGraph.lapMatrix`, but not the Cauchy-Binet formula"}
Sia $G$ un grafo con vertici $1, \dots, n$ e matrice laplaciana $L$. Sia $L_v$ la matrice che si ottiene cancellando da $L$ la riga e la colonna del vertice $v$. Allora $\tau(G) = \det L_v$ per ogni vertice $v$.
:::

Quindi ogni [[minor|minore]] di $L$ di ordine $n - 1$ ottenuto togliendo la stessa riga e la stessa colonna ha lo stesso valore, e tale valore è il numero degli alberi ricoprenti. Se $G$ non è connesso, il valore è 0. Non dimostriamo il teorema qui. Due dimostrazioni brevi usano la formula di Cauchy-Binet per $L = B^{\mathsf T} B$, con la matrice di incidenza $B$ di A1, oppure l'induzione sul numero degli archi. Le note di questo capitolo indicano le fonti.

Per il grafo completo $K_4$ ogni vertice ha grado 3. Cancella la riga e la colonna del vertice 4:
$$ \det L_4 = \det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 3 & -1 \\ -1 & -1 & 3 \end{bmatrix} = 16 = 4^{4-2} , $$
come dice la formula di Cayley. Per $K_4$ senza l'arco $34$, prendi $v = 1$. I vertici 2, 3, 4 hanno gradi 3, 2, 2, e
$$ \det L_1 = \det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 2 & 0 \\ -1 & 0 & 2 \end{bmatrix} = 12 - 2 - 2 = 8 , $$
il conteggio dell'@ex:tree-count-small. Per il ciclo $C_4$ la matrice ridotta ha 2 sulla diagonale e $-1$ accanto, e il suo determinante è $4 = \tau(C_4)$.

Il determinante di una matrice di ordine $n - 1$ richiede circa $n^3$ operazioni con l'eliminazione. Quindi il teorema fornisce $\tau(G)$ per un grafo con mille vertici in poco tempo, mentre il numero degli alberi ricoprenti può avere migliaia di cifre.

::: check chk:tree-matrix-tree
1. Scrivi la matrice laplaciana del cammino $(1, 2, 3)$ e trova $\det L_2$.
2. Quanto vale $\det L_v$ per la stella $K_{1,3}$, per ogni $v$?
3. Sia $G$ il grafo di due triangoli che condividono un vertice. Usa il @chk:tree-spanning per prevedere $\det L_v$.
:::
