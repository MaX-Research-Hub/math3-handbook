---
title: I grafi e il loro laplaciano
source: content/A1-linear-algebra/09-markov-graphs-odes/03-laplacian.md
source_hash: "8c874d7b"
translator: agent
reviewed_by: ""
---

Metti un numero $x_i$ su ogni vertice $i$ di un grafo: una temperatura, una tensione, un'opinione su una certa questione. Quanto cambiano i numeri lungo gli archi? Se i vertici vicini portano numeri vicini, i numeri sono regolari sul grafo. Se il grafo è fatto di due pezzi, i numeri possono essere costanti su ogni pezzo e comunque saltare da un pezzo all'altro. Questa sezione costruisce una matrice che misura la variazione lungo gli archi. Il suo spazio nullo conta i pezzi del grafo e i suoi autovettori indicano dove un grafo è quasi tagliato in due.

Usiamo i grafi della @sec:walks: vertici $1, \dots, n$ e archi che uniscono due vertici distinti, con al massimo un arco per ogni coppia. Ricorda che il [grado]{.idx} $d_i$ di un vertice è il suo numero di archi e che la matrice di adiacenza $A$ ha $a_{ij} = 1$ quando $i$ e $j$ sono uniti.

## La matrice di incidenza

Assegna a ogni arco una direzione, da un estremo all'altro, e numera gli archi $1, \dots, m$. La direzione è solo una convenzione di segno, come il verso di una corrente in un filo.

::: definition def:lap-incidence (Matrice di incidenza)
Sia dato un grafo con $n$ vertici e $m$ archi, ciascuno con una direzione. La sua **matrice di incidenza** è la matrice $B$ di dimensioni $m \times n$ con una riga per ogni arco. La riga $k$ ha l'elemento $-1$ nella colonna dell'estremo iniziale dell'arco $k$, l'elemento $1$ nella colonna del suo estremo finale e 0 altrove.
:::

Per un vettore $\mathbf{x}$ di numeri sui vertici, l'elemento $k$ di $B\mathbf{x}$ è $x_j - x_i$ quando l'arco $k$ va da $i$ a $j$. Quindi $B\mathbf{x}$ elenca le differenze di $\mathbf{x}$ lungo gli archi. In una rete elettrica queste sono le cadute di tensione lungo i fili.

::: example ex:lap-square (Il quadrato con una diagonale)
Prendiamo il grafo dell'@ex:graph-walks: i vertici da 1 a 4 e gli archi $1 \to 2$, $2 \to 3$, $3 \to 4$, $4 \to 1$ e $1 \to 3$, con queste direzioni. Allora
$$ B = \begin{bmatrix} -1 & 1 & 0 & 0 \\ 0 & -1 & 1 & 0 \\ 0 & 0 & -1 & 1 \\ 1 & 0 & 0 & -1 \\ -1 & 0 & 1 & 0 \end{bmatrix} , \qquad B^{\mathsf T}B = \begin{bmatrix} 3 & -1 & -1 & -1 \\ -1 & 2 & -1 & 0 \\ -1 & -1 & 3 & -1 \\ -1 & 0 & -1 & 2 \end{bmatrix} . $$
La diagonale di $B^{\mathsf T}B$ contiene i gradi 3, 2, 3, 2 e fuori dalla diagonale c'è $-1$ per ogni arco.
:::

## La matrice laplaciana

::: definition def:graph-laplacian (Matrice laplaciana)
Sia dato un grafo con matrice di adiacenza $A$ e gradi $d_1, \dots, d_n$, e sia $D = \operatorname{diag}(d_1, \dots, d_n)$. La **matrice laplaciana** del grafo è $L = D - A$.
:::

Ogni riga di $L$ ha il grado $d_i$ sulla diagonale e $d_i$ elementi uguali a $-1$, quindi ha somma 0: $L\mathbf{1} = \mathbf{0}$. La matrice $L$ è simmetrica, come $A$. L'elemento $i$ di $L\mathbf{x}$ è
$$ (L\mathbf{x})_i = d_i x_i - \sum_{j \sim i} x_j = \sum_{j \sim i} (x_i - x_j) , $$
dove $j \sim i$ significa che $j$ è un vicino di $i$. Confronta $x_i$ con i numeri dei vicini. Il nome deriva dall'operatore di Laplace dell'analisi, che confronta il valore di una funzione in un punto con la sua media lì attorno.

::: proposition prop:lap-incidence ($L = B^{\mathsf T}B$)
Per ogni scelta delle direzioni degli archi, la matrice di incidenza $B$ e il laplaciano $L$ di un grafo soddisfano $L = B^{\mathsf T}B$.
:::

::: proof
L'elemento $(i, j)$ di $B^{\mathsf T}B$ è $\sum_k b_{ki}b_{kj}$, il prodotto scalare delle colonne $i$ e $j$ di $B$. Per $i = j$, ogni arco con un estremo in $i$ aggiunge $(\pm 1)^2 = 1$ e la somma è $d_i$. Per $i \ne j$, il prodotto $b_{ki}b_{kj}$ non è nullo solo per un arco $k$ con estremi $i$ e $j$, e allora vale $(-1)(1) = -1$. Quindi l'elemento $(i, j)$ è $-1$ se $i$ e $j$ sono uniti e 0 in caso contrario, cioè $-a_{ij}$.
:::

