---
title: Distanze e similarità
source: content/C5-data-analysis/01-data-as-matrices/04-dmx-distances.md
source_hash: "ea772161"
translator: agent
reviewed_by: ""
---

Molti metodi di questo volume chiedono quanto due elementi sono vicini. Ognuno di questi ha bisogno di una distanza tra le righe di $X$, e la scelta della distanza fa parte del modello.

## Tre distanze

Siano $x$ e $y$ due righe di $X$, scritte come vettori in $\mathbb{R}^p$. La distanza euclidea è la [[euclidean-norm|norma euclidea]] $\lVert x - y \rVert_2$, e la distanza di Manhattan è $\lVert x - y \rVert_1 = \sum_j \lvert x_j - y_j \rvert$. Per $x$ e $y$ non nulli, la **similarità del coseno** è
$$ \cos(x, y) = \frac{x^{\mathsf T} y}{\lVert x \rVert_2 \lVert y \rVert_2} . $$
È il coseno dell'angolo tra i due vettori, quindi appartiene a $[-1, 1]$ e non cambia quando moltiplichiamo $x$ o $y$ per un numero positivo.

I primi due pinguini del file sono $x = (39.1, 18.7, 181, 3750)$ e $y = (39.5, 17.4, 186, 3800)$. La loro distanza euclidea è 50.27 e la loro distanza di Manhattan è 56.7, e in entrambi i casi i 50 g di massa danno quasi tutto. La loro similarità del coseno è $0.9999997$, perché entrambi i vettori puntano quasi lungo l'asse della massa, come tutti i pinguini. Dopo la standardizzazione la distanza euclidea è 0.754, e tutte e quattro le misure contribuiscono.

## La distanza di Mahalanobis

La standardizzazione divide ogni colonna per la sua dispersione, ma ignora le correlazioni. Due colonne correlate misurano in parte la stessa cosa, e una distanza che le somma conta due volte quella parte. La soluzione usa tutta la matrice di covarianza.

::: definition def:dmx-mahalanobis (Distanza di Mahalanobis)
Sia $S \in \mathbb{R}^{p \times p}$ simmetrica e definita positiva. La **distanza di Mahalanobis** di $x, y \in \mathbb{R}^p$ rispetto a $S$ è
$$ d_M(x, y) = \sqrt{(x - y)^{\mathsf T} S^{-1} (x - y)} . $$
Quando $S$ è la matrice di covarianza campionaria di $X$, chiamiamo $d_M$ la distanza di Mahalanobis dei dati.
:::

::: lean def:dmx-mahalanobis
:::

Se $S$ è la covarianza campionaria e si mantiene solo la sua diagonale $D_s^2$, allora $d_M$ è la distanza euclidea dei dati standardizzati. Se $S = I$, è la distanza euclidea. L'insieme dei punti $x$ con $d_M(x, \bar{x}) = r$ è un ellissoide attorno alla media, con assi lungo gli autovettori di $S$ e semiassi $r \sqrt{\lambda_k}$. Per dati da una [[multivariate-normal-distribution|distribuzione normale multivariata]] con covarianza $S$, questi ellissoidi sono le curve di livello della densità (@prop:sdist-mvn-density).

Le 221 eruzioni dell'Old Faithful con durata misurata danno una matrice $221 \times 2$ dell'attesa prima di un'eruzione e della durata dell'eruzione, entrambe in minuti. La media è $\bar{x} = (72.16, 3.49)$, e
$$ S = \begin{bmatrix} 211.51 & -12.19 \\ -12.19 & 1.489 \end{bmatrix} , \qquad r_{12} = -0.687 . $$
La @fig:dmx-mahalanobis disegna i dati in z-score, con le circonferenze di distanza euclidea 1 e 2 e le ellissi di distanza di Mahalanobis 1 e 2 attorno alla media.

::: figure fig:dmx-mahalanobis {fig=c5-dmx-mahalanobis width=0.85}
Le 221 eruzioni misurate dell'Old Faithful in z-score dell'attesa e della durata. Le circonferenze tratteggiate hanno distanza euclidea 1 e 2 dalla media, e le ellissi hanno distanza di Mahalanobis 1 e 2. I punti A e B hanno la stessa distanza euclidea 2 dalla media. A va contro la correlazione e ha distanza di Mahalanobis 3.57, mentre B va nel suo verso e ha 1.54.
:::

