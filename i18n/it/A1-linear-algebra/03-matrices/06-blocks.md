---
title: Matrici a blocchi
source: content/A1-linear-algebra/03-matrices/06-blocks.md
source_hash: "7b6f7438"
translator: agent
reviewed_by: ""
---

Traccia linee orizzontali e verticali su una matrice: la tagli in matrici più piccole, i suoi blocchi. Molte matrici in pratica hanno una struttura che si vede solo così: un grande blocco nullo, un blocco identità, oppure lo stesso blocco ripetuto. La regola di questa sezione è che i blocchi si moltiplicano come se fossero numeri, purché i tagli combacino.

## Moltiplicazione a blocchi

Taglia le righe di $A$ in gruppi di dimensioni $m_1, \dots, m_r$ e le sue colonne in gruppi di dimensioni $n_1, \dots, n_s$. Si ottiene una [matrice a blocchi]{.idx}
$$ A = \begin{bmatrix} A_{11} & \cdots & A_{1s} \\ \vdots & & \vdots \\ A_{r1} & \cdots & A_{rs} \end{bmatrix}, $$
dove $A_{IK}$ è il blocco $m_I \times n_K$ nella riga del gruppo $I$ e nella colonna del gruppo $K$. I tagli delle colonne di $A$ devono combaciare con i tagli delle righe di $B$.

::: proposition prop:block-product (Moltiplicazione a blocchi)
Sia $A$ suddivisa in blocchi $A_{IK}$ e $B$ in blocchi $B_{KJ}$, tali che i gruppi di colonne di $A$ abbiano le stesse dimensioni dei gruppi di righe di $B$. Allora $AB$ è la matrice a blocchi con i blocchi
$$ (AB)_{IJ} = \sum_{K} A_{IK} B_{KJ} . $$
In particolare, con due gruppi di ogni tipo,
$$ \begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix} \begin{bmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{bmatrix} = \begin{bmatrix} A_{11}B_{11} + A_{12}B_{21} & A_{11}B_{12} + A_{12}B_{22} \\ A_{21}B_{11} + A_{22}B_{21} & A_{21}B_{12} + A_{22}B_{22} \end{bmatrix}. $$
:::

::: proof
Sia $(i, j)$ un elemento di $AB$, con riga $i$ nel gruppo $I$ e colonna $j$ nel gruppo $J$. Per l'@eq:product-entry è $\sum_k a_{ik}b_{kj}$. Spezziamo la somma su $k$ secondo i gruppi $K$ delle colonne di $A$. La parte relativa a un gruppo $K$ è la somma sulle colonne di $A_{IK}$, che è l'elemento di $A_{IK}B_{KJ}$ in posizione $(i, j)$. Sommando su $K$ si ottiene l'elemento di $\sum_K A_{IK}B_{KJ}$.
:::

::: lean prop:block-product
:::

I quattro modi della @sec:product sono casi particolari. Taglia $B$ nelle sue colonne e non tagliare $A$: si ottiene $AB = [\,A\mathbf{b}_1 \cdots A\mathbf{b}_p\,]$. Taglia $A$ nelle sue colonne e $B$ nelle sue righe: si ottiene la somma dei prodotti esterni. La @fig:block-structure mostra come i tagli devono combaciare.

::: figure fig:block-structure {fig=a1-block-structure width=0.95}
Un prodotto di due matrici a blocchi $2 \times 2$, con dimensioni $5 = 2 + 3$ e $4 = 3 + 1$. I blocchi $A_{11}$ e $B_{11}$ e il blocco del prodotto a cui contribuiscono sono colorati. (a) Il taglio delle colonne di $A$ combacia con il taglio delle righe di $B$. (b) Il blocco $(AB)_{11}$ è $A_{11}B_{11} + A_{12}B_{21}$, una matrice $2 \times 3$.
:::

## Sistemi triangolari a blocchi

Una matrice a blocchi della forma $\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$ con $A$ e $D$ quadrate è [triangolare superiore a blocchi]{.idx}. Un sistema con questa matrice si spezza in due, come avviene per un sistema triangolare superiore:
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} \begin{bmatrix} \mathbf{x} \\ \mathbf{y} \end{bmatrix} = \begin{bmatrix} \mathbf{f} \\ \mathbf{g} \end{bmatrix} \iff D\mathbf{y} = \mathbf{g} \text{ e } A\mathbf{x} = \mathbf{f} - B\mathbf{y} . $$
Risolvi prima la seconda riga a blocchi, per determinare $\mathbf{y}$, poi la prima riga a blocchi, per determinare $\mathbf{x}$. Questa è la sostituzione all'indietro con i blocchi.

