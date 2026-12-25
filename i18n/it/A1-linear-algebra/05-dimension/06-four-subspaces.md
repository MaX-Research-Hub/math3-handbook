---
title: I quattro sottospazi fondamentali
source: content/A1-linear-algebra/05-dimension/06-four-subspaces.md
source_hash: "21e07832"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha assegnato a ogni matrice $A$ di dimensioni $m \times n$ due sottospazi: lo spazio delle colonne $C(A)$ in $\mathbb{R}^m$ e lo spazio nullo $N(A)$ in $\mathbb{R}^n$. La trasposta $A^{\mathsf T}$ è una matrice $n \times m$, e ha gli stessi due sottospazi. Con essi abbiamo quattro sottospazi di una matrice, due in $\mathbb{R}^n$ e due in $\mathbb{R}^m$. Questa sezione trova una base e la dimensione di ciascuno di essi, con un'unica eliminazione.

::: definition def:row-space (Spazio delle righe)
Lo **spazio delle righe** di una matrice $A$ di dimensioni $m \times n$ è il sottospazio generato dalle sue righe, un sottospazio di $\mathbb{R}^n$. È lo spazio delle colonne $C(A^{\mathsf T})$ della trasposta.
:::

::: definition def:left-null-space (Spazio nullo a sinistra)
Lo **spazio nullo sinistro** di una matrice $A$ di dimensioni $m \times n$ è lo spazio nullo $N(A^{\mathsf T})$ della trasposta, un sottospazio di $\mathbb{R}^m$. Contiene i vettori $\mathbf{y}$ tali che $A^{\mathsf T}\mathbf{y} = \mathbf{0}$, cioè tali che $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$.
:::

Il nome «a sinistra» deriva dalla seconda forma: $\mathbf{y}^{\mathsf T}$ moltiplica $A$ da sinistra. Gli elementi di $\mathbf{y}^{\mathsf T}A$ sono $\mathbf{y} \cdot \mathbf{a}_j$ per le colonne $\mathbf{a}_j$, quindi $\mathbf{y}$ appartiene a $N(A^{\mathsf T})$ esattamente quando è ortogonale a ogni colonna di $A$. Inoltre $\mathbf{y}^{\mathsf T}A$ è la combinazione delle righe di $A$ con pesi $y_1, \dots, y_m$. Quindi un $\mathbf{y}$ non nullo nello spazio nullo sinistro è una dipendenza tra le righe di $A$.

## Basi dalla forma ridotta

Sia $R = \operatorname{rref}(A)$ di rango $r$. La @sec:bases ha fornito due delle basi: le $r$ colonne con pivot di $A$ sono una base di $C(A)$, e le $n - r$ soluzioni speciali sono una base di $N(A)$. Lo spazio delle righe ha una base in $R$ stessa.

Le operazioni per righe non cambiano lo spazio delle righe. Ogni operazione per righe sostituisce le righe con combinazioni delle vecchie righe, quindi il nuovo spazio delle righe è contenuto in quello vecchio. Ogni operazione per righe si annulla con un'altra operazione per righe, quindi anche il vecchio spazio delle righe è contenuto in quello nuovo. Quindi $A$ e $R$ hanno lo stesso spazio delle righe. Le $r$ righe non nulle di $R$ lo generano. Sono anche linearmente indipendenti. La riga $i$ ha l'elemento 1 nella colonna con pivot $p_i$, dove le altre righe hanno 0, quindi una combinazione delle righe ha il suo peso $c_i$ in posizione $p_i$. Quindi le righe non nulle di $R$ sono una base di $C(A^{\mathsf T})$.

::: theorem thm:row-rank-column-rank (Il rango delle righe è uguale al rango delle colonne)
Per ogni matrice $A$, lo spazio delle righe e lo spazio delle colonne hanno la stessa dimensione, il rango di $A$:
$$ \dim C(A^{\mathsf T}) = \dim C(A) = \operatorname{rank} A . $$
:::

::: proof
Le righe non nulle di $R$ sono una base dello spazio delle righe, e ce ne sono $r$, una per ogni pivot. Le colonne con pivot di $A$ sono una base dello spazio delle colonne, e sono anch'esse $r$. Quindi entrambe le dimensioni sono $r = \operatorname{rank} A$.
:::

Il teorema dice che $\operatorname{rank} A^{\mathsf T} = \operatorname{rank} A$, poiché il rango di $A^{\mathsf T}$ è la dimensione del suo spazio delle colonne $C(A^{\mathsf T})$. Questo non è evidente dalla definizione del rango come conteggio dei pivot. Una matrice $3 \times 5$ di rango 3 ha 3 righe indipendenti di lunghezza 5, e il teorema dice che 3 delle sue 5 colonne, vettori di $\mathbb{R}^3$, sono indipendenti anch'esse.