In z-score i due punti $A = (\sqrt 2, \sqrt 2)$ e $B = (\sqrt 2, -\sqrt 2)$ si trovano entrambi a distanza euclidea 2 dalla media. Un'attesa lunga seguita da un'eruzione lunga è anomala in questi dati, mentre un'attesa lunga seguita da un'eruzione breve è comune. La distanza di Mahalanobis lo vede: $d_M(A, \bar{x}) = 3.57$ e $d_M(B, \bar{x}) = 1.54$. L'eruzione più lontana dalla media in $d_M$ ha un'attesa di 94 minuti seguita da una durata di 4.42 minuti, con $d_M = 2.89$.

Delle 221 eruzioni, 47 cadono a distanza di Mahalanobis al più 1 dalla media e 205 al più 2. Per dati normali nel piano, la frazione entro distanza $r$ è $1 - e^{-r^2/2}$, che dà il 39 e l'86 per cento. I dati hanno il 21 e il 93 per cento. Le eruzioni formano due gruppi, e poche cadono vicino alla media tra i gruppi. Il Capitolo 8 adatta una mistura di due leggi normali a questi dati.

::: theorem thm:dmx-mahalanobis-invariance (Invarianza affine della distanza di Mahalanobis)
Sia $X \in \mathbb{R}^{n \times p}$ con matrice di covarianza campionaria definita positiva $S_X$. Sia $A \in \mathbb{R}^{p \times p}$ invertibile, sia $b \in \mathbb{R}^p$, e sia $Y$ con righe $y_i = A x_i + b$. Allora $S_Y = A S_X A^{\mathsf T}$ è definita positiva, e per ogni $x, x' \in \mathbb{R}^p$
$$ d_{M,Y}(A x + b, A x' + b) = d_{M,X}(x, x') . $$
:::

::: proof
La media di $Y$ è $A \bar{x} + b$, quindi $y_i - \bar{y} = A (x_i - \bar{x})$ e
$$ S_Y = \frac{1}{n - 1} \sum_i A (x_i - \bar{x})(x_i - \bar{x})^{\mathsf T} A^{\mathsf T} = A S_X A^{\mathsf T} . $$
Per $v \ne 0$ si ha $v^{\mathsf T} S_Y v = (A^{\mathsf T} v)^{\mathsf T} S_X (A^{\mathsf T} v) > 0$, perché $A^{\mathsf T} v \ne 0$. Quindi $S_Y$ è definita positiva e invertibile, con $S_Y^{-1} = A^{-\mathsf T} S_X^{-1} A^{-1}$. Sia $u = x - x'$. La differenza delle due immagini è $A u$, e
$$ (A u)^{\mathsf T} S_Y^{-1} (A u) = u^{\mathsf T} A^{\mathsf T} A^{-\mathsf T} S_X^{-1} A^{-1} A u = u^{\mathsf T} S_X^{-1} u . $$
Prendi le radici quadrate.
:::

::: lean thm:dmx-mahalanobis-invariance
:::

Il teorema copre il cambio di unità, dove $A$ è diagonale, e anche rotazioni e combinazioni delle variabili. La distanza euclidea è invariante solo per $A$ ortogonali, e la distanza dei dati standardizzati solo per $A$ diagonali e permutazioni.

## Sbiancamento

Una [[cholesky-factorization|fattorizzazione di Cholesky]] $S = L L^{\mathsf T}$ trasforma la distanza di Mahalanobis in una euclidea (@thm:cholesky).

::: proposition prop:dmx-whitening (Sbiancamento)
Sia $X$ di media $\bar{x}$ e con matrice di covarianza campionaria definita positiva $S = L L^{\mathsf T}$, con $L$ triangolare inferiore. Sia $w_i = L^{-1}(x_i - \bar{x})$ e sia $W$ la matrice le cui righe sono $w_i^{\mathsf T}$. Allora $W$ ha media 0 e covarianza campionaria $I$, e
$$ d_M(x_i, x_j) = \lVert w_i - w_j \rVert_2 \quad \text{per ogni } i, j . $$
Per ogni $Q$ ortogonale, le righe $Q w_i$ hanno le stesse due proprietà.
:::

::: lean prop:dmx-whitening
:::

