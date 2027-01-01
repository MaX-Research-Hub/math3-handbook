---
title: Problemi ai minimi quadrati
source: content/C1-numerical-analysis/07-direct-methods/07-dls-least-squares.md
source_hash: "8d99ff4b"
translator: agent
reviewed_by: ""
---

Approssima con un polinomio di grado 9 i 50 valori equispaziati su $[0, 1]$, presi da $p(t) = 1 + t + \dots + t^{9}$, così che i coefficienti esatti siano tutti uguali a 1 e l'approssimazione sia esatta. Risolto con le equazioni normali e il metodo di Cholesky, i coefficienti calcolati hanno un errore di $1.5 \cdot 10^{-4}$. Risolto con QR di Householder, l'errore è $1.8 \cdot 10^{-10}$. Entrambi i metodi sono stabili all'indietro per il sistema che risolvono, quindi le sei cifre di differenza devono venire dai sistemi stessi. Questa sezione spiega la differenza e mostra quando conta.

## Due modi di risolvere il problema

Sia $A$ una matrice $m \times n$ con $m \ge n$ e rango $n$. La [[least-squares-solution|soluzione ai minimi quadrati]] minimizza $\lVert Ax - b \rVert_2$. Per il @thm:normal-equations essa risolve le [[normal-equations|equazioni normali]] $A^{\mathsf T} A x = A^{\mathsf T} b$. La matrice $A^{\mathsf T} A$ è simmetrica definita positiva, quindi si può applicare Cholesky: si calcola $A^{\mathsf T} A$ con $mn^{2}$ flop, sfruttando la sua simmetria, e la si fattorizza con $\frac{1}{3} n^{3}$.

L'altro modo usa la [[qr-factorization|fattorizzazione QR]] $A = QR$ mediante [[householder-reflection|riflessioni di Householder]] (@alg:householder-qr). Poiché $Q$ è ortogonale, $\lVert Ax - b \rVert_2 = \lVert Rx - Q^{\mathsf T} b \rVert_2$, e il minimo è raggiunto nella soluzione del sistema triangolare $R_1 x = c_1$, dove $R_1$ è il blocco $n \times n$ in alto di $R$ e $c_1$ le prime $n$ componenti di $Q^{\mathsf T} b$. La funzione Go `LeastSquares` applica le riflessioni alla matrice estesa $[A \; b]$, quindi non forma mai $Q$:

```go file=examples/C1/linsys/linsys.go region=householder-ls
for k := 0; k < n; k++ {
    norm := 0.0
    for i := k; i < m; i++ {
        norm = math.Hypot(norm, a[i][k])
    }
    if a[k][k] > 0 { // map column k to -sign(a_kk)||x|| e_k: no cancellation in v_k
        norm = -norm
    }
    vv := 0.0
    for i := k; i < m; i++ {
        v[i] = a[i][k]
        vv += v[i] * v[i]
    }
    vv += -2*v[k]*norm + norm*norm
    v[k] -= norm
    for j := k; j <= n; j++ { // apply I - 2vv^T/(v^Tv) to column j of [A b]
        s := 0.0
        for i := k; i < m; i++ {
            s += v[i] * a[i][j]
        }
        s *= 2 / vv
        for i := k; i < m; i++ {
            a[i][j] -= s * v[i]
        }
    }
}
x := make([]float64, n)
for i := range x {
    x[i] = a[i][n] // the first n entries of Q^T b
}
BackSub(a[:n], x) // Rx = (Q^T b)_{1..n}
```

Il costo è di $2mn^{2} - \frac{2}{3} n^{3}$ flop, circa il doppio di quello delle equazioni normali quando $m \gg n$. Per la @prop:nla-householder-stable la soluzione calcolata $\hat{x}$ è la soluzione esatta ai minimi quadrati per una matrice $A + \Delta A$ con $\lVert \Delta a_j \rVert_2 \le c_{mn} u \lVert a_j \rVert_2$ per ogni colonna, e per un $b$ leggermente modificato [@higham2002, Capitolo 20].

## Il numero di condizionamento si eleva al quadrato

Per una matrice di rango pieno si usa $\kappa_2(A) = \sigma_1 / \sigma_n$, il rapporto tra il massimo e il minimo dei [[singular-value|valori singolari]]. Per una matrice quadrata questo è il [[condition-number|numero di condizionamento]] nella norma 2.

::: proposition prop:dls-normal-equations-condition (Condizionamento delle equazioni normali) {lean="none: Mathlib has no singular values of a rectangular matrix, so no condition number kappa_2"}
Se $A$ è $m \times n$ con rango $n$, allora $\kappa_2(A^{\mathsf T} A) = \kappa_2(A)^{2}$.
:::

::: proof
Scrivi la [[svd|decomposizione ai valori singolari]] $A = U \Sigma V^{\mathsf T}$, con $\Sigma$ la matrice $m \times n$ con $\sigma_1 \ge \dots \ge \sigma_n > 0$ sulla diagonale. Allora $A^{\mathsf T} A = V (\Sigma^{\mathsf T} \Sigma) V^{\mathsf T}$ e $\Sigma^{\mathsf T} \Sigma = \operatorname{diag}(\sigma_1^{2}, \dots, \sigma_n^{2})$. Questa è una diagonalizzazione ortogonale della matrice simmetrica $A^{\mathsf T} A$, quindi i suoi valori singolari sono $\sigma_i^{2}$ e $\kappa_2(A^{\mathsf T} A) = \sigma_1^{2} / \sigma_n^{2}$.
:::

