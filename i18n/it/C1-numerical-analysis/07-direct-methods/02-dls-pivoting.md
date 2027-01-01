---
title: Pivoting
source: content/C1-numerical-analysis/07-direct-methods/02-dls-pivoting.md
source_hash: "bfba709d"
translator: agent
reviewed_by: ""
---

Nel sistema della @fig:dls-opening il pivot $10^{-20}$ non è nullo, quindi l'eliminazione in aritmetica esatta funziona. In virgola mobile il moltiplicatore $l_{21} = 10^{20}$ è enorme, e l'elemento $1 - 10^{20}$ di $U$ viene arrotondato a $-10^{20}$: l'elemento $1$ di $A$ va perso. I fattori calcolati sono i fattori esatti di $\begin{pmatrix} 10^{-20} & 1 \\ 1 & 0 \end{pmatrix}$, una matrice lontana da $A$. Quindi il problema non è il pivot piccolo in sé, ma gli elementi grandi che genera.

## Pivoting parziale

Il [[partial-pivoting|pivoting parziale]] scambia, prima del passo $k$, la riga $k$ con la riga $r \ge k$ che ha il valore $\lvert a_{rk}^{(k)} \rvert$ più grande. Così ogni moltiplicatore soddisfa $\lvert l_{ik} \rvert \le 1$. Gli scambi sono raccolti in una matrice di permutazione $P$, e la fattorizzazione è $PA = LU$. Il programma Go conserva $P$ come una lista di numeri di riga ed effettua gli scambi scambiando le righe in memoria.

```go file=examples/C1/linsys/linsys.go region=lu-partial
for k := 0; k < n; k++ {
    r := k
    if pivot { // the row with the largest |a_ik| in column k
        for i := k + 1; i < n; i++ {
            if math.Abs(a[i][k]) > math.Abs(a[r][k]) {
                r = i
            }
        }
    }
    if a[r][k] == 0 {
        return nil, ErrSingular
    }
    a[k], a[r] = a[r], a[k]
    p[k], p[r] = p[r], p[k]
    for i := k + 1; i < n; i++ {
        l := a[i][k] / a[k][k] // the multiplier l_ik
        a[i][k] = l
        for j := k + 1; j < n; j++ {
            a[i][j] -= l * a[k][j]
        }
    }
}
```

Il test del pacchetto Go stampa le due soluzioni del sistema qui sopra.

```text
no pivoting:      [0 1]
partial pivoting: [1 1]
growth of W_10:   512
```

Esempio: per $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ il pivoting parziale scambia le righe, e $PA = LU$ con $L = \begin{pmatrix} 1 & 0 \\ 1/3 & 1 \end{pmatrix}$ e $U = \begin{pmatrix} 3 & 4 \\ 0 & 2/3 \end{pmatrix}$.

Ogni matrice invertibile ammette una fattorizzazione $PA = LU$ con il pivoting parziale: al passo $k$ la prima colonna del blocco rimanente non può essere nulla, altrimenti $A$ sarebbe singolare. Il costo è $\frac{1}{2} n^{2}$ confronti, poco rispetto a $\frac{2}{3} n^{3}$ flop.

## Il fattore di crescita

Moltiplicatori piccoli non impediscono agli elementi di crescere. La grandezza degli elementi entra nella stima dell'errore della @sec:dls-backward, quindi le diamo un nome.

::: definition def:dls-growth-factor (Fattore di crescita del pivot)
Il **fattore di crescita del pivot** dell'eliminazione su $A$ è
$$ \rho_n = \frac{\max_{i, j, k} \lvert a_{ij}^{(k)} \rvert}{\max_{i, j} \lvert a_{ij} \rvert} , $$
dove $A^{(1)} = A, A^{(2)}, \dots, A^{(n)} = U$ sono le matrici dell'eliminazione.
:::

::: lean def:dls-growth-factor
:::

La funzione Go `Growth` esegue gli stessi cicli e conserva l'elemento più grande:

```go file=examples/C1/linsys/linsys.go region=growth
for j := k + 1; j < n; j++ {
    a[i][j] -= l * a[k][j]
    big = math.Max(big, math.Abs(a[i][j])) // the largest entry so far
}
```

Esempio: per il sistema della @fig:dls-opening senza pivoting, $\rho_2 = 10^{20}$. Con il pivoting parziale le matrici sono $A$ e $U = \begin{pmatrix} 1 & 1 \\ 0 & 1 - 10^{-20} \end{pmatrix}$, quindi $\rho_2 = 1$.

