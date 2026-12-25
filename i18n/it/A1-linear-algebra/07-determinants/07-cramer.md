---
title: La regola di Cramer e l'inversa
source: content/A1-linear-algebra/07-determinants/07-cramer.md
source_hash: "d40c9307"
translator: agent
reviewed_by: ""
---

Per una matrice $2 \times 2$, nel Capitolo 3 abbiamo trovato l'inversa con una formula, @eq:inverse-two: si scambiano gli elementi diagonali, si cambia il segno degli altri due e si divide per $ad - bc$. Gli elementi $d$, $-b$, $-c$, $a$ di quella matrice sono cofattori. Lo stesso vale per ogni dimensione.

::: definition def:adjugate (Matrice aggiunta)
L'**aggiunta** di una matrice $A$ di tipo $n \times n$ è la matrice $\operatorname{adj} A$ di tipo $n \times n$ il cui elemento $(i, j)$ è il cofattore $C_{ji}$. È la trasposta della matrice dei cofattori.
:::

Attenzione all'ordine degli indici: il cofattore dell'elemento $(j, i)$ di $A$ va al posto $(i, j)$. Per $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ i cofattori sono $C_{11} = d$, $C_{12} = -c$, $C_{21} = -b$ e $C_{22} = a$, quindi
$$ \operatorname{adj} A = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix} . $$

