---
title: Matrici elementari
source: content/A1-linear-algebra/03-matrices/04-elementary-matrices.md
source_hash: "cb8ecdc2"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha modificato una matrice mediante [[row-operation|operazioni per righe]]. Ogni operazione per righe è anche un prodotto: è la moltiplicazione a sinistra per una matrice. Così l'eliminazione diventa algebra con le matrici, e se ne ricava il criterio principale per l'invertibilità.

::: definition def:elementary-matrix (Matrice elementare)
Una matrice **elementare** $n \times n$ è una matrice che si ottiene da $I_n$ con un'operazione per righe. Ce ne sono tre tipi:

1. $P_{ij}$, da $I$ con lo scambio $R_i \leftrightarrow R_j$;
2. $D_i(c)$, da $I$ con $R_i \to cR_i$ con $c \neq 0$;
3. $E_{ij}(c)$, da $I$ con $R_i \to R_i + cR_j$ con $i \neq j$.
:::

Per $n = 3$, tre esempi sono
$$ P_{12} = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad D_2(5) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad E_{31}(-2) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ -2 & 0 & 1 \end{bmatrix}. $$

::: proposition prop:row-operation-product (Un'operazione per righe è un prodotto)
Sia $A$ una matrice $n \times p$ e sia $E$ la matrice elementare che si ottiene da $I_n$ con un'operazione per righe. Allora la stessa operazione per righe trasforma $A$ in $EA$.
:::

::: proof
Per la vista per righe del prodotto, la riga $i$ di $EA$ è la riga $i$ di $E$ moltiplicata per $A$. È la combinazione delle righe di $A$ con i coefficienti della riga $i$ di $E$. Per una riga $i$ che l'operazione non modifica, la riga $i$ di $E$ è $\mathbf{e}_i$, e la riga $i$ di $EA$ è la riga $i$ di $A$. Per lo scambio, la riga $i$ di $P_{ij}$ è $\mathbf{e}_j$, quindi la riga $i$ di $P_{ij}A$ è la riga $j$ di $A$, e viceversa. Per $D_i(c)$, la riga $i$ di $D_i(c)$ è $c\mathbf{e}_i$, e questo dà $c$ volte la riga $i$ di $A$. Per $E_{ij}(c)$, la riga $i$ è $\mathbf{e}_i + c\mathbf{e}_j$, e questo dà la riga $i$ di $A$ più $c$ volte la riga $j$ di $A$.
:::

Quindi per eseguire un'operazione per righe, moltiplica a sinistra per la sua matrice elementare. La moltiplicazione a destra agisce sulle colonne: $AE$ è il risultato della stessa operazione sulle colonne di $A$. Per $E_{ij}(c)$ i ruoli di $i$ e $j$ si scambiano.

## Le tre applicazioni elementari del piano

Nel piano, i tre tipi corrispondono a tre semplici applicazioni. Lo scambio $P_{12}$ è la riflessione rispetto alla retta $y = x$. La dilatazione $D_1(c)$ dilata lungo l'asse $x$ di un fattore $c$ e riflette il piano quando $c < 0$. La matrice $E_{12}(c)$ è uno scorrimento: tiene fisso l'asse $x$ e sposta ogni retta orizzontale di $c$ volte la sua altezza. La @fig:elementary-matrices mostra le tre applicazioni.

::: figure fig:elementary-matrices {fig=a1-elementary-matrices width=1.0}
I tre tipi di matrici elementari agiscono sulla griglia e su una casa. (a) Lo scambio $P_{12}$ riflette rispetto alla retta $y = x$. (b) La dilatazione $D_1(2)$ allunga lungo l'asse $x$. (c) La matrice $E_{12}(1)$ fa scorrere verso destra. Ogni applicazione ha un'inversa dello stesso tipo.
:::

## Inverse delle matrici elementari

Il Capitolo 2 ha mostrato che ogni operazione per righe può essere annullata da un'operazione per righe dello stesso tipo. Nel linguaggio delle matrici questo significa:
$$ P_{ij}^{-1} = P_{ij}, \qquad D_i(c)^{-1} = D_i(1/c), \qquad E_{ij}(c)^{-1} = E_{ij}(-c). $$ {#eq:elementary-inverses}
Ad esempio, $E_{ij}(-c)E_{ij}(c)$ è il risultato dell'operazione $R_i \to R_i - cR_j$ applicata a $E_{ij}(c)$, per la @prop:row-operation-product. Quell'operazione annulla $R_i \to R_i + cR_j$ e dà $I$. Quindi ogni matrice elementare è invertibile e la sua inversa è elementare.

## L'eliminazione come prodotto

La riduzione per righe di $A$ è una sequenza di operazioni per righe. Se a queste corrispondono le matrici elementari $E_1, E_2, \dots, E_k$ in quest'ordine, allora per la @prop:row-operation-product
$$ E_k \cdots E_2 E_1 A = R , $$ {#eq:elimination-product}
dove $R$ è la forma a scala ridotta di $A$. Il prodotto $E = E_k \cdots E_1$ è invertibile per la @prop:inverse-product, e $EA = R$.

::: example ex:elimination-product (L'eliminazione come prodotto)
Sia $A = \begin{bmatrix} 2 & 1 \\ 6 & 4 \end{bmatrix}$. L'operazione $R_2 \to R_2 - 3R_1$ dà $\begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$. Poi $R_1 \to R_1 - R_2$ dà $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$, e $R_1 \to \tfrac12 R_1$ dà $I$. Quindi
$$ D_1(\tfrac12)\, E_{12}(-1)\, E_{21}(-3)\, A = I . $$
Per il @thm:one-sided-inverse, $A^{-1} = D_1(\tfrac12) E_{12}(-1) E_{21}(-3) = \begin{bmatrix} 2 & -\tfrac12 \\ -3 & 1 \end{bmatrix}$, che coincide con l'@eq:inverse-two. Annulla ogni fattore nell'ordine opposto:
$$ A = E_{21}(3)\, E_{12}(1)\, D_1(2) . $$
Quindi $A$ è un prodotto di tre matrici elementari: una dilatazione, uno scorrimento e un secondo scorrimento.
:::

L'esempio funziona per ogni matrice invertibile. Questo porta al teorema principale della sezione.

::: theorem thm:invertible-elementary (Matrici invertibili)
Per una matrice $A$ di tipo $n \times n$, questi enunciati sono equivalenti:

1. $A$ è invertibile;
2. il sistema $A\mathbf{x} = \mathbf{0}$ ha come unica soluzione $\mathbf{x} = \mathbf{0}$;
3. la forma a scala ridotta di $A$ è $I$;
4. $A$ è un prodotto di matrici elementari.
:::

::: proof
Da 1 a 2: $A\mathbf{x} = \mathbf{0}$ dà $\mathbf{x} = A^{-1}A\mathbf{x} = \mathbf{0}$. Da 2 a 3: non essendoci variabili libere, ciascuna delle $n$ colonne ha un pivot, quindi la forma a scala ridotta della matrice quadrata $A$ è $I$. Da 3 a 4: per l'@eq:elimination-product, $E_k \cdots E_1 A = I$. Moltiplichiamo a sinistra per $E_1^{-1} \cdots E_k^{-1}$ per ottenere $A = E_1^{-1} \cdots E_k^{-1}$, un prodotto di matrici elementari per l'@eq:elementary-inverses. Da 4 a 1: le matrici elementari sono invertibili, e anche un prodotto di matrici invertibili lo è, per la @prop:inverse-product.
:::

::: lean thm:invertible-elementary
:::

Letto insieme alla @fig:elementary-matrices, l'enunciato 4 è un disegno: ogni applicazione invertibile del piano è una sequenza di riflessioni, dilatazioni e scorrimenti. Il Capitolo 6 aggiunge altri enunciati all'elenco, e il Capitolo 7 aggiunge uno sul determinante.

::: pitfall pit:left-or-right
L'ordine dei fattori conta. Nell'@eq:elimination-product la prima operazione per righe è $E_1$, e compare accanto ad $A$, all'estremità destra del prodotto delle $E$. La moltiplicazione a destra per $E$ esegue un'operazione sulle colonne, non un'operazione per righe.
:::

::: check chk:elementary-matrices
1. Scrivi la matrice elementare $3 \times 3$ per $R_3 \to R_3 + 4R_1$ e la sua inversa.
2. Calcola $P_{12} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ e $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} P_{12}$. Quale delle due scambia le righe?
3. Scrivi $\begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix}$ come prodotto di matrici elementari.
:::
