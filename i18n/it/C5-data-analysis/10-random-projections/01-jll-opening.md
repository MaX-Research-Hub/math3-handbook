---
title: Da mille pixel a meno di mille
source: content/C5-data-analysis/10-random-projections/01-jll-opening.md
source_hash: "d1c20913"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 usava le cifre come 64 conteggi, uno per ogni blocco di 4 per 4 pixel. Questo capitolo usa le bitmap direttamente: 1797 righe di 1024 pixel, ciascuno pari a 0 o 1. Per due bitmap $x$ e $y$, la distanza al quadrato $\lVert x - y \rVert^2$ è il numero di pixel in cui differiscono. Sulle 1613706 coppie di bitmap essa varia tra 20 e 492.

Il k-means del Capitolo 7, i grafi di similarità del Capitolo 9 e la classificazione per più vicini del Capitolo 5 hanno bisogno di tutte queste distanze. Ognuna costa 1024 moltiplicazioni. Con un'applicazione a valori in $\mathbb{R}^k$ che conservi le distanze, ognuna ne costerebbe $k$.

## Applicazioni casuali

::: definition def:jll-random-projection (Proiezione casuale)
Siano $k$ e $d$ interi positivi e sia $G$ una matrice $k \times d$ i cui $kd$ elementi sono variabili aleatorie normali standard indipendenti. L'applicazione lineare $f : \mathbb{R}^d \to \mathbb{R}^k$, $f(x) = Gx/\sqrt{k}$, è una **proiezione casuale** gaussiana. Quando gli elementi di $G$ sono segni indipendenti, $+1$ o $-1$ con probabilità $\frac12$ ciascuno, $f$ è una proiezione di segni.
:::

::: lean def:jll-random-projection
:::

Il nome è antico e non esatto: $f$ non è una proiezione nel senso di A1.

La @sec:jll-norm mostra che ogni elemento di $Gx$ è normale con media 0 e varianza $\lVert x \rVert^2$. Quindi $\operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2$. Poiché $f(x) - f(y) = f(x - y)$, $f$ conserva in media ogni distanza al quadrato. La domanda è di quanto un singolo rapporto, e il peggiore tra molti rapporti, possono allontanarsi dalla media.

::: algorithm alg:jll-gaussian (Proiezione casuale gaussiana)
1. estrai una matrice $G$ di tipo $k \times d$ con elementi normali standard indipendenti
2. per $i = 1, \dots, n$: $z_i \leftarrow G x_i / \sqrt{k}$
3. restituisci $z_1, \dots, z_n$
:::

La riga 2 costa $nkd$ moltiplicazioni, e poi tutte le distanze al quadrato costano circa $n^2 k / 2$ invece di $n^2 d / 2$. La funzione `Gaussian` estrae $G$ con il generatore di numeri casuali del Capitolo 7. La funzione `Project` omette il fattore $1/\sqrt{k}$.

```go file=examples/C5/sketch/sketch.go region=jll-gaussian
// Gaussian returns a k by d matrix of independent standard normal numbers, drawn row by row.
func Gaussian(r *cluster.Rng, k, d int) [][]float64 {
    G := make([][]float64, k)
    for i := range G {
        G[i] = make([]float64, d)
        for j := range G[i] {
            G[i][j] = r.Normal()
        }
    }
    return G
}

// Project returns the rows of X G^T, the images G x of the points x without the factor 1/sqrt(k).
func Project(X, G [][]float64) [][]float64 {
    Z := make([][]float64, len(X))
    for i, x := range X {
        Z[i] = make([]float64, len(G))
        for r, g := range G {
            s := 0.0
            for j, v := range x {
                s += g[j] * v
            }
            Z[i][r] = s
        }
    }
    return Z
}
```

## Di quanto si spostano le distanze

Per punti $x_1, \dots, x_n$ e un'applicazione $f$, sia $r_{ij}$ il rapporto tra $\lVert f(x_i) - f(x_j) \rVert^2$ e $\lVert x_i - x_j \rVert^2$ quando $x_i \ne x_j$. La distorsione di $f$ è il massimo tra i valori $\lvert r_{ij} - 1 \rvert$. Una distorsione al più $\varepsilon$ significa
$$ (1 - \varepsilon) \lVert x_i - x_j \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2 \le (1 + \varepsilon) \lVert x_i - x_j \rVert^2 \quad \text{per ogni } i, j . $$ {#eq:jll-keep}

Nella @fig:jll-opening, con $k = 10$, i 2000 rapporti variano da 0.071 a 3.201. La @fig:jll-distortion usa tutte le 1613706 coppie e quaranta valori di $k$.

::: figure fig:jll-distortion {fig=c5-jll-distortion width=1}
La distorsione delle bitmap su tutte le 1613706 coppie in funzione di $k$, su scala logaritmica. Le linee usano le prime $k$ righe di una matrice gaussiana (linea continua, seme 10) e di una matrice di segni (tratto e punto, seme 11). La curva tratteggiata è l'$\varepsilon$ del @thm:jll-lemma per $k$ righe. La linea punteggiata segna la distorsione 0.5, e la linea verticale è $k = 360$.
:::

A $k = 10$ la distorsione gaussiana è 2.729. A $k = 360$ tutti i rapporti sono compresi tra 0.677 e 1.388, quindi la distorsione è 0.388, e la matrice di segni dà 0.360. La @sec:jll-lemma mostra che 360 righe danno distorsione 0.5 con probabilità positiva. Entrambe le estrazioni restano sotto la curva tratteggiata del lemma.

L'estrazione gaussiana mantiene ogni rapporto tra 0.5 e 1.5 a partire da $k = 310$, e quella di segni a partire da $k = 230$.

## Componenti principali e applicazione casuale a confronto

Il Capitolo 3 fornisce un'altra applicazione in $\mathbb{R}^k$: i punteggi sulle prime $k$ direzioni principali (@def:eym-scores, @alg:eym-pca). Sottrae la media e proietta ortogonalmente, quindi ogni rapporto è al più 1. La @fig:jll-pca-vs-random confronta le due applicazioni.

::: figure fig:jll-pca-vs-random {fig=c5-jll-pca-vs-random width=1}
Il rapporto minimo e quello massimo su tutte le coppie di bitmap in funzione di $k$. Le linee continue usano i punteggi sulle prime $k$ direzioni principali, e le linee tratteggiate le prime $k$ righe della matrice gaussiana della @fig:jll-distortion.
:::

A $k = 40$ i rapporti dei punteggi principali sono compresi tra 0.112 e 0.888, e le prime 40 direzioni contengono la quota 0.748 della varianza. L'applicazione gaussiana dà rapporti tra 0.295 e 2.425. A $k = 360$ i punteggi principali danno rapporti tra 0.673 e 0.982, contro 0.677 e 1.388. Quindi le componenti principali conservano meglio le distanze delle bitmap.

L'applicazione casuale è estratta prima che i dati arrivino, quindi un nuovo punto usa la stessa $G$. La sua garanzia nella @sec:jll-lemma vale per ogni insieme di $n$ punti in qualsiasi dimensione. Le bitmap sono vicine a un sottospazio di dimensione bassa, che le componenti principali individuano e l'applicazione casuale non sfrutta.

::: check chk:jll-opening
1. Perché $\lVert x - y \rVert^2$ è il numero di pixel in cui le bitmap $x$ e $y$ differiscono?
2. Un'applicazione lineare conserva in media il quadrato della lunghezza di ogni vettore. Perché conserva in media ogni distanza al quadrato?
3. Perché ogni rapporto dei punteggi principali è al più 1, e perché la sottrazione della media non cambia i rapporti?
:::