::: lean prop:lap-incidence
:::

::: proposition prop:laplacian-form (La forma quadratica del laplaciano)
Per ogni vettore $\mathbf{x} \in \mathbb{R}^n$,
$$ \mathbf{x}^{\mathsf T}L\mathbf{x} = \sum_{\text{archi } \{i, j\}} (x_i - x_j)^2 . $$
:::

::: proof
Per la @prop:lap-incidence, $\mathbf{x}^{\mathsf T}L\mathbf{x} = \mathbf{x}^{\mathsf T}B^{\mathsf T}B\mathbf{x} = (B\mathbf{x}) \cdot (B\mathbf{x})$. Gli elementi di $B\mathbf{x}$ sono le differenze $x_j - x_i$ lungo gli archi e il prodotto scalare somma i loro quadrati.
:::

Quindi $\mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$ per ogni $\mathbf{x}$ e $L$ è semidefinita positiva, una proprietà che studieremo nel Capitolo 12. I suoi autovalori sono reali per il @thm:symmetric-real-eigenvalues e sono tutti almeno 0: se $L\mathbf{x} = \lambda\mathbf{x}$ con $\mathbf{x} \ne \mathbf{0}$ reale, allora $\lambda\,\mathbf{x} \cdot \mathbf{x} = \mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$. Li elenchiamo come $0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_n$; il primo è 0 perché $L\mathbf{1} = \mathbf{0}$. La forma quadratica è piccola quando $\mathbf{x}$ varia poco lungo gli archi e vale 0 per un $\mathbf{x}$ costante.

::: example ex:lap-square-eigen (Gli autovalori del quadrato)
Per il laplaciano $L$ dell'@ex:lap-square si verifica che
$$ L\mathbf{1} = \mathbf{0}, \quad L\begin{bmatrix} 0 \\ 1 \\ 0 \\ -1 \end{bmatrix} = 2\begin{bmatrix} 0 \\ 1 \\ 0 \\ -1 \end{bmatrix}, \quad L\begin{bmatrix} 1 \\ 0 \\ -1 \\ 0 \end{bmatrix} = 4\begin{bmatrix} 1 \\ 0 \\ -1 \\ 0 \end{bmatrix}, \quad L\begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} = 4\begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} . $$
Gli autovalori sono 0, 2, 4 e 4, con somma $10 = \operatorname{tr} L$, che è il doppio del numero di archi. Il vettore $(0, 1, 0, -1)$ relativo al più piccolo autovalore non nullo è 0 nei due vertici di grado 3 e ha segni opposti negli altri due. La @fig:graph-laplacian mostra il grafo e la sua matrice.
:::

::: figure fig:graph-laplacian {fig=a1-graph-laplacian width=0.75}
(a) Il grafo dell'@ex:lap-square, con le direzioni dei suoi archi. (b) Il suo laplaciano $L = D - A$: i gradi sulla diagonale (colorati) e $-1$ per ogni arco, due volte, nelle posizioni $(i, j)$ e $(j, i)$. Ogni riga ha somma 0.
:::

Ecco l'algoritmo che costruisce $L$. Legge una sola volta l'elenco degli archi e ogni arco modifica quattro elementi.

::: algorithm alg:laplacian (Il laplaciano dagli archi)
1. parti dalla matrice nulla $n \times n$ $L$
2. per ogni arco $\{i, j\}$: aggiungi 1 a $l_{ii}$ e a $l_{jj}$ e sottrai 1 da $l_{ij}$ e da $l_{ji}$
3. restituisci $L$
:::

```go file=examples/A1/graph/laplacian.go region=laplacian
l := zero(n, n)
for _, e := range edges {
    l[e.I][e.I]++ // each edge adds 1 to the degree of its two ends
    l[e.J][e.J]++
    l[e.I][e.J]-- // and -1 in the two places of the adjacency matrix
    l[e.J][e.I]--
}
return l
```

## Componenti connesse

Un grafo è [connesso]{.idx} se esiste una passeggiata da ogni vertice a ogni altro vertice. In generale, diciamo che due vertici sono connessi quando una passeggiata li unisce. I vertici si dividono allora in classi, le [componenti connesse]{.idx}: due vertici stanno nella stessa componente esattamente quando una passeggiata li unisce. Ogni arco ha entrambi gli estremi in una componente. Per una componente $C$, il [vettore indicatore]{.idx} $\mathbf{1}_C$ ha l'elemento 1 in ogni vertice di $C$ e 0 altrove.

::: theorem thm:laplacian-components (Componenti e spazio nullo)
Lo spazio nullo del laplaciano $L$ di un grafo ha come base i vettori indicatori delle componenti connesse. Quindi $\dim N(L)$ è il numero delle componenti connesse e il grafo è connesso esattamente quando $\lambda_2 > 0$.
:::

