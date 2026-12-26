---
title: Equazioni lineari e serie di Neumann
source: content/N3-real-analysis/08-contractions/02-cmap-linear.md
source_hash: "07ad2170"
translator: agent
reviewed_by: ""
---

Sia $V$ uno spazio di Banach e sia $T \in L(V)$ un operatore lineare limitato. Vogliamo risolvere l'equazione
$$ x - Tx = y $$ {#eq:cmap-linear}
per un dato $y \in V$. Scritta come $x = Tx + y$, chiede un punto fisso dell'applicazione $F(x) = Tx + y$. Poiché $F(x) - F(x') = T(x - x')$, l'applicazione $F$ è lipschitziana con costante $\lVert T \rVert$. Quindi se $\lVert T \rVert < 1$, il @thm:cmap-banach dà esattamente una soluzione, per ogni $y$.

Le iterate di $F$ a partire da $x_0 = 0$ sono $x_1 = y$, $x_2 = Ty + y$, e in generale
$$ x_n = y + Ty + T^2 y + \cdots + T^{n-1} y . $$
Quindi la soluzione è la somma della serie $\sum_k T^k y$. La prossima proposizione somma la serie di operatori nello spazio di Banach $L(V)$ e trova l'inverso di $I - T$, dove $I$ è l'applicazione identità di $V$.

::: proposition prop:cmap-neumann (La serie di Neumann)
Sia $V$ uno spazio di Banach e sia $T \in L(V)$ con $\sum_{k \ge 0} \lVert T^k \rVert < \infty$. Ciò vale quando $\lVert T \rVert < 1$. Allora $I - T$ è una biiezione di $V$, il suo inverso è limitato, e
$$ (I - T)^{-1} = \sum_{k = 0}^\infty T^k \quad \text{in } L(V) . $$
Se $\lVert T \rVert < 1$, allora $\lVert (I - T)^{-1} \rVert \le 1/(1 - \lVert T \rVert)$.
:::

::: proof
Se $\lVert T \rVert < 1$, allora $\lVert T^k \rVert \le \lVert T \rVert^k$ per il @thm:nsp-bounded-continuous, quindi la serie delle norme converge per confronto con una serie geometrica. Lo spazio $L(V)$ è uno spazio di Banach per lo stesso teorema. Quindi per il @thm:nsp-absolute-series la serie $\sum_k T^k$ converge in $L(V)$ a un operatore $S$, con $\lVert S \rVert \le \sum_k \lVert T^k \rVert$. Per $\lVert T \rVert < 1$ questa è al più $\sum_k \lVert T \rVert^k = 1/(1 - \lVert T \rVert)$.

Sia $S_n = \sum_{k=0}^{n} T^k$. La somma telescopica dà
$$ (I - T) S_n = S_n (I - T) = I - T^{n+1} . $$
I termini di una serie convergente tendono a $0$, quindi $\lVert T^{n+1} \rVert \to 0$. La moltiplicazione per l'operatore fisso $I - T$ è un'applicazione lineare limitata di $L(V)$, quindi è continua, e $(I - T) S_n \to (I - T) S$. Passando al limite, $(I - T) S = S (I - T) = I$. Quindi $I - T$ è una biiezione con inverso $S$.
:::

::: lean prop:cmap-neumann
:::

La serie $\sum_k T^k$ è la **serie di Neumann** di $T$. È la serie geometrica $1/(1 - t) = \sum t^k$, con un operatore al posto del numero $t$. Le sue somme parziali sono le iterate viste sopra, quindi la @prop:cmap-a-posteriori dà una stima dell'errore per esse. La condizione $\sum \lVert T^k \rVert < \infty$ è più debole di $\lVert T \rVert < 1$. La @sec:cmap-integral-equations la usa per operatori le cui potenze decrescono rapidamente mentre l'operatore stesso non è piccolo.

Il Capitolo 11 usa il prossimo corollario nella dimostrazione del teorema della funzione inversa.

::: corollary cor:cmap-invertible-open (Piccole perturbazioni conservano l'invertibilità)
Sia $V$ uno spazio di Banach, e sia $A \in L(V)$ con inverso limitato. Se $B \in L(V)$ soddisfa $\lVert B - A \rVert < 1/\lVert A^{-1} \rVert$, allora $B$ ha anch'esso un inverso limitato.
:::

::: proof
Scriviamo $B = A(I - T)$ con $T = A^{-1}(A - B)$. Allora $\lVert T \rVert \le \lVert A^{-1} \rVert \, \lVert A - B \rVert < 1$, quindi $I - T$ ha un inverso limitato per la @prop:cmap-neumann. Quindi $B$ ha l'inverso limitato $(I - T)^{-1} A^{-1}$.
:::

::: lean cor:cmap-invertible-open
:::

## L'iterazione di Jacobi

Sia $A$ una matrice $n \times n$ con elementi $a_{ij}$, e sia $b \in \mathbb{R}^n$. Il sistema $Ax = b$ si può risolvere rispetto alle incognite sulla diagonale. Se tutti gli $a_{ii}$ sono diversi da $0$, allora l'equazione $i$-esima è
$$ x_i = \frac{1}{a_{ii}} \Big( b_i - \sum_{j \ne i} a_{ij} x_j \Big) . $$
L'iterazione di [Jacobi]{.idx} sostituisce nel secondo membro i vecchi valori di tutte le incognite e calcola nuovi valori. In forma matriciale, scriviamo $A = D + R$, dove $D$ è la parte diagonale di $A$. Allora il passo è $x \mapsto Tx + D^{-1} b$, con $T = -D^{-1} R$. La matrice $T$ ha elementi $-a_{ij}/a_{ii}$ fuori dalla diagonale e $0$ sulla diagonale.

La matrice $A$ è a dominanza diagonale stretta per righe quando $|a_{ii}| > \sum_{j \ne i} |a_{ij}|$ per ogni $i$. Per la norma del massimo su $\mathbb{R}^n$ la norma di una matrice è la sua massima somma di riga (@ex:nsp-operators). Quindi
$$ \lVert T \rVert_\infty = \max_i \frac{1}{|a_{ii}|} \sum_{j \ne i} |a_{ij}| < 1 , $$
e il @thm:cmap-banach dà quanto segue. Se $A$ è a dominanza diagonale stretta per righe, allora $Ax = b$ ha esattamente una soluzione, e le iterate di Jacobi vi convergono da qualsiasi punto di partenza, con costante $L = \lVert T \rVert_\infty$ nelle stime dell'errore.

::: example ex:cmap-jacobi (Un'iterazione di Jacobi)
Prendiamo il sistema $4x + y = 9$, $2x + 5y = 9$, con soluzione $(2, 1)$. La matrice è a dominanza diagonale stretta per righe, con $L = \max(\tfrac14, \tfrac25) = \tfrac25$. Il passo è
$$ (x, y) \mapsto \big( \tfrac14 (9 - y), \ \tfrac15 (9 - 2x) \big) . $$
Da $(0, 0)$ le iterate sono $(2.25, 1.8)$, $(1.8, 0.9)$, $(2.025, 1.08)$, $(1.98, 0.99)$ e $(2.0025, 1.008)$. La @fig:cmap-jacobi le mostra. L'ultimo passo ha grandezza $0.0225$, quindi la stima a posteriori è $\tfrac{0.4}{0.6} \cdot 0.0225 = 0.015$. L'errore vero è $0.008$.
:::

::: figure fig:cmap-jacobi {fig=n3-cmap-jacobi width=0.6}
Le iterate di Jacobi del sistema $4x + y = 9$, $2x + 5y = 9$ a partire dall'origine. Le due rette sono gli insiemi soluzione delle due equazioni, e si incontrano in $(2, 1)$. Le iterate saltano da una parte all'altra della soluzione, e la distanza da essa si riduce di un fattore al più $\tfrac25$ a ogni passo.
:::

Per un sistema grande con pochi elementi diversi da $0$ in ogni riga, un passo dell'iterazione è molto più economico dell'eliminazione di Gauss. Il metodo di Gauss-Seidel usa ogni nuovo valore appena è noto. Anche questo metodo converge per matrici a dominanza diagonale stretta (@exr:cmap-jacobi-practice).

::: check chk:cmap-linear
1. Trova la serie di Neumann della matrice $T$ con righe $(0, a)$ e $(0, 0)$, e l'inverso di $I - T$. Per quali valori di $a$ la serie converge?
2. La matrice con righe $(3, 1, 1)$, $(1, 3, 1)$ e $(1, 1, 3)$ è a dominanza diagonale stretta per righe? Trova $L$ per la sua iterazione di Jacobi.
3. Sia $\lVert T \rVert = \tfrac12$. Stima $\lVert (I - T)^{-1} - (I + T) \rVert$.
:::
