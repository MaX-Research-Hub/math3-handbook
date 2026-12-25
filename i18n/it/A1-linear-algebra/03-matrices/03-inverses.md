---
title: Inverse
source: content/A1-linear-algebra/03-matrices/03-inverses.md
source_hash: "45134f73"
translator: agent
reviewed_by: ""
---

La rotazione di $90^\circ$ compie un quarto di giro nel piano. La rotazione di $-90^\circ$ lo annulla, quindi il prodotto delle due matrici è $I$. Una matrice che si può annullare in questo modo è invertibile, e la matrice che la annulla è la sua inversa.

::: definition def:inverse-matrix (Matrice inversa)
Sia $A$ una matrice $n \times n$. Una matrice $B$ di tipo $n \times n$ è un'**inversa** di $A$ quando
$$ AB = I \quad \text{e} \quad BA = I . $$
Se $A$ ha un'inversa, $A$ è [invertibile]{.idx}, e scriviamo l'inversa come $A^{-1}$. Una matrice quadrata senza inversa è [singolare]{.idx}.
:::

Una matrice ha al massimo un'inversa. Se $B$ e $C$ sono entrambe inverse di $A$, allora
$$ B = BI = B(AC) = (BA)C = IC = C , $$
per la @prop:product-rules. Quindi il simbolo $A^{-1}$ è ben definito. La @fig:inverse-undo mostra una matrice e la sua inversa, una dopo l'altra.

::: figure fig:inverse-undo {fig=a1-inverse-undo width=1.0}
Una matrice e la sua inversa sulla griglia. (a) La griglia e una casa prima dell'applicazione. (b) Dopo $A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$. (c) Dopo $A^{-1} = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$, che riporta ogni punto al suo posto.
:::

## Matrici due per due

Per una matrice $2 \times 2$ esiste una formula. Sia
$$ A = \begin{bmatrix} a & b \\ c & d \end{bmatrix} \quad \text{e} \quad C = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}. $$
Moltiplica: $AC = CA = (ad - bc) I$. Quindi se $ad - bc \neq 0$, l'inversa è $C$ divisa per $ad - bc$:
$$ A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}. $$ {#eq:inverse-two}
Il numero $ad - bc$ è il [[determinant>|determinante]] di $A$, oggetto del Capitolo 7. Se $ad - bc = 0$, allora $AC = 0$, e $A$ non ha inversa. Un'inversa $B$ darebbe $C = (BA)C = B(AC) = 0$, quindi $a = b = c = d = 0$, e la matrice nulla non ha inversa.

::: example ex:inverse-two (Un'inversa due per due)
Per $A = \begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix}$, $ad - bc = 6 - 5 = 1$, quindi $A^{-1} = \begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$. Verifica un prodotto: la prima riga di $AA^{-1}$ è $(2 \cdot 3 + 1 \cdot (-5), \; 2 \cdot (-1) + 1 \cdot 2) = (1, 0)$.
:::

La matrice $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ ha $ad - bc = 4 - 4 = 0$. La sua seconda colonna è il doppio della prima, quindi manda ogni vettore in un multiplo di $(1, 2)$. Appiattisce il piano su una retta, e nessuna matrice può riportare il piano da una retta. La @fig:singular-collapse mostra questo collasso.

::: figure fig:singular-collapse {fig=a1-singular-collapse width=0.95}
Una matrice singolare. (a) La griglia e tre punti segnati. (b) La matrice $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ manda tutto il piano sulla retta per $(1, 2)$. I tre punti segnati stanno su una retta $x + 2y = 2$, e tutti e tre vanno nello stesso punto $(2, 4)$.
:::

## Inverse e sistemi

Se $A$ è invertibile, il sistema $A\mathbf{x} = \mathbf{b}$ ha esattamente una soluzione per ogni $\mathbf{b}$, cioè $\mathbf{x} = A^{-1}\mathbf{b}$. È una soluzione, perché $A(A^{-1}\mathbf{b}) = I\mathbf{b} = \mathbf{b}$. È l'unica, perché $A\mathbf{x} = \mathbf{b}$ dà $\mathbf{x} = A^{-1}A\mathbf{x} = A^{-1}\mathbf{b}$. In particolare $A\mathbf{x} = \mathbf{0}$ ha solo la soluzione $\mathbf{x} = \mathbf{0}$.

Il teorema seguente dice che per una matrice quadrata basta metà della definizione. Non è una semplice regola di calcolo sui prodotti. Usa il conteggio del @cor:more-unknowns, e non vale per matrici non quadrate: la matrice $A = \begin{bmatrix} 1 & 0 \end{bmatrix}$ di tipo $1 \times 2$ e la matrice $B = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$ di tipo $2 \times 1$ hanno $AB = I_1$, ma $BA \neq I_2$.

::: theorem thm:one-sided-inverse (Un'inversa da un solo lato è un'inversa)
Siano $A$ e $B$ matrici $n \times n$ con $AB = I$. Allora $BA = I$, quindi $A$ e $B$ sono invertibili e $B = A^{-1}$.
:::

::: proof
Per prima cosa, $B\mathbf{x} = \mathbf{0}$ ha solo la soluzione $\mathbf{x} = \mathbf{0}$, poiché $B\mathbf{x} = \mathbf{0}$ dà $\mathbf{x} = I\mathbf{x} = AB\mathbf{x} = \mathbf{0}$. Quindi il sistema omogeneo $B\mathbf{x} = \mathbf{0}$ non ha variabili libere, e ciascuna delle $n$ colonne di $B$ ha un pivot. Una matrice quadrata con $n$ pivot ha forma a scala ridotta $I$, per la @def:reduced-echelon-form. Quindi per ogni $\mathbf{b}$, il sistema $B\mathbf{x} = \mathbf{b}$ si riduce a $I\mathbf{x} = \mathbf{c}$ e ha una soluzione, per il @cor:consistency. Sia $\mathbf{c}_j$ la soluzione di $B\mathbf{x} = \mathbf{e}_j$, e sia $C$ la matrice con colonne $\mathbf{c}_1, \dots, \mathbf{c}_n$. Allora $BC = I$. Ora
$$ A = AI = A(BC) = (AB)C = IC = C , $$
quindi $BA = BC = I$.
:::

::: lean thm:one-sided-inverse
:::

::: proposition prop:inverse-product (Inversa di un prodotto)
Se $A$ e $B$ sono matrici $n \times n$ invertibili, allora $AB$ è invertibile e
$$ (AB)^{-1} = B^{-1} A^{-1} . $$
:::

::: proof
Per la @prop:product-rules, $(AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = AIA^{-1} = AA^{-1} = I$. Per il @thm:one-sided-inverse questo singolo prodotto basta.
:::

L'ordine si inverte, come per calze e scarpe: metti prima le calze e poi le scarpe, ma togli per prime le scarpe. Per annullare «prima $B$ e poi $A$», annulla prima $A$ e poi $B$.

## Inversione con Gauss-Jordan

La dimostrazione del @thm:one-sided-inverse è anche un metodo. Per trovare $A^{-1}$, risolvi gli $n$ sistemi $A\mathbf{x} = \mathbf{e}_j$. Tutti hanno la stessa matrice $A$, quindi li riduciamo insieme: scrivi la matrice $[\,A \mid I\,]$ di tipo $n \times 2n$ e riducila per righe. Se la metà sinistra diventa $I$, la metà destra è $A^{-1}$. Se la metà sinistra ha meno di $n$ pivot, $A$ è singolare.

::: algorithm alg:inverse (Inversione con Gauss-Jordan)
1. forma la matrice $[\,A \mid I\,]$ di tipo $n \times 2n$
2. riducila per righe con l'@alg:gauss-jordan
3. se la metà sinistra è $I$
4. | restituisci la metà destra, che è $A^{-1}$
5. altrimenti segnala che $A$ è singolare
:::

::: example ex:gauss-jordan-inverse (Un'inversa tre per tre)
Sia $A = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$. Sottrai la riga 1 dalla riga 2, poi la riga 2 dalla riga 3:
$$ \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 1 & 2 & 1 & 0 & 1 & 0 \\ 0 & 1 & 2 & 0 & 0 & 1 \end{array}\right] \to \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & -1 & 1 & 0 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right]. $$
Ora elimina sopra i pivot: sottrai la riga 3 dalla riga 2, poi la riga 2 dalla riga 1:
$$ \to \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 0 & -2 & 2 & -1 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right] \to \left[\begin{array}{rrr|rrr} 1 & 0 & 0 & 3 & -2 & 1 \\ 0 & 1 & 0 & -2 & 2 & -1 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right]. $$
Quindi $A^{-1} = \begin{bmatrix} 3 & -2 & 1 \\ -2 & 2 & -1 \\ 1 & -1 & 1 \end{bmatrix}$. Verifica: la riga 1 di $A$ per la colonna 1 di $A^{-1}$ è $3 - 2 + 0 = 1$, e la riga 2 di $A$ per la colonna 1 è $3 - 4 + 1 = 0$.
:::

