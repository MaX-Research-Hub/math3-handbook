---
title: Matrici sparse e riempimento
source: content/C1-numerical-analysis/07-direct-methods/06-dls-sparse.md
source_hash: "9eb43050"
translator: agent
reviewed_by: ""
---

L'equazione del calore su un quadrato, discretizzata su una griglia di $1{,}000 \times 1{,}000$ punti, dà un sistema lineare con $n = 10^{6}$ incognite. Ogni equazione lega un punto ai suoi quattro vicini, quindi la matrice ha circa $5 \cdot 10^{6}$ elementi non nulli su $10^{12}$. Memorizzata come array denso occuperebbe 8 terabyte, e una LU densa richiederebbe circa $7 \cdot 10^{17}$ flop. Memorizzata per i suoi elementi non nulli occupa meno di 100 megabyte. La domanda di questa sezione è quanto di questo vantaggio sopravvive all'eliminazione.

## Memorizzazione di una matrice sparsa

Una **matrice sparsa** è una matrice con così tanti elementi nulli che conviene memorizzare e usare solo quelli non nulli. Non esiste una soglia fissa; in pratica il numero di elementi non nulli è $O(n)$, pochi per riga. Il formato più comune è quello delle righe sparse compresse (CSR). Usa tre array. `Val` contiene i valori non nulli riga per riga, e `Col` contiene la colonna di ogni valore. `RowPtr[i]` è la posizione in `Val` in cui inizia la riga $i$, e `RowPtr[n]` è il numero di elementi non nulli. Il tipo Go `CSR` memorizza una matrice in questa forma, e il prodotto per un vettore visita ogni elemento non nullo una sola volta:

```go file=examples/C1/linsys/linsys.go region=csr
y := make([]float64, m.N)
for i := 0; i < m.N; i++ {
    s := 0.0
    for k := m.RowPtr[i]; k < m.RowPtr[i+1]; k++ {
        s += m.Val[k] * x[m.Col[k]]
    }
    y[i] = s
}
return y
```

Esempio: la matrice $\begin{pmatrix} 4 & 0 & -1 \\ 0 & 3 & 0 \\ -1 & 2 & 5 \end{pmatrix}$ ha `Val` $= (4, -1, 3, -1, 2, 5)$, `Col` $= (0, 2, 1, 0, 1, 2)$ e `RowPtr` $= (0, 2, 3, 6)$, contando da 0 come fa Go. Il prodotto costa $2 \cdot 6$ flop invece di $2 \cdot 9$.

Il prodotto $Ax$ costa $2 \operatorname{nnz}(A)$ flop, dove $\operatorname{nnz}(A)$ è il numero di elementi non nulli. Questo è tutto ciò che i metodi iterativi del Capitolo 8 chiedono ad $A$. I metodi diretti chiedono di più, perché l'eliminazione crea nuovi elementi non nulli.

## Riempimento

::: definition def:dls-fill-in (Riempimento)
Sia $A = LU$ calcolata per eliminazione. Un elemento $(i, j)$ con $a_{ij} = 0$ e $l_{ij} \ne 0$ oppure $u_{ij} \ne 0$ è un elemento di **riempimento**. Il riempimento della fattorizzazione è l'insieme di questi elementi.
:::

::: lean def:dls-fill-in
:::

Il riempimento dipende fortemente dall'ordine delle incognite. La @fig:dls-arrow mostra il caso limite.

::: figure fig:dls-arrow {fig=c1-dls-arrow width=0.8}
La matrice a freccia di ordine 8, con elementi non nulli sulla diagonale e in una riga e una colonna piene, con due ordini diversi delle incognite. In (a) la riga e la colonna dense vengono per prime: il primo passo di eliminazione rende non nullo ogni elemento del blocco rimanente, e $L + U$ ha 42 elementi di riempimento (in colore), tutti gli zeri della matrice. In (b) le stesse incognite sono numerate nell'ordine opposto: la riga e la colonna dense vengono per ultime, e non c'è alcun riempimento.
:::

Esempio: nella @fig:dls-arrow (a), il passo 1 sottrae multipli della prima riga piena da ogni altra riga, quindi tutti gli zeri si perdono in una volta sola. In (b) ciascuno dei primi sette passi ha un singolo elemento non nullo sotto il pivot, nell'ultima riga. Il passo sottrae un multiplo di una riga con due elementi non nulli, il che cambia solo l'ultimo elemento dell'ultima riga.

Un caso contrario: una matrice a banda senza pivoting ha riempimento solo all'interno della sua banda (la @prop:dls-band-lu), e una matrice tridiagonale non ha alcun riempimento.

