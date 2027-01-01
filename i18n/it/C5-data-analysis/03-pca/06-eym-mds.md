---
title: Scaling multidimensionale classico
source: content/C5-data-analysis/03-pca/06-eym-mds.md
source_hash: "fcfde2fe"
translator: agent
reviewed_by: ""
---

A volte i dati non sono punti ma distanze: i tempi di viaggio tra città, oppure le dissimilarità che le persone riportano tra coppie di colori. Il compito è allora quello di collocare $n$ punti $y_1, \dots, y_n$ in $\mathbb{R}^k$ in modo che le loro distanze corrispondano a quelle date. Il Capitolo 1 di questo volume ha mostrato che le distanze al quadrato dei punti fissano la matrice di Gram dei punti centrati. Questa sezione trasforma quell'osservazione in un metodo e dimostra che è il migliore.

Sia $D$ una matrice simmetrica $n \times n$ a diagonale nulla con elementi $d_{ij} \ge 0$, che interpretiamo come dissimilarità al quadrato. $D$ è una matrice di distanze euclidee se esistono punti $y_1, \dots, y_n$ in un certo $\mathbb{R}^k$ tali che $d_{ij} = \lVert y_i - y_j \rVert^2$ per ogni $i, j$. Sia $J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$ la matrice di centratura, per cui $J \mathbf{1} = 0$ e $J y$ è $y$ meno la sua media.

## Doppia centratura

::: definition def:eym-double-centring (Doppia centratura)
La **doppia centratura** di una matrice simmetrica $n \times n$ $D$ è la matrice $B = -\frac12 J D J$.
:::

::: lean def:eym-double-centring
:::