Gli errori di arrotondamento nel formare $A^{\mathsf T} A$ e $A^{\mathsf T} b$, e in Cholesky, hanno grandezza relativa $u$ per le equazioni normali. Quindi per il @thm:man-perturbation la soluzione calcolata ha un errore relativo di grandezza $\kappa_2(A)^{2} u$, anche quando l'approssimazione passa esattamente per i dati. QR di Householder in tal caso dà un errore di grandezza $\kappa_2(A) u$. Nell'esempio iniziale, $\kappa_2(A) \approx 3.6 \cdot 10^{6}$ per il grado 9, quindi $\kappa_2(A) u \approx 4 \cdot 10^{-10}$ e $\kappa_2(A)^{2} u \approx 1.4 \cdot 10^{-3}$. Entrambi gli errori sono pari o inferiori a queste grandezze.

La @fig:dls-least-squares mostra i due errori per tutti i gradi fino a 14. In scala logaritmica la linea in colore cresce circa il doppio più in fretta di quella nera, come prevede il numero di condizionamento elevato al quadrato. Per $d = 12$ si ha $\kappa_2(A) \approx 6.8 \cdot 10^{8}$ e $\kappa_2(A)^{2} \approx 4.6 \cdot 10^{17}$, circa 50 volte $1/u$, quindi la matrice $A^{\mathsf T} A$ calcolata non è definita positiva e Cholesky fallisce, mentre QR dà ancora 7 cifre esatte.

::: figure fig:dls-least-squares {fig=c1-dls-least-squares width=0.9}
L'errore massimo su un coefficiente nell'approssimazione ai minimi quadrati di $1 + t + \dots + t^{d}$ in 50 punti equispaziati di $[0, 1]$, nella base monomiale, in funzione del grado $d$, in scala logaritmica. In nero: QR di Householder. In colore: le equazioni normali con Cholesky; da $d = 12$ in poi, dove $\kappa_2(A)^{2} u$ vale 50 o più, Cholesky incontra un pivot non positivo, e i punti vuoti in alto segnalano questi fallimenti.
:::

Un caso contrario: le equazioni normali possono fallire anche se $A$ è ben condizionata rispetto alla precisione. Prendi la matrice di Läuchli [@lauchli1961]
$$ A = \begin{pmatrix} 1 & 1 \\ \epsilon & 0 \\ 0 & \epsilon \end{pmatrix} , \qquad A^{\mathsf T} A = \begin{pmatrix} 1 + \epsilon^{2} & 1 \\ 1 & 1 + \epsilon^{2} \end{pmatrix} . $$
Per $\epsilon = 10^{-9}$ la matrice $A$ ha rango 2 e $\kappa_2(A) \approx 1.4 \cdot 10^{9}$, quindi QR risolve il problema con circa 7 cifre esatte. Ma $\epsilon^{2} = 10^{-18}$ è inferiore a $u$, quindi $\operatorname{fl}(1 + \epsilon^{2}) = 1$, e la matrice $A^{\mathsf T} A$ calcolata è la matrice singolare con tutti gli elementi uguali a 1. L'informazione in $A$ è andata perduta nel momento in cui si sono formati i prodotti, prima ancora che venisse risolta qualche equazione.

## Quando il residuo è grande

Il quadrato del numero di condizionamento non è un difetto esclusivo delle equazioni normali. Il problema ai minimi quadrati in sé è più sensibile quando l'approssimazione è scarsa. Una perturbazione di $A$ di grandezza relativa $\epsilon$ cambia la soluzione di una quantità relativa dell'ordine
$$ \epsilon \left( \kappa_2(A) + \kappa_2(A)^{2} \frac{\lVert r \rVert_2}{\lVert A \rVert_2 \lVert x \rVert_2} \right) , $$
dove $r = b - Ax$ è il residuo nella soluzione [@bjorck1996, Capitolo 1]. Quando il residuo è piccolo, domina il primo termine, e QR è migliore delle equazioni normali di un fattore $\kappa_2(A)$. Quando il residuo è grande, ogni metodo ha il termine $\kappa^{2}$, e le equazioni normali perdono poco. Sono anche più veloci, e sono il metodo da preferire quando $\kappa_2(A)$ è piccolo, diciamo sotto $10^{3}$, poiché allora $\kappa_2(A)^{2} u$ è ancora piccolo.

::: pitfall pit:dls-monomials
I monomi $1, t, \dots, t^{d}$ su $[0, 1]$ formano una base mal condizionata: nella @fig:dls-least-squares $\kappa_2(A)$ cresce di un fattore circa 6 per ogni grado in più. Nessun risolutore può rimediare. Usa una base di [[orthogonal-polynomial|polinomi ortogonali]] o di polinomi di Chebyshev per approssimazioni di grado elevato (@sec:bap-least-squares).
:::

::: check chk:dls-least-squares
1. Se $\kappa_2(A) = 10^{5}$, quante cifre esatte danno in doppia precisione le equazioni normali e QR di Householder, per dati con un residuo piccolo?
2. Perché `LeastSquares` applica le riflessioni a $[A \; b]$ invece di formare $Q$?
3. Per quali valori di $\epsilon$ la matrice $A^{\mathsf T} A$ calcolata della matrice di Läuchli diventa esattamente singolare?
:::
