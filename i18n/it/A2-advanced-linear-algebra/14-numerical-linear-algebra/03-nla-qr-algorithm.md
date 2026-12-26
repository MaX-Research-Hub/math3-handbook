---
title: L'algoritmo QR
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/03-nla-qr-algorithm.md
source_hash: "1ebccca7"
translator: agent
reviewed_by: ""
---

Il metodo delle potenze di A1 (@alg:power-method) trova un autovalore, quello di modulo maggiore. L'algoritmo QR di J. Francis [@francis1961] e V. Kublanovskaya [@kublanovskaya1962] li trova tutti, ed è il metodo alla base delle routine per gli autovalori di ogni libreria numerica. Si articola in due fasi: una fase finita porta la matrice a una forma con molti zeri, e poi un'iterazione spinge a 0 gli elementi rimanenti sotto la diagonale.

## La forma di Hessenberg

::: definition def:nla-hessenberg (Matrice di Hessenberg)
Una matrice quadrata $H$ è una **matrice di Hessenberg superiore** se $h_{ij} = 0$ ogni volta che $i > j + 1$. È non ridotta se inoltre $h_{j + 1, j} \neq 0$ per ogni $j$.
:::

::: lean def:nla-hessenberg
:::

Quindi tutti gli elementi sotto la sottodiagonale sono 0. Una matrice triangolare sarebbe ancora meglio, ma in generale un processo finito di operazioni razionali e radici quadrate non può raggiungerla, dato che fornirebbe le radici di ogni polinomio tramite la sua matrice compagna. La forma di Hessenberg è il meglio che un processo finito può dare.

::: theorem thm:nla-hessenberg (Riduzione a forma di Hessenberg) {lean="none: the proof is long: an induction on the columns with one Householder reflection for each column"}
Per ogni matrice reale $n \times n$ $A$ esiste una matrice ortogonale $Q$, prodotto di $n - 2$ riflessioni di Householder, tale che $Q^{\mathsf T} A Q$ sia di Hessenberg superiore.
:::

::: proof
Lavoriamo sulle colonne $k = 1, \dots, n - 2$ una dopo l'altra, e supponiamo che le colonne precedenti a $k$ abbiano già zeri sotto la loro sottodiagonale. Per la @prop:orth-householder-target esiste una riflessione $P_k$ che agisce solo sulle coordinate $k + 1, \dots, n$ e porta gli elementi $k + 1, \dots, n$ della colonna $k$ a un multiplo di $e_{k + 1}$. La moltiplicazione a sinistra per $P_k$ rende nulli gli elementi $k + 2, \dots, n$ della colonna $k$ e lascia invariate le righe $1, \dots, k$. La moltiplicazione a destra per $P_k = P_k^{\mathsf T}$ mescola solo le colonne $k + 1, \dots, n$, quindi gli zeri delle colonne $1, \dots, k$ restano. Dopo $n - 2$ passi, $Q = P_1 P_2 \cdots P_{n - 2}$.
:::

Una riflessione che rendesse nulla la colonna 1 sotto la diagonale agirebbe su tutte le righe, e il suo prodotto a destra riempirebbe di nuovo la colonna 1. Ecco perché la riduzione si ferma una riga più in alto. Costa circa $\frac{10}{3} n^3$ operazioni, e `Hessenberg` in `examples/A2/qralg` la esegue.

## Il passo QR

::: theorem thm:nla-qr-step (Un passo QR)
Sia $H$ una matrice di Hessenberg superiore $n \times n$ e sia $s$ un numero reale. Siano $G_1, \dots, G_{n - 1}$ le rotazioni piane, $G_k$ nelle coordinate $k$ e $k + 1$, che riducono $H - sI$ a una matrice triangolare superiore $R = G_{n - 1}^{\mathsf T} \cdots G_1^{\mathsf T} (H - sI)$, e sia $Q = G_1 \cdots G_{n - 1}$. Allora
$$ H' = RQ + sI = Q^{\mathsf T} H Q , $$ {#eq:nla-qr-step}
quindi $H'$ ha gli autovalori di $H$, ed $H'$ è di Hessenberg superiore.
:::

::: proof
Da $H - sI = QR$ si ricava $R = Q^{\mathsf T}(H - sI)$, quindi $RQ + sI = Q^{\mathsf T}(H - sI) Q + sI = Q^{\mathsf T} H Q$. Una similitudine conserva gli autovalori. Quanto alla forma, $RQ = R G_1 \cdots G_{n - 1}$, e la moltiplicazione a destra per $G_k$ combina le colonne $k$ e $k + 1$. Sotto la diagonale può riempire solo la posizione $(k + 1, k)$. Partendo dalla $R$ triangolare, gli $n - 1$ prodotti riempiono al massimo la sottodiagonale.
:::

::: lean thm:nla-qr-step
:::

Se $s$ non è un autovalore, $H - sI$ è invertibile, e la sua fattorizzazione QR è unica a meno dei segni delle colonne di $Q$. Lo stesso vale per ogni fattorizzazione QR. Un passo costa circa $6n^2$ moltiplicazioni, contro $n^3$ per una matrice densa. In Go il passo memorizza le rotazioni, le applica alle righe e poi alle colonne di $R$:

