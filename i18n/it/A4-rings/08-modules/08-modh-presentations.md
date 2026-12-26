---
title: Generatori e relazioni
source: content/A4-rings/08-modules/08-modh-presentations.md
source_hash: "427d2232"
translator: agent
reviewed_by: ""
---

## Presentazioni

Sia $M$ un $R$-modulo finitamente generato, generato da $m_1, \dots, m_n$. Per la @prop:modh-quotient-of-free l'applicazione $\pi: R^n \to M$ con $\pi(e_i) = m_i$ è suriettiva, e $M \cong R^n / K$ con $K = \ker\pi$. Un elemento $(r_1, \dots, r_n)$ di $K$ è una *relazione* tra i generatori: $r_1 m_1 + \dots + r_n m_n = 0$. Se $K$ è generato da un numero finito di relazioni, le scriviamo come colonne di una matrice.

::: definition def:modh-presentation (Matrice di presentazione)
Sia $A$ una matrice $n \times k$ su $R$, e sia $AR^k$ il sottomodulo di $R^n$ generato dalle sue colonne. La matrice $A$ è una **matrice di presentazione** del modulo $R^n / AR^k$, e di ogni modulo isomorfo a esso.
:::

::: lean def:modh-presentation
:::

Il modulo $R^n/AR^k$ ha $n$ generatori, le classi di $e_1, \dots, e_n$, e $k$ relazioni, le colonne di $A$. È il conucleo dell'applicazione $R^k \to R^n$, $v \mapsto Av$. In forma di successione esatta,
$$ R^k \xrightarrow{\ A\ } R^n \to M \to 0 . $$

::: example ex:modh-presentations (Presentazioni sugli interi)
1. La matrice $(n)$, di tipo $1 \times 1$, presenta $\mathbb{Z}/n$: un generatore $e$ e una relazione $ne = 0$.
2. La matrice $\binom{2}{0}$ presenta $\mathbb{Z}/2 \oplus \mathbb{Z}$: due generatori, e una relazione $2e_1 = 0$. Il secondo generatore non ha relazioni, quindi genera una copia di $\mathbb{Z}$.
3. La matrice diagonale $\operatorname{diag}(d_1, \dots, d_n)$ presenta $\mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$.
4. La matrice $\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$ presenta $\mathbb{Z}^2/N \cong \mathbb{Z}/6$, per l'@ex:modh-quotient. Una matrice non diagonale può presentare un modulo ciclico.
:::

Su $\mathbb{Z}$ ogni modulo finitamente generato ha una matrice di presentazione: il nucleo $K$ è un sottogruppo di $\mathbb{Z}^n$, ed è finitamente generato per A3 (@cor:fab-subgroup-fg). Su un anello generico $K$ non è necessariamente finitamente generato (@exr:modh-not-finitely-generated). Il Capitolo 11 mostra che lo è comunque quando $R$ è un anello noetheriano.

## Cambiare la presentazione

Matrici diverse possono presentare lo stesso modulo. Le operazioni per righe e per colonne di A1 cambiano la matrice e lasciano invariato il modulo.

::: proposition prop:modh-change-presentation (Matrici equivalenti presentano lo stesso modulo)
Sia $A$ una matrice $n \times k$ su $R$, e siano $P$ e $Q$ matrici invertibili su $R$ di dimensioni rispettivamente $n \times n$ e $k \times k$. Allora $R^n / AR^k \cong R^n / (PAQ)R^k$.
:::

::: proof
Poiché $Q$ è invertibile, $v \mapsto Qv$ manda $R^k$ su $R^k$, quindi $(AQ)R^k = A(QR^k) = AR^k$. L'applicazione $v \mapsto Pv$ è un automorfismo di $R^n$, e manda $AR^k$ su $PAR^k$. Induce quindi un isomorfismo $R^n/AR^k \to R^n/PAR^k$, per il primo teorema di isomorfismo applicato a $R^n \to R^n/PAR^k$, $v \mapsto Pv + PAR^k$. Applichiamo questo risultato ad $AQ$ al posto di $A$.
:::

::: lean prop:modh-change-presentation
:::

