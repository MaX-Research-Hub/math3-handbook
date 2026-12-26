---
title: Ancora il determinante
source: content/A2-advanced-linear-algebra/12-exterior-algebra/03-wedge-determinant.md
source_hash: "d5e6edca"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare sposta i vettori, quindi sposta i prodotti esterni di vettori. Questo determina un'applicazione lineare su ogni potenza esterna e, sulla potenza massima $\Lambda^n V$, è il determinante.

::: proposition prop:wedge-induced (Le potenze esterne di un'applicazione lineare)
Sia $T : V \to W$ lineare e $k \ge 1$. Esiste esattamente un'applicazione lineare $\Lambda^k T : \Lambda^k V \to \Lambda^k W$ tale che
$$ \Lambda^k T \, (v_1 \wedge \dots \wedge v_k) = T v_1 \wedge \dots \wedge T v_k \quad \text{per ogni } v_1, \dots, v_k \in V . $$
Per le applicazioni lineari $S : U \to V$ e $T : V \to W$ vale $\Lambda^k (T S) = \Lambda^k T \circ \Lambda^k S$ e $\Lambda^k \mathrm{id}_V = \mathrm{id}$.
:::

::: proof
L'applicazione $(v_1, \dots, v_k) \mapsto T v_1 \wedge \dots \wedge T v_k$ è $k$-lineare perché $T$ è lineare e il prodotto esterno è $k$-lineare, ed è alternante perché due $v_i$ uguali danno due $T v_i$ uguali. La proprietà universale della @def:wedge-exterior-power fornisce $\Lambda^k T$. Entrambi i membri di $\Lambda^k(TS) = \Lambda^k T \circ \Lambda^k S$ mandano $u_1 \wedge \dots \wedge u_k$ in $TSu_1 \wedge \dots \wedge TSu_k$, e i prodotti esterni generano $\Lambda^k U$, quindi le due applicazioni lineari coincidono. Lo stesso ragionamento dà $\Lambda^k \mathrm{id} = \mathrm{id}$.
:::

::: lean prop:wedge-induced
:::

## La potenza massima

Sia $\dim V = n$. Per il @thm:wedge-basis lo spazio $\Lambda^n V$ ha dimensione $\binom{n}{n} = 1$. Un'applicazione lineare da una retta in sé è la moltiplicazione per un numero. Quindi per un operatore $T$ su $V$ esiste esattamente un numero $d$ tale che $\Lambda^n T(\omega) = d\, \omega$ per ogni $\omega \in \Lambda^n V$, e la sua definizione non usa alcuna base.

::: theorem thm:wedge-det-top (Il determinante è l'azione sulla potenza massima)
Sia $T$ un operatore su uno spazio $V$ di dimensione $n \ge 1$ e sia $A$ la matrice di $T$ in una base $e_1, \dots, e_n$. Allora
$$ T v_1 \wedge \dots \wedge T v_n = \det A \; v_1 \wedge \dots \wedge v_n \quad \text{per ogni } v_1, \dots, v_n \in V . $$ {#eq:wedge-det-top}
Quindi il numero $d$ definito sopra è $\det A$, e $\det A$ è lo stesso per le matrici di $T$ in tutte le basi.
:::

::: proof
La colonna $j$ di $A$ contiene le coordinate di $T e_j$. Per l'@eq:wedge-coords con $k = n$ c'è un solo insieme $S = \{1, \dots, n\}$, e $A_S = A$, quindi $T e_1 \wedge \dots \wedge T e_n = \det A \; e_1 \wedge \dots \wedge e_n$. Poiché $e_1 \wedge \dots \wedge e_n$ genera $\Lambda^n V$, l'applicazione $\Lambda^n T$ è la moltiplicazione per $\det A$, e questo è l'@eq:wedge-det-top. Il numero $d$ è stato definito senza una base, quindi ogni base dà lo stesso $\det A$.
:::

::: lean thm:wedge-det-top
:::

Definiamo il determinante $\det T$ di un operatore $T$ come questo numero. Quindi matrici simili hanno lo stesso determinante, perché il determinante appartiene all'operatore. La @fig:wedge-det-volume illustra il teorema nel piano: il quadrato unitario viene mandato in un parallelogramma di area orientata $\det T$.

::: figure fig:wedge-det-volume {fig=a2-wedge-det-volume width=0.95}
(a) $T = \begin{bmatrix} 1.5 & 0.5 \\ 0.25 & 1.75 \end{bmatrix}$ manda il quadrato unitario, in grigio, nel parallelogramma generato da $T e_1$ e $T e_2$, quindi $T e_1 \wedge T e_2 = 2.5\, e_1 \wedge e_2$. (b) $S = \begin{bmatrix} 0.5 & 1.5 \\ 1.25 & 0.75 \end{bmatrix}$ dà $S e_1 \wedge S e_2 = -1.5\, e_1 \wedge e_2$: l'area è $1.5$, e la rotazione da $S e_1$ a $S e_2$ è in senso orario.
:::

::: corollary cor:wedge-det-rules (Regole del determinante)
Siano $S$ e $T$ operatori su $V$, con $\dim V = n$.

1. $\det(ST) = \det S \det T$ e $\det \mathrm{id} = 1$.
2. $T$ è invertibile se e solo se $\det T \ne 0$.
:::

::: proof
Per la @prop:wedge-induced, $\Lambda^n(ST) = \Lambda^n S \circ \Lambda^n T$. Il membro di destra moltiplica per $\det T$ e poi per $\det S$, quindi $\det(ST) = \det S \det T$, e $\Lambda^n \mathrm{id} = \mathrm{id}$ dà $\det \mathrm{id} = 1$. Se $T$ è invertibile, allora $\det T \det T^{-1} = \det \mathrm{id} = 1$, quindi $\det T \ne 0$. Se $T$ non è invertibile, allora $T e_1, \dots, T e_n$ sono dipendenti per una base $e_i$, quindi il loro prodotto esterno $\det T \; e_1 \wedge \dots \wedge e_n$ è 0 per la parte 4 della @prop:wedge-alternating-rules.
:::

::: lean cor:wedge-det-rules
:::

In A1 la regola del prodotto @thm:det-product richiedeva le matrici elementari e un ragionamento a parte per le matrici singolari. Qui è un caso di $\Lambda^k(ST) = \Lambda^k S \circ \Lambda^k T$.

## Matrici composte

Per $k < n$ l'applicazione $\Lambda^k T$ ha anch'essa una matrice, nelle basi $e_S$. I suoi elementi sono i minori della matrice di $T$. Scriviamo $A[S, T]$ per la sottomatrice $k \times k$ di $A$ formata dalle righe in $S$ e dalle colonne in $T$.

::: proposition prop:wedge-compound (La matrice di $\Lambda^k A$) {lean="none: Mathlib has the basis of an exterior power, but not the compound matrix of a matrix"}
Sia $A$ una matrice $m \times n$, vista come applicazione $F^n \to F^m$, e $1 \le k \le \min(m, n)$. Nelle basi $e_T$ di $\Lambda^k F^n$ e $e_S$ di $\Lambda^k F^m$, la matrice di $\Lambda^k A$ ha l'elemento $\det A[S, T]$ alla riga $S$ e alla colonna $T$. Questa matrice, di dimensione $\binom{m}{k} \times \binom{n}{k}$, è la $k$-esima matrice composta $C_k(A)$, e $C_k(AB) = C_k(A)\, C_k(B)$.
:::

::: proof
Per $T = \{t_1 < \dots < t_k\}$, $\Lambda^k A (e_T) = A e_{t_1} \wedge \dots \wedge A e_{t_k}$, il prodotto esterno delle colonne $t_1, \dots, t_k$ di $A$. Per l'@eq:wedge-coords il suo coefficiente su $e_S$ è il minore di queste colonne sulle righe $S$, che è $\det A[S, T]$. La regola del prodotto è $\Lambda^k(AB) = \Lambda^k A \circ \Lambda^k B$ in termini di matrici.
:::

La @fig:wedge-compound mostra un elemento di una matrice composta per una matrice $3 \times 3$.

::: figure fig:wedge-compound {fig=a2-wedge-compound width=0.95}
(a) $A = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 2 \\ 0 & 1 & 1 \end{bmatrix}$ con le righe $\{1, 2\}$ e le colonne $\{1, 3\}$ evidenziate. (b) La matrice composta $C_2(A)$, la matrice di $\Lambda^2 A$ nella base $e_{12}, e_{13}, e_{23}$. L'elemento evidenziato alla riga $12$ e alla colonna $13$ è il minore $\det \begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix} = 2$. Qui $\det A = -7$ e $\det C_2(A) = 49$.
:::

La regola del prodotto per le matrici composte contiene una formula classica. Basta prendere $k$ uguale alla dimensione minore dei fattori.

::: corollary cor:wedge-cauchy-binet (Formula di Cauchy-Binet) {lean="none: Mathlib has no Cauchy-Binet formula for the determinant of a product of rectangular matrices"}
Sia $A$ una matrice $k \times n$ e $B$ una matrice $n \times k$. Allora
$$ \det(AB) = \sum_{S} \det A[\{1, \dots, k\}, S] \; \det B[S, \{1, \dots, k\}] , $$ {#eq:wedge-cauchy-binet}
dove $S$ varia tra i sottoinsiemi di $k$ elementi di $\{1, \dots, n\}$. Se $k > n$ la somma è vuota e $\det(AB) = 0$.
:::

::: proof
Lo spazio $\Lambda^k F^k$ ha l'unico elemento di base $e_{\{1, \dots, k\}}$, quindi $C_k(AB)$ è la matrice di ordine 1 con elemento $\det(AB)$ per il @thm:wedge-det-top. La matrice $C_k(A)$ è una riga con elementi $\det A[\{1, \dots, k\}, S]$, e $C_k(B)$ è una colonna con elementi $\det B[S, \{1, \dots, k\}]$. Quindi l'@eq:wedge-cauchy-binet è $C_k(AB) = C_k(A) C_k(B)$. Per $k > n$, $\Lambda^k F^n = 0$, e $\Lambda^k(AB)$ si fattorizza attraverso lo spazio nullo.
:::

::: check chk:wedge-determinant
1. Per l'operatore $T(x, y) = (x + y, 2y)$ su $F^2$, calcola $T e_1 \wedge T e_2$ e ricava $\det T$.
2. Sia $A$ una matrice $3 \times 3$. Qual è la dimensione di $C_2(A)$, e che cos'è $C_3(A)$?
3. Usa l'@eq:wedge-cauchy-binet per trovare $\det(AB)$ con $A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix}$ e $B = A^{\mathsf T}$.
:::
