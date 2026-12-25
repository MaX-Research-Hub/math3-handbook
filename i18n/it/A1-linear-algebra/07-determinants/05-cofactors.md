---
title: Cofattori
source: content/A1-linear-algebra/07-determinants/05-cofactors.md
source_hash: "53fc7d8a"
translator: agent
reviewed_by: ""
---

Raggruppa gli $n!$ termini dell'@eq:det-formula secondo il fattore preso dalla riga 1. I termini con il fattore $a_{11}$ hanno per somma $a_{11}$ per un determinante di ordine $n - 1$; lo stesso vale per i termini con $a_{12}$, e così via. Per $n = 3$, @eq:det-three si riorganizza come
$$ \det A = a_{11}(a_{22}a_{33} - a_{23}a_{32}) - a_{12}(a_{21}a_{33} - a_{23}a_{31}) + a_{13}(a_{21}a_{32} - a_{22}a_{31}) . $$
Ogni parentesi è il determinante $2 \times 2$ che resta quando si elimina la riga 1 e una colonna. Così si trasforma un determinante grande in determinanti più piccoli.

::: definition def:minor (Minore)
Sia $A$ una matrice $n \times n$ con $n \ge 2$. Il **minore** $M_{ij}$ di $A$ è il determinante della matrice $(n - 1) \times (n - 1)$ che si ottiene eliminando la riga $i$ e la colonna $j$ di $A$.
:::

::: definition def:cofactor (Cofattore)
Il **cofattore**, o complemento algebrico, dell'elemento $(i, j)$ di $A$ è $C_{ij} = (-1)^{i + j} M_{ij}$.
:::

Il segno $(-1)^{i + j}$ segue uno schema a scacchiera, con $+$ sulla diagonale:
$$ \begin{bmatrix} + & - & + & \cdots \\ - & + & - & \cdots \\ + & - & + & \cdots \\ \vdots & \vdots & \vdots & \ddots \end{bmatrix} . $$

