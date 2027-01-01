---
title: Sistemi definiti positivi, a banda e tridiagonali
source: content/C1-numerical-analysis/07-direct-methods/05-dls-band.md
source_hash: "87add348"
translator: agent
reviewed_by: ""
---

La spline cubica naturale del Capitolo 3 con 1000 nodi richiede la soluzione del sistema dell'@eq:itp-spline-system di ordine 999. L'eliminazione LU densa spenderebbe $\frac{2}{3} \cdot 999^{3} \approx 6.6 \cdot 10^{8}$ flop per risolverlo. Ma ogni riga ha al massimo tre elementi non nulli, sulla diagonale e accanto, e l'eliminazione non ha mai bisogno di toccare gli zeri lontani da essa. La soluzione costa allora circa $8 \cdot 999 \approx 8{,}000$ flop e, come vedremo, non servono scambi di righe. Questa sezione raccoglie le strutture che rendono l'eliminazione più economica o più sicura: matrici definite positive, matrici a banda e matrici diagonalmente dominanti.

## Matrici a banda

::: definition def:dls-band (Matrice a banda)
Una matrice $A$, $n \times n$, è una **matrice a banda** con ampiezza di banda inferiore $p$ e ampiezza di banda superiore $q$ se $a_{ij} = 0$ ogni volta che $i > j + p$ oppure $j > i + q$. Una matrice a banda con $p = q = 1$ è una **matrice tridiagonale**.
:::

::: lean def:dls-band
:::

Esempio: la matrice del sistema dell'@eq:itp-spline-system è tridiagonale. La matrice della seconda differenza $-u_{i - 1} + 2u_i - u_{i + 1}$ su una retta è tridiagonale; su una griglia quadrata di $m \times m$ punti, numerati riga per riga, è una matrice a banda con $p = q = m$.

Un caso contrario: una matrice con ultima riga e ultima colonna piene e per il resto diagonale (una freccia che punta in basso e a destra) ha ampiezza di banda $n - 1$, benché abbia solo $3n - 2$ elementi non nulli. L'ampiezza di banda dipende dall'ordine delle incognite.

::: proposition prop:dls-band-lu (LU di una matrice a banda) {lean="none: the proof is long: an induction on the steps of elimination that follows the zero entries"}
Sia $A$ con ampiezza di banda inferiore $p$ e ampiezza di banda superiore $q$.

1. Se l'eliminazione senza pivoting arriva alla fine, allora $L$ ha ampiezza di banda inferiore $p$, $U$ ha ampiezza di banda superiore $q$ e la fattorizzazione costa al massimo $n(2pq + p)$ flop.
2. Con il pivoting parziale, $U$ ha ampiezza di banda superiore al massimo $p + q$ e ogni colonna di $L$ ha al massimo $p$ elementi non nulli sotto la diagonale.
:::

::: proof
(1) Per induzione sulil passo $k$. Supponi che il blocco rimanente abbia la forma a banda. La colonna $k$ ha elementi non nulli solo nelle righe $k, \dots, k + p$ e la riga $k$ solo nelle colonne $k, \dots, k + q$. Quindi il passo $k$ calcola al massimo $p$ moltiplicatori, ciascuno con una divisione, e modifica solo gli elementi $(i, j)$ con $k < i \le k + p$ e $k < j \le k + q$, ciascuno con una moltiplicazione e una sottrazione. Per un tale elemento vale $i - j \le (k + p) - (k + 1) < p$ e $j - i \le (k + q) - (k + 1) < q$, quindi ogni elemento modificato resta nella banda e gli zeri esterni restano nulli. Così la forma a banda si conserva e il passo $k$ costa al massimo $p + 2pq$ flop.

(2) Al passo $k$ i candidati al pivot si trovano nelle righe $k, \dots, k + p$. La riga $k + p$ ha elementi non nulli fino alla colonna $k + p + q$, quindi dopo lo scambio la riga $k$ di $U$ ha elementi non nulli fino alla colonna $k + p + q$. I moltiplicatori del passo $k$ sono gli elementi delle righe $k + 1, \dots, k + p$ della colonna $k$, per cui ogni colonna di $L$ ne ha al massimo $p$. Un'induzione su $k$ mostra che la riga $i$ di ogni blocco restante ha elementi non nulli solo fino alla colonna $i + p + q$ (@exr:dls-band-pivot).
:::

