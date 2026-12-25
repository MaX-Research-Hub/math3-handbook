---
title: La PCA con la SVD
source: content/A1-linear-algebra/14-data-pca/04-pca-svd.md
source_hash: "350571d1"
translator: agent
reviewed_by: ""
---

La matrice di covarianza è $S = X_c^{\mathsf T}X_c/(N - 1)$, e nel Capitolo 13 abbiamo trovato gli autovettori di una matrice $A^{\mathsf T}A$ nella SVD di $A$. Quindi le direzioni principali derivano dalla SVD dei dati centrati, e $S$ non serve.

::: theorem thm:pca-svd (La PCA con la SVD)
Siano $X_c$ i dati centrati di una matrice dei dati $N \times d$, con decomposizione ai valori singolari $X_c = U\Sigma W^{\mathsf T}$ e valori singolari $\sigma_1 \ge \sigma_2 \ge \dots$. Allora:

1. le colonne $\mathbf{w}_1, \dots, \mathbf{w}_d$ di $W$ sono direzioni principali dei dati;
2. la varianza lungo $\mathbf{w}_k$ è $\lambda_k = \sigma_k^2/(N - 1)$, con $\sigma_k = 0$ per $k > \min(N, d)$;
3. la matrice dei punteggi è $Z = X_cW = U\Sigma$, quindi i punteggi sulla direzione $k$ sono $\mathbf{z}_k = \sigma_k\mathbf{u}_k$.
:::

::: proof
Poiché $U^{\mathsf T}U = I$,
$$ S = \frac{1}{N - 1}W\Sigma^{\mathsf T}U^{\mathsf T}U\Sigma W^{\mathsf T} = W\Bigl(\frac{1}{N - 1}\Sigma^{\mathsf T}\Sigma\Bigr)W^{\mathsf T} . $$
La matrice tra parentesi è diagonale, con elementi $\sigma_k^2/(N - 1)$ in ordine decrescente, e $W$ è ortogonale. Quindi questa è una decomposizione spettrale di $S$, e seguono i punti 1 e 2. Per il punto 3, $X_cW = U\Sigma W^{\mathsf T}W = U\Sigma$, e la colonna $k$ di $U\Sigma$ è $\sigma_k\mathbf{u}_k$.
:::

::: lean thm:pca-svd
:::

Il teorema dà anche un massimo al numero di direzioni con varianza positiva. Il rango di $X_c$ è al massimo $d$ e al massimo $N - 1$, perché le sue $d$ colonne appartengono al sottospazio di $\mathbb{R}^N$ dei vettori con somma 0. Quindi al massimo $\min(N - 1, d)$ dei $\lambda_k$ sono positivi. Due punti hanno una direzione di varianza positiva, la direzione da un punto all'altro.

::: example ex:pca-five-svd
Per i cinque punti, l'@ex:pca-five-directions dà $\lambda_1 = 9$ e $\lambda_2 = 1$. Quindi $\sigma_1 = \sqrt{4 \cdot 9} = 6$ e $\sigma_2 = \sqrt{4 \cdot 1} = 2$. I vettori singolari sinistri sono i punteggi divisi per i valori singolari:
$$ \mathbf{u}_1 = \frac{\mathbf{z}_1}{6} = \frac{1}{3\sqrt2}(-3, -1, 0, 2, 2), \qquad \mathbf{u}_2 = \frac{\mathbf{z}_2}{2} = \frac{1}{\sqrt2}(0, 0, 0, 1, -1) . $$
Entrambi hanno lunghezza 1, e $X_c = 6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + 2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$.
:::

## L'algoritmo

::: algorithm alg:pca (Analisi delle componenti principali)
Dati: una matrice dei dati $X$, $N \times d$, con $N \ge 2$.

1. $\mathbf{m} \leftarrow$ la media delle righe di $X$; $X_c \leftarrow X - \mathbf{1}\mathbf{m}^{\mathsf T}$
2. calcola la SVD ridotta $X_c = U\Sigma W^{\mathsf T}$
3. $\lambda_k \leftarrow \sigma_k^2/(N - 1)$ per ogni $k$
4. $Z \leftarrow U\Sigma$, i punteggi
5. restituisci $\mathbf{m}$, le direzioni $W$, le varianze $\lambda_k$ e i punteggi $Z$
:::

In Go, la funzione `PCA` segue l'algoritmo. Chiama `Centre` e la funzione `SVD` del pacchetto `examples/A1/svd` del Capitolo 13, che calcola la SVD ridotta con il metodo di Jacobi unilaterale dell'@alg:svd-jacobi:

```go file=examples/A1/pca/pca.go region=svd
mean, xc := Centre(x)
u, sigma, w, _ := svd.SVD(xc) // xc = U Σ W^T
n := float64(len(x))
variances := make([]float64, len(sigma))
for k, s := range sigma {
    variances[k] = s * s / (n - 1)
}
```

Poi fissa i segni, come descrive il @pit:pca-sign, e calcola i punteggi:

```go file=examples/A1/pca/pca.go region=scores
scores := make(Matrix, len(u))
for i := range u {
    scores[i] = make([]float64, len(sigma))
    for k, s := range sigma {
        scores[i][k] = u[i][k] * s // the row i of U Σ
    }
}
```

I test del pacchetto eseguono `PCA` sui cinque punti e verificano la media $(4, 5)$, le varianze 9 e 1, la direzione $(1, 1)/\sqrt2$ e i punteggi dell'@ex:pca-five-directions.

## Perché non la matrice di covarianza

Potresti anche calcolare $S$ con `Covariance` e passarla a un programma per gli autovalori, come il metodo di Jacobi del Capitolo 12. Per dati di dimensione moderata, con varianze di grandezze simili, le due strade danno gli stessi numeri. La strada della SVD è migliore in due casi.

Il primo caso è l'accuratezza. Il rapporto $\lambda_1/\lambda_d$ degli autovalori di $S$ è il quadrato del rapporto $\sigma_1/\sigma_d$ dei valori singolari di $X_c$, come abbiamo trovato nella @sec:conditioning per le equazioni normali. Una varianza di circa $10^{-16}$ volte la più grande è al livello degli errori di arrotondamento negli elementi di $S$, quindi un programma per gli autovalori applicato a $S$ non ne trova nessuna cifra corretta. L'@ex:svd-lauchli lo mostra per una piccola matrice. La SVD di $X_c$ lavora con le radici quadrate, i $\sigma_k$, e trova la stessa piccola varianza con diverse cifre corrette. Le piccole varianze contano quando cerchi caratteristiche che dipendono l'una dall'altra: una varianza vicina a 0 dice che una combinazione delle caratteristiche è quasi costante.

Il secondo caso è la forma. Un insieme di $N = 100$ immagini di $64 \times 64$ pixel ha $d = 4096$ caratteristiche. Allora $S$ ha circa $1.7 \cdot 10^7$ elementi, e servono circa $Nd^2 \approx 1.7 \cdot 10^9$ moltiplicazioni per costruirla. La SVD ridotta di $X_c$ richiede solo 100 vettori singolari, e il metodo di Jacobi lavora su 100 colonne di lunghezza 4096. L'@exr:pca-eigenfaces usa questo fatto.

::: check chk:pca-svd
1. I dati centrati di 11 campioni hanno valori singolari 10, 5 e 0. Trova le varianze lungo le direzioni principali e la varianza totale.
2. Una matrice dei dati ha $N = 3$ e $d = 5$. Quante direzioni principali hanno al massimo una varianza positiva?
3. Nell'@ex:pca-five-svd, verifica che $6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + 2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$ ha la riga $(1, 3)$ in posizione 4.
:::