Su $\mathbb{Z}$ le matrici invertibili sono quelle con determinante $\pm 1$ (@prop:modh-free-matrices). Sono quindi ammesse le operazioni elementari di A3, Capitolo 8, che scambiano due righe o due colonne, aggiungono un multiplo intero di una riga o di una colonna a un'altra, e cambiano il segno di una riga o di una colonna. La forma di Smith di A3 (@thm:fab-smith) le usa per rendere $A$ diagonale, e poi il modulo si legge come nel punto 3 dell'esempio. Il Capitolo 9 fa lo stesso su ogni dominio a ideali principali.

Una presentazione del modulo di un operatore si trova già in A2.

::: proposition prop:modh-operator-presentation (Il modulo di un operatore)
Sia $A$ una matrice $n \times n$ su un campo $F$, e sia $V_A$ il $F[x]$-modulo $F^n$ con $x$ che agisce come $A$. Allora $xI - A$ è una matrice di presentazione di $V_A$: $V_A \cong F[x]^n / (xI - A)F[x]^n$.
:::

::: proof
È il @lem:rcf-presentation di A2. L'applicazione $F[x]^n \to V_A$ con $e_i \mapsto e_i$ è suriettiva, e il suo nucleo è generato dalle colonne di $xI - A$.
:::

Quindi la forma razionale di A2 è la forma di Smith della matrice di presentazione $xI - A$ su $F[x]$, letta come modulo. Il Capitolo 10 riprende tutto questo con la teoria del Capitolo 9.

## L'ordine di un modulo sugli interi

Sia $A$ una matrice $n \times k$ a interi, e sia $M = \mathbb{Z}^n / A\mathbb{Z}^k$. Il modulo $M$ è finito? E quanti elementi ha? Per rispondere bastano le operazioni per colonne. Queste lasciano invariato il sottogruppo $A\mathbb{Z}^k$ generato dalle colonne, per la dimostrazione della @prop:modh-change-presentation con $P = I$. L'algoritmo di Euclide su due colonne annulla un elemento di una riga, come in A3. Quindi le colonne possono essere portate a forma a scala: ogni colonna non nulla ha un primo elemento non nullo, positivo, il suo *pivot*, e i pivot scendono lungo le righe da sinistra a destra.

::: algorithm alg:modh-quotient-order (Ordine di un modulo sugli interi)
1. $c \gets 1$, la prossima colonna da posizionare
2. per ogni riga $i$ da $1$ a $n$, finché $c \leq k$
3. | per ogni colonna $j > c$
4. | | finché $a_{ij} \neq 0$: sia $q$ il quoziente di $a_{ic}$ per $a_{ij}$, sottrai $q$ volte la colonna $j$ dalla colonna $c$, e scambia le colonne $c$ e $j$
5. | se $a_{ic} \neq 0$
6. | | se $a_{ic} < 0$, cambia il segno della colonna $c$
7. | | registra il pivot $h_i = a_{ic}$, e $c \gets c + 1$
8. se una riga non ha un pivot, restituisci "infinito"
9. restituisci $h_1 h_2 \cdots h_n$
:::

Nel passo 4 il quoziente $q$ è $a_{ic}/a_{ij}$ arrotondato verso $0$, come nella divisione tra interi di Go. Ogni passo del passo 4 sostituisce $a_{ij}$ con un resto di valore assoluto minore, quindi il ciclo termina, con $a_{ic}$ un massimo comune divisore degli elementi originali.

