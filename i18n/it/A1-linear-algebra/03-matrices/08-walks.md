---
title: Passeggiate in un grafo
source: content/A1-linear-algebra/03-matrices/08-walks.md
source_hash: "ddb1346c"
translator: agent
reviewed_by: ""
---

Un prodotto di matrici sa contare. L'elemento $\sum_k a_{ik}b_{kj}$ somma, su tutti i punti intermedi $k$, i prodotti di due numeri. Quando i numeri contano i modi per andare da $i$ a $k$ e da $k$ a $j$, la somma conta i modi per andare da $i$ a $j$. Questa sezione applica l'idea a una rete.

## La matrice di adiacenza

Un [grafo]{.idx} è un insieme finito di punti, i [vertici]{.idx}, con alcune coppie di vertici distinti unite da [archi]{.idx}. Pensa a città collegate da strade, o a persone legate da amicizia. Numeriamo i vertici $1, \dots, n$.

::: definition def:adjacency-matrix (Matrice di adiacenza)
Sia dato un grafo con i vertici $1, \dots, n$. La sua **matrice di adiacenza** è la matrice $A$ di tipo $n \times n$ con $a_{ij} = 1$ se i vertici $i$ e $j$ sono uniti da un arco, e $a_{ij} = 0$ in caso contrario.
:::

Un arco unisce $i$ a $j$ e anche $j$ a $i$, quindi $A$ è simmetrica. Nessun vertice è unito a sé stesso, quindi la diagonale di $A$ è nulla. La riga $i$ di $A$ ha un 1 per ogni vicino di $i$, e la somma della riga $i$ è il numero di archi incidenti in $i$, il [grado]{.idx} di $i$.

Una [passeggiata]{.idx} di lunghezza $k$ da $i$ a $j$ è un elenco di vertici $i = v_0, v_1, \dots, v_k = j$ in cui ogni coppia di vertici consecutivi $v_{t-1}$ e $v_t$ è unita da un arco. Una passeggiata può ripassare per un vertice e può usare un arco più di una volta. Per esempio, $1, 2, 1, 3$ è una passeggiata di lunghezza 3 quando ci sono gli archi $1$-$2$ e $1$-$3$.

## Le potenze contano le passeggiate

::: theorem thm:walks (Passeggiate e potenze)
Sia $A$ la matrice di adiacenza di un grafo e sia $k \ge 1$. L'elemento $(i, j)$ di $A^k$ è il numero di passeggiate di lunghezza $k$ dal vertice $i$ al vertice $j$.
:::

::: proof
Per induzione su $k$. Per $k = 1$, una passeggiata di lunghezza 1 da $i$ a $j$ è un singolo arco, e ce n'è una se $a_{ij} = 1$ e nessuna se $a_{ij} = 0$. Supponiamo che l'enunciato valga per $k$. Una passeggiata di lunghezza $k + 1$ da $i$ a $j$ è una passeggiata di lunghezza $k$ da $i$ a un qualche vertice $l$, seguita da un arco da $l$ a $j$. Fissata la penultima fermata $l$, il numero di tali passeggiate è $(A^k)_{il} \cdot a_{lj}$: il numero di passeggiate verso $l$ se $l$ è unito a $j$, e 0 in caso contrario. Le passeggiate con $l$ diversi sono diverse, quindi il totale è
$$ \sum_{l=1}^{n} (A^k)_{il}\, a_{lj} = (A^k A)_{ij} = (A^{k+1})_{ij} , $$
per l'@eq:product-entry.
:::

::: lean thm:walks
:::

