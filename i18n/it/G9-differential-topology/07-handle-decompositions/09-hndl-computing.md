---
title: Calcolo
source: content/G9-differential-topology/07-handle-decompositions/09-hndl-computing.md
source_hash: "33473eb5"
translator: agent
reviewed_by: ""
---

Le matrici $D_1, \dots, D_n$ contengono l'omologia di una varietà con manici. Un programma la calcola con interi esatti. Può anche indicare quale combinazione di manici è un generatore e quali scorrimenti conducono a una decomposizione semplice.

## Omologia con generatori

Il @thm:shom-snf-homology dà i gruppi a partire dalle forme normali di Smith delle matrici. La sua dimostrazione dà di più: se si conservano le operazioni sulle righe, si ottengono cicli che generano i gruppi.

::: algorithm alg:hndl-homology (Omologia e cicli di una decomposizione in manici)
Input: le matrici $D_1, \dots, D_n$ dell'@eq:hndl-complex, con $D_0 = 0$ e $D_{n+1} = 0$. Per ogni $\lambda = 0, \dots, n$ fai così.

1. Calcola $U D_{\lambda+1} V = S$, la forma normale di Smith, con matrici invertibili $U$ e $V$. Applica l'inverso di ogni operazione sulle righe alle colonne di una matrice $P$ che parte dall'identità, in modo che $P = U^{-1}$. Siano $d_1, \dots, d_r$ gli elementi non nulli di $S$ ed $e_1, \dots, e_c$ le colonne di $P$.
2. Per ogni $i \leq r$ con $d_i > 1$ restituisci l'addendo $\mathbb{Z}/d_i$ con il ciclo $e_i$.
3. Sia $P'$ la matrice con le colonne $e_{r+1}, \dots, e_c$. Calcola $U' (D_\lambda P') V' = S'$ e sia $r'$ il numero di elementi non nulli di $S'$.
4. Per ogni colonna di $P'V'$ dopo le prime $r'$ colonne restituisci un addendo $\mathbb{Z}$ con questa colonna come ciclo.
:::

*Perché è corretto.* Per la dimostrazione del @thm:shom-snf-homology l'immagine di $D_{\lambda+1}$ ha base $d_1e_1, \dots, d_re_r$. Il nucleo di $D_\lambda$ è la somma dello spazio generato da $e_1, \dots, e_r$ e del nucleo nello spazio generato da $e_{r+1}, \dots, e_c$. Il secondo nucleo è $P'$ applicato al nucleo di $D_\lambda P'$, e questo ha come base le ultime colonne di $V'$.

La funzione `Smith` conserva $U$, $P$ e $V$. Prende come pivot l'elemento di valore assoluto minimo, e un passaggio che lascia un resto rende il valore minimo più piccolo. Così termina.

```go file=examples/G9/handles/smith.go region=smith
// Form is the Smith normal form S = U D V of an integer matrix D. P is the
// inverse of U, and Rank is the number of entries of S that are not 0.
type Form struct {
    S, U, P, V *Matrix
    Rank       int
}

// Smith computes the normal form of d.
func Smith(d *Matrix) *Form {
    f := &Form{S: d.Copy(), U: Identity(d.Rows), P: Identity(d.Rows), V: Identity(d.Cols)}
    for {
        t := f.Rank
        r, c := f.S.least(t, nil, nil)
        if r < 0 {
            return f
        }
        f.S.swapRows(t, r)
        f.U.swapRows(t, r)
        f.P.swapCols(t, r)
        f.S.swapCols(t, c)
        f.V.swapCols(t, c)
        if f.clear(t) {
            f.Rank++
        }
    }
}

// row adds x times row j != i to row i of S and keeps S = U D V and U P = 1.
func (f *Form) row(i, j int, x *big.Int) {
    f.S.addRow(i, j, x)
    f.U.addRow(i, j, x)
    f.P.addCol(j, i, new(big.Int).Neg(x))
}

// clear uses the pivot at (t, t) on its column, its row and the block behind
// it. It returns false if an entry with a smaller absolute value appeared.
func (f *Form) clear(t int) bool {
    s, done := f.S, true
    for i := t + 1; i < s.Rows; i++ {
        f.row(i, t, minus(s.A[i][t], s.A[t][t]))
        done = done && s.A[i][t].Sign() == 0
    }
    for j := t + 1; j < s.Cols; j++ {
        q := minus(s.A[t][j], s.A[t][t])
        s.addCol(j, t, q)
        f.V.addCol(j, t, q)
        done = done && s.A[t][j].Sign() == 0
    }
    for i := t + 1; done && i < s.Rows; i++ {
        for j := t + 1; j < s.Cols; j++ {
            if new(big.Int).Rem(s.A[i][j], s.A[t][t]).Sign() != 0 {
                f.row(t, i, big.NewInt(1)) // the next pass finds a remainder in row t
                return false
            }
        }
    }
    if done && s.A[t][t].Sign() < 0 {
        x := big.NewInt(-2) // the factor 1 - 2 = -1, which is its own inverse
        s.addRow(t, t, x)
        f.U.addRow(t, t, x)
        f.P.addCol(t, t, x)
    }
    return done
}
```

Gli elementi di $U$ e $V$ possono diventare grandi, perciò il programma usa interi di dimensione arbitraria. La seconda funzione segue l'algoritmo.

```go file=examples/G9/handles/smith.go region=homology
// Group is a homology group: Z^Free and the cyclic groups of the orders in
// Torsion. Column i of Cycles is a cycle that generates the summand i, where
// the summands of finite order come first.
type Group struct {
    Free    int
    Torsion []*big.Int
    Cycles  *Matrix
}

// Homology returns the groups H_0, ..., H_n of the complex with the matrices
// d[1], ..., d[n]. The entry d[0] has no rows and one column for each 0-handle.
func Homology(d []*Matrix) []Group {
    groups := make([]Group, len(d))
    for k := range d {
        next := Zero(d[k].Cols, 0)
        if k+1 < len(d) {
            next = d[k+1]
        }
        f := Smith(next)
        rest := f.P.columns(f.Rank)
        g := Smith(d[k].Times(rest))
        free := rest.Times(g.V).columns(g.Rank)
        h := Group{Free: free.Cols, Cycles: free}
        for i := f.Rank - 1; i >= 0; i-- {
            if a := f.S.A[i][i]; a.Cmp(big.NewInt(1)) > 0 {
                h.Torsion = append([]*big.Int{a}, h.Torsion...)
                h.Cycles = before(f.P, i, h.Cycles)
            }
        }
        groups[k] = h
    }
    return groups
}
```

Per $L(5, 2)$ con le matrici $(0)$, $(5)$, $(0)$ restituisce $\mathbb{Z}$, $\mathbb{Z}/5$, $0$, $\mathbb{Z}$, come nell'@ex:hndl-lens-matrices. Per la bottiglia di Klein dell'@ex:hndl-slide-klein trova $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$. Il ciclo di ordine $2$ è $e_1 = h_1 + h_2$, la curva che percorre una volta tutte e due le strisce. La circonferenza di attaccamento del coperchio è il doppio di questo ciclo in $C_1$.

## Un registro degli scorrimenti

La forma normale di Smith mescola tre cose: scorrimenti, numeri nuovi per i manici e nuove orientazioni. Ora usiamo solo scorrimenti e non chiediamo $d_1 \mid d_2 \mid \cdots$. Ci fermiamo a una matrice con al più un elemento non nullo per riga e per colonna.

::: algorithm alg:hndl-slides (Riduzione per scorrimenti)
Input: la matrice $D = D_{\lambda+1}$ di una decomposizione. Le sue righe corrispondono ai manici $g_1, \dots, g_a$ di indice $\lambda$ e le sue colonne ai manici $h_1, \dots, h_c$ di indice $\lambda + 1$.

1. Tra le righe e le colonne non segnate, trova un elemento $d_{rs} \neq 0$ di valore assoluto minimo. Se non ce ne sono, fermati.
2. Per ogni colonna $j \neq s$ sia $q$ il quoziente $d_{rj}/d_{rs}$, arrotondato verso $0$. Fai scorrere $h_j$ su $h_s$, $-q$ volte. La colonna $j$ diventa la colonna $j$ meno $q$ volte la colonna $s$.
3. Per ogni riga $i \neq r$ sia $q$ il quoziente $d_{is}/d_{rs}$, arrotondato verso $0$. Fai scorrere $g_r$ su $g_i$, $q$ volte. La riga $i$ diventa la riga $i$ meno $q$ volte la riga $r$.
4. Se tutti gli altri elementi della riga $r$ e della colonna $s$ sono $0$, segna questa riga e questa colonna. Torna al punto 1.

Output: la matrice e l'elenco degli scorrimenti.
:::

*Perché è corretto.* L'effetto di uno scorrimento sulla matrice è @eq:hndl-slide-action. Per la parte 3 vedi anche il @pit:hndl-slide-row. Una riga e una colonna segnate hanno solo il pivot, quindi i passi successivi non le cambiano. Nel punto 2 la colonna $s$ ha l'elemento $0$ nelle righe segnate, e nella parte 3 la riga $r$ ha l'elemento $0$ nelle colonne segnate. Se un elemento nella parte 4 non è $0$, il suo valore assoluto è minore di $|d_{rs}|$. Così il valore assoluto minimo nel punto 1 diminuisce, finché una riga e una colonna non vengono segnate. L'algoritmo si ferma dopo un numero finito di passi.

```go file=examples/G9/handles/slides.go region=slides
// Slide says that the handle From slides over the handle Over, M times with
// the sign of M. Upper tells which side of the matrix moves: the handles of
// the columns if it is true, the handles of the rows if it is false.
type Slide struct {
    Upper      bool
    From, Over int
    M          *big.Int
}

// Do changes the matrix as the slide does. For a column handle the column
// From changes. For a row handle the row Over changes, with the other sign.
func (s Slide) Do(d *Matrix) {
    if s.Upper {
        d.addCol(s.From, s.Over, s.M)
    } else {
        d.addRow(s.Over, s.From, new(big.Int).Neg(s.M))
    }
}

// Reduce finds slides after which each row and each column of d has at most
// one entry that is not 0. It returns the new matrix and the slides in order.
func Reduce(d *Matrix) (*Matrix, []Slide) {
    d = d.Copy()
    var list []Slide
    do := func(s Slide) {
        if s.M.Sign() != 0 {
            s.Do(d)
            list = append(list, s)
        }
    }
    rowDone, colDone := make([]bool, d.Rows), make([]bool, d.Cols)
    for {
        r, c := d.least(0, rowDone, colDone)
        if r < 0 {
            return d, list
        }
        zero := true
        for j := 0; j < d.Cols; j++ {
            if j != c {
                do(Slide{true, j, c, minus(d.A[r][j], d.A[r][c])})
                zero = zero && d.A[r][j].Sign() == 0
            }
        }
        for i := 0; i < d.Rows; i++ {
            if i != r {
                do(Slide{false, r, i, new(big.Int).Quo(d.A[i][c], d.A[r][c])})
                zero = zero && d.A[i][c].Sign() == 0
            }
        }
        rowDone[r], colDone[c] = zero, zero
    }
}
```

::: example ex:hndl-reduction (Due manici su due manici)
Siano due $\lambda$-manici $g_1$, $g_2$ e due $(\lambda+1)$-manici $h_1$, $h_2$ con la matrice $\begin{pmatrix} 2 & 3 \\ 4 & 8 \end{pmatrix}$. Il programma restituisce questo elenco:

| Passo | Scorrimento | Volte | Nuova matrice |
| --- | --- | --- | --- |
| 1 | $h_2$ su $h_1$ | $-1$ | $\begin{pmatrix} 2 & 1 \\ 4 & 4 \end{pmatrix}$ |
| 2 | $g_1$ su $g_2$ | $2$ | $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ |
| 3 | $h_1$ su $h_2$ | $-2$ | $\begin{pmatrix} 0 & 1 \\ -4 & 2 \end{pmatrix}$ |
| 4 | $g_1$ su $g_2$ | $2$ | $\begin{pmatrix} 0 & 1 \\ -4 & 0 \end{pmatrix}$ |

Così dopo sette scorrimenti $h_2$ percorre $g_1$ una volta, contati con i segni, e $h_1$ percorre $g_2$ quattro volte. Il conucleo è $\mathbb{Z}/4$, in accordo con il determinante $16 - 12 = 4$.
:::

*Quali elenchi sono moti?* Per la parte 3 della @prop:hndl-slide ogni passo è un vero moto di manici se $2 \leq \lambda$ e $\lambda + 1 \leq n - 2$ e i bordi superiori sono connessi. Così la dimensione è almeno $5$. In dimensioni basse l'elenco è solo algebra.

*Due problemi diversi.* Per la matrice $E_8$ dell'@ex:hndl-e8 il programma trova il determinante $1$ con un secondo metodo, e la riduzione termina con otto elementi $\pm 1$ dopo 25 righe dell'elenco. Così il conucleo è $0$. Qui il programma cambia righe e colonne in modo indipendente. Uno scorrimento dei 2-manici di $W_L$ cambia insieme righe e colonne, secondo l'@eq:hndl-slide-form. Con passi così $E_8$ non diventa mai diagonale con elementi $\pm 1$: tutti gli elementi diagonali $n_i$ sono pari, e anche $n_i + n_j \pm 2\operatorname{lk}(K_i, K_j)$ è pari.

*I test.* Per $200$ matrici casuali il test verifica $U D V = S$ e $UP = I$. Per $200$ complessi casuali con quattro gruppi ricalcola l'omologia dopo ogni riga dell'elenco, 860 volte in tutto, ed è sempre lo stesso.

::: check chk:hndl-computing
1. Trova $H_1$ e un generatore di ordine finito per $D_1 = 0$ e $D_2 = \begin{pmatrix} 3 \\ 6 \end{pmatrix}$ a mano.
2. Nel punto 3 dell'@alg:hndl-slides, quale riga cambia se $g_1$ scorre su $g_2$? Che segno ha?
3. La matrice ridotta ha un elemento $\pm 1$. I due manici formano una coppia standard?
:::