Lo spazio nullo sinistro si ottiene dalla stessa eliminazione, se registriamo le operazioni per righe. Riduciamo la matrice a blocchi $[\,A \mid I\,]$ in $[\,R \mid E\,]$. Le operazioni per righe agiscono su $I$ come su $A$, quindi $E$ è il prodotto delle loro matrici elementari, per la @prop:row-operation-product, e $EA = R$. Le ultime $m - r$ righe di $R$ sono nulle, quindi le ultime $m - r$ righe $\mathbf{y}^{\mathsf T}$ di $E$ soddisfano $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$. Sono indipendenti, perché $E$ è invertibile. Applichiamo l'@eq:dim-column-null alla matrice $n \times m$ $A^{\mathsf T}$, che ha rango $r$ per il teorema:
$$ \dim N(A^{\mathsf T}) = m - r . $$
Quindi le ultime $m - r$ righe di $E$ sono $m - r$ vettori indipendenti in uno spazio di dimensione $m - r$, e per il @cor:n-vectors-basis sono una base di $N(A^{\mathsf T})$.

## Le quattro dimensioni

Per una matrice $m \times n$ di rango $r$, i quattro sottospazi e le loro dimensioni sono

| sottospazio | contenuto in | dimensione | base dall'eliminazione |
|:--|:--|:--|:--|
| spazio delle righe $C(A^{\mathsf T})$ | $\mathbb{R}^n$ | $r$ | le righe non nulle di $R$ |
| spazio nullo $N(A)$ | $\mathbb{R}^n$ | $n - r$ | le soluzioni speciali |
| spazio delle colonne $C(A)$ | $\mathbb{R}^m$ | $r$ | le colonne con pivot di $A$ |
| spazio nullo sinistro $N(A^{\mathsf T})$ | $\mathbb{R}^m$ | $m - r$ | le ultime $m - r$ righe di $E$ |

Le dimensioni dei due sottospazi in $\mathbb{R}^n$ hanno somma $n$, e quelle dei due in $\mathbb{R}^m$ hanno somma $m$. C'è di più. Un vettore $\mathbf{x}$ di $N(A)$ soddisfa $A\mathbf{x} = \mathbf{0}$, quindi il suo prodotto scalare con ogni riga di $A$ è 0, e così con ogni vettore dello spazio delle righe. Allo stesso modo ogni vettore di $N(A^{\mathsf T})$ è ortogonale a ogni vettore di $C(A)$. La @fig:four-subspaces disegna i quattro sottospazi nella forma resa popolare da Gilbert Strang [@strang1993]. Il Capitolo 10 dimostra che ogni coppia è una coppia di complementi ortogonali.

::: figure fig:four-subspaces {fig=a1-four-subspaces width=0.95}
I quattro sottospazi fondamentali di una matrice $A$ di dimensioni $m \times n$ di rango $r$. A sinistra, in $\mathbb{R}^n$, lo spazio delle righe (dimensione $r$) e lo spazio nullo (dimensione $n - r$) si incontrano ad angolo retto. A destra, in $\mathbb{R}^m$, lo spazio delle colonne (dimensione $r$) e lo spazio nullo sinistro (dimensione $m - r$). La matrice $A$ porta $\mathbb{R}^n$ in $C(A)$ e $N(A)$ in $\mathbf{0}$; la matrice $A^{\mathsf T}$ porta $\mathbb{R}^m$ in $C(A^{\mathsf T})$ e $N(A^{\mathsf T})$ in $\mathbf{0}$.
:::

::: example ex:four-subspaces (La matrice del Capitolo 2)
Per la matrice $A$ di dimensioni $3 \times 4$ dell'@eq:free-example, l'eliminazione su $[\,A \mid I\,]$ dà
$$ \left[\begin{array}{cccc|ccc} 1 & 3 & 0 & 2 & 1 & 0 & 0 \\ 2 & 6 & 1 & 7 & 0 & 1 & 0 \\ 1 & 3 & 2 & 8 & 0 & 0 & 1 \end{array}\right] \longrightarrow \left[\begin{array}{cccc|ccc} 1 & 3 & 0 & 2 & 0 & 2/3 & -1/3 \\ 0 & 0 & 1 & 3 & 0 & -1/3 & 2/3 \\ 0 & 0 & 0 & 0 & 1 & -2/3 & 1/3 \end{array}\right] . $$
Il rango è $r = 2$, con $m = 3$ e $n = 4$.

1. Spazio delle righe: $(1, 3, 0, 2)$ e $(0, 0, 1, 3)$, dimensione 2, in $\mathbb{R}^4$.
2. Spazio nullo: le soluzioni speciali $(-3, 1, 0, 0)$ e $(-2, 0, -3, 1)$, dimensione 2, in $\mathbb{R}^4$.
3. Spazio delle colonne: le colonne con pivot $(1, 2, 1)$ e $(0, 1, 2)$, dimensione 2, in $\mathbb{R}^3$.
4. Spazio nullo a sinistra: l'ultima riga $(1, -2/3, 1/3)$ di $E$, o il suo multiplo $(3, -2, 1)$, dimensione 1, in $\mathbb{R}^3$.