Siano $r_i = \frac1n \sum_l d_{il}$ le medie di riga di $D$ e $m = \frac{1}{n^2} \sum_{i, l} d_{il}$ la media di tutti i suoi elementi. Sviluppando $J D J$ si ottiene
$$ b_{ij} = -\tfrac12 \bigl( d_{ij} - r_i - r_j + m \bigr) . $$ {#eq:eym-double-centre}
Quindi la doppia centratura sottrae le medie di riga e di colonna e riaggiunge la media totale. Ogni riga e ogni colonna di $B$ ha somma 0, poiché $B \mathbf{1} = -\frac12 J D J \mathbf{1} = 0$. Così $B$ ha sempre autovalore 0 con autovettore $\mathbf{1}$.

::: theorem thm:eym-torgerson (Torgerson e Schoenberg)
Sia $D$ una matrice simmetrica $n \times n$ a diagonale nulla e sia $B = -\frac12 J D J$. Allora $D$ è una matrice di distanze euclidee se e solo se $B$ è semidefinita positiva. In tal caso il più piccolo $k$ per cui esistono punti in $\mathbb{R}^k$ è $\operatorname{rank} B$. I punti sono le righe di $Y = Q_r \Lambda_r^{1/2}$, dove $B = Q \Lambda Q^{\mathsf T}$ con gli autovalori in ordine decrescente e $r = \operatorname{rank} B$.
:::

::: proof
Sia $d_{ij} = \lVert y_i - y_j \rVert^2$ per le righe $y_i^{\mathsf T}$ di una matrice $n \times k$ $Y$, e sia $c_i = \lVert y_i \rVert^2$. Allora $d_{ij} = c_i + c_j - 2 y_i^{\mathsf T} y_j$, quindi $D = c \mathbf{1}^{\mathsf T} + \mathbf{1} c^{\mathsf T} - 2 Y Y^{\mathsf T}$. Poiché $J \mathbf{1} = 0$, ottieni $J D J = -2 J Y Y^{\mathsf T} J$, e $B = (JY)(JY)^{\mathsf T}$ è semidefinita positiva. Il suo rango è al più $k$, quindi $k \ge \operatorname{rank} B$.

Viceversa, sia $B$ semidefinita positiva e sia $Y = Q_r \Lambda_r^{1/2}$. Allora $Y Y^{\mathsf T} = Q_r \Lambda_r Q_r^{\mathsf T} = B$, quindi $y_i^{\mathsf T} y_j = b_{ij}$. Per l'@eq:eym-double-centre con $d_{ii} = d_{jj} = 0$,
$$ \lVert y_i - y_j \rVert^2 = b_{ii} + b_{jj} - 2 b_{ij} = -\tfrac12 \bigl( (-2 r_i + m) + (-2 r_j + m) - 2 (d_{ij} - r_i - r_j + m) \bigr) = d_{ij} . $$
Quindi le righe di $Y$ sono punti in $\mathbb{R}^r$ con le distanze al quadrato $D$.
:::

::: lean thm:eym-torgerson
:::

W. Torgerson ha presentato il metodo nel 1952 [@torgerson1952]. Il criterio è più antico: I. Schoenberg lo dimostrò nel 1935 [@schoenberg1935] e G. Young e A. Householder lo enunciarono con $B$ nel 1938 [@younghouseholder1938]. Il teorema fornisce un test facile da applicare. Calcola gli autovalori di $B$ e cerca quelli negativi.

## La migliore collocazione

Quando $D$ non è euclidea, o quando si vogliono poche dimensioni, si conservano gli autovalori più grandi.

::: definition def:eym-classical-mds (Scaling multidimensionale classico)
Sia $D$ una matrice simmetrica $n \times n$ a diagonale nulla e sia $B = -\frac12 J D J = Q \Lambda Q^{\mathsf T}$, con $\lambda_1 \ge \dots \ge \lambda_n$ e $\lambda_k > 0$. Lo **scaling multidimensionale classico** in dimensione $k$ colloca l'oggetto $i$ alla riga $i$ di
$$ Y_k = Q_k \Lambda_k^{1/2} \in \mathbb{R}^{n \times k} . $$ {#eq:eym-mds}
:::

::: lean def:eym-classical-mds
:::

Il metodo è chiamato anche scaling classico o MDS classico. La sua ottimalità è un caso del @thm:eym-mirsky-approximation per la matrice $B$.

::: theorem thm:eym-mds-optimal (Lo scaling classico è ottimale) {lean="none: Mathlib has no Eckart-Young theorem for the best approximation of low rank in the Frobenius norm, on which classical scaling rests"}
Nel contesto della @def:eym-classical-mds, tra tutte le matrici simmetriche semidefinite positive $n \times n$ $G$ di rango al più $k$, la matrice $G = Y_k Y_k^{\mathsf T}$ rende minimo $\lVert B - G \rVert_F$, e
$$ \min_G \lVert B - G \rVert_F^2 = \sum_{j > k} \lambda_j^2 . $$ {#eq:eym-mds-optimal}
Se $D$ contiene le distanze al quadrato delle righe di una matrice dei dati $X$, allora $B = X_c X_c^{\mathsf T}$ e $Y_k$ fornisce i punteggi principali $U_k \Sigma_k = X_c V_k$. Se $\sigma_1 > \dots > \sigma_k > \sigma_{k+1}$, i due coincidono a meno dei segni delle colonne.
:::

::: proof
Scomponi $B = B_+ - B_-$ con $B_+ = \sum_{\lambda_j > 0} \lambda_j q_j q_j^{\mathsf T}$ e $B_- = \sum_{\lambda_j < 0} (-\lambda_j) q_j q_j^{\mathsf T}$. Entrambe sono semidefinite positive e $\operatorname{tr}(B_+ B_-) = 0$. Per $G$ semidefinita positiva di rango al più $k$,
$$ \lVert B - G \rVert_F^2 = \lVert B_+ - G \rVert_F^2 + \lVert B_- \rVert_F^2 + 2 \operatorname{tr}(G B_-) \ge \lVert B_+ - G \rVert_F^2 + \lVert B_- \rVert_F^2 , $$
poiché $\operatorname{tr}(G B_-) = \operatorname{tr}(B_-^{1/2} G B_-^{1/2}) \ge 0$. I valori singolari di $B_+$ sono i suoi autovalori positivi. Per il @thm:eym-mirsky-approximation nella norma di Frobenius, $\lVert B_+ - G \rVert_F^2 \ge \sum_{j > k, \, \lambda_j > 0} \lambda_j^2$. Poiché $\lambda_k > 0$, tutti i $\lambda_j$ negativi hanno $j > k$, quindi le due minorazioni sommate danno $\sum_{j > k} \lambda_j^2$. Per $G = Y_k Y_k^{\mathsf T} = Q_k \Lambda_k Q_k^{\mathsf T}$ si ha $B - G = \sum_{j > k} \lambda_j q_j q_j^{\mathsf T}$, che realizza il minimo.

Se $D$ proviene dalle righe di $X$, la prima parte della dimostrazione del @thm:eym-torgerson dà $B = (JX)(JX)^{\mathsf T} = X_c X_c^{\mathsf T} = U \Sigma^2 U^{\mathsf T}$. Quindi $\lambda_j = \sigma_j^2$. Se $\sigma_1 > \dots > \sigma_k > \sigma_{k+1}$, ogni autovalore $\lambda_j$ con $j \le k$ è semplice, quindi $q_j = \pm u_j$. Allora $Y_k = U_k \Sigma_k$ a meno di questi segni, che è $X_c V_k$ per l'@eq:eym-scores.
:::

Quindi le componenti principali e lo scaling classico sono un unico metodo visto da due lati. Le componenti principali partono dalla matrice $p \times p$ $X_c^{\mathsf T} X_c$, e lo scaling classico dalla matrice $n \times n$ $X_c X_c^{\mathsf T}$, come nella @prop:eym-gram-trick. J. Gower stabilì questo legame nel 1966 e chiamò il risultato coordinate principali [@gower1966].

## L'algoritmo

::: algorithm alg:eym-mds (Scaling classico)
1. $r_i \leftarrow \frac1n \sum_l d_{il}$ per ogni $i$, e $m \leftarrow \frac1n \sum_i r_i$
2. $b_{ij} \leftarrow -\frac12 (d_{ij} - r_i - r_j + m)$ per ogni $i, j$
3. calcola $B = Q \Lambda Q^{\mathsf T}$ con il metodo di Jacobi ciclico (@alg:jacobi-eigen)
4. ordina gli autovalori in ordine decrescente, con i rispettivi autovettori
5. se $\lambda_k \le 0$: fermati con un errore
6. restituisci i $\lambda_j$ e $Y_k$, la cui colonna $j$ è $\sqrt{\lambda_j} \, q_j$
:::

Le righe 1 e 2 costano $O(n^2)$ operazioni e ogni passata del metodo di Jacobi costa $O(n^3)$. La funzione `MDS` del pacchetto `pca` chiama `JacobiEig` del pacchetto `examples/C1/eigen`.

```go file=examples/C5/pca/pca.go region=eym-mds
B := DoubleCentre(D)
l, V, _ := eigen.JacobiEig(B, 1e-15)
idx := make([]int, len(l))
for i := range idx {
    idx[i] = i
}
sort.Slice(idx, func(a, b int) bool { return l[idx[a]] > l[idx[b]] })
lam = make([]float64, len(l))
for i, j := range idx {
    lam[i] = l[j]
}
if k > 0 && lam[k-1] <= 0 {
    return lam, nil, ErrNegative
}
Y = make([][]float64, len(B))
for i := range Y {
    Y[i] = make([]float64, k)
    for j := 0; j < k; j++ {
        Y[i][j] = math.Sqrt(lam[j]) * V[i][idx[j]]
    }
}
```

Il test `TestMDSRecovers` colloca 12 punti casuali di $\mathbb{R}^3$ a partire dalle loro distanze al quadrato. Trova $\lambda_4 = 0$ entro $10^{-10} \lambda_1$, e i nuovi punti hanno le vecchie distanze entro $10^{-10}$.

## Venti città

Il file `cities.csv` elenca 20 grandi città su sei continenti con le loro latitudini e longitudini da GeoNames [@geonames]. Su una sfera di raggio 6371 km calcoliamo le distanze ortodromiche, ovvero le lunghezze dei cammini più brevi sulla superficie, e le eleviamo al quadrato per ottenere $D$. $D$ è una matrice di distanze euclidee?

Non lo è. La matrice $B$ ha 10 autovalori positivi, 9 negativi e l'autovalore nullo per $\mathbf{1}$. Per il @thm:eym-torgerson nessun insieme di punti in un $\mathbb{R}^k$ ha queste distanze. I due autovalori più grandi contengono il 75.07 per cento della somma dei positivi, e i tre più grandi contengono il 95.42 per cento. Il test `TestCities` verifica i segni e la quota del 75.07 per cento.

La @fig:eym-cities disegna la configurazione $Y_2$. I continenti appaiono nelle loro posizioni, ma la mappa distorce. Il piano non può contenere una sfera, quindi il metodo comprime alcune coppie e allunga altre. Londra e Lagos distano 5020 km sulla Terra e soltanto 668 km sulla mappa. Sydney e Auckland, che distano 2156 km, risultano a 3575 km. Nel secondo riquadro la maggior parte delle coppie si trova vicino alla retta di uguaglianza, mentre quelle compresse cadono ben al di sotto.

::: figure fig:eym-cities {fig=c5-eym-cities width=0.95}
Scaling classico delle 20 città a partire dalle loro distanze ortodromiche al quadrato su una sfera di raggio 6371 km. Nel primo riquadro: la configurazione $Y_2$ nel piano, con i nomi. Nel secondo riquadro: le 190 distanze nel piano rispetto alle distanze ortodromiche, con la retta di uguaglianza. Londra e Lagos, che distano 5020 km, risultano a 668 km. Sydney e Auckland, che distano 2156 km, risultano a 3575 km.
:::

Le distanze cordali, ovvero i segmenti rettilinei attraverso la Terra tra le città, si comportano diversamente. Sono distanze di punti in $\mathbb{R}^3$. Quindi $B$ ha rango 3, e lo scaling classico in dimensione 3 restituisce le distanze entro $10^{-9}$ km.

::: check chk:eym-mds
1. Calcola la doppia centratura $B$ di $D = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ e i due punti che lo scaling classico fornisce in dimensione 1.
2. Perché $B$ ha sempre autovalore 0?
3. $D$ contiene le distanze al quadrato di 100 punti di $\mathbb{R}^5$. Qual è il rango massimo possibile di $B$?
:::
