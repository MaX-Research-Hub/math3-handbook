---
title: Trasposta e matrici simmetriche
source: content/A1-linear-algebra/03-matrices/05-transpose.md
source_hash: "125f5bf6"
translator: agent
reviewed_by: ""
---

Le righe e le colonne di una matrice svolgono due ruoli diversi in un prodotto. La trasposta le scambia.

::: definition def:transpose (Trasposta)
La **trasposta** di una matrice $A$ di tipo $m \times n$ è la matrice $A^{\mathsf T}$ di tipo $n \times m$ con elementi
$$ (A^{\mathsf T})_{ij} = a_{ji} . $$
La riga $i$ di $A^{\mathsf T}$ è la colonna $i$ di $A$.
:::

Ad esempio,
$$ \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}^{\mathsf T} = \begin{bmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{bmatrix}. $$
La trasposta di un vettore colonna $\mathbf{x}$ in $\mathbb{R}^n$ è una matrice $1 \times n$, cioè una riga. Con questa notazione il [[dot-product|prodotto scalare]] è un prodotto tra matrici: $\mathbf{x}^{\mathsf T}\mathbf{y} = x_1y_1 + \dots + x_ny_n = \mathbf{x} \cdot \mathbf{y}$, dove leggiamo la matrice $1 \times 1$ come un numero.

::: proposition prop:transpose-rules (Regole della trasposta)
Quando le dimensioni sono tali che ogni membro è definito, $(A^{\mathsf T})^{\mathsf T} = A$, $(A + B)^{\mathsf T} = A^{\mathsf T} + B^{\mathsf T}$, $(cA)^{\mathsf T} = cA^{\mathsf T}$ e $I^{\mathsf T} = I$.
:::

Ogni regola vale elemento per elemento. La regola per il prodotto inverte l'ordine, come avviene per l'inversa.

::: proposition prop:transpose-product (Trasposta di un prodotto)
Se $A$ è $m \times n$ e $B$ è $n \times p$, allora $(AB)^{\mathsf T} = B^{\mathsf T} A^{\mathsf T}$. Se $A$ è invertibile, lo è anche $A^{\mathsf T}$, e $(A^{\mathsf T})^{-1} = (A^{-1})^{\mathsf T}$.
:::

::: proof
L'elemento $(i, j)$ di $(AB)^{\mathsf T}$ è l'elemento $(j, i)$ di $AB$, cioè $\sum_k a_{jk}b_{ki}$. L'elemento $(i, j)$ di $B^{\mathsf T}A^{\mathsf T}$ è $\sum_k (B^{\mathsf T})_{ik}(A^{\mathsf T})_{kj} = \sum_k b_{ki}a_{jk}$, la stessa somma. Per la seconda affermazione, trasponiamo $AA^{-1} = I$ per ottenere $(A^{-1})^{\mathsf T}A^{\mathsf T} = I^{\mathsf T} = I$, e usiamo il @thm:one-sided-inverse.
:::

::: lean prop:transpose-product
:::

La prima regola permette di spostare una matrice da un fattore all'altro del prodotto scalare. Per $\mathbf{x}$ in $\mathbb{R}^n$ e $\mathbf{y}$ in $\mathbb{R}^m$,
$$ (A\mathbf{x}) \cdot \mathbf{y} = (A\mathbf{x})^{\mathsf T}\mathbf{y} = \mathbf{x}^{\mathsf T}A^{\mathsf T}\mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y}) . $$ {#eq:transpose-dot}
È per questa identità che la trasposta è importante. Ritorna nel Capitolo 10 per le proiezioni e nel Capitolo 11 per i minimi quadrati.

## Matrici simmetriche e antisimmetriche

::: definition def:symmetric-matrix (Matrice simmetrica)
Una matrice quadrata $A$ è **simmetrica** quando $A^{\mathsf T} = A$, cioè $a_{ij} = a_{ji}$ per ogni $i$ e $j$. È [antisimmetrica]{.idx} quando $A^{\mathsf T} = -A$.
:::

Una matrice simmetrica è uguale alla sua immagine riflessa rispetto alla diagonale:
$$ \begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix} \text{ è simmetrica}, \qquad \begin{bmatrix} 0 & 3 \\ -3 & 0 \end{bmatrix} \text{ è antisimmetrica}. $$
La diagonale di una matrice antisimmetrica è nulla, poiché $a_{ii} = -a_{ii}$. Ogni matrice quadrata è la somma di una matrice simmetrica e di una matrice antisimmetrica:
$$ A = \tfrac12 (A + A^{\mathsf T}) + \tfrac12 (A - A^{\mathsf T}) , $$
e l'@exr:symmetric-split ti chiede di dimostrare che queste due parti sono uniche.