Per $p, q \ll n$ il costo $2npq$ è lineare in $n$ e la memoria occupata è di $n(p + q + 1)$ numeri invece di $n^{2}$. La @fig:dls-band mostra gli schemi di una matrice con $p = 2$ e $q = 1$.

::: figure fig:dls-band {fig=c1-dls-band width=0.95}
Lo schema degli elementi non nulli di una matrice a banda casuale $10 \times 10$ con $p = 2$ e $q = 1$ (a), dei fattori $L$ (b) e $U$ (c) dell'eliminazione senza pivoting e di $U$ con pivoting parziale (d). Senza pivoting i fattori restano nella banda. Con il pivoting, una riga che sta fino a $p$ posizioni più in basso può diventare la riga pivot e $U$ ha ampiezza di banda superiore $p + q = 3$; gli elementi fuori dalla banda di $U$ in (c) sono in colore.
:::

## Matrici definite positive

Per una matrice [[positive-definite|definita positiva]] simmetrica la [[cholesky-factorization|fattorizzazione di Cholesky]] $A = LL^{\mathsf T}$ di A1 (@thm:cholesky) non richiede pivoting, costa $\frac{1}{3} n^{3}$ flop, la metà dell'LU, e conserva l'eventuale struttura a banda di $A$. La funzione Go `Cholesky` calcola $L$ colonna per colonna e restituisce un errore se un pivot non è positivo:

```go file=examples/C1/linsys/linsys.go region=cholesky
for j := 0; j < n; j++ {
    s := A[j][j]
    for k := 0; k < j; k++ {
        s -= L[j][k] * L[j][k]
    }
    if s <= 0 {
        return nil, ErrNotPositive
    }
    L[j][j] = math.Sqrt(s)
    for i := j + 1; i < n; i++ {
        t := A[i][j]
        for k := 0; k < j; k++ {
            t -= L[i][k] * L[j][k]
        }
        L[i][j] = t / L[j][j]
    }
}
```

Non serve il pivoting perché gli elementi non possono crescere. La riga $i$ di $L L^{\mathsf T} = A$ dà $\sum_{k \le i} l_{ik}^{2} = a_{ii}$, quindi $\lvert l_{ik} \rvert \le \sqrt{a_{ii}}$ per ogni $k$. Gli errori di arrotondamento sono limitati nello stesso modo.

