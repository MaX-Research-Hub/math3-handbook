---
title: L'eliminazione come fattorizzazione
source: content/C1-numerical-analysis/07-direct-methods/01-dls-lu.md
source_hash: "0d9c3498"
translator: agent
reviewed_by: ""
---

Un programma che modella un ponte risolve $Ax = b$ con la stessa matrice $A$ per ogni carico $b$: vento, traffico, il peso della neve. L'eliminazione costa circa $\frac{2}{3} n^{3}$ operazioni, mentre una risoluzione con i fattori noti costa $2n^{2}$. Per $n = 1000$ sono $6.7 \cdot 10^{8}$ contro $2 \cdot 10^{6}$. Conviene quindi conservare il lavoro dell'eliminazione nei fattori $L$ e $U$ e riutilizzarli per ogni nuovo $b$.

## I fattori

Il passo $k$ dell'[[gaussian-elimination|eliminazione di Gauss]] sottrae alla riga $i$ un multiplo $l_{ik} = a_{ik}^{(k)} / a_{kk}^{(k)}$ della riga $k$, per $i > k$. Qui $A^{(k)}$ è la matrice prima del passo $k$, con $A^{(1)} = A$, e $a_{kk}^{(k)}$ è il pivot. La @fig:dls-elimination-steps mostra gli zeri che i passi producono. A1 ha dimostrato (per il @thm:lu) che, se nessun pivot è nullo, allora $A = LU$, dove $L$ è triangolare inferiore unitaria con i moltiplicatori $l_{ik}$ sotto la diagonale e $U = A^{(n)}$ è triangolare superiore.

::: figure fig:dls-elimination-steps {fig=c1-dls-elimination-steps width=0.95}
Eliminazione su una matrice $5 \times 5$. I riquadri da (a) a (d) mostrano la matrice dopo i passi da 1 a 4. I quadrati pieni sono gli elementi non nulli, i quadrati vuoti sono gli zeri prodotti dall'eliminazione e in colore ci sono gli elementi modificati dal passo. Ogni passo modifica solo il blocco a destra e sotto il pivot, e il riquadro (d) è $U$.
:::

In forma matriciale, il passo $k$ è un aggiornamento di rango uno del blocco in basso a destra: con $l_k = (l_{k+1,k}, \dots, l_{nk})^{\mathsf T}$ e $u_k^{\mathsf T}$ la parte della riga $k$ a destra del pivot, il blocco diventa $B - l_k u_k^{\mathsf T}$. Questa è la forma a prodotto esterno dell'eliminazione. Gli stessi numeri si ottengono dalla forma a prodotto interno, che calcola la riga $i$ di $U$ come $u_{ij} = a_{ij} - \sum_{k < i} l_{ik} u_{kj}$ e la colonna $j$ di $L$ nello stesso modo. Entrambe le forme eseguono le stesse operazioni nello stesso ordine per ogni elemento; differiscono solo nell'ordine dei cicli, che è importante per come un computer usa la memoria.

Con $A = LU$, il sistema $Ax = b$ diventa due sistemi triangolari: $Ly = b$, poi $Ux = y$.