L'applicazione da $X$ a $W$ è detta **sbiancamento**, perché il risultato ha la covarianza di un rumore bianco. La dimostrazione è un caso del @thm:dmx-mahalanobis-invariance con $A = L^{-1}$, e l'@exr:dmx-whitening la chiede. Per l'Old Faithful,
$$ L = \begin{bmatrix} 14.543 & 0 \\ -0.838 & 0.887 \end{bmatrix} . $$
La prima coordinata sbiancata è lo z-score dell'attesa. La seconda è ciò che resta della durata dopo aver rimosso la parte prevista dall'attesa, scalata a varianza 1. La @fig:dmx-whitening mostra i dati prima e dopo.

::: figure fig:dmx-whitening {fig=c5-dmx-whitening width=0.85}
Nel primo riquadro, le eruzioni misurate dell'Old Faithful in minuti, con l'ellisse di distanza di Mahalanobis 2. Nel secondo riquadro, le stesse eruzioni dopo lo sbiancamento con il fattore di Cholesky di $S$. L'ellisse diventa la circonferenza di raggio 2, e la covarianza campionaria diventa l'identità.
:::

Lo sbiancamento non è unico, poiché ogni $Q w_i$ funziona altrettanto bene. La scelta $Q = I$ con il fattore di Cholesky è economica. Lo sbiancamento PCA usa $S = V \Lambda V^{\mathsf T}$ e manda $x_i - \bar{x}$ in $\Lambda^{-1/2} V^{\mathsf T}(x_i - \bar{x})$, che dà i punteggi delle componenti principali scalati a varianza 1.

::: algorithm alg:dmx-mahalanobis (Distanza di Mahalanobis con Cholesky)
**Input:** una matrice $S \in \mathbb{R}^{p \times p}$ simmetrica definita positiva e punti $x, y \in \mathbb{R}^p$.

1. Fattorizza $S = L L^{\mathsf T}$ con Cholesky. Se un pivot non è positivo, fermati: $S$ non è definita positiva.
2. Risolvi $L u = x - y$ con sostituzione in avanti.
3. Restituisci $\lVert u \rVert_2$.

**Output:** $d_M(x, y)$. La fattorizzazione costa $O(p^3)$ una volta sola, e ogni distanza costa poi $O(p^2)$.
:::

L'algoritmo non forma mai $S^{-1}$. Poiché $u^{\mathsf T} u = (x - y)^{\mathsf T} L^{-\mathsf T} L^{-1} (x - y) = (x - y)^{\mathsf T} S^{-1} (x - y)$, la norma di $u$ è la distanza.

```go file=examples/C5/describe/describe.go region=mahalanobis
d := make([]float64, len(x))
for j := range x {
    d[j] = x[j] - y[j]
}
z := forward(L, d) // L z = x - y, so z^T z = (x - y)^T S^-1 (x - y)
s := 0.0
for _, v := range z {
    s += v * v
}
return math.Sqrt(s)
```

## La matrice di Gram e la matrice delle distanze

Alcuni metodi usano solo i prodotti scalari o le distanze tra elementi, mai le coordinate.

::: definition def:dmx-gram (Matrice di Gram e matrice dei quadrati delle distanze)
Sia $X \in \mathbb{R}^{n \times p}$ con righe $x_1^{\mathsf T}, \ldots, x_n^{\mathsf T}$. La matrice di Gram delle righe è $G = X X^{\mathsf T} \in \mathbb{R}^{n \times n}$, con $g_{ij} = x_i^{\mathsf T} x_j$. La matrice dei quadrati delle distanze è $D \in \mathbb{R}^{n \times n}$ con $d_{ij} = \lVert x_i - x_j \rVert_2^2$. Più in generale, una matrice simmetrica con elementi non negativi e diagonale nulla è una **matrice di dissimilarità**.
:::

::: lean def:dmx-gram
:::

La matrice di Gram è semidefinita positiva, poiché $v^{\mathsf T} G v = \lVert X^{\mathsf T} v \rVert_2^2 \ge 0$. Una matrice di dissimilarità può avere le origini più diverse: i tempi di viaggio tra città, o il numero di passaggi tra membri di un club in un grafo di amicizie. Il Capitolo 3 chiede quando una matrice così contiene le distanze al quadrato di punti.

