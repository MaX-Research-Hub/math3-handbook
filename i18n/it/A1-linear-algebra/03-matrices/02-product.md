---
title: Il prodotto
source: content/A1-linear-algebra/03-matrices/02-product.md
source_hash: "768fd2bc"
translator: agent
reviewed_by: ""
---

Esegui un'applicazione del piano e poi un'altra. Il risultato è di nuovo un'applicazione che conserva somme e multipli, quindi per l'@rem:every-linear-map ha una matrice. Questa sezione trova quella matrice. La chiamiamo prodotto delle due matrici, e tutta la regola del prodotto segue da questa sola idea.

## Il prodotto come composizione

Sia $B$ una matrice $n \times p$ e $A$ una matrice $m \times n$. L'applicazione di $B$ porta $\mathbb{R}^p$ in $\mathbb{R}^n$, e l'applicazione di $A$ porta $\mathbb{R}^n$ in $\mathbb{R}^m$. Possiamo quindi applicare prima $B$ e poi $A$: $\mathbf{x} \mapsto A(B\mathbf{x})$. Per l'@eq:columns-images, la colonna $j$ della matrice di questa applicazione è l'immagine di $\mathbf{e}_j$, cioè $A(B\mathbf{e}_j) = A\mathbf{b}_j$.

::: definition def:matrix-product (Prodotto tra matrici)
Sia $A$ una matrice $m \times n$ e $B$ una matrice $n \times p$ con colonne $\mathbf{b}_1, \dots, \mathbf{b}_p$. Il **prodotto tra matrici** $AB$ è la matrice $m \times p$ con colonne $A\mathbf{b}_1, \dots, A\mathbf{b}_p$:
$$ AB = \begin{bmatrix} A\mathbf{b}_1 & A\mathbf{b}_2 & \cdots & A\mathbf{b}_p \end{bmatrix}. $$
Il prodotto è definito solo quando il numero di colonne di $A$ è uguale al numero di righe di $B$.
:::

::: theorem thm:product-composition (Il prodotto è la composizione)
Sia $A$ una matrice $m \times n$ e $B$ una matrice $n \times p$. Per ogni $\mathbf{x}$ in $\mathbb{R}^p$,
$$ (AB)\mathbf{x} = A(B\mathbf{x}). $$
Quindi l'applicazione di $AB$ è l'applicazione di $B$ seguita dalla applicazione di $A$.
:::

::: proof
Scriviamo $\mathbf{x} = x_1\mathbf{e}_1 + \dots + x_p\mathbf{e}_p$. Allora $B\mathbf{x} = x_1\mathbf{b}_1 + \dots + x_p\mathbf{b}_p$. L'applicazione di $A$ conserva somme e multipli per la @prop:mulvec-linear, quindi
$$ A(B\mathbf{x}) = x_1 A\mathbf{b}_1 + \dots + x_p A\mathbf{b}_p . $$
Il secondo membro è la combinazione delle colonne di $AB$ con pesi $x_1, \dots, x_p$, cioè $(AB)\mathbf{x}$.
:::

::: lean thm:product-composition
:::

Il prodotto $AB$ si legge da destra a sinistra: $B$ agisce per prima. È lo stesso ordine di $f(g(x))$, dove agisce prima $g$.

## Quattro modi per calcolare un prodotto

La definizione dà il prodotto colonna per colonna. Gli altri tre modi nascono dagli stessi numeri in un ordine diverso, e ognuno è utile. Sia $A$ una matrice $m \times n$ e $B$ una matrice $n \times p$.

