---
title: Triangolarizzazione
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/05-inv-triangularization.md
source_hash: "960ec2ad"
translator: agent
reviewed_by: ""
---

Non ogni operatore ammette una base di autovettori. Ma sui numeri complessi ogni operatore ha una matrice triangolare superiore, e gli autovalori compaiono sulla sua diagonale. Una matrice triangolare superiore deriva da una catena di sottospazi invarianti, uno di ciascuna dimensione.

::: definition def:inv-flag (Bandiera) {lean="none: Mathlib has flags only as maximal chains of an order, without the condition that V_j has dimension j"}
Sia $\dim V = n$. Una **bandiera** in $V$ è una catena di sottospazi $\{0\} = V_0 \subset V_1 \subset \dots \subset V_n = V$ con $\dim V_j = j$ per ogni $j$.
:::

Una base $v_1, \dots, v_n$ determina la bandiera $V_j = \operatorname{span}(v_1, \dots, v_j)$. Ogni bandiera si ottiene da una base in questo modo: prendi $v_j$ in $V_j$ ma non in $V_{j-1}$. Allora $v_1, \dots, v_j$ sono linearmente indipendenti per la @prop:add-vector, quindi formano una base di $V_j$. La @fig:inv-flag mostra una bandiera in $\mathbb{R}^3$.

::: figure fig:inv-flag {fig=a2-inv-flag width=0.6}
Una bandiera in $\mathbb{R}^3$: il punto $0$, la retta $V_1$ per $v_1$, il piano $V_2$ per $v_1$ e $v_2$, e lo spazio $V_3 = \mathbb{R}^3$. Quando ogni $V_j$ è invariante per $T$, la matrice di $T$ nella base $v_1, v_2, v_3$ è triangolare superiore.
:::

::: proposition prop:inv-triangular-flag (Matrici triangolari e bandiere) {lean="none: the statement uses flags with the condition that V_j has dimension j, which Mathlib does not have"}
Sia $\mathcal{B} = (v_1, \dots, v_n)$ una base di $V$. La matrice $[T]_{\mathcal{B}}$ è triangolare superiore esattamente quando ogni sottospazio $V_j = \operatorname{span}(v_1, \dots, v_j)$ è invariante per $T$.
:::

::: proof
La colonna $j$ di $[T]_{\mathcal{B}}$ ha zeri sotto la diagonale esattamente quando $Tv_j$ appartiene a $V_j$. Se ogni $V_j$ è invariante, allora $Tv_j$ appartiene a $V_j$. Se ogni $Tv_i$ appartiene a $V_i$, allora per $i \leq j$ appartiene a $V_i \subseteq V_j$, quindi $V_j$ è invariante.
:::

::: definition def:inv-triangularizable (Triangolarizzabile) {lean="none: Mathlib has no triangularizable operators in the sense of a basis with an upper triangular matrix"}
Un operatore $T$ su uno spazio di dimensione finita è **triangolarizzabile** quando una qualche base gli assegna una matrice triangolare superiore. Una matrice quadrata è triangolarizzabile quando è simile a una matrice triangolare superiore.
:::

Un polinomio si spezza su $F$ quando è un prodotto di fattori $x - \lambda$ con tutti i $\lambda$ in $F$. Un campo è algebricamente chiuso quando ogni polinomio di grado almeno $1$ su di esso ha una radice in esso. Su un tale campo ogni polinomio si spezza: si elimina un fattore $x - \lambda$ per una radice $\lambda$, e si ripete. Il campo $\mathbb{C}$ è algebricamente chiuso per il teorema fondamentale dell'algebra. Il campo $\mathbb{R}$ non lo è, perché $x^2 + 1$ non ha radici reali.

::: theorem thm:inv-triangularization (Triangolarizzazione) {lean="none: Mathlib has the generalized eigenspaces that span V when the characteristic polynomial splits, but not a basis with an upper triangular matrix"}
Sia $T$ un operatore su uno spazio vettoriale $V$ su $F$ con $1 \leq \dim V < \infty$. Allora $T$ è triangolarizzabile esattamente quando il suo polinomio caratteristico si spezza su $F$. La diagonale di una matrice triangolare di $T$ contiene gli autovalori di $T$, ciascuno tante volte quante è la sua molteplicità algebrica. Su $\mathbb{C}$, o su un qualsiasi campo algebricamente chiuso, ogni operatore è triangolarizzabile.
:::