::: proposition prop:dls-growth-bound (Crescita con il pivoting parziale)
L'eliminazione con pivoting parziale su una matrice invertibile $n \times n$ ha $\rho_n \le 2^{n - 1}$. Il limite è raggiunto dalla matrice $W_n$ con $1$ sulla diagonale e nell'ultima colonna, $-1$ sotto la diagonale e $0$ altrove.
:::

::: proof
Questa è la @prop:nla-growth di A2, e la dimostrazione è breve. Un passo sostituisce $a_{ij}$ con $a_{ij} - l_{ik} a_{kj}$ con $\lvert l_{ik} \rvert \le 1$, quindi l'elemento più grande raddoppia al massimo, e ci sono $n - 1$ passi. Per $W_n$ tutti i candidati a pivot hanno valore assoluto 1, quindi non si scambiano righe, e il passo $k$ raddoppia l'ultima colonna sotto la riga $k$. L'ultima colonna di $U$ è $(1, 2, 4, \dots, 2^{n - 1})^{\mathsf T}$.
:::

::: lean prop:dls-growth-bound
:::

Per $n = 60$ il limite $2^{59} \approx 5.8 \cdot 10^{17}$ volte $u$ è maggiore di 1, quindi non promette nulla. Eppure il pivoting parziale è il metodo di ogni libreria. La @fig:dls-growth mostra perché: per matrici casuali la crescita è piccola, e cresce lentamente con $n$. Matrici con crescita grande esistono, e alcune si incontrano in pratica, ma sono rare [@trefethenbau1997, Lecture 22].

::: figure fig:dls-growth {fig=c1-dls-growth width=0.9}
Il fattore di crescita del pivoting parziale in funzione di $n$, in scala logaritmica sui due assi. I punti sono 1000 matrici casuali con elementi normali standard indipendenti, 100 per ogni $n = 10, 20, \dots, 100$; la retta passante per le loro medie ha pendenza vicina a $\frac{1}{2}$ su queste scale. La linea in colore è la matrice di Wilkinson $W_n$, con $\rho_n = 2^{n - 1}$, che lascia il grafico a $n = 34$.
:::

## Pivoting completo

Il **pivoting completo** sceglie come pivot del passo $k$ l'elemento più grande dell'intero blocco rimanente, e scambia sia righe sia colonne per portarlo in posizione $(k, k)$. Il risultato è $PAQ = LU$ con due permutazioni. La sua crescita nel caso peggiore è molto minore: Wilkinson ha dimostrato [@wilkinson1961]
$$ \rho_n \le n^{1/2} \bigl( 2 \cdot 3^{1/2} \cdot 4^{1/3} \cdots n^{1/(n - 1)} \bigr)^{1/2} , $$
che è circa $19$ per $n = 10$ e $3.6 \cdot 10^{3}$ per $n = 100$, e cresce più lentamente di qualsiasi potenza $2^{cn}$. La ricerca del pivot costa circa $\frac{1}{3} n^{3}$ confronti, metà dei flop, e sposta dati in tutta la matrice. Poiché il pivoting parziale è stabile per le matrici che si incontrano in pratica, il pivoting completo si usa solo quando serve una stima garantita.

::: pitfall pit:dls-scaling
Il pivoting parziale confronta le grandezze degli elementi, quindi dipende dal bilanciamento delle righe. Moltiplica la prima equazione del sistema della @fig:dls-opening per $10^{30}$: diventa $10^{10} x_1 + 10^{30} x_2 = 10^{30}$, il pivoting parziale ora mantiene la prima riga come riga di pivot, e la $x_1$ calcolata è di nuovo 0. Bilancia le righe di un sistema mal bilanciato portandole a grandezze confrontabili prima di affidarti alla scelta del pivot.
:::

::: check chk:dls-pivoting
1. Trova $P$, $L$ e $U$ per $A = \begin{pmatrix} 2 & 1 \\ 4 & 1 \end{pmatrix}$ con il pivoting parziale.
2. Calcola il fattore di crescita di $W_3$ con il pivoting parziale.
3. Perché il pivoting parziale dà $\lvert l_{ik} \rvert \le 1$, e perché questo non limita $\rho_n$ a 1?
:::