1. *Elementi.* L'elemento nella riga $i$ e nella colonna $j$ di $AB$ è la riga $i$ di $A$ per la colonna $j$ di $B$:
$$ (AB)_{ij} = a_{i1}b_{1j} + a_{i2}b_{2j} + \dots + a_{in}b_{nj} = \sum_{k=1}^{n} a_{ik} b_{kj} . $$ {#eq:product-entry}
Questo è il prodotto scalare della riga $i$ di $A$ con la colonna $j$ di $B$.
2. *Colonne.* La colonna $j$ di $AB$ è $A\mathbf{b}_j$, una combinazione delle colonne di $A$ con gli elementi di $\mathbf{b}_j$ come pesi. Questa è la definizione.
3. *Righe.* La riga $i$ di $AB$ è la riga $i$ di $A$ per $B$, una combinazione delle righe di $B$ con gli elementi della riga $i$ di $A$ come pesi.
4. *Somme di colonne per righe.* $AB$ è la somma, su $k$, della colonna $k$ di $A$ per la riga $k$ di $B$. Ogni termine è una matrice $m \times p$ con elementi $a_{ik}b_{kj}$, detto [prodotto esterno]{.idx}.

Tutti e quattro danno la stessa somma $\sum_k a_{ik}b_{kj}$ in posizione $(i, j)$, quindi coincidono. Per la formula degli elementi, la colonna $A\mathbf{b}_j$ ha elemento $i$ uguale a $a_{i1}b_{1j} + \dots + a_{in}b_{nj}$, che è l'@eq:product-entry.

::: example ex:product-four-ways (Un prodotto, quattro modi)
Sia
$$ A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}, \qquad B = \begin{bmatrix} 2 & 0 \\ 1 & 3 \end{bmatrix}. $$
Per elementi, $(AB)_{11} = 1 \cdot 2 + 2 \cdot 1 = 4$, $(AB)_{12} = 1 \cdot 0 + 2 \cdot 3 = 6$, $(AB)_{21} = 3 \cdot 2 + 4 \cdot 1 = 10$ e $(AB)_{22} = 3 \cdot 0 + 4 \cdot 3 = 12$. Per colonne, la prima colonna è $2(1, 3) + 1(2, 4) = (4, 10)$. Per righe, la prima riga è $1 \cdot (2, 0) + 2 \cdot (1, 3) = (4, 6)$. Per prodotti esterni,
$$ AB = \begin{bmatrix} 1 \\ 3 \end{bmatrix} \begin{bmatrix} 2 & 0 \end{bmatrix} + \begin{bmatrix} 2 \\ 4 \end{bmatrix} \begin{bmatrix} 1 & 3 \end{bmatrix} = \begin{bmatrix} 2 & 0 \\ 6 & 0 \end{bmatrix} + \begin{bmatrix} 2 & 6 \\ 4 & 12 \end{bmatrix} = \begin{bmatrix} 4 & 6 \\ 10 & 12 \end{bmatrix}. $$
:::

La @fig:product-four-ways colora i numeri che ciascuno dei quattro modi utilizza.

::: figure fig:product-four-ways {fig=a1-product-four-ways width=1.0}
Le quattro viste del prodotto dell'@ex:product-four-ways. Le celle colorate di $A$ e $B$ sono i numeri che formano le celle colorate di $AB$. (a) Un elemento è una riga per una colonna. (b) Una colonna è $A$ per una colonna di $B$. (c) Una riga è una riga di $A$ per $B$. (d) Il prodotto è la somma di due prodotti esterni.
:::

## L'ordine conta

Nello stesso esempio,
$$ BA = \begin{bmatrix} 2 & 0 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 2 & 4 \\ 10 & 14 \end{bmatrix} \neq AB . $$
Quindi il prodotto tra matrici non è commutativo. Un disegno spiega perché. Una rotazione seguita da uno scorrimento non porta una casa dove la porta lo scorrimento seguito dalla rotazione.

::: example ex:composition-order (Rotazione e scorrimento)
Sia $S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ lo scorrimento e $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ la rotazione di $90^\circ$. Prima la rotazione e poi lo scorrimento danno
$$ SR = \begin{bmatrix} 1 & -1 \\ 1 & 0 \end{bmatrix}, \qquad \text{e} \qquad RS = \begin{bmatrix} 0 & -1 \\ 1 & 1 \end{bmatrix} $$
dà prima lo scorrimento e poi la rotazione. Segui $\mathbf{e}_1$: la rotazione lo porta in $\mathbf{e}_2$ e lo scorrimento sposta $\mathbf{e}_2$ in $(1, 1)$. Nell'altro ordine, lo scorrimento lascia fisso $\mathbf{e}_1$ e la rotazione lo porta in $(0, 1)$.
:::

La @fig:composition disegna entrambi gli ordini sulla figura di una casa.

::: figure fig:composition {fig=a1-composition width=1.0}
Due ordini delle stesse due applicazioni su una casa. Riga superiore: (a) la casa, (b) dopo la rotazione $R$, (c) dopo lo scorrimento $S$, che dà $SR$. Riga inferiore: (d) la casa, (e) dopo $S$, (f) dopo $R$, che dà $RS$. Le immagini finali sono diverse, quindi $SR \neq RS$.
:::

Alcune coppie commutano. Ogni matrice commuta con sé stessa, con la matrice nulla e con la matrice identità definita più avanti. Due rotazioni del piano commutano, perché in entrambi gli ordini si ruota della somma degli angoli. L'@exr:commuting chiede quali matrici commutano con una data.

## La matrice identità e le regole del prodotto

::: definition def:identity-matrix (Matrice identità)
La matrice **identità** $n \times n$, $I$ oppure $I_n$, ha elementi uguali a 1 sulla diagonale e 0 altrove. Le sue colonne sono $\mathbf{e}_1, \dots, \mathbf{e}_n$, quindi $I\mathbf{x} = \mathbf{x}$ per ogni $\mathbf{x}$ in $\mathbb{R}^n$.
:::

::: proposition prop:product-rules (Regole del prodotto)
Siano $A$, $B$ e $C$ matrici e $c$ un numero. Quando le dimensioni sono tali che ogni membro è definito,