::: proof
Sia $\chi_T$ il polinomio caratteristico. Supponiamo che $[T]_{\mathcal{B}}$ sia triangolare superiore con diagonale $t_{11}, \dots, t_{nn}$. Allora $xI - [T]_{\mathcal{B}}$ è triangolare superiore e il suo determinante è il prodotto degli elementi diagonali (A1, la @prop:triangular-det). Quindi $\chi_T = (x - t_{11}) \cdots (x - t_{nn})$, che si spezza, e i $t_{jj}$ sono le radici di $\chi_T$ con le loro molteplicità.

Per il viceversa procediamo per induzione su $n = \dim V$. Per $n = 1$ ogni matrice è triangolare. Sia $n > 1$ e $\chi_T = (x - \lambda_1) \cdots (x - \lambda_n)$. La radice $\lambda_1$ è un autovalore, quindi $T$ ha un autovettore $v_1$, e $U = \operatorname{span}(v_1)$ è invariante. Per il @cor:inv-charpoly-factors, $\chi_T = (x - \lambda_1) \chi_{T/U}$. Semplifichiamo il fattore $x - \lambda_1$ nei due membri e otteniamo $\chi_{T/U} = (x - \lambda_2) \cdots (x - \lambda_n)$, che si spezza. Lo spazio $V/U$ ha dimensione $n - 1$. Per induzione esso ammette una base $c_2, \dots, c_n$ in cui la matrice di $T/U$ è triangolare superiore. Scegliamo $v_j$ in $V$ con $v_j + U = c_j$.

I vettori $v_1, \dots, v_n$ formano una base di $V$. Se $a_1 v_1 + \dots + a_n v_n = 0$, allora $a_2 c_2 + \dots + a_n c_n = 0 + U$, quindi $a_2 = \dots = a_n = 0$, e allora $a_1 = 0$. Sono $n$ vettori linearmente indipendenti in uno spazio di dimensione $n$. Per $j \geq 2$, $Tv_j + U = (T/U)(c_j)$ è una combinazione di $c_2, \dots, c_j$, quindi $Tv_j$ è una combinazione di $v_2, \dots, v_j$ più un vettore di $U$. Quindi $Tv_j$ appartiene a $\operatorname{span}(v_1, \dots, v_j)$ e la matrice è triangolare superiore.
:::

In forma matriciale: per ogni matrice complessa $A$ di dimensione $n \times n$ esiste una matrice invertibile $Q$ tale che $A = QTQ^{-1}$ con $T$ triangolare superiore. Il Capitolo 9 mostra che $Q$ può essere scelta unitaria. Questa è la forma di Schur, il risultato standard dei programmi per il calcolo degli autovalori.

::: example ex:inv-triangularize-2 (Una matrice due per due)
Sia $A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$. Allora $\chi_A = x^2 - 4x + 4 = (x - 2)^2$, e $A - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ ha rango $1$. Quindi gli unici autovettori sono i multipli di $v_1 = (1, -1)$, e $A$ non è diagonalizzabile. Prendi $v_2 = (1, 0)$. Allora $Av_2 = (3, -1) = v_1 + 2v_2$, e
$$ Q = \begin{bmatrix} 1 & 1 \\ -1 & 0 \end{bmatrix}, \qquad Q^{-1} A Q = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix} . $$
:::

La dimostrazione è un algoritmo, detto deflazione: trova un autovettore, mettilo per primo nella base, e procedi con il blocco in basso a destra. In virgola mobile, l'autovettore di ogni passo deriva da un'iterazione. Il nostro codice usa l'iterazione del quoziente di Rayleigh a partire da vettori casuali, e il Capitolo 14 ritorna a questi metodi. L'algoritmo colloca l'autovettore $v$ per primo e completa il resto della base con i vettori della base canonica $e_i$ per $i \neq j$, dove $v_j$ è l'elemento di modulo massimo di $v$. Quindi la nuova matrice di base $P$ ha determinante $\pm v_j \neq 0$.

::: algorithm alg:inv-triangularize (Triangolarizzazione per deflazione)
1. Poni $T = A$ e $Q = I$
2. per $k = 1, \dots, n - 1$
3. | sia $C$ il blocco in basso a destra di $T$, di dimensione $n - k + 1$
4. | trova un autovalore $\lambda$ e un autovettore $v$ di $C$
5. | sia $j$ l'indice dell'elemento di modulo massimo di $v$
6. | sia $P$ la matrice con colonne $v$ ed $e_i$ per $i \neq j$, e $\hat{P} = \operatorname{diag}(I_{k-1}, P)$
7. | sostituisci $T$ con $\hat{P}^{-1} T \hat{P}$ e $Q$ con $Q\hat{P}$
8. | poni a $0$ gli elementi della colonna $k$ sotto la diagonale
9. restituisci $T$ e $Q$, con $AQ = QT$
:::

