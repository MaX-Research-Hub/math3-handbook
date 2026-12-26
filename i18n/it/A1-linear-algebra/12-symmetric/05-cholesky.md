---
title: La fattorizzazione di Cholesky
source: content/A1-linear-algebra/12-symmetric/05-cholesky.md
source_hash: "c2815f6d"
translator: agent
reviewed_by: ""
---

La dimostrazione del @thm:positive-definite-tests ha trovato $A = LDL^{\mathsf T}$ con pivot positivi sulla diagonale di $D$. Scriviamo $D$ come prodotto di due radici quadrate, $D = \sqrt D\sqrt D$, e diamone una a ciascun fattore: $A = (L\sqrt D)(L\sqrt D)^{\mathsf T}$. La matrice $L\sqrt D$ è triangolare inferiore e sulla sua diagonale ci sono le radici quadrate dei pivot.

::: definition def:cholesky-factorization (Fattorizzazione di Cholesky)
Una **fattorizzazione di Cholesky** di una matrice quadrata $A$ è una scomposizione $A = LL^{\mathsf T}$ in cui $L$ è triangolare inferiore con elementi positivi sulla diagonale.
:::

::: theorem thm:cholesky (Fattorizzazione di Cholesky)
Una matrice reale simmetrica ammette una fattorizzazione di Cholesky se e solo se è definita positiva, e in tal caso la scomposizione è unica.
:::

::: proof
Se $A = LL^{\mathsf T}$ con diagonale positiva, allora $L$ è invertibile, quindi la sua trasposta $R = L^{\mathsf T}$ ha colonne linearmente indipendenti, e $A = R^{\mathsf T}R$ è definita positiva per il terzo test del @thm:positive-definite-tests. Viceversa, una matrice $A$ definita positiva ha $A = LDL^{\mathsf T}$ con pivot positivi per l'@eq:ldlt, e $L\sqrt D$ è una fattorizzazione di Cholesky.

Per l'unicità, sia $LL^{\mathsf T} = MM^{\mathsf T}$ con entrambi i fattori triangolari inferiori con diagonale positiva. Allora $M^{-1}L = M^{\mathsf T}(L^{\mathsf T})^{-1}$. Il membro di sinistra è triangolare inferiore e quello di destra è triangolare superiore, quindi entrambi sono uguali a una matrice diagonale $E$, e $L = ME$. Allora $MM^{\mathsf T} = LL^{\mathsf T} = ME^2M^{\mathsf T}$, quindi $E^2 = I$. Gli elementi diagonali di $E$ sono $l_{kk}/m_{kk} > 0$, quindi $E = I$ e $L = M$.
:::

::: lean thm:cholesky
:::

## Calcolo del fattore

Per calcolare $L$ non serve passare da $LDL^{\mathsf T}$. Confronta gli elementi di $A$ e di $LL^{\mathsf T}$ nel triangolo inferiore. Per $i \ge j$, l'elemento $(i, j)$ di $LL^{\mathsf T}$ è il prodotto scalare delle righe $i$ e $j$ di $L$, e la riga $j$ finisce alla colonna $j$:
$$ a_{jj} = l_{j1}^2 + \dots + l_{jj}^2 , \qquad a_{ij} = l_{i1}l_{j1} + \dots + l_{ij}l_{jj} \quad (i > j) . $$
Percorri le colonne di $L$ da sinistra a destra. Nella colonna $j$, la prima equazione dà $l_{jj}$ a partire dagli elementi della riga $j$ già trovati, e la seconda dà ogni $l_{ij}$ sotto di esso.

::: algorithm alg:cholesky (Fattorizzazione di Cholesky)
1. per $j = 1, 2, \dots, n$
2. | poni $d = a_{jj} - (l_{j1}^2 + \dots + l_{j,j-1}^2)$
3. | se $d \le 0$, fermati: $A$ non è definita positiva
4. | poni $l_{jj} = \sqrt d$
5. | per $i = j + 1, \dots, n$, poni $l_{ij} = \bigl(a_{ij} - (l_{i1}l_{j1} + \dots + l_{i,j-1}l_{j,j-1})\bigr) / l_{jj}$
6. restituisci $L$
:::

Il numero $d$ del passo 2 è il pivot $d_j$ dell'eliminazione, e il passo 3 è il test 5 del @thm:positive-definite-tests. Quindi l'algoritmo stabilisce se $A$ è definita positiva, ed è il modo meno costoso per farlo.

::: example ex:sym-cholesky (Una fattorizzazione di Cholesky)
Sia $A = \begin{bmatrix} 4 & 2 & 2 \\ 2 & 5 & 3 \\ 2 & 3 & 6 \end{bmatrix}$. Colonna 1: $l_{11} = \sqrt4 = 2$, $l_{21} = 2/2 = 1$, $l_{31} = 2/2 = 1$. Colonna 2: $l_{22} = \sqrt{5 - 1^2} = 2$ e $l_{32} = (3 - 1 \cdot 1)/2 = 1$. Colonna 3: $l_{33} = \sqrt{6 - 1^2 - 1^2} = 2$. Quindi
$$ \begin{bmatrix} 4 & 2 & 2 \\ 2 & 5 & 3 \\ 2 & 3 & 6 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 0 \\ 1 & 2 & 0 \\ 1 & 1 & 2 \end{bmatrix} \begin{bmatrix} 2 & 1 & 1 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{bmatrix} . $$
I pivot di $A$ sono i quadrati $4, 4, 4$ della diagonale di $L$. Per risolvere $A\mathbf{x} = (8, 10, 11)$, risolvi $L\mathbf{y} = (8, 10, 11)$ dall'alto: $\mathbf{y} = (4, 3, 2)$. Poi risolvi $L^{\mathsf T}\mathbf{x} = \mathbf{y}$ dal basso: $\mathbf{x} = (1, 1, 1)$.
:::

