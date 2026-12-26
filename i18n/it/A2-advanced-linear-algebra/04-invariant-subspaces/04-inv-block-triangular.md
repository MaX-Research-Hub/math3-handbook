---
title: Matrici triangolari a blocchi
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/04-inv-block-triangular.md
source_hash: "237fbb0c"
translator: agent
reviewed_by: ""
---

Un sottospazio invariante si manifesta nella matrice di $T$ come un blocco di zeri, quando la base inizia con una base del sottospazio. In questa sezione $V$ ha dimensione $n$ e $U$ è un sottospazio di dimensione $m$ con $0 < m < n$. Scegliamo una base $u_1, \dots, u_m$ di $U$ e la estendiamo a una base $\mathcal{B} = (u_1, \dots, u_m, w_1, \dots, w_{n-m})$ di $V$. Sia $W = \operatorname{span}(w_1, \dots, w_{n-m})$, un complemento di $U$.

::: theorem thm:inv-block-triangular (Sottospazi invarianti e blocchi) {lean="none: Mathlib has block triangular matrices, but not the link between an invariant subspace and the blocks of the matrix in an adapted basis"}
1. $U$ è invariante rispetto a $T$ esattamente quando
$$ [T]_{\mathcal{B}} = \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} $$ {#eq:inv-block}
con $A$ di dimensione $m \times m$, $D$ di dimensione $(n - m) \times (n - m)$ e un blocco nullo di dimensione $(n - m) \times m$. Allora $A$ è la matrice di $T|_U$ nella base $u_1, \dots, u_m$.
2. $U$ e $W$ sono entrambi invarianti rispetto a $T$ esattamente quando, inoltre, $B = 0$. Allora $D$ è la matrice di $T|_W$ nella base $w_1, \dots, w_{n-m}$.
:::

::: proof
1. La colonna $j$ di $[T]_{\mathcal{B}}$ contiene le coordinate dell'immagine del $j$-esimo vettore di base (A1, la @def:matrix-of-map). Le coordinate in una base sono uniche, quindi un vettore appartiene a $U$ esattamente quando le sue ultime $n - m$ coordinate sono $0$. Quindi le prime $m$ colonne hanno zeri negli ultimi $n - m$ elementi esattamente quando ogni $Tu_j$ appartiene a $U$, e ciò vale esattamente quando $U$ è invariante. In tal caso $Tu_j = a_{1j} u_1 + \dots + a_{mj} u_m$, il che dice che la colonna $j$ di $A$ contiene le coordinate di $T|_U(u_j)$.

2. Allo stesso modo, le ultime $n - m$ colonne hanno zeri nei primi $m$ elementi esattamente quando ogni $Tw_j$ appartiene a $W$.
:::

La @fig:inv-block-shape mostra la forma. Con più sottospazi invarianti e $V = V_1 \oplus \dots \oplus V_k$, la stessa dimostrazione produce una matrice diagonale a blocchi, con la matrice di $T|_{V_j}$ come $j$-esimo blocco. L'esempio iniziale è il caso $\mathbb{R}^3 = (\text{piano}) \oplus (\text{retta})$.

::: figure fig:inv-block-shape {fig=a2-inv-block-shape width=0.95}
(a) La matrice di $T$ in una base che inizia con una base di $U$. Le prime $m$ colonne sono le immagini di $u_1, \dots, u_m$, quindi hanno zeri sotto il blocco $A$. (b) Nel piano, $U$ è una retta di autovettori: $Tu$ resta su $U$, e $Tw = bu + dw$ lascia la retta di $w$.
:::

::: pitfall pit:inv-basis-order (L'ordine della base conta)
Il blocco nullo si trova nell'angolo in basso a sinistra solo quando la base di $U$ viene per prima. Se viene per ultima, gli zeri si spostano nell'angolo in alto a destra. E un blocco nullo in basso a sinistra non dice nulla su $W$: il complemento $W$ è invariante solo quando anche $B = 0$.
:::

Il blocco $D$ ha anche un significato: è la matrice di un operatore sullo spazio quoziente $V/U$ del Capitolo 2. Ricorda che $V/U$ è lo spazio delle classi laterali $v + U$, e che $v + U = v' + U$ esattamente quando $v - v'$ appartiene a $U$.

::: definition def:inv-quotient-operator (Operatore quoziente)
Sia $U$ invariante rispetto a $T$. L'**operatore quoziente** $T/U \colon V/U \to V/U$ è dato da $(T/U)(v + U) = Tv + U$.
:::

::: lean def:inv-quotient-operator
:::

La formula non dipende dalla scelta di $v$ nella sua classe laterale. Se $v + U = v' + U$, allora $v - v'$ appartiene a $U$, quindi $Tv - Tv' = T(v - v')$ appartiene a $U$, e $Tv + U = Tv' + U$. Qui usiamo che $U$ è invariante. L'operatore $T/U$ è lineare perché lo è $T$.

::: proposition prop:inv-quotient-block (Il blocco del quoziente) {lean="none: Mathlib has the quotient of an operator by an invariant subspace, but not its matrix as a block of the matrix of T"}
Sia $U$ invariante rispetto a $T$, con l'@eq:inv-block. Le classi laterali $w_1 + U, \dots, w_{n-m} + U$ formano una base di $V/U$, e $D$ è la matrice di $T/U$ in questa base.
:::

::: proof
Ogni $v$ è della forma $u + c_1 w_1 + \dots + c_{n-m} w_{n-m}$ con $u$ in $U$, quindi $v + U = c_1(w_1 + U) + \dots + c_{n-m}(w_{n-m} + U)$ e le classi laterali generano. Se $c_1(w_1 + U) + \dots + c_{n-m}(w_{n-m} + U) = 0 + U$, allora $c_1 w_1 + \dots + c_{n-m} w_{n-m}$ sta in $U$, quindi è una combinazione di $u_1, \dots, u_m$. La base $\mathcal{B}$ è linearmente indipendente, dunque tutti i $c_l = 0$. La colonna $j$ della matrice dà $Tw_j = \sum_i b_{ij} u_i + \sum_l d_{lj} w_l$, quindi $(T/U)(w_j + U) = \sum_l d_{lj} (w_l + U)$.
:::

Così $A$ descrive $T$ all'interno di $U$, e $D$ descrive ciò che $T$ fa al resto, quando ignoriamo la parte in $U$. Il determinante della matrice a blocchi è il prodotto dei due.

::: lemma lem:inv-block-det (Determinante di una matrice triangolare a blocchi)
Sia $A$ una matrice $m \times m$ e $D$ una matrice $k \times k$. Allora
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \, \det D . $$
:::

::: proof
Per induzione su $m$. Chiamiamo la matrice a blocchi $M$ ed espandiamo $\det M$ lungo la prima colonna (A1, la @prop:cofactor-expansion). Solo i primi $m$ elementi $a_{11}, \dots, a_{m1}$ di questa colonna possono essere non nulli. Se eliminiamo la riga $i \leq m$ e la colonna $1$ di $M$, otteniamo la matrice a blocchi con $A_{i1}$ al posto di $A$, dove $A_{i1}$ è $A$ senza la riga $i$ e la colonna $1$. Per $m = 1$ si ottiene $D$, quindi $\det M = a_{11} \det D$. Per $m > 1$ l'ipotesi induttiva dà $\det D \det A_{i1}$ per ogni $i$, e
$$ \det M = \sum_{i=1}^{m} (-1)^{i+1} a_{i1} \det A_{i1} \det D = \det A \, \det D . $$
La dimostrazione usa solo somme e prodotti di elementi, quindi il lemma vale anche quando gli elementi sono polinomi in $x$.
:::

::: lean lem:inv-block-det
:::

::: corollary cor:inv-charpoly-factors (Fattorizzazione del polinomio caratteristico)
Se $U$ è invariante rispetto a $T$, allora il polinomio caratteristico di $T$ è il prodotto dei polinomi caratteristici di $T|_U$ e di $T/U$.
:::

::: proof
Con l'@eq:inv-block, $xI - [T]_{\mathcal{B}}$ è triangolare a blocchi con blocchi diagonali $xI - A$ e $xI - D$. Applichiamo il @lem:inv-block-det e usiamo la @prop:inv-quotient-block per $D$.
:::

::: lean cor:inv-charpoly-factors
:::

Quindi gli autovalori di $T$, con le loro molteplicità algebriche, sono quelli di $T|_U$ insieme a quelli di $T/U$. Nell'esempio iniziale, il piano $U$ dà $x^2 - 2x + 2$, e il quoziente è la matrice $1 \times 1$ $[2]$.

::: example ex:inv-quotient-small (Un quoziente nel piano)
Sia $T$ la matrice $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ su $\mathbb{R}^2$, e sia $U$ la retta dell'autovettore $u = (1, 1)$, con $Tu = 3u$. Prendi $w = (0, 1)$. Allora $Tw = (1, 2) = u + w$, quindi nella base $u, w$
$$ [T]_{\mathcal{B}} = \begin{bmatrix} 3 & 1 \\ 0 & 1 \end{bmatrix} . $$
L'operatore quoziente moltiplica la classe laterale $w + U$ per $1$, e il polinomio caratteristico è $(x - 3)(x - 1)$. La retta di $w$ non è invariante, perché $B = 1 \neq 0$. La retta di $(1, -1)$ è un complemento invariante.
:::

::: check chk:inv-block-triangular
Sia $A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 3 & 0 \\ 4 & 5 & 6 \end{bmatrix}$. Quali tra i piani $\operatorname{span}(e_1, e_2)$, $\operatorname{span}(e_1, e_3)$ e $\operatorname{span}(e_2, e_3)$ sono invarianti rispetto ad $A$? Usa la risposta per trovare gli autovalori di $A$.
:::