::: proposition prop:adjugate (L'aggiunta e l'inversa)
Per ogni matrice $A$ di tipo $n \times n$,
$$ A \operatorname{adj} A = (\operatorname{adj} A) A = (\det A)\, I . $$
Quindi se $\det A \neq 0$, allora
$$ A^{-1} = \frac{1}{\det A} \operatorname{adj} A . $$ {#eq:inverse-adjugate}
:::

::: proof
L'elemento $(i, k)$ di $A \operatorname{adj} A$ è $a_{i1}C_{k1} + a_{i2}C_{k2} + \dots + a_{in}C_{kn}$. Per $k = i$ questo è lo sviluppo di $\det A$ lungo la riga $i$, per la @prop:cofactor-expansion. Per $k \neq i$, sia $A'$ la matrice $A$ con la riga $k$ sostituita dalla riga $i$. I cofattori $C_{k1}, \dots, C_{kn}$ non usano la riga $k$, quindi sono gli stessi per $A$ e per $A'$, e la somma è lo sviluppo di $\det A'$ lungo la riga $k$. Ma $A'$ ha due righe uguali, quindi la somma è 0. Ciò dimostra che $A \operatorname{adj} A = (\det A) I$. Lo stesso ragionamento con le colonne e l'@eq:cofactor-column dà $(\operatorname{adj} A) A = (\det A) I$. Se $\det A \neq 0$, si divide per $\det A$.
:::

Strada facendo, la dimostrazione mostra un fatto utile: una riga di $A$ moltiplicata per i cofattori di un'altra riga dà 0, uno [sviluppo con i cofattori sbagliati]{.idx}.

::: example ex:inverse-adjugate (Un'inversa per cofattori)
Sia $A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 1 & 0 & 1 \end{bmatrix}$. I suoi nove cofattori sono
$$ C_{11} = 1, \; C_{12} = 3, \; C_{13} = -1, \; C_{21} = -2, \; C_{22} = 1, \; C_{23} = 2, \; C_{31} = 6, \; C_{32} = -3, \; C_{33} = 1 . $$
Lo sviluppo lungo la riga 1 dà $\det A = 1 \cdot 1 + 2 \cdot 3 + 0 = 7$. Metti $C_{ji}$ al posto $(i, j)$:
$$ A^{-1} = \frac17 \begin{bmatrix} 1 & -2 & 6 \\ 3 & 1 & -3 \\ -1 & 2 & 1 \end{bmatrix} . $$
Verifica un elemento di $AA^{-1}$: la riga 2 di $A$ per la colonna 2 è $\tfrac17(0 \cdot (-2) + 1 \cdot 1 + 3 \cdot 2) = 1$.
:::

## La regola di Cramer

La formula per l'inversa fornisce una formula per la soluzione di un sistema quadrato.

::: corollary cor:cramer (Regola di Cramer)
Sia $A$ una matrice $n \times n$ con $\det A \neq 0$ e sia $\mathbf{b}$ in $\mathbb{R}^n$. Il sistema $A\mathbf{x} = \mathbf{b}$ ha esattamente una soluzione, e
$$ x_i = \frac{\det B_i}{\det A} \quad \text{per } i = 1, \dots, n , $$ {#eq:cramer}
dove $B_i$ è la matrice $A$ con la colonna $i$ sostituita da $\mathbf{b}$.
:::

::: proof
Per il @thm:det-invertible, $A$ è invertibile, quindi l'unica soluzione è $\mathbf{x} = A^{-1}\mathbf{b} = \frac{1}{\det A} (\operatorname{adj} A) \mathbf{b}$. L'elemento $i$ di $(\operatorname{adj} A)\mathbf{b}$ è $C_{1i}b_1 + C_{2i}b_2 + \dots + C_{ni}b_n$. Questo è lo sviluppo di $\det B_i$ lungo la sua colonna $i$. Infatti, $B_i$ ha gli elementi $b_1, \dots, b_n$ in quella colonna e coincide con $A$ nelle altre, quindi i suoi cofattori lungo la colonna $i$ sono quelli di $A$.
:::

::: lean cor:cramer
:::

::: example ex:cramer-two (La regola di Cramer per due incognite)
Risolvi il sistema $2x + y = 3$ e $5x + 3y = 7$. Qui $\det A = 2 \cdot 3 - 1 \cdot 5 = 1$, e
$$ x = \begin{vmatrix} 3 & 1 \\ 7 & 3 \end{vmatrix} = 2, \qquad y = \begin{vmatrix} 2 & 3 \\ 5 & 7 \end{vmatrix} = -1 . $$
Verifica: $2 \cdot 2 - 1 = 3$ e $5 \cdot 2 - 3 = 7$.
:::

La regola di Cramer mostra come la soluzione dipende dai dati: ogni $x_i$ è una frazione con numeratore e denominatore che sono polinomi negli elementi di $A$ e $\mathbf{b}$. Se tutti gli elementi sono interi e $\det A = \pm 1$, allora la soluzione ha elementi interi, e così anche $A^{-1}$ per l'@eq:inverse-adjugate.

## Perché i programmi non la usano

Come metodo, la regola di Cramer richiede $n + 1$ determinanti. Ognuno costa circa $\tfrac23 n^3$ operazioni per eliminazione, quindi la regola costa circa $\tfrac23 n^4$, mentre una sola eliminazione risolve il sistema in circa $\tfrac23 n^3$ operazioni. Con i determinanti per cofattori va molto peggio. La funzione Go è breve.

::: algorithm alg:cramer (Regola di Cramer)
1. calcola $d = \det A$ con l'@alg:det-elimination; se $d = 0$, fermati: la regola non si applica
2. per $i = 1, 2, \dots, n$
3. | sia $B_i$ la matrice $A$ con la colonna $i$ sostituita da $\mathbf{b}$
4. | poni $x_i = \det B_i / d$
5. restituisci $\mathbf{x}$
:::

```go file=examples/A1/det/cramer.go region=cramer
n := len(a)
d := Det(a)
if d == 0 {
    return nil, ErrSingular
}
x := make([]float64, n)
for i := 0; i < n; i++ {
    bi := clone(a)
    for r := 0; r < n; r++ {
        bi[r][i] = b[r] // column i of a becomes b
    }
    x[i] = Det(bi) / d
}
return x, nil
```

La @fig:cramer-cost mostra i tempi dei tre metodi su matrici casuali. Lo sviluppo per cofattori richiede 20 secondi per $n = 11$, e per $n = 15$ richiederebbe circa una settimana. La regola di Cramer con eliminazione cresce più in fretta dell'eliminazione, di una potenza di $n$, e per $n = 256$ è circa 260 volte più lenta. C'è una seconda ragione per non usarla. Con gli arrotondamenti, la soluzione che si ottiene può avere un residuo $A\mathbf{x} - \mathbf{b}$ molto più grande di quello dell'eliminazione con pivoting parziale, già per $n = 2$ [@higham2002, Capitolo 1].

::: figure fig:cramer-cost {fig=a1-cramer-cost width=0.9}
Tempo per risolvere $A\mathbf{x} = \mathbf{b}$ per una matrice casuale $n \times n$, in Go su un solo processore, su scale logaritmiche. Lo sviluppo per cofattori calcola solo $\det A$, cresce come $n!$ e richiede 20 secondi per $n = 11$. La regola di Cramer con determinanti per eliminazione cresce come $n^4$, e l'eliminazione con sostituzione all'indietro come $n^3$; le linee tratteggiate hanno queste pendenze.
:::

Il valore della regola di Cramer e dell'aggiunta sta nelle dimostrazioni e nei casi piccoli. Mostrano che $A^{-1}$ e la soluzione dipendono continuamente dagli elementi quando $\det A \neq 0$, e danno risposte esatte per sistemi $2 \times 2$ e $3 \times 3$ con lettere.

::: pitfall pit:cramer-singular
La regola di Cramer richiede $\det A \neq 0$. Se $\det A = 0$, il sistema non ha soluzioni oppure ne ha infinite, e l'@eq:cramer divide per zero. Quando anche tutti i $\det B_i$ sono 0, la regola non dice quale dei due casi si verifica; l'eliminazione sì.
:::

::: check chk:cramer
1. Trova $\operatorname{adj} A$ e $A^{-1}$ per $A = \begin{bmatrix} 4 & 3 \\ 1 & 1 \end{bmatrix}$.
2. Risolvi $x + 2y = 4$, $3x - y = 5$ con la regola di Cramer.
3. Una matrice $3 \times 3$ ha $\det A = 2$. Trova $\det(\operatorname{adj} A)$, usando $A \operatorname{adj} A = (\det A) I$ e la regola del prodotto.
:::