Il passo dell'algoritmo modifica le righe e le colonne $k, \dots, n$ di $T$. Il prodotto $\hat{P}^{-1} T \hat{P}$ non richiede il calcolo dell'inversa, perché $P$ differisce da $I$ in una sola colonna. Ogni passo mantiene $Q^{-1} A Q = T$, e la nuova colonna $k$ è $\lambda e_k$ a meno di errori di arrotondamento, perché $P^{-1} C P e_1 = P^{-1} C v = \lambda e_1$.

```go file=examples/A2/proj/triangular.go region=deflate
// b is the lower right block of t, and b v = lambda v.
_, v, err := Eigenpair(block(t, k))
if err != nil {
    return nil, nil, err
}
j := largest(v) // v_j is not zero, so P is invertible
// left multiplication by P^-1 changes the rows k to n-1
for c := 0; c < n; c++ {
    col := make([]complex128, n-k)
    for i := range col {
        col[i] = t[k+i][c]
    }
    col = solveExchange(v, j, col)
    for i := range col {
        t[k+i][c] = col[i]
    }
}
for _, m := range []CMatrix{t, q} { // right multiplication by P
    for r := range m {
        m[r] = mulExchange(m[r], k, v, j)
    }
}
for i := k + 1; i < n; i++ { // P^-1 b P has the first column lambda e_1
    t[i][k] = 0
}
```

I test eseguono l'algoritmo su matrici reali e complesse casuali di dimensione da $2$ a $6$, su una rotazione, e su una matrice con un solo autovalore e con troppo pochi autovettori. Verificano che $T$ sia triangolare superiore, che $AQ = QT$, e che la traccia e il determinante di $A$ siano la somma e il prodotto degli elementi diagonali di $T$ (A1, il @thm:trace-det-eigenvalues).

Su $\mathbb{R}$, il teorema afferma che una matrice reale è triangolarizzabile su $\mathbb{R}$ esattamente quando tutti i suoi autovalori sono reali. Una rotazione del piano non lo è. Ma ogni operatore reale ammette comunque un piccolo sottospazio invariante.

::: proposition prop:inv-real-invariant (Operatori reali) {lean="none: the proof needs a complex eigenvalue of the complexification of T and its real and imaginary parts, and it is long"}
Ogni operatore $T$ su uno spazio vettoriale reale $V$ con $1 \leq \dim V < \infty$ ammette un sottospazio invariante di dimensione $1$ o $2$.
:::

::: proof
Sia $A$ la matrice di $T$ in una base. Il suo polinomio caratteristico ha una radice complessa $\lambda = a + bi$, per il teorema fondamentale dell'algebra. Se $b = 0$, allora $\lambda$ è un autovalore reale e un autovettore genera una retta invariante. Se $b \neq 0$, prendiamo un autovettore complesso $z = x + iy$ con $x, y$ in $\mathbb{R}^n$. Le parti reale e immaginaria di $Az = (a + bi)(x + iy)$ danno
$$ Ax = ax - by, \qquad Ay = bx + ay . $$
Quindi $\operatorname{span}(x, y)$ è invariante per $A$. Non è $\{0\}$, perché $z \neq 0$, e ha dimensione $1$ o $2$. I vettori di $V$ con coordinate in $\operatorname{span}(x, y)$ formano il sottospazio invariante di $T$.
:::

Per la matrice iniziale, $\lambda = 1 + i$ ha l'autovettore $(1, -i, 0)$, quindi $x = (1, 0, 0)$ e $y = (0, -1, 0)$. Essi generano il piano invariante $z = 0$. Ripeti la dimostrazione del @thm:inv-triangularization con questa proposizione al posto di un autovettore. Il risultato è una base in cui la matrice di $T$ è triangolare superiore a blocchi, con blocchi diagonali di dimensione $1$ o $2$.

::: check chk:inv-triangularization
La matrice di rotazione $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ è triangolarizzabile su $\mathbb{R}$? Su $\mathbb{C}$? Se lo è, quali numeri compaiono sulla diagonale?
:::