Lo spazio nullo sinistro è coerente con la @sec:column-and-null-space, che ha trovato che $\mathbf{b}$ appartiene a $C(A)$ esattamente quando $3b_1 - 2b_2 + b_3 = 0$. Tale condizione dice $\mathbf{y} \cdot \mathbf{b} = 0$ per $\mathbf{y} = (3, -2, 1)$. E $3(\text{riga } 1) - 2(\text{riga } 2) + (\text{riga } 3) = \mathbf{0}$ è la dipendenza tra le righe. Ogni soluzione speciale è ortogonale a entrambe le righe di $R$: per esempio $(-2, 0, -3, 1) \cdot (0, 0, 1, 3) = -3 + 3 = 0$.
:::

La @fig:row-column-rank mostra il caso più piccolo con tutti e quattro i sottospazi non nulli, una matrice $2 \times 2$ di rango 1. Ognuno dei quattro sottospazi è una retta in $\mathbb{R}^2$.

::: figure fig:row-column-rank {fig=a1-row-column-rank width=0.95}
I quattro sottospazi di $A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$, di rango 1. (a) Nel piano di ingresso, lo spazio delle righe è la retta per $(1, 2)$ e lo spazio nullo è la retta per $(-2, 1)$. (b) Nel piano di uscita, lo spazio delle colonne è la retta per $(1, 3)$ e lo spazio nullo sinistro è la retta per $(-3, 1)$. Ogni sottospazio ha dimensione 1, come dice il teorema sul rango delle righe e delle colonne.
:::

La funzione Go `FourSubspaces` riduce $[\,A \mid I\,]$ una volta con la funzione `RREF` della @sec:row-reduction e legge le quattro basi dal risultato. Usa `PivotColumns` per lo spazio delle colonne e la funzione `SpecialSolutions` del Capitolo 2 per lo spazio nullo.

::: algorithm alg:four-subspaces (I quattro sottospazi)
1. riduci $[\,A \mid I\,]$ in $[\,R \mid E\,]$, e sia $r$ il numero di pivot nelle prime $n$ colonne
2. spazio delle colonne: le colonne con pivot di $A$
3. spazio delle righe: le prime $r$ righe di $R$
4. spazio nullo: le soluzioni speciali di $R\mathbf{x} = \mathbf{0}$
5. spazio nullo sinistro: le ultime $m - r$ righe di $E$
:::

```go file=examples/A1/rref/subspaces.go region=four
aug := make(Matrix, m) // the m by (n+m) matrix [a | I]
for i := range a {
    aug[i] = make([]float64, n+m)
    copy(aug[i], a[i])
    aug[i][n+i] = 1
}
r, all := RREF(aug, tol)
var s Subspaces
var pivots []int // the pivot columns of a itself
for _, p := range all {
    if p < n {
        pivots = append(pivots, p)
    }
}
rk := len(pivots)
_, s.Column = PivotColumns(a, tol) // pivot columns of a
for i := 0; i < rk; i++ {
    s.Row = append(s.Row, append([]float64(nil), r[i][:n]...)) // nonzero rows of R
}
rA := make(Matrix, m) // the left block R = rref(a)
for i := range a {
    rA[i] = r[i][:n]
}
s.Null = SpecialSolutions(rA, pivots)
for i := rk; i < m; i++ {
    s.LeftNull = append(s.LeftNull, append([]float64(nil), r[i][n:]...)) // last m-r rows of E
}
return s
```

La riduzione di $[\,A \mid I\,]$ prosegue oltre le prime $n$ colonne, quindi può azzerare anche elementi nel blocco $E$. Queste ulteriori operazioni per righe agiscono su righe intere, quindi mantengono $EA = R$, e il blocco sinistro è ancora $\operatorname{rref}(A)$ per il @thm:rref-unique. Il test del pacchetto usa la matrice dell'@ex:four-subspaces. Controlla le quattro dimensioni, le basi dello spazio delle righe e dello spazio nullo, e $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ per lo spazio nullo sinistro.

La libreria Lean di questo libro definisce lo spazio delle righe come il sottospazio generato dalle righe e lo spazio nullo sinistro come $N(A^{\mathsf T})$. Dimostra il @thm:row-rank-column-rank con il `Matrix.rank_transpose` di Mathlib, e dimostra le quattro dimensioni $r$, $n - r$, $r$, $m - r$ della tabella in un unico enunciato.

::: lean thm:row-rank-column-rank
:::

::: check chk:four-subspaces
1. Una matrice $5 \times 7$ ha rango 3. Quali sono le dimensioni dei suoi quattro sottospazi?
2. Trova una base di ciascuno dei quattro sottospazi di $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$.
3. Una matrice $3 \times 3$ può avere uno spazio delle righe e uno spazio nullo che sono entrambi rette?
:::