::: proposition prop:cofactor-expansion (Sviluppo per cofattori)
Sia $A$ una matrice $n \times n$ con $n \ge 2$. Per ogni riga $i$,
$$ \det A = a_{i1}C_{i1} + a_{i2}C_{i2} + \dots + a_{in}C_{in} , $$ {#eq:cofactor-row}
e per ogni colonna $j$,
$$ \det A = a_{1j}C_{1j} + a_{2j}C_{2j} + \dots + a_{nj}C_{nj} . $$ {#eq:cofactor-column}
:::

::: proof
Si comincia dalla riga 1. La riga 1 è $a_{11}\mathbf{e}_1 + \dots + a_{1n}\mathbf{e}_n$, quindi per la regola 1, $\det A = \sum_j a_{1j} \det B_j$, dove $B_j$ è $A$ con la riga 1 sostituita da $\mathbf{e}_j$. In $B_j$, si sottraggono multipli della riga 1 dalle altre righe per annullare la colonna $j$ sotto l'1. Questo non modifica $\det B_j$ (@prop:axiom-consequences). Poi si porta la colonna $j$ in prima posizione con $j - 1$ scambi di colonne adiacenti; per la @prop:det-transpose ogni scambio cambia il segno. Il risultato è la matrice a blocchi
$$ \begin{bmatrix} 1 & \mathbf{0} \\ \mathbf{0} & M \end{bmatrix} , $$
dove $M$ è $A$ senza la riga 1 e la colonna $j$. Come funzione di $M$, il determinante di questa matrice a blocchi soddisfa le tre regole per l'ordine $n - 1$, quindi per il @thm:det-unique è $\det M = M_{1j}$. Quindi $\det B_j = (-1)^{j-1} M_{1j} = (-1)^{1+j} M_{1j} = C_{1j}$, il che dimostra l'@eq:cofactor-row per $i = 1$.

Per la riga $i$, si porta la riga $i$ in cima con $i - 1$ scambi di righe adiacenti. Le altre righe mantengono il loro ordine, quindi i minori lungo la nuova prima riga sono i minori $M_{i1}, \dots, M_{in}$ di $A$, e il segno cambia di un fattore $(-1)^{i - 1}$. Questo dà l'@eq:cofactor-row. Lo sviluppo lungo la colonna $j$ è lo sviluppo di $A^{\mathsf T}$ lungo la riga $j$, per la @prop:det-transpose.
:::

::: lean prop:cofactor-expansion
:::

La @fig:cofactor-expansion mostra lo sviluppo di un determinante $3 \times 3$ lungo la sua prima riga. Ogni elemento della riga viene moltiplicato per il determinante degli elementi che non sono nella sua riga o colonna.

::: figure fig:cofactor-expansion {fig=a1-cofactor-expansion width=1.0}
Sviluppo lungo la riga 1 di $A = \begin{bmatrix} 2 & 1 & 3 \\ 0 & 4 & 1 \\ 5 & 2 & 0 \end{bmatrix}$. In ogni pannello la riga e la colonna eliminate sono evidenziate, e i quattro elementi rimasti formano il minore. I segni sono $+$, $-$, $+$, e $\det A = 2 \cdot (-2) - 1 \cdot (-5) + 3 \cdot (-20) = -59$.
:::

## Scegli una riga con zeri

Lo sviluppo funziona lungo qualsiasi riga o colonna, quindi scegli quella con più zeri: ogni elemento nullo elimina un intero minore. Per una matrice triangolare, lo sviluppo lungo la prima colonna dà $a_{11}$ per un determinante triangolare più piccolo, e si ritrova la @prop:triangular-det.

::: example ex:cofactor-four (Un determinante $4 \times 4$)
Sia $A = \begin{bmatrix} 1 & 0 & 2 & 0 \\ 3 & 1 & 0 & 1 \\ 0 & 2 & 1 & 0 \\ 1 & 0 & 0 & 2 \end{bmatrix}$. La riga 1 ha due zeri, quindi
$$ \det A = 1 \cdot C_{11} + 2 \cdot C_{13} = \begin{vmatrix} 1 & 0 & 1 \\ 2 & 1 & 0 \\ 0 & 0 & 2 \end{vmatrix} + 2 \begin{vmatrix} 3 & 1 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 2 \end{vmatrix} . $$
Il primo minore ha la riga $(0, 0, 2)$, e lo sviluppo lungo quella riga dà $2 \cdot (1 \cdot 1 - 0 \cdot 2) = 2$. Il secondo ha la riga $(0, 2, 0)$, e lo sviluppo lungo quella riga dà $2 \cdot (3 \cdot 2 - 1 \cdot 1) = 10$. Entrambi i segni $(-1)^{3+3}$ e $(-1)^{2+2}$ sono $+$. Quindi $\det A = 2 + 2 \cdot 10 = 22$.
:::

L'eliminazione e lo sviluppo si combinano bene. Annulla una colonna con operazioni per righe, che non cambiano il determinante, e poi sviluppa lungo quella colonna, dove resta un solo elemento non nullo.

## Un metodo ricorsivo

Lo sviluppo lungo la prima riga, applicato di nuovo a ogni minore, è un metodo completo. Si scrive in poche righe. Il caso base è la matrice di ordine 0, il cui determinante è il prodotto vuoto 1, così che una matrice $[a]$ di tipo $1 \times 1$ dà $a \cdot 1 = a$.

::: algorithm alg:det-cofactor (Determinante per cofattori)
1. se $n = 0$, restituisci $1$
2. Poni $d = 0$
3. per $j = 1, 2, \dots, n$
4. | sia $M$ la matrice $A$ senza la riga 1 e la colonna $j$
5. | poni $d = d + (-1)^{1 + j} a_{1j} \cdot \det M$, con $\det M$ calcolato con questo metodo
6. restituisci $d$
:::

La funzione Go salta gli elementi nulli della riga, l'unico risparmio facile che il metodo consente.

```go file=examples/A1/det/cofactor.go region=recursive
n := len(a)
if n == 0 {
    return 1 // the empty product
}
d, sign := 0.0, 1.0
for j := 0; j < n; j++ {
    if a[0][j] != 0 {
        d += sign * a[0][j] * Cofactor(minor(a, j)) // a_1j times C_1j
    }
    sign = -sign // the signs alternate along the row
}
return d
```

Il costo è il problema. Sia $T(n)$ il numero di moltiplicazioni per una matrice piena di dimensione $n$. Il metodo effettua $n$ chiamate di dimensione $n - 1$ e altre $n$ moltiplicazioni, quindi $T(n) = nT(n - 1) + n$. Con $T(0) = 0$, dividendo per $n!$: $T(n)/n! = T(n-1)/(n-1)! + 1/(n-1)!$, da cui $T(n)/n! = 1 + \tfrac1{1!} + \dots + \tfrac1{(n-1)!}$, che tende a $e \approx 2.72$. Il costo cresce come $n!$. Per $n = 20$ sono circa $6.6 \cdot 10^{18}$ moltiplicazioni, secoli di lavoro per un portatile, contro circa 5000 operazioni con l'eliminazione. I test in `examples/A1/det` misurano il tempo del metodo e verificano che ogni passo da $n$ a $n + 1$ moltiplichi il tempo per circa $n + 1$. La @sec:cramer mostra i tempi misurati.

::: pitfall pit:cofactor-sign
Il minore $M_{ij}$ non contiene il segno a scacchiera, il cofattore $C_{ij}$ sì. Dimenticare lo schema a scacchiera dei segni è l'errore più comune negli sviluppi per cofattori. Lungo la riga 2 i segni iniziano con $-$.
:::

::: check chk:cofactors
1. Trova il minore $M_{23}$ e il cofattore $C_{23}$ di $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$.
2. Calcola $\det \begin{bmatrix} 5 & 0 & 0 \\ 1 & 2 & 3 \\ 4 & 0 & 1 \end{bmatrix}$ con lo sviluppo lungo una riga o colonna conveniente.
3. Dimostra che lo sviluppo lungo la prima riga di una matrice $2 \times 2$ dà $ad - bc$.
:::