La stessa idea trova l'inversa. Se $A$ e $D$ sono invertibili, allora
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix}^{-1} = \begin{bmatrix} A^{-1} & -A^{-1}BD^{-1} \\ 0 & D^{-1} \end{bmatrix}, $$ {#eq:block-triangular-inverse}
che si verifica con la @prop:block-product nell'@exr:block-triangular-inverse. Per una matrice diagonale a blocchi, con $B = 0$, l'inversa è diagonale a blocchi con i blocchi $A^{-1}$ e $D^{-1}$.

::: example ex:block-inverse (Un'inversa triangolare a blocchi)
Sia $M = \begin{bmatrix} I & B \\ 0 & I \end{bmatrix}$ con blocchi identità di ordine $k$ e un qualsiasi blocco $B$, $k \times k$. Per l'@eq:block-triangular-inverse, $M^{-1} = \begin{bmatrix} I & -B \\ 0 & I \end{bmatrix}$. Questa è la versione a blocchi di $E_{12}(c)^{-1} = E_{12}(-c)$ nell'@eq:elementary-inverses.
:::

## Blocchi e velocità

Un computer non vede una matrice come una tabella. Vede una lunga sequenza di numeri in memoria, e legge la memoria a piccoli pezzi attraverso una memoria piccola e veloce, la [cache]{.idx}. Una lettura dalla cache costa circa un centesimo di una lettura dalla memoria principale. Il prodotto dell'@alg:matrix-product legge tutta $B$ per ogni riga di $A$. Quando $B$ è più grande della cache, ogni riga di $A$ rilegge $B$ dalla memoria principale.

La @prop:block-product offre una soluzione. Taglia ogni matrice in tessere quadrate di lato $t$, abbastanza piccole perché tre tessere entrino insieme nella cache. Poi moltiplica tessera per tessera: ogni prodotto di tessere $A_{IK}B_{KJ}$ lavora solo su dati nella cache. Le operazioni sono le stesse $2n^3$, in un ordine diverso. Il listing in Go è il prodotto a tessere.

```go file=examples/A1/mat/mul.go region=blocked
// MulBlocked returns ab, computed tile by tile. A tile is a t by t
// block; three tiles, one of each matrix, fit in the cache together.
func MulBlocked(a, b Matrix, t int) (Matrix, error) {
    m, n, p := len(a), len(b), cols(b)
    if cols(a) != n || t < 1 {
        return nil, ErrShape
    }
    c := Zero(m, p)
    for i0 := 0; i0 < m; i0 += t {
        for k0 := 0; k0 < n; k0 += t {
            for j0 := 0; j0 < p; j0 += t {
                // C[I, J] += A[I, K] B[K, J] for the tiles I, K, J.
                for i := i0; i < min(i0+t, m); i++ {
                    ci := c[i]
                    for k := k0; k < min(k0+t, n); k++ {
                        aik := a[i][k]
                        bk := b[k]
                        for j := j0; j < min(j0+t, p); j++ {
                            ci[j] += aik * bk[j]
                        }
                    }
                }
            }
        }
    }
    return c, nil
}
```

La @fig:blocked-speed confronta la velocità misurata degli algoritmi.

::: figure fig:blocked-speed {fig=a1-blocked-speed width=0.8}
Velocità misurata di tre algoritmi per il prodotto di due matrici $n \times n$, in miliardi di operazioni al secondo, in funzione di $n$. L'algoritmo per elementi legge $B$ per colonne. È il più lento e per $n = 1024$ raggiunge circa un quinto della velocità degli altri. L'algoritmo per righe dell'@alg:matrix-product è più veloce, fino a quattro volte. L'algoritmo a tessere con $t = 64$ è il più veloce da $n = 256$ in poi. Ogni punto è il migliore di tre esecuzioni dei benchmark Go del libro su un server condiviso con 8 core.
:::

Le librerie per il prodotto tra matrici, come BLAS, vanno oltre. Usano tessere di diverse dimensioni, una per ogni livello della cache, e istruzioni che agiscono su più numeri alla volta. Golub e Van Loan descrivono questi metodi [@golubvanloan2013, sez. 1.3 e 1.5].

::: pitfall pit:block-order
I blocchi non commutano. In $(AB)_{IJ} = \sum_K A_{IK}B_{KJ}$ il blocco di $A$ resta a sinistra. La formula $\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1}$ dell'@eq:inverse-two non ha una forma a blocchi con l'ordine dei fattori lasciato libero.
:::

::: check chk:blocks
1. Taglia $\begin{bmatrix} 1 & 2 & 0 \\ 3 & 4 & 0 \\ 0 & 0 & 5 \end{bmatrix}$ in una matrice diagonale a blocchi e usa i blocchi per trovarne l'inversa.
2. Se $A$ è $5 \times 4$, $B$ è $4 \times 6$ e le colonne di $A$ sono tagliate come $4 = 1 + 3$, come devono essere tagliate le righe di $B$?
3. Calcola $\begin{bmatrix} I & B \\ 0 & I \end{bmatrix}^2$ a blocchi.
:::