::: definition def:dls-forward-substitution (Sostituzione in avanti e all'indietro)
Sia $L$ triangolare inferiore con diagonale non nulla. La **sostituzione in avanti** risolve $Ly = b$ dall'alto verso il basso:
$$ y_i = \Bigl( b_i - \sum_{j < i} l_{ij} y_j \Bigr) \Big/ l_{ii} , \qquad i = 1, \dots, n . $$
La [[back-substitution|sostituzione all'indietro]] risolve $Ux = y$ con $U$ triangolare superiore nello stesso modo, dal basso verso l'alto.
:::

::: lean def:dls-forward-substitution
:::

```go file=examples/C1/linsys/linsys.go region=forward-sub
for i := 0; i < n; i++ {
    s := b[i]
    for j := 0; j < i; j++ {
        s -= L[i][j] * b[j]
    }
    if unit {
        b[i] = s
    } else {
        b[i] = s / L[i][i]
    }
}
```

Quando $L$ ha diagonale unitaria, come nel fattore dell'eliminazione, la divisione si omette. Risolvere con i fattori richiede allora tre righe.

```go file=examples/C1/linsys/linsys.go region=solve
x := make([]float64, len(b))
for i := range x {
    x[i] = b[f.P[i]] // x = Pb
}
ForwardSub(f.A, x, true) // Ly = Pb
BackSub(f.A, x)          // Ux = y
return x
```

Esempio: per $L = \begin{pmatrix} 2 & 0 \\ 1 & 3 \end{pmatrix}$ e $b = (4, 5)^{\mathsf T}$, la sostituzione in avanti dà $y_1 = 2$ e $y_2 = (5 - 2)/3 = 1$.

Un caso contrario: la matrice $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ è invertibile ma non ha fattorizzazione LU, perché il suo primo pivot è nullo. Servono scambi di righe, e la @sec:dls-pivoting li introduce.

## Il costo

Contiamo i flop, cioè le operazioni in virgola mobile: addizioni, sottrazioni, moltiplicazioni e divisioni.

::: proposition prop:dls-flops (Costo dell'eliminazione e di una risoluzione)
La fattorizzazione LU di una matrice $n \times n$ costa $\frac{2}{3} n^{3} - \frac{1}{2} n^{2} - \frac{1}{6} n$ flop. La sostituzione all'indietro costa $n^{2}$ flop, e la sostituzione in avanti con diagonale unitaria costa $n^{2} - n$.
:::

::: proof
Al passo $k$ ci sono $m = n - k$ righe sotto il pivot. Ognuna richiede una divisione per il proprio moltiplicatore e una moltiplicazione e una sottrazione per ciascuna degli $m$ elementi a destra. Quindi il passo $k$ costa $2m^{2} + m$, e
$$ \sum_{m = 1}^{n - 1} (2m^{2} + m) = \frac{(n - 1) n (2n - 1)}{3} + \frac{n(n - 1)}{2} = \frac{2}{3} n^{3} - \frac{1}{2} n^{2} - \frac{1}{6} n . $$
La riga $i$ della sostituzione all'indietro costa $n - i$ moltiplicazioni, $n - i$ sottrazioni e una divisione, e $\sum_{i = 1}^{n} (2(n - i) + 1) = n^{2}$. Con diagonale unitaria non ci sono divisioni e restano $n^{2} - n$.
:::

::: lean prop:dls-flops
:::

La @fig:dls-flops mostra il tempo del programma Go in funzione di $n$. La pendenza della retta passante per i punti è vicina a 3, come prevede il conteggio. La velocità è compresa tra $5 \cdot 10^{8}$ e $10^{9}$ flop al secondo, ed è minore per $n$ grandi, quando la matrice non entra più nella memoria veloce del processore. I programmi di libreria riorganizzano i cicli a blocchi e raggiungono velocità molto più elevate sulla stessa macchina, con gli stessi errori di arrotondamento.

::: figure fig:dls-flops {fig=c1-dls-flops width=0.85}
Il tempo della funzione Go `Factor` con pivoting parziale in funzione di $n$, in scala logaritmica sui due assi. Le matrici sono casuali, con $n$ da 50 a 1600, e ogni tempo è il migliore di tre esecuzioni su una macchina. La linea tratteggiata ha pendenza 3, cioè la crescita di $\frac{2}{3} n^{3}$.
:::

## Arrotondamento in una risoluzione triangolare

Ogni riga della sostituzione in avanti è un prodotto interno seguito da una divisione, quindi valgono gli errori di arrotondamento del Capitolo 1.

::: theorem thm:dls-triangular-backward (Errore all'indietro di una risoluzione triangolare) {lean="none: the proof is long: an induction on the rows in the standard model of this library"}
Sia $L$ triangolare inferiore di ordine $n$ con $nu < 1$ e sia $\hat{y}$ calcolato mediante sostituzione in avanti in virgola mobile. Allora
$$ (L + \Delta L) \hat{y} = b , \qquad \lvert \Delta l_{ij} \rvert \le \gamma_n \lvert l_{ij} \rvert \ \text{per ogni } i, j . $$ {#eq:dls-triangular-backward}
Lo stesso vale per la sostituzione all'indietro con una matrice triangolare superiore.
:::

::: proof
Fissa la riga $i$. Il programma pone $s_0 = b_i$ e $s_j = \operatorname{fl}(s_{j - 1} - \hat{p}_j)$ per $j < i$, dove $\hat{p}_j = \operatorname{fl}(l_{ij} \hat{y}_j) = l_{ij} \hat{y}_j (1 + \epsilon_j)$. Per la seconda forma del modello standard, $s_j (1 + \eta_j) = s_{j - 1} - \hat{p}_j$ con $\lvert \eta_j \rvert \le u$. Moltiplicando,
$$ s_{i - 1} \prod_{k = 1}^{i - 1} (1 + \eta_k) = b_i - \sum_{j < i} l_{ij} \hat{y}_j (1 + \epsilon_j) \prod_{k < j} (1 + \eta_k) . $$
L'ultimo passaggio dà $\hat{y}_i = (s_{i - 1} / l_{ii}) / (1 + \eta_i')$, quindi $s_{i - 1} = l_{ii} \hat{y}_i (1 + \eta_i')$. Quindi
$$ b_i = \sum_{j < i} l_{ij} \hat{y}_j (1 + \epsilon_j) \prod_{k < j} (1 + \eta_k) + l_{ii} \hat{y}_i (1 + \eta_i') \prod_{k = 1}^{i - 1} (1 + \eta_k) . $$
Ogni coefficiente di $l_{ij} \hat{y}_j$ è un prodotto di al più $i \le n$ fattori $1 + \delta$ con $\lvert \delta \rvert \le u$, quindi per il @lem:nla-gamma vale $1 + \theta_{ij}$ con $\lvert \theta_{ij} \rvert \le \gamma_n$. Poni $\Delta l_{ij} = \theta_{ij} l_{ij}$. La sostituzione all'indietro è lo stesso calcolo con le righe nell'ordine opposto.
:::

Quindi una risoluzione triangolare è stabile all'indietro, e la perturbazione è piccola relativamente a ciascun elemento: gli zeri di $L$ restano nulli. L'errore in avanti può comunque essere grande, della grandezza di $\kappa(L) \gamma_n$, se $L$ è mal condizionata.

::: pitfall pit:dls-inverse
Non calcolare $A^{-1}$ per risolvere $Ax = b$. L'inversa costa $2n^{3}$ flop, il triplo della fattorizzazione (@exr:dls-inverse-cost), e in generale $x = A^{-1} b$ è meno accurato: il suo residuo $b - A\hat{x}$ può essere $\kappa(A)$ volte più grande di quello di una risoluzione con i fattori [@higham2002, Capitolo 14]. Per applicare $A^{-1}$ a molti vettori, conserva i fattori.
:::

::: check chk:dls-lu
1. Risolvi $\begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix} y = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$ con la sostituzione in avanti.
2. Quanti flop richiede la fattorizzazione di una matrice $100 \times 100$? Dai due cifre significative.
3. Un programma fattorizza $A$ una volta e risolve 50 sistemi con secondi membri noti, con $n = 300$. Quale parte del lavoro è maggiore?
:::