::: proof
Sia $L\mathbf{x} = \mathbf{0}$. Allora $\mathbf{x}^{\mathsf T}L\mathbf{x} = 0$ e, per la @prop:laplacian-form, ogni quadrato $(x_i - x_j)^2$ relativo a un arco è 0. Quindi $x_i = x_j$ per ogni arco $\{i, j\}$ e, lungo una passeggiata, l'elemento di $\mathbf{x}$ non cambia. Quindi $\mathbf{x}$ è costante su ogni componente, con valore $c_C$ sulla componente $C$, e $\mathbf{x} = \sum_C c_C\mathbf{1}_C$. I vettori indicatori generano $N(L)$.

Ogni vettore indicatore appartiene a $N(L)$: ogni arco ha entrambi gli estremi in $C$ o nessuno in $C$, quindi $B\mathbf{1}_C = \mathbf{0}$ e $L\mathbf{1}_C = B^{\mathsf T}B\mathbf{1}_C = \mathbf{0}$. I vettori indicatori di componenti distinte hanno i loro 1 in posizioni diverse, quindi sono linearmente indipendenti. Formano una base e $\dim N(L)$ è il loro numero. La matrice simmetrica $L$ è diagonalizzabile per il @thm:spectral-real, quindi la molteplicità algebrica del suo autovalore 0 è $\dim N(L)$, e $\lambda_2 > 0$ esattamente quando $\dim N(L) = 1$.
:::

::: example ex:lap-two-pieces (Un grafo in due pezzi)
Prendiamo sei vertici, con un triangolo sui vertici 1, 2, 3 e un cammino $4, 5, 6$. Il suo laplaciano è a blocchi diagonali, con il laplaciano del triangolo e quello del cammino come blocchi. Il suo spazio nullo è generato da $(1, 1, 1, 0, 0, 0)$ e $(0, 0, 0, 1, 1, 1)$ e ha dimensione 2. La @fig:components-nullspace mostra il grafo e i due vettori.
:::

::: figure fig:components-nullspace {fig=a1-components-nullspace width=0.85}
Un grafo con due componenti connesse e il suo laplaciano. Il vettore indicatore di ogni componente (i valori sui vertici, nel colore evidenziato sulla componente in cui valgono 1) soddisfa $L\mathbf{x} = \mathbf{0}$. I due vettori formano una base di $N(L)$.
:::

Il teorema trasforma una domanda sulle passeggiate in un calcolo di rango: il numero delle componenti è $n - \operatorname{rank} L$. Una ricerca lungo gli archi trova le componenti più in fretta, ma gli autovalori di $L$ dicono di più. Se $\lambda_2$ è positivo ma piccolo, il grafo è connesso, ma qualche vettore $\mathbf{x}$ ortogonale a $\mathbf{1}$ varia poco lungo gli archi. Miroslav Fiedler chiamò $\lambda_2$ la [connettività algebrica]{.idx} del grafo [@fiedler1973]. Un autovettore relativo a $\lambda_2$ è un [vettore di Fiedler]{.idx}. I suoi segni dividono i vertici in due gruppi con pochi archi tra loro, come nella @fig:fiedler-split. Questa [partizione spettrale]{.idx} taglia grandi griglie in parti per computer paralleli e suddivide le reti in comunità.

::: figure fig:fiedler-split {fig=a1-fiedler-split width=0.8}
Un grafo con dieci vertici in due gruppi densi uniti da due archi. La connettività algebrica è $\lambda_2 = 0.444$. Gli elementi del vettore di Fiedler variano da $0.45$ a $-0.45$ e l'area di ogni disco mostra la grandezza del rispettivo elemento. Gli elementi positivi (pieni) e quelli negativi (vuoti) dividono il grafo lungo i due archi che li uniscono.
:::

::: pitfall pit:lap-adjacency (Non tutte le matrici di un grafo contano le componenti)
Lo spazio nullo della matrice di adiacenza $A$ non dice nulla sulle componenti. Per il grafo con un singolo arco, $A = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ è invertibile, benché il grafo abbia una sola componente. La matrice $D + A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ è singolare, ma il suo spazio nullo è generato da $(1, -1)$, non da $\mathbf{1}$. Il segno meno in $L = D - A$ fa sì che la somma di ogni riga sia 0.
:::

::: pitfall pit:lap-directions (Le direzioni non contano per $L$)
La matrice di incidenza $B$ dipende dalle direzioni scelte per gli archi: invertire un arco cambia il segno della sua riga. Il laplaciano $L = B^{\mathsf T}B$ non dipende da esse, perché la riga e il suo opposto danno gli stessi prodotti.
:::

::: check chk:lap-laplacian
1. Scrivi il laplaciano del cammino $1 - 2 - 3$ e trova i suoi autovalori.
2. Un grafo ha 10 vertici e il suo laplaciano ha rango 7. Quante componenti connesse ha?
3. Dimostra che $\operatorname{tr} L$ è il doppio del numero di archi.
:::