## Il grafo dell'eliminazione

Per una matrice con uno schema simmetrico di elementi non nulli, come una matrice definita positiva, il riempimento si vede meglio su un grafo. Il grafo $G(A)$ ha i vertici $1, \dots, n$ e un arco $\{i, j\}$ ogni volta che $i \ne j$ e $a_{ij} \ne 0$.

::: proposition prop:dls-graph-elimination (Eliminazione sul grafo) {lean="none: the statement uses the assumption that no numbers cancel exactly, which is not a property of the matrix alone"}
Sia $A$ con uno schema simmetrico, ed elimina prima l'incognita $k$. Salvo cancellazioni esatte tra i numeri, il grafo del blocco rimanente si ottiene da $G(A)$ eliminando il vertice $k$ e unendo con un arco ogni coppia di vicini di $k$. I nuovi archi sono il riempimento del passo.
:::

::: proof
I nuovi elementi sono $a'_{ij} = a_{ij} - a_{ik} a_{kj} / a_{kk}$ per $i, j \ne k$. Se $a_{ij} \ne 0$, l'elemento resta non nullo a meno che i due termini non si cancellino esattamente. Se $a_{ij} = 0$, diventa non nullo esattamente quando $a_{ik} \ne 0$ e $a_{kj} \ne 0$, cioè quando $i$ e $j$ sono entrambi vicini di $k$.
:::

La @fig:dls-graph-elimination mostra un passo. Ogni passo trasforma i vicini del vertice eliminato in una cricca, un insieme di vertici uniti a coppie. Quindi un vertice con pochi vicini produce poco riempimento. L'ordine a [grado minimo]{.idx} elimina a ogni passo un vertice con il minor numero di vicini nel grafo corrente. È una regola golosa (greedy), non dà in generale il riempimento minimo, e trovare l'ordine con il riempimento minimo è un problema combinatorio difficile. Ma funziona bene in pratica, e versioni migliorate sono la scelta standard nei risolutori diretti per matrici sparse [@golubvanloan2013, Sezione 11.1].

::: figure fig:dls-graph-elimination {fig=c1-dls-graph-elimination width=0.8}
(a) Il grafo di una matrice simmetrica di ordine 6, un esagono con l'arco aggiuntivo $\{1, 4\}$. (b) Dopo l'eliminazione del vertice 1 (cerchio vuoto), i suoi vicini 2, 4 e 6 vengono uniti tra loro. I tre archi in colore $\{2, 4\}$, $\{2, 6\}$ e $\{4, 6\}$ sono il riempimento del passo.
:::

Esempio: nella @fig:dls-arrow (a) il primo vertice ha 7 vicini, gli altri ne hanno 1. Il grado minimo elimina prima gli altri, e si ottiene l'ordine (b).

La @fig:dls-laplacian-fill confronta l'ordine naturale di una griglia con l'ordine a grado minimo. Nell'ordine naturale, con i punti numerati riga per riga, la matrice è una matrice a banda con $p = q = m$ per una griglia $m \times m$, e la banda si riempie completamente: il fattore ha circa $n m = n^{3/2}$ elementi. L'ordine a grado minimo dà circa il 40 per cento in meno di elementi già per $m = 12$, e il vantaggio cresce con $m$.

::: figure fig:dls-laplacian-fill {fig=c1-dls-laplacian-fill width=0.9}
Lo schema degli elementi non nulli del fattore di Cholesky $L$ del laplaciano a cinque punti su una griglia $12 \times 12$, $n = 144$, che ha 408 elementi non nulli nel triangolo inferiore. I punti neri sono elementi di $A$, i punti in colore sono riempimento. (a) Nell'ordine naturale la banda di ampiezza 12 si riempie completamente: 1739 elementi. (b) Nell'ordine a grado minimo: 1026 elementi, la maggior parte dei quali nelle ultime righe.
:::

::: pitfall pit:dls-sparse-inverse
L'inversa di una matrice sparsa è in generale densa. Per il laplaciano a cinque punti, il cui grafo è connesso, ogni elemento di $A^{-1}$ è non nullo. Calcolare $A^{-1}$ di una matrice sparsa distrugge tutti i risparmi. Mantieni i fattori sparsi e risolvi.
:::

::: check chk:dls-sparse
1. Scrivi gli array CSR della matrice identità $3 \times 3$.
2. Elimina prima il vertice 2 nel grafo della @fig:dls-graph-elimination (a). Quali archi di riempimento appaiono?
3. Perché l'ordine a grado minimo elimina prima le foglie di un albero, e quanto riempimento produce su un albero?
:::