::: example ex:graph-walks (Passeggiate in un grafo piccolo)
Prendi quattro vertici con gli archi $1$-$2$, $2$-$3$, $3$-$4$, $4$-$1$ e $1$-$3$: un quadrato con una diagonale. Allora
$$ A = \begin{bmatrix} 0 & 1 & 1 & 1 \\ 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 1 \\ 1 & 0 & 1 & 0 \end{bmatrix}, \quad A^2 = \begin{bmatrix} 3 & 1 & 2 & 1 \\ 1 & 2 & 1 & 2 \\ 2 & 1 & 3 & 1 \\ 1 & 2 & 1 & 2 \end{bmatrix}, \quad A^3 = \begin{bmatrix} 4 & 5 & 5 & 5 \\ 5 & 2 & 5 & 2 \\ 5 & 5 & 4 & 5 \\ 5 & 2 & 5 & 2 \end{bmatrix}. $$
L'elemento $(A^2)_{11} = 3$ conta le passeggiate $1, l, 1$ per i tre vicini $l = 2, 3, 4$ del vertice 1. L'elemento $(A^3)_{24} = 2$ conta le passeggiate $2, 1, 3, 4$ e $2, 3, 1, 4$. L'elemento $(A^2)_{24} = 2$ dice che i vertici 2 e 4 hanno due vicini comuni, 1 e 3.
:::

La @fig:graph-walks disegna le passeggiate che un elemento di $A^3$ conta.

::: figure fig:graph-walks {fig=a1-graph-walks width=1.0}
Passeggiate e potenze della matrice di adiacenza per il grafo dell'@ex:graph-walks. (a) Il grafo, con le due passeggiate di lunghezza 3 dal vertice 2 al vertice 4 disegnate a colori. (b) La matrice $A^3$, con l'elemento $(2, 4)$ colorato. (c) Le passeggiate di lunghezza 3 dal vertice 1 a sé stesso, due per ciascuno dei due triangoli, che danno $(A^3)_{11} = 4$.
:::

## Che cosa ci dicono i conteggi

La diagonale di $A^2$ contiene i gradi, poiché una passeggiata $i, l, i$ va e torna lungo un singolo arco. Una passeggiata di lunghezza 3 da $i$ a $i$ percorre un triangolo, in una delle due direzioni. Ogni triangolo ha tre vertici, quindi la somma della diagonale di $A^3$ conta ogni triangolo sei volte. Per il grafo dell'@ex:graph-walks, $4 + 2 + 4 + 2 = 12$, e $12 / 6 = 2$ triangoli, $1, 2, 3$ e $1, 3, 4$.

Due vertici $i$ e $j$ sono collegati da una passeggiata esattamente quando l'elemento $(i, j)$ di $A + A^2 + \dots + A^{n-1}$ è positivo. Una passeggiata più breve possibile non visita mai un vertice due volte, quindi ha lunghezza al massimo $n - 1$. La [distanza]{.idx} da $i$ a $j$ è il più piccolo $k$ tale che $(A^k)_{ij} > 0$.

Gli stessi prodotti contano in un [grafo orientato]{.idx}, dove ogni arco ha un verso, come una strada a senso unico o un collegamento da una pagina web a un'altra. Allora $a_{ij} = 1$ quando esiste un arco da $i$ a $j$, la matrice non è necessariamente simmetrica, e la dimostrazione del @thm:walks non cambia. Il Capitolo 9 sostituisce gli 1 con probabilità, e le potenze della matrice danno allora le probabilità di una passeggiata casuale.

::: pitfall pit:walk-not-path
Una passeggiata non è un cammino: può ripetere vertici e archi. $(A^k)_{ij}$ conta tutte le passeggiate, e il numero dei cammini, senza vertici ripetuti, è in generale più piccolo. Per il grafo dell'@ex:graph-walks, $(A^3)_{11} = 4$, ma nessun cammino di lunghezza 3 inizia e finisce nel vertice 1.
:::

::: check chk:walks
1. Scrivi la matrice di adiacenza del cammino $1$-$2$-$3$ e calcola $A^2$. Che cosa conta $(A^2)_{13}$?
2. Per il grafo dell'@ex:graph-walks, elenca le cinque passeggiate di lunghezza 3 dal vertice 1 al vertice 2.
3. Perché $A^k$ è simmetrica per ogni $k$ quando $A$ è la matrice di adiacenza di un grafo?
:::