```go file=examples/A2/qralg/qralg.go region=step
c := make([]float64, n)
sn := make([]float64, n)
for k := 0; k < n-1; k++ { // rotate rows k, k+1 to zero r[k+1][k]
    x, y := r[k][k], r[k+1][k]
    d := math.Hypot(x, y)
    c[k], sn[k] = 1, 0
    if d > 0 {
        c[k], sn[k] = x/d, y/d
    }
    for j := k; j < n; j++ {
        a, b := r[k][j], r[k+1][j]
        r[k][j] = c[k]*a + sn[k]*b
        r[k+1][j] = -sn[k]*a + c[k]*b
    }
}
for k := 0; k < n-1; k++ { // R Q: rotate columns k, k+1 back
    top := k + 2
    if top > n {
        top = n
    }
    for i := 0; i < top; i++ {
        a, b := r[i][k], r[i][k+1]
        r[i][k] = c[k]*a + sn[k]*b
        r[i][k+1] = -sn[k]*a + c[k]*b
    }
}
for i := 0; i < n; i++ {
    r[i][i] += s
}
```

## Perché i passi convergono

Prendiamo $s = 0$ e scriviamo $H_0 = A$ e $H_{k - 1} = Q_k R_k$, $H_k = R_k Q_k$. Per induzione, $A^k = (Q_1 \cdots Q_k)(R_k \cdots R_1)$ (@exr:nla-qr-power), che è una fattorizzazione QR di $A^k$. Quindi la prima colonna di $Q_1 \cdots Q_k$ è $A^k e_1$ normalizzata a lunghezza 1, il vettore del metodo delle potenze. Le prime $j$ colonne generano $A^k$ applicato al sottospazio generato da $e_1, \dots, e_j$. Se gli autovalori hanno moduli distinti $\lvert \lambda_1 \rvert > \cdots > \lvert \lambda_n \rvert$, questi sottospazi convergono ai sottospazi invarianti, e l'elemento $(j + 1, j)$ di $H_k$ tende a 0 come $\lvert \lambda_{j + 1} / \lambda_j \rvert^k$. La @fig:nla-opening lo mostra con il rapporto $1/2$.

Un rapporto vicino a 1 rallenta il processo, e uno shift rimedia. Da $A^{-k} = (R_k \cdots R_1)^{-1} (Q_1 \cdots Q_k)^{\mathsf T}$, l'ultima colonna di $Q_1 \cdots Q_k$ è $(A^{\mathsf T})^{-k} e_n$ normalizzata, quindi il metodo esegue l'iterazione inversa. Con uno shift $s$ esegue l'iterazione inversa con $(A^{\mathsf T} - sI)^{-1}$, e l'elemento $(n, n - 1)$ si riduce del fattore $\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$ a ogni passo, dove $\lambda_n$ è l'autovalore più vicino a $s$ e $\lambda_{n - 1}$ il secondo più vicino. Uno shift vicino a $\lambda_n$ rende il fattore piccolissimo. Lo shift di Rayleigh $s = h_{nn}$ è la stima corrente di $\lambda_n$, e raddoppia il numero di cifre esatte a ogni passo. Lo shift di Wilkinson, l'autovalore del blocco $2 \times 2$ finale di $H$ più vicino a $h_{nn}$, fa lo stesso ed evita i casi in cui lo shift di Rayleigh si blocca (@exr:nla-qr-by-hand). La @fig:nla-qr-convergence confronta le tre scelte.

::: figure fig:nla-qr-convergence {fig=a2-nla-qr-convergence width=0.95}
Il modulo dell'elemento $(6, 5)$ di $H_k$ per la matrice della @fig:nla-opening. Senza shift (cerchi) decresce del fattore $\lambda_6 / \lambda_5 = 1/2$ per passo. Con lo shift di Rayleigh $s = h_{nn}$ e con lo shift di Wilkinson scende sotto $10^{-15}$ entro sei passi.
:::

Quando $\lvert h_{n, n - 1} \rvert$ è inferiore a una tolleranza per $\lvert h_{n - 1, n - 1} \rvert + \lvert h_{nn} \rvert$, la poniamo a 0. Allora $h_{nn}$ è un autovalore di una matrice entro la tolleranza da $H$, e continuiamo con le prime $n - 1$ righe e colonne. Questa è la deflazione.

::: algorithm alg:nla-qr (Algoritmo QR con shift)
1. riduci $A$ alla forma di Hessenberg $H$ tramite il @thm:nla-hessenberg
2. finché $H$ è più grande di $1 \times 1$
3. | se $\lvert h_{n, n - 1} \rvert$ è sotto la tolleranza, registra $h_{nn}$ ed elimina l'ultima riga e colonna
4. | altrimenti prendi lo shift di Wilkinson $s$ e sostituisci $H$ con $RQ + sI$ tramite il @thm:nla-qr-step
5. registra l'ultimo elemento
:::

In pratica bastano circa due passi per autovalore, quindi l'intero algoritmo costa circa $10 n^3$ operazioni, la maggior parte delle quali nella riduzione. Ogni passo è ortogonale, quindi per il ragionamento della @prop:nla-householder-stable gli autovalori calcolati sono quelli esatti di una matrice $A + E$ con $\lVert E \rVert_2$ un multiplo modesto di $u \lVert A \rVert_2$. Una matrice reale può avere autovalori complessi, e con shift reali non si può convergere verso di essi. Il doppio shift di Francis li gestisce in aritmetica reale (@exr:nla-francis). Per una matrice simmetrica la forma di Hessenberg è tridiagonale, e un passo costa solo $O(n)$ (@exr:nla-tridiagonal).

::: check chk:nla-qr-algorithm
1. Quali elementi di una matrice di Hessenberg superiore $5 \times 5$ devono essere 0?
2. Perché il passo QR conserva gli autovalori?
3. Con gli autovalori $10$, $9.9$ e $1$ e senza shift, quale elemento sottodiagonale tende a 0 lentamente?
:::