::: theorem thm:dmx-gram-distance (Distanze dalla matrice di Gram)
Sia $G = X X^{\mathsf T}$, sia $g \in \mathbb{R}^n$ la diagonale di $G$, e sia $D$ la matrice delle distanze al quadrato delle righe di $X$. Allora
$$ D = g \mathbf{1}^{\mathsf T} + \mathbf{1} g^{\mathsf T} - 2 G . $$ {#eq:dmx-gram-distance}
:::

::: proof
Sviluppa il quadrato: $d_{ij} = (x_i - x_j)^{\mathsf T}(x_i - x_j) = x_i^{\mathsf T} x_i + x_j^{\mathsf T} x_j - 2 x_i^{\mathsf T} x_j = g_i + g_j - 2 g_{ij}$. La matrice $g \mathbf{1}^{\mathsf T}$ ha elemento $g_i$ nella riga $i$ e colonna $j$, e $\mathbf{1} g^{\mathsf T}$ ha elemento $g_j$.
:::

::: lean thm:dmx-gram-distance
:::

L'equazione si può leggere anche al contrario. Sia $J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$, la matrice che centra un vettore. Allora $-\frac12 J D J = X_c X_c^{\mathsf T}$, la matrice di Gram delle righe centrate (@exr:dmx-gram-distance). Quindi le distanze determinano i prodotti scalari dei punti centrati, e quindi i punti a meno di un'applicazione ortogonale (una rotazione o una riflessione) e di una traslazione.

::: algorithm alg:dmx-gram-distance (Distanze al quadrato con la matrice di Gram)
**Input:** una matrice $X \in \mathbb{R}^{n \times p}$.

1. Calcola $G = X X^{\mathsf T}$, gli elementi con $j \le i$, e copiali simmetricamente rispetto alla diagonale.
2. Poni $d_{ij} = g_{ii} + g_{jj} - 2 g_{ij}$ per ogni $i, j$.
3. Poni $d_{ii} = 0$.

**Output:** la matrice $D$. Il costo è $O(n^2 p)$, e il passo 1 è un singolo prodotto matriciale.
:::

```go file=examples/C5/describe/describe.go region=gram
n := len(X)
G := make([][]float64, n)
for i := range G {
    G[i] = make([]float64, n)
    for j := 0; j <= i; j++ {
        for k := range X[i] {
            G[i][j] += X[i][k] * X[j][k]
        }
        G[j][i] = G[i][j]
    }
}
D := make([][]float64, n)
for i := range D {
    D[i] = make([]float64, n)
    for j := range D[i] {
        D[i][j] = G[i][i] + G[j][j] - 2*G[i][j]
    }
    D[i][i] = 0 // exact on the diagonal
}
```

Il prodotto $X X^{\mathsf T}$ è veloce sulle macchine moderne, ed è per questo che le librerie calcolano le distanze in questo modo. Il prezzo è la cancellazione. Se i punti sono lontani dall'origine, allora $g_{ii}$, $g_{jj}$ e $2 g_{ij}$ sono grandi, e la loro differenza è piccola. Centrare prima $X$ elimina gran parte di questa perdita. Sui dati iris i test confrontano il risultato con le somme dirette $\sum_k (x_{ik} - x_{jk})^2$, e la differenza massima è $5.5 \times 10^{-14}$.

## Una matrice di dissimilarità senza punti

Prendi la stella con un centro e tre foglie, e definisci la dissimilarità di due vertici come il numero di archi del cammino tra loro. Il centro è a distanza 1 da ogni foglia, e due foglie sono a distanza 2. Questa è una metrica, ma non esistono quattro punti di uno spazio euclideo con queste distanze. L'@exr:dmx-star lo dimostra con la disuguaglianza triangolare. Un altro test usa i quadrati: per la matrice $D$ delle lunghezze dei cammini al quadrato, la matrice $-\frac12 J D J$ ha autovalori $2$, $2$, $0$ e $-\frac14$. Una matrice di Gram non ha autovalori negativi, quindi $D$ non è una matrice di distanze al quadrato di punti. Il teorema di Schoenberg dice che questo test è esatto (@exr:dmx-schoenberg). Il Capitolo 3 lo dimostra e lo usa per ricostruire le 20 città dalle loro distanze.

::: check chk:dmx-distances
1. Calcola la distanza euclidea, quella di Manhattan e la similarità del coseno per $x = (1, 2, 2)$ e $y = (2, 0, 1)$.
2. Per $S = \operatorname{diag}(4, 9)$, quanto vale $d_M((2, 3), (0, 0))$?
3. Tre punti hanno $g = (1, 1, 2)$ e $g_{12} = 0$. Quanto vale $d_{12}$?
:::