::: proposition prop:modh-quotient-order (L'ordine dai pivot)
Sia $H$ la forma a scala di $A$ dall'@alg:modh-quotient-order. Se ogni riga ha un pivot, allora ogni elemento di $\mathbb{Z}^n/A\mathbb{Z}^k$ ha esattamente un rappresentante $(v_1, \dots, v_n)$ con $0 \leq v_i < h_i$ per ogni $i$, e il modulo ha $h_1 \cdots h_n$ elementi. Se una riga non ha un pivot, il modulo è infinito. Per una matrice quadrata $A$, il modulo è finito esattamente quando $\det A \neq 0$, e allora il suo ordine è $|\det A|$.
:::

::: proof
Le colonne di $H$ generano $A\mathbb{Z}^k$. Supponiamo che ogni riga abbia un pivot. Allora le colonne dei pivot formano una matrice $n \times n$ triangolare inferiore con gli $h_i$ sulla diagonale, e le altre colonne sono nulle. Dato $v$, sottraiamo il multiplo $\lfloor v_1 / h_1 \rfloor$ della prima colonna per portare $v_1$ in $0 \leq v_1 < h_1$. Questo cambia solo la riga $1$ e quelle sotto. Poi facciamo lo stesso con la riga $2$ e la seconda colonna, e così via. Questo dà un rappresentante nella scatola. Due rappresentanti nella scatola che differiscono per un elemento $\sum_i t_i H_i$ del sottogruppo generato hanno $t_1 h_1 = v_1 - v'_1$, con $|v_1 - v'_1| < h_1$, quindi $t_1 = 0$. Allora $t_2 = 0$ nello stesso modo, e così via. Quindi il rappresentante è unico.

Supponiamo che la riga $i$ non abbia un pivot. Mostriamo che i vettori $te_i$, per $t \in \mathbb{Z}$, stanno in classi diverse. Sia $(t - t')e_i = \sum_j u_j H_j$, dove $H_j$ sono le colonne di $H$. Prendiamo le colonne con i pivot sopra la riga $i$ in ordine. La prima ha il pivot in una riga dove le altre colonne ed $e_i$ sono nulle, quindi il suo $u_j$ è $0$. Poi vale lo stesso per la seconda, e così via. Le altre colonne hanno i pivot sotto la riga $i$, quindi sono nulle nella riga $i$. La riga $i$ ora dà $t - t' = 0$. Quindi il modulo è infinito.

Per una $A$ quadrata, teniamo le colonne nulle di $H$, in modo che $H$ sia $n \times n$. Le operazioni per colonne cambiano il determinante solo per il segno, quindi $|\det A| = |\det H|$. Se ogni riga ha un pivot, $H$ è triangolare inferiore con gli $h_i$ sulla diagonale, e $|\det A| = h_1 \cdots h_n$. Altrimenti $H$ ha meno di $n$ colonne non nulle, quindi $\det A = \det H = 0$.
:::

Il pacchetto Go `examples/A4/zmodule` realizza l'algoritmo. Il codice seguente porta le colonne a forma a scala. La matrice è memorizzata per righe, e la riga $i$ del libro è la riga $i - 1$ in Go.

```go file=examples/A4/zmodule/zmodule.go region=hermite
// HermiteForm brings the columns of a to echelon form by the column
// operations of Z: swap two columns, subtract a multiple of one column from
// another, change the sign of a column. Each operation keeps the subgroup
// spanned by the columns. Row i is cleared to the right of the next pivot
// column by Euclid's algorithm on the columns.
func HermiteForm(a Matrix) Hermite {
    n := len(a)
    m := 0
    if n > 0 {
        m = len(a[0])
    }
    h := make(Matrix, n)
    for i := range a {
        h[i] = append([]int64(nil), a[i]...)
    }
    subCol := func(k, j int, q int64) { // column k -= q * column j
        for i := range h {
            h[i][k] = add(h[i][k], -mul(q, h[i][j]))
        }
    }
    swapCol := func(k, j int) {
        for i := range h {
            h[i][k], h[i][j] = h[i][j], h[i][k]
        }
    }
    var pivot []int
    k := 0
    for i := 0; i < n && k < m; i++ {
        for j := k + 1; j < m; j++ {
            for h[i][j] != 0 {
                subCol(k, j, h[i][k]/h[i][j])
                swapCol(k, j)
            }
        }
        if h[i][k] == 0 {
            continue // no pivot in row i
        }
        if h[i][k] < 0 {
            subCol(k, k, 2) // column k -= 2 * column k changes its sign
        }
        pivot = append(pivot, i)
        k++
    }
    for i := range h {
        h[i] = h[i][:k]
    }
    return Hermite{Rows: n, H: h, Pivot: pivot}
}
```

Il codice successivo riduce un vettore al suo rappresentante nella scatola, come nella dimostrazione della @prop:modh-quotient-order. Un vettore sta in $A\mathbb{Z}^k$ esattamente quando il suo rappresentante è $0$. La dimostrazione mostra che la riduzione è la stessa forma normale anche quando alcune righe non hanno pivot: la riduzione non cambia quelle righe.

```go file=examples/A4/zmodule/zmodule.go region=reduce
// Reduce returns the normal form of b modulo the span of the columns of H.
// Row by row, a pivot row is brought into the range from 0 to the pivot
// minus 1 by subtracting a multiple of its column, and the other rows are
// left alone. Two vectors have the same normal form exactly when their
// difference lies in the span.
func (h Hermite) Reduce(b []int64) []int64 {
    if len(b) != h.Rows {
        panic("zmodule: the vector has the wrong length")
    }
    r := append([]int64(nil), b...)
    for k, i := range h.Pivot {
        q := floorDiv(r[i], h.H[i][k])
        for row := i; row < h.Rows; row++ {
            r[row] = add(r[row], -mul(q, h.H[row][k]))
        }
    }
    return r
}

// Contains reports whether b lies in the span of the columns of H.
func (h Hermite) Contains(b []int64) bool {
    for _, v := range h.Reduce(b) {
        if v != 0 {
            return false
        }
    }
    return true
}
```

L'ordine è il prodotto dei pivot.

```go file=examples/A4/zmodule/zmodule.go region=order
// Order returns the number of elements of Z^n / A Z^m. The module is finite
// exactly when every row of the Hermite form has a pivot, and then its order
// is the product of the pivots. For a square matrix A this product is
// |det A|.
func Order(a Matrix) (order int64, finite bool) {
    h := HermiteForm(a)
    if len(h.Pivot) < h.Rows {
        return 0, false
    }
    order = 1
    for k, i := range h.Pivot {
        order = mul(order, h.H[i][k])
    }
    return order, true
}
```

::: example ex:modh-presentation-run (Un'esecuzione dell'algoritmo)
Prendiamo $A = \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$. Nella riga $1$, il passo 4 sottrae $2$ volte la colonna $2$ dalla colonna $1$ e le scambia. Le colonne diventano $(1, 3)$ e $(0, -6)$. Nella riga $2$ il pivot $-6$ cambia segno. Quindi $H = \begin{pmatrix} 1 & 0 \\ 3 & 6 \end{pmatrix}$, l'ordine è $1 \cdot 6 = 6 = \det A$, e i rappresentanti sono $(0, 0), (0, 1), \dots, (0, 5)$. Il modulo è ciclico, generato dalla classe di $e_2$, come l'@ex:modh-quotient ha trovato a mano. Il vettore $(5, 7)$ si riduce a $(0, 4)$. La @fig:modh-presentation mostra le tre fasi.
:::

::: figure fig:modh-presentation {fig=a4-modh-presentation width=0.9}
Da una presentazione a un modulo. A sinistra: la matrice $A$ con colonne $(2, 0)$ e $(1, 3)$, due relazioni su due generatori. Al centro: la sua forma a scala $H$ con pivot $1$ e $6$. A destra: i sei rappresentanti $(0, j)$, uno per ogni elemento di $\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/6$.
:::

I test del pacchetto verificano l'algoritmo con una ricerca in una scatola. Prendono piccole matrici casuali, e verificano che ogni vettore $Av$, con $v$ a elementi piccoli, si riduca a $0$. Per le matrici quadrate verificano che l'ordine sia $|\det A|$, e che i vettori con componenti da $0$ all'ordine meno $1$ cadano esattamente in quel numero di classi. Gli elementi della matrice possono crescere durante le operazioni per colonne. Il pacchetto usa interi a 64 bit e si ferma con un errore in caso di overflow, quindi è adatto a esempi piccoli. Il Capitolo 9 aggiunge le operazioni per righe e calcola la forma di Smith.

::: check chk:modh-presentations
1. Scrivi una matrice di presentazione di $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}$.
2. Usa la @prop:modh-quotient-order per trovare l'ordine di $\mathbb{Z}^2 / A\mathbb{Z}^2$ con $A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$.
3. Esegui l'@alg:modh-quotient-order sulla matrice $(4 \ \ 6)$, di tipo $1 \times 2$. Quale modulo presenta?
:::