Il listing Go usa la funzione `RREF` della @sec:row-reduction sulla matrice $[\,A \mid I\,]$.

```go file=examples/A1/rref/inverse.go region=gaussjordan
n := len(a)
aug := make(Matrix, n) // the n by 2n matrix [a | I]
for i := range a {
    aug[i] = make([]float64, 2*n)
    copy(aug[i], a[i])
    aug[i][n+i] = 1
}
r, pivots := RREF(aug, tol)
if len(pivots) < n || pivots[n-1] != n-1 {
    return nil, ErrSingular // a pivot is missing on the left
}
inv := make(Matrix, n)
for i := range r {
    inv[i] = r[i][n:] // the left half is I, the right half is the inverse
}
return inv, nil
```

Il costo è quello della riduzione per righe su $n$ righe e $2n$ colonne, circa $2n^3$ operazioni, tre volte il costo di un'eliminazione. Per risolvere un sistema $A\mathbf{x} = \mathbf{b}$, non calcolare $A^{-1}$ e poi $A^{-1}\mathbf{b}$: l'eliminazione su $[\,A \mid \mathbf{b}\,]$ è più economica e perde meno cifre. La @sec:lu mostra come risolvere molti sistemi con una sola eliminazione.

::: pitfall pit:inverse-sum
L'inversa di una somma non è la somma delle inverse. Per esempio $I$ e $-I$ sono invertibili, ma $I + (-I) = 0$ non lo è. Anche quando $A + B$ è invertibile, $(A + B)^{-1}$ in generale non è $A^{-1} + B^{-1}$: per $A = B = I$, il primo membro è $\tfrac12 I$ e il secondo è $2I$.
:::

::: pitfall pit:inverse-order
$(AB)^{-1}$ è $B^{-1}A^{-1}$, non $A^{-1}B^{-1}$. Le due matrici coincidono solo quando $A^{-1}$ e $B^{-1}$ commutano.
:::

::: check chk:inverses
1. Trova l'inversa di $\begin{bmatrix} 4 & 7 \\ 1 & 2 \end{bmatrix}$ con l'@eq:inverse-two, e verificala.
2. Per quali numeri $t$ la matrice $\begin{bmatrix} 1 & t \\ t & 4 \end{bmatrix}$ è singolare?
3. Se $A^2 = I$, quanto vale $A^{-1}$? Dai una matrice diversa da $\pm I$ con $A^2 = I$.
:::