::: theorem thm:dls-cholesky-stable (Errore all'indietro di Cholesky) {lean="none: the proof is long: an induction on the columns in the standard model of this library"}
Sia $A$ simmetrica definita positiva di ordine $n$ con $(n + 1) u < 1$ e supponi che la fattorizzazione di Cholesky in virgola mobile arrivi alla fine con fattore calcolato $\hat{L}$. Allora $\hat{L} \hat{L}^{\mathsf T} = A + \Delta A$ con
$$ \lvert \Delta a_{ij} \rvert \le \frac{\gamma_{n + 1}}{1 - \gamma_{n + 1}} \sqrt{a_{ii} a_{jj}} \quad \text{per ogni } i, j . $$
:::

::: proof
La dimostrazione del @thm:dls-wilkinson si applica ai cicli di `Cholesky` con una sola variante: l'elemento diagonale è $\hat{l}_{jj} = \operatorname{fl}(\sqrt{s})$ e la radice quadrata aggiunge un altro fattore di arrotondamento. Quindi $\lvert \Delta A \rvert \le \gamma_{n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$. Indica con $\ell_i$ la riga $i$ di $\hat{L}$. Per la disuguaglianza di Cauchy-Schwarz, $(\lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T})_{ij} = \sum_k \lvert \hat{l}_{ik} \rvert \lvert \hat{l}_{jk} \rvert \le \lVert \ell_i \rVert_2 \lVert \ell_j \rVert_2$. L'elemento diagonale dell'enunciato dà $\lVert \ell_i \rVert_2^{2} = a_{ii} + \Delta a_{ii} \le a_{ii} + \gamma_{n + 1} \lVert \ell_i \rVert_2^{2}$, quindi $\lVert \ell_i \rVert_2^{2} \le a_{ii}/(1 - \gamma_{n + 1})$. Quindi $\lvert \Delta a_{ij} \rvert \le \gamma_{n + 1} \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$.
:::

La stima non ha fattore di crescita, quindi Cholesky è stabile all'indietro per ogni matrice definita positiva. La fattorizzazione arriva alla fine quando $\kappa_2(A) u$ è abbastanza piccolo rispetto a una potenza di $n$ [@higham2002, Capitolo 10]. Altrimenti l'arrotondamento può rendere negativo un pivot e la matrice è troppo mal condizionata per la precisione disponibile. La soluzione con $\hat{L}$ e $\hat{L}^{\mathsf T}$ ha un errore all'indietro dello stesso tipo (@exr:dls-cholesky-solve).

## Dominanza diagonale

::: definition def:dls-diagonally-dominant (Matrice strettamente diagonalmente dominante)
Una matrice quadrata $A$ è **strettamente diagonalmente dominante** per righe se $\lvert a_{ii} \rvert > \sum_{j \ne i} \lvert a_{ij} \rvert$ per ogni $i$, e per colonne se $A^{\mathsf T}$ è strettamente diagonalmente dominante per righe.
:::

::: lean def:dls-diagonally-dominant
:::

Esempio: la matrice della spline ha elemento diagonale $2(h_{i - 1} + h_i)$ e la somma degli altri elementi è $h_{i - 1} + h_i$, quindi è strettamente diagonalmente dominante per righe. La matrice della seconda differenza, con righe $(-1, 2, -1)$, non lo è: nelle righe interne vale l'uguaglianza. È però definita positiva.

::: theorem thm:dls-diagonal-dominance (Eliminazione su matrici diagonalmente dominanti)
Sia $A$ strettamente diagonalmente dominante per righe. Allora l'eliminazione senza pivoting arriva alla fine, ogni blocco rimanente è strettamente diagonalmente dominante per righe e il fattore di crescita soddisfa $\rho_n \le 2$.
:::

::: proof
Considera il primo passo; gli altri sono lo stesso passo sul blocco rimanente. Poiché $\lvert a_{11} \rvert > \sum_{j \ge 2} \lvert a_{1j} \rvert \ge 0$, il pivot non è nullo. I nuovi elementi sono $a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$ per $i, j \ge 2$. Per una riga $i \ge 2$,
$$ \sum_{j \ge 2, \, j \ne i} \lvert a'_{ij} \rvert \le \sum_{j \ge 2, \, j \ne i} \lvert a_{ij} \rvert + \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \sum_{j \ge 2, \, j \ne i} \lvert a_{1j} \rvert , \qquad \lvert a'_{ii} \rvert \ge \lvert a_{ii} \rvert - \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \lvert a_{1i} \rvert . $$
Sottrai: $\lvert a'_{ii} \rvert - \sum_{j \ge 2, j \ne i} \lvert a'_{ij} \rvert \ge \lvert a_{ii} \rvert - \sum_{j \ge 2, j \ne i} \lvert a_{ij} \rvert - \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \sum_{j \ge 2} \lvert a_{1j} \rvert \ge \lvert a_{ii} \rvert - \sum_{j \ne i} \lvert a_{ij} \rvert > 0$, dove abbiamo usato $\sum_{j \ge 2} \lvert a_{1j} \rvert \le \lvert a_{11} \rvert$. Quindi il blocco rimanente è strettamente diagonalmente dominante per righe e, per induzione, ogni pivot è non nullo.

Quanto alla crescita, la stessa stima senza eliminare il termine $j = i$ dà $\sum_{j \ge 2} \lvert a'_{ij} \rvert \le \sum_{j \ge 2} \lvert a_{ij} \rvert + \lvert a_{i1} \rvert = \sum_{j} \lvert a_{ij} \rvert$. Quindi la somma dei valori assoluti di una riga non aumenta mai durante l'eliminazione e ogni elemento di ogni matrice intermedia nella riga $i$ è al massimo $\sum_j \lvert a_{ij} \rvert < 2 \lvert a_{ii} \rvert \le 2 \max \lvert a_{ij} \rvert$. Quindi $\rho_n \le 2$.
:::

::: lean thm:dls-diagonal-dominance
:::

Per il @thm:dls-wilkinson e il @cor:dls-normwise, l'eliminazione senza pivoting è allora stabile all'indietro. Per una matrice strettamente diagonalmente dominante per colonne il pivoting parziale non esegue alcuno scambio (@exr:dls-dominance-columns) e di nuovo $\rho_n \le 2$.

## L'algoritmo di Thomas

Per una matrice tridiagonale con sottodiagonale $a_2, \dots, a_n$, diagonale $b_1, \dots, b_n$ e superdiagonale $c_1, \dots, c_{n - 1}$, i fattori della @prop:dls-band-lu sono $L$ con sottodiagonale $m_2, \dots, m_n$ e $U$ con diagonale $u_1, \dots, u_n$ e superdiagonale $c_i$ invariata. L'eliminazione si riduce a tre brevi ricorrenze.

::: proposition prop:dls-thomas (L'algoritmo di Thomas)
Se l'eliminazione senza pivoting sulla matrice tridiagonale arriva alla fine, la soluzione di $Ax = d$ è data da
$$ u_1 = b_1 , \quad m_i = \frac{a_i}{u_{i - 1}} , \quad u_i = b_i - m_i c_{i - 1} , \quad y_1 = d_1 , \quad y_i = d_i - m_i y_{i - 1} \quad (i = 2, \dots, n) , $$
$$ x_n = \frac{y_n}{u_n} , \qquad x_i = \frac{y_i - c_i x_{i + 1}}{u_i} \quad (i = n - 1, \dots, 1) , $$
e costa $8n - 7$ flop.
:::

::: proof
Le ricorrenze per $m_i$ e $u_i$ sono il passo $i - 1$ dell'eliminazione: un solo moltiplicatore è non nullo e cambia solo l'elemento diagonale della riga successiva. La ricorrenza per $y_i$ è la sostituzione in avanti con la $L$ bidagonale unitaria, e l'ultima riga è la sostituzione all'indietro con la $U$ bidagonale. La passata in avanti costa una divisione, due moltiplicazioni e due sottrazioni per ogni $i \ge 2$, quindi $5(n - 1)$ flop. La passata all'indietro costa $1 + 3(n - 1)$. Il totale è $8(n - 1) + 1 = 8n - 7$.
:::

::: lean prop:dls-thomas
:::

La soluzione di un sistema tridiagonale con queste ricorrenze si chiama **algoritmo di Thomas**. La funzione Go `Thomas` sovrascrive una copia di $d$ prima con $y$ e poi con $x$:

```go file=examples/C1/linsys/linsys.go region=thomas
u[0] = b[0]
for i := 1; i < n; i++ {
    m := a[i] / u[i-1] // the multiplier l_i
    u[i] = b[i] - m*c[i-1]
    x[i] -= m * x[i-1] // forward substitution, Ly = d
}
x[n-1] /= u[n-1]
for i := n - 2; i >= 0; i-- { // back substitution, Ux = y
    x[i] = (x[i] - c[i]*x[i+1]) / u[i]
}
```

Per il @thm:dls-diagonal-dominance le ricorrenze sono sicure per il sistema della spline della @prop:itp-spline-system e per ogni matrice tridiagonale strettamente diagonalmente dominante. Sono sicure anche per le matrici tridiagonali definite positive, poiché l'eliminazione senza pivoting su una matrice definita positiva ha $\rho_n \le 1$ (@exr:dls-cholesky-positive).

Un caso contrario: per $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ l'algoritmo di Thomas divide per $u_1 = 0$, benché la matrice sia una permutazione. Un sistema tridiagonale generale richiede il pivoting parziale e allora $U$ ha due superdiagonali.

::: pitfall pit:dls-band-inverse
L'inversa di una matrice a banda è in generale piena. L'inversa della matrice tridiagonale con righe $(-1, 2, -1)$ non ha elementi nulli. Conserva e usa i fattori, che restano nella banda.
:::

::: check chk:dls-band
1. Quali sono l'ampiezza di banda inferiore e superiore di una matrice bidagonale superiore?
2. Quanti flop servono con l'algoritmo di Thomas per $n = 1{,}000$?
3. La matrice $\begin{pmatrix} 3 & 1 & 1 \\ 1 & 3 & 1 \\ 2 & 0 & 3 \end{pmatrix}$ è strettamente diagonalmente dominante per righe? Per colonne?
:::