La funzione Go segue l'@alg:cholesky riga per riga. Legge solo il triangolo inferiore di $A$.

```go file=examples/A1/chol/chol.go region=cholesky
n := len(a)
l := make(Matrix, n)
for i := range l {
    l[i] = make([]float64, n)
}
for j := 0; j < n; j++ {
    d := a[j][j] // the pivot: a_jj less the squares in row j of L
    for k := 0; k < j; k++ {
        d -= l[j][k] * l[j][k]
    }
    if d <= 0 {
        return nil, ErrNotPositive
    }
    l[j][j] = math.Sqrt(d)
    for i := j + 1; i < n; i++ { // column j of L below the diagonal
        s := a[i][j]
        for k := 0; k < j; k++ {
            s -= l[i][k] * l[j][k]
        }
        l[i][j] = s / l[j][j]
    }
}
return l, nil
```

Risolvere $A\mathbf{x} = \mathbf{b}$ richiede quindi la soluzione di due sistemi triangolari, in avanti con $L$ e all'indietro con $L^{\mathsf T}$, come nell'@ex:sym-cholesky:

```go file=examples/A1/chol/chol.go region=solve
n := len(l)
y := make([]float64, n)
for i := 0; i < n; i++ { // L y = b
    s := b[i]
    for k := 0; k < i; k++ {
        s -= l[i][k] * y[k]
    }
    y[i] = s / l[i][i]
}
x := make([]float64, n)
for i := n - 1; i >= 0; i-- { // L^T x = y: column i of L is row i of L^T
    s := y[i]
    for k := i + 1; k < n; k++ {
        s -= l[k][i] * x[k]
    }
    x[i] = s / l[i][i]
}
return x
```

## Costo e accuratezza

I cicli interni del passo 5 fanno circa $j$ moltiplicazioni per ciascuno dei $n - j$ elementi sotto la diagonale nella colonna $j$. La somma su $j$ è circa $\sum_j j(n - j) \approx n^3/6$ moltiplicazioni e altrettante addizioni, quindi in tutto circa $n^3/3$ operazioni. L'eliminazione per ottenere $LU$ costa circa $\tfrac23 n^3$. Cholesky ne risparmia la metà, perché la simmetria permette di calcolare un solo triangolo.

Non richiede nemmeno scambi di righe. Nella @sec:lu, il pivoting parziale teneva i moltiplicatori non più grandi di 1 in valore assoluto, per non far crescere gli errori di arrotondamento. Per una matrice definita positiva, la prima equazione qui sopra dà $l_{j1}^2 + \dots + l_{jj}^2 = a_{jj}$, quindi nessun elemento della riga $j$ di $L$ è più grande di $\sqrt{a_{jj}}$, qualunque sia l'ordine delle operazioni. Gli elementi non possono crescere, e il fattore calcolato è accurato senza pivoting [@higham2002, Capitolo 10].

Le grandi matrici definite positive, come le matrici del metodo degli elementi finiti in ingegneria, sono fatte in gran parte di zeri. Il fattore $L$ conserva uno zero di $A$ solo in alcune posizioni. La @fig:cholesky-pattern mostra quanto dipenda dall'ordine delle incognite. Una matrice in cui la prima riga e la prima colonna sono piene dà una $L$ piena. La stessa matrice con quella riga e quella colonna spostate in fondo dà una $L$ senza nuovi elementi non nulli. I programmi per grandi matrici sparse scelgono prima un ordine delle incognite che mantenga $L$ sparsa [@golubvanloan2013, Sezione 11.1].

::: figure fig:cholesky-pattern {fig=a1-cholesky-pattern width=0.95}
Gli elementi non nulli di una matrice definita positiva $8 \times 8$ e del suo fattore di Cholesky. (a) Una matrice a freccia con prima riga e prima colonna piene. (b) Il suo fattore $L$ è pieno: i quadretti chiari sono i 21 elementi che sono nulli in $A$ e non lo sono in $L$. (c) La stessa matrice con le incognite in ordine inverso. (d) Il suo fattore ha gli zeri di $A$.
:::

::: pitfall pit:sym-cholesky-not-symmetric
La funzione legge solo il triangolo inferiore. Se le dai una matrice non simmetrica, restituisce il fattore della matrice simmetrica con quel triangolo inferiore, senza segnalare alcun errore. Controlla la simmetria prima di chiamarla, oppure costruisci la matrice in modo che sia simmetrica, come $R^{\mathsf T}R$.
:::

::: check chk:sym-cholesky
1. Trova il fattore di Cholesky di $\begin{bmatrix} 9 & 3 \\ 3 & 5 \end{bmatrix}$.
2. Esegui l'@alg:cholesky su $\begin{bmatrix} 1 & 2 \\ 2 & 3 \end{bmatrix}$. Dove si ferma, e che cosa dice sulla matrice?
3. Quante moltiplicazioni richiede l'@alg:cholesky per $n = 3$? Contale nell'@ex:sym-cholesky.
:::