Le matrici simmetriche compaiono in molte situazioni: per esempio la tabella delle distanze tra città, la matrice di adiacenza di una rete stradale nella @sec:walks e le derivate seconde di una funzione di più variabili. Il Capitolo 12 mostra che una matrice simmetrica possiede un insieme completo di direzioni perpendicolari lungo le quali si limita a dilatare.

## La matrice A trasposta A

Per ogni matrice $A$ di tipo $m \times n$, la matrice $A^{\mathsf T}A$ di tipo $n \times n$ è simmetrica, perché $(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}(A^{\mathsf T})^{\mathsf T} = A^{\mathsf T}A$ per la @prop:transpose-product. Il suo elemento $(i, j)$ è $\mathbf{a}_i \cdot \mathbf{a}_j$, il prodotto scalare delle colonne $i$ e $j$ di $A$. La sua diagonale contiene i quadrati delle lunghezze $\|\mathbf{a}_i\|^2$. Per l'@eq:transpose-dot,
$$ \mathbf{x} \cdot (A^{\mathsf T}A\mathbf{x}) = (A\mathbf{x}) \cdot (A\mathbf{x}) = \|A\mathbf{x}\|^2 \ge 0 . $$
Questo numero è zero solo quando $A\mathbf{x} = \mathbf{0}$. Quindi i sistemi omogenei di $A^{\mathsf T}A$ e di $A$ hanno le stesse soluzioni: $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ dà $\|A\mathbf{x}\|^2 = 0$, quindi $A\mathbf{x} = \mathbf{0}$.

::: example ex:gram (La matrice dei prodotti scalari)
Sia $A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{bmatrix}$, con colonne $\mathbf{a}_1 = (1, 1, 0)$ e $\mathbf{a}_2 = (0, 1, 1)$. Allora
$$ A^{\mathsf T}A = \begin{bmatrix} \mathbf{a}_1 \cdot \mathbf{a}_1 & \mathbf{a}_1 \cdot \mathbf{a}_2 \\ \mathbf{a}_2 \cdot \mathbf{a}_1 & \mathbf{a}_2 \cdot \mathbf{a}_2 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad AA^{\mathsf T} = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 1 \end{bmatrix}. $$
Entrambe sono simmetriche e hanno dimensioni diverse. L'angolo tra le colonne ha $\cos\theta = 1/(\sqrt2\sqrt2) = \tfrac12$, quindi $\theta = 60^\circ$.
:::

::: pitfall pit:transpose-order
$(AB)^{\mathsf T}$ è $B^{\mathsf T}A^{\mathsf T}$, non $A^{\mathsf T}B^{\mathsf T}$. Se $A$ è $2 \times 3$ e $B$ è $3 \times 4$, il prodotto $A^{\mathsf T}B^{\mathsf T}$ non è nemmeno definito.
:::

::: pitfall pit:symmetric-product
Il prodotto di due matrici simmetriche in generale non è simmetrico. $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T} = BA$, e questo coincide con $AB$ solo quando $A$ e $B$ commutano.
:::

::: check chk:transpose
1. Scrivi la trasposta di $\begin{bmatrix} 1 & 0 & 2 \\ 3 & -1 & 4 \end{bmatrix}$.
2. Dimostra che $A + A^{\mathsf T}$ è simmetrica per ogni matrice quadrata $A$.
3. Per $\mathbf{u} = (1, 2)$, calcola la matrice $\mathbf{u}\mathbf{u}^{\mathsf T}$ di tipo $2 \times 2$ e il numero $\mathbf{u}^{\mathsf T}\mathbf{u}$.
:::
