---
title: Diagonalizzabilità
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/06-minp-diagonalizable.md
source_hash: "1a11516e"
translator: agent
reviewed_by: ""
---

A1 ha deciso la diagonalizzabilità contando gli autovettori: una matrice è diagonalizzabile quando la molteplicità geometrica di ogni autovalore è uguale alla sua molteplicità algebrica (A1, il @cor:eig-diagonalizable-multiplicities). Il polinomio minimo fornisce un criterio che non richiede autovettori.

::: theorem thm:minp-diagonalizable (Diagonalizzabilità) {lean="none: Mathlib has no diagonalizable operators in the sense of a basis of eigenvectors"}
Un operatore $T$ su uno spazio a dimensione finita su $F$ è diagonalizzabile esattamente quando il suo polinomio minimo si spezza su $F$ con radici distinte:
$$ m_T = (x - \lambda_1)(x - \lambda_2) \cdots (x - \lambda_k), \qquad \lambda_i \neq \lambda_j \text{ per } i \neq j. $$
:::

::: proof
Supponiamo che $T$ ammetta una base di autovettori e siano $\lambda_1, \dots, \lambda_k$ i suoi autovalori distinti. Poniamo $p = (x - \lambda_1) \cdots (x - \lambda_k)$. Per un autovettore $v$ con autovalore $\lambda_j$, i fattori di $p(T)$ commutano e $(T - \lambda_j I) v = 0$, quindi $p(T) v = 0$. Quindi $p(T)$ è nullo su una base, e $p(T) = 0$. Quindi $m_T$ divide $p$ e ha radici distinte. Ha come radice ogni $\lambda_j$ per il @thm:minp-minimal-polynomial, quindi in realtà $m_T = p$.

Viceversa, sia $m_T = (x - \lambda_1) \cdots (x - \lambda_k)$ con i $\lambda_i$ distinti. I fattori $x - \lambda_i$ sono irriducibili e distinti, e ciascuno ha esponente $1$. Per il @thm:minp-primary-decomposition, $V$ è la somma diretta degli spazi $\ker(T - \lambda_i I)$, che sono gli autospazi. Le basi degli autospazi, messe insieme, formano una base di $V$ formata da autovettori.
:::

::: example ex:minp-diagonalizable (Quattro applicazioni del criterio)
1. Una proiezione $P$ soddisfa $P^2 = P$, quindi $m_P$ divide $x^2 - x = x(x - 1)$. Questo ha radici distinte, quindi ogni proiezione è diagonalizzabile, con autovalori $0$ e $1$.
2. Se $F$ non ha caratteristica $2$, una matrice con $A^2 = I$ è diagonalizzabile: $m_A$ divide $x^2 - 1 = (x - 1)(x + 1)$, e $1 \neq -1$.
3. Lo scorrimento $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ha $m = (x - 1)^2$, con una radice multipla. Non è diagonalizzabile (@fig:minp-roots).
4. La rotazione di un angolo retto ha $m = x^2 + 1$. Su $\mathbb{R}$ non si spezza, quindi la rotazione non è diagonalizzabile su $\mathbb{R}$. Su $\mathbb{C}$ è $(x - i)(x + i)$, e la rotazione è diagonalizzabile su $\mathbb{C}$.
:::

::: pitfall pit:minp-char-two (Caratteristica 2)
Su $\mathbb{F}_2$, la matrice $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ soddisfa $A^2 = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix} = I$. Ma $x^2 - 1 = (x + 1)^2$ su $\mathbb{F}_2$, quindi $m_A = (x + 1)^2$ e $A$ non è diagonalizzabile. Il criterio del punto 2 richiede $1 \neq -1$.
:::

::: figure fig:minp-roots {fig=a2-minp-roots width=0.9}
Due matrici con lo stesso polinomio caratteristico $(x - 1)^2$ e polinomi minimi diversi. A sinistra: $I$, con $m = x - 1$; ogni retta è invariante. A destra: lo scorrimento $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, con $m = (x - 1)^2$; una griglia di punti si muove lungo rette orizzontali, e solo l'asse orizzontale è un autospazio unidimensionale.
:::

Il polinomio minimo della restrizione $T|_U$ a un sottospazio invariante divide $m_T$, poiché $m_T$ annulla $T|_U$. Un divisore di un prodotto di fattori distinti $x - \lambda_i$ è di nuovo un prodotto dello stesso tipo. Questo fornisce una breve dimostrazione di un lemma del Capitolo 4 (@lem:inv-restriction-diagonalizable).

::: corollary cor:minp-restriction (Restrizioni) {lean="none: Mathlib has the restriction of a semisimple operator, but no diagonalizable operators in the sense of a basis of eigenvectors"}
Se $T$ è diagonalizzabile e $U$ è invariante per $T$, allora $T|_U$ è diagonalizzabile.
:::

## Un criterio senza radici

Per applicare il @thm:minp-diagonalizable, dobbiamo sapere se $m_T$ ha una radice multipla. Si può stabilirlo senza trovare le radici. Una radice multipla $\lambda$ di $m$, con $m = (x - \lambda)^2 g$, è radice della derivata $m' = 2(x - \lambda) g + (x - \lambda)^2 g'$. Qui $m'$ è la derivata formale, definita dai coefficienti tramite $(x^k)' = k x^{k-1}$, e soddisfa la regola del prodotto su ogni campo.

::: proposition prop:minp-squarefree (Radici multiple)
Sia $F$ uguale a $\mathbb{Q}$, $\mathbb{R}$ o $\mathbb{C}$. Un polinomio non nullo $m$ su $F$ ha una radice multipla in $\mathbb{C}$ esattamente quando $\gcd(m, m') \neq 1$.
:::

::: proof
Il MCD è lo stesso su $F$ e su $\mathbb{C}$, poiché l'algoritmo di Euclide si esegue su $F$ e produce gli stessi resti anche su $\mathbb{C}$. Se $m = (x - \lambda)^2 g$, allora $x - \lambda$ divide sia $m$ sia $m'$. Viceversa, supponiamo che $x - \lambda$ divida $m$ e $m'$, e scriviamo $m = (x - \lambda) h$. Allora $m' = h + (x - \lambda) h'$, quindi $x - \lambda$ divide $h$ e $\lambda$ è una radice multipla.
:::

::: lean prop:minp-squarefree
:::

Quindi una matrice razionale è diagonalizzabile su $\mathbb{C}$ esattamente quando $\gcd(m_A, m_A') = 1$. Sia $m_A$ sia il MCD si ottengono da calcoli esatti su $\mathbb{Q}$: Krylov ed Euclide. La matrice iniziale ha $m_A = x^2 - 5x - 2$ e $m_A' = 2x - 5$, con resto costante $-\tfrac{33}{4}$, quindi è diagonalizzabile su $\mathbb{R}$, con autovalori $\tfrac{1}{2}(5 \pm \sqrt{33})$.

::: check chk:minp-diagonalizable
Senza trovare gli autovettori, stabilisci quali di queste matrici reali sono diagonalizzabili: $\begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$, $\begin{bmatrix} 2 & 5 \\ 0 & 2 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, e una matrice reale $3 \times 3$ con $A^3 = A$.
:::