1. $(AB)C = A(BC)$;
2. $A(B + C) = AB + AC$ e $(A + B)C = AC + BC$;
3. $c(AB) = (cA)B = A(cB)$;
4. $I_m A = A = A I_n$ per una matrice $A$ di dimensione $m \times n$.
:::

::: proof
Per la regola 1, entrambi i membri sono matrici la cui applicazione è $\mathbf{x} \mapsto A(B(C\mathbf{x}))$, per il @thm:product-composition applicato due volte. Una matrice è determinata dalla sua applicazione, perché le sue colonne sono le immagini di $\mathbf{e}_1, \dots, \mathbf{e}_n$. Quindi i due membri sono uguali. Le regole 2 e 3 seguono dall'@eq:product-entry, poiché $\sum_k a_{ik}(b_{kj} + c_{kj}) = \sum_k a_{ik}b_{kj} + \sum_k a_{ik}c_{kj}$, e vale lo stesso per le altre regole. Per la regola 4, la colonna $j$ di $IA$ è $I\mathbf{a}_j = \mathbf{a}_j$, e la colonna $j$ di $AI$ è $A\mathbf{e}_j = \mathbf{a}_j$.
:::

La regola 1 ci permette di scrivere $ABC$ senza parentesi, e ci permette di definire le potenze di una matrice quadrata: $A^2 = AA$, $A^3 = AAA$ e $A^0 = I$. La rotazione $R$ di $90^\circ$ soddisfa $R^2 = -I$, una rotazione di mezzo giro, e $R^4 = I$, un giro completo.

::: pitfall pit:cancel
Da $AB = AC$ non si può concludere che $B = C$, e da $AB = 0$ non si può concludere che $A = 0$ oppure $B = 0$. Per esempio $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ha $A^2 = 0$, ma $A \neq 0$. L'applicazione di $A$ manda $\mathbf{e}_2$ in $\mathbf{e}_1$ e $\mathbf{e}_1$ in $\mathbf{0}$, quindi due passi mandano tutto in $\mathbf{0}$. La semplificazione è ammessa solo quando $A$ ha un'inversa, argomento della @sec:inverses.
:::

::: pitfall pit:entrywise
Il prodotto non è il prodotto elemento per elemento. La matrice con elementi $a_{ij}b_{ij}$ ha un nome a parte, il prodotto di Hadamard, e non è la matrice di una composizione.
:::

## Calcolo del prodotto

La formula degli elementi, @eq:product-entry, è il classico ciclo dei libri di testo, con tre indici $i$, $j$, $k$. Ciascuno dei $mp$ elementi richiede $n$ moltiplicazioni e $n - 1$ addizioni, quindi il prodotto costa circa $2mnp$ operazioni, e $2n^3$ per due matrici $n \times n$.

::: algorithm alg:matrix-product (Prodotto tra matrici)
1. Poni $C$ uguale alla matrice nulla $m \times p$
2. per $i = 1, 2, \dots, m$
3. | per $k = 1, 2, \dots, n$
4. | | aggiungi $a_{ik}$ volte la riga $k$ di $B$ alla riga $i$ di $C$
5. restituisci $C$
:::

L'algoritmo mette in mezzo il ciclo su $k$. Il ciclo interno scorre quindi lungo una riga di $B$ e una riga di $C$, che in memoria sono contigue. Questa è la vista per righe del prodotto e, su un computer, è più veloce dell'ordine $i$, $j$, $k$ della formula degli elementi. Il listing è il codice Go del libro.

```go file=examples/A1/mat/mul.go region=ijk
// Mul returns the product ab of an m by n matrix a and an n by p
// matrix b. The loop order i, k, j reads b and c row by row.
func Mul(a, b Matrix) (Matrix, error) {
    m, n, p := len(a), len(b), cols(b)
    if cols(a) != n {
        return nil, ErrShape
    }
    c := Zero(m, p)
    for i := 0; i < m; i++ {
        ci := c[i]
        for k := 0; k < n; k++ {
            aik := a[i][k]
            bk := b[k]
            for j := 0; j < p; j++ {
                ci[j] += aik * bk[j]
            }
        }
    }
    return c, nil
}
```

Per matrici grandi il costo non dipende solo dalle operazioni. Un processore ha vicino a sé una piccola quantità di memoria, la cache. Quando $B$ non entra nella cache, ogni passo su $B$ la rilegge dalla memoria principale. La @sec:blocks divide le matrici in blocchi che entrano nella cache e misura il guadagno.

::: check chk:product
1. Calcola $AB$ e $BA$ con $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ e $B = \begin{bmatrix} 3 & 0 \\ 1 & 1 \end{bmatrix}$.
2. Se $A$ è $2 \times 3$ e $B$ è $3 \times 4$, quale tra $AB$ e $BA$ è definito, e di che dimensioni è?
3. Dimostra che $R_\alpha R_\beta = R_{\alpha + \beta}$ per le matrici di rotazione della @sec:matrices-as-maps.
:::
