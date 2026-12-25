---
title: Esercizi
source: content/A1-linear-algebra/14-data-pca/exercises.md
source_hash: "c5d0c6d5"
translator: agent
reviewed_by: ""
---

::: exercise exr:pca-covariance-small {level=1}
Prendi i tre punti $(1, 1)$, $(2, 3)$, $(3, 2)$.

1. Calcola la media, i dati centrati $X_c$ e la matrice di covarianza $S$.
2. Trova le direzioni principali, le varianze lungo di esse e la quota della prima.
3. Trova i punteggi $\mathbf{z}_1$ e $\mathbf{z}_2$, e verifica che $\mathbf{z}_1 \cdot \mathbf{z}_2 = 0$.
:::

::: exercise exr:pca-centring {level=1}
Sia $X = \begin{bmatrix} 2 & 10 \\ 4 & 14 \\ 6 & 12 \\ 8 & 16 \end{bmatrix}$.

1. Trova $\mathbf{m}$ e $X_c$, e verifica che le colonne di $X_c$ hanno somma 0.
2. Scrivi la matrice di centraggio $I - \frac14\mathbf{1}\mathbf{1}^{\mathsf T}$, e verifica che trasforma $X$ in $X_c$ e $X_c$ in sé stessa.
3. Calcola le varianze delle due caratteristiche e la matrice di covarianza.
:::

::: exercise exr:pca-two-by-two {level=1}
Trova le direzioni principali, le varianze lungo di esse e la quota della prima direzione per ciascuna matrice di covarianza.

1. $\begin{bmatrix} 4 & 0 \\ 0 & 9 \end{bmatrix}$
2. $\begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$
3. $\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}$
:::

::: exercise exr:pca-correlation {level=1}
1. Calcola la matrice delle correlazioni dei cinque punti dell'@ex:pca-five-points.
2. Calcola la correlazione dei punti $(1, 2)$, $(2, 4)$, $(3, 6)$, e dei punti $(1, 3)$, $(2, 2)$, $(3, 1)$.
3. Dimostra che la correlazione di due caratteristiche non cambia quando misuri una di esse in millimetri invece che in centimetri.
:::

::: exercise exr:pca-units {level=1}
Moltiplica la caratteristica $j$ di una matrice dei dati per il numero $c_j > 0$, per ogni $j$, in modo che i nuovi dati siano $XD$ con $D = \operatorname{diag}(c_1, \dots, c_d)$.

1. Dimostra che la nuova matrice di covarianza è $DSD$. Come cambiano le varianze e le covarianze?
2. Misura la prima coordinata dei cinque punti in mm, con la seconda in cm: $D = \operatorname{diag}(10, 1)$. Trova la nuova $S$, la sua prima direzione principale e la quota di quella direzione.
:::

::: exercise exr:pca-read-shares {level=1}
La matrice di covarianza di un insieme di dati con quattro caratteristiche ha autovalori $6$, $3$, $0.6$ e $0.4$.

1. Calcola la varianza totale e la quota di ciascuna direzione.
2. Quante direzioni tieni per il 90% della varianza? Per il 95%?
3. Supponiamo che l'ultimo autovalore fosse 0 invece di $0.4$. Che cosa ci direbbe questo sui dati?
:::

::: exercise exr:pca-plane-cloud {level=2 compute=true}
Prendi i quattro punti $(5, 7, 5)$, $(1, 5, 9)$, $(1, -1, -3)$, $(-3, -3, 1)$ in $\mathbb{R}^3$.

1. Calcola la media e $X_c$, e dimostra che $X_c^{\mathsf T}X_c = \begin{bmatrix} 32 & 40 & 16 \\ 40 & 68 & 56 \\ 16 & 56 & 80 \end{bmatrix}$.
2. Dimostra che $(2, -2, 1)$ appartiene allo spazio nullo di $X_c$. Quale piano contiene i quattro punti?
3. Verifica che $(1, 2, 2)$ e $(2, 1, -2)$ sono autovettori di $X_c^{\mathsf T}X_c$. Dai le direzioni principali, le varianze e i punteggi.
4. Esegui la funzione `PCA` del pacchetto Go sui quattro punti, e confronta.
:::

::: exercise exr:pca-standardized {level=2}
Due caratteristiche hanno varianze 100 e 1 e covarianza 6.

1. Calcola la correlazione e la matrice di covarianza dei dati standardizzati.
2. Trova la prima direzione principale e la sua quota per i dati grezzi e per i dati standardizzati.
3. Quale risposta daresti se la prima caratteristica è una massa in grammi e la seconda una lunghezza in metri? Se entrambe sono lunghezze in cm?
:::

::: exercise exr:pca-scores-svd {level=2}
Sia $X_c = U\Sigma W^{\mathsf T}$ una SVD sottile dei dati centrati.

1. Dimostra che i vettori dei punteggi $\mathbf{z}_1, \dots, \mathbf{z}_d$ sono ortogonali, che $\lVert \mathbf{z}_k \rVert = \sigma_k$, e che le componenti di ciascun $\mathbf{z}_k$ hanno somma 0.
2. Per i tre punti dell'@exr:pca-covariance-small, trova $\sigma_1$, $\sigma_2$, $\mathbf{u}_1$ e $\mathbf{u}_2$.
:::

::: exercise exr:pca-two-points {level=2}
Siano i dati due punti $\mathbf{p} \ne \mathbf{q}$ in $\mathbb{R}^d$.

1. Trova $X_c$ e dimostra che $S = \frac12(\mathbf{p} - \mathbf{q})(\mathbf{p} - \mathbf{q})^{\mathsf T}$.
2. Trova la direzione principale con varianza positiva, e quella varianza.
3. Qual è la retta migliore del @thm:best-subspace e della @prop:pca-through-mean?
:::

::: exercise exr:pca-best-line-small {level=2}
Prendi i quattro punti $(0, 0)$, $(1, 2)$, $(2, 1)$, $(3, 3)$.

1. Trova la retta migliore della PCA e la somma dei quadrati delle distanze dalla retta.
2. Trova la retta di regressione di $y$ su $x$ e la somma dei quadrati degli scarti verticali.
3. Trova la somma dei quadrati degli scarti verticali rispetto alla retta della PCA, e la somma dei quadrati delle distanze perpendicolari rispetto alla retta di regressione.
:::

::: exercise exr:pca-reconstruct {level=2}
Tieni una direzione per i cinque punti dell'@ex:pca-five-points.

1. Sostituisci ogni punto centrato con $z_{i1}\mathbf{w}_1$, riaggiungi la media, ed elenca i cinque nuovi punti.
2. Calcola la somma dei quadrati delle distanze tra i punti vecchi e quelli nuovi, e confrontala con l'@eq:pca-best-sum.
3. Quali punti vecchi non si muovono? Perché?
:::

::: exercise exr:pca-covariance-psd {level=3 lean=true}
Sia $X$ una matrice dei dati $N \times d$ con matrice di covarianza $S$.

1. Dimostra che $S$ è simmetrica e semidefinita positiva.
2. Dimostra che $S$ è invertibile se e solo se $\operatorname{rank} X_c = d$, e che $S$ è singolare quando $N \le d$.
3. Dimostra che $S\mathbf{w} = \mathbf{0}$ se e solo se tutti i punti stanno nell'iperpiano affine $\{\mathbf{x} : \mathbf{w} \cdot (\mathbf{x} - \mathbf{m}) = 0\}$, per $\mathbf{w} \ne \mathbf{0}$.
:::

::: exercise exr:pca-trace {level=3 lean=true}
1. Dimostra che la varianza totale soddisfa $\operatorname{tr} S = \lVert X_c \rVert_F^2/(N - 1) = \lambda_1 + \dots + \lambda_d$.
2. Sia $Q$ una matrice ortogonale $d \times d$. I dati $XQ$ hanno righe $Q^{\mathsf T}\mathbf{x}_i$: gli stessi punti in nuovi assi ortonormali. Dimostra che la sua matrice di covarianza è $Q^{\mathsf T}SQ$, e che la sua varianza totale è $\operatorname{tr} S$.
:::

::: exercise exr:pca-regression-slopes {level=3}
Siano due caratteristiche con matrice di covarianza $S = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ con $b > 0$.

1. Dimostra che la pendenza $\mu$ della retta migliore della PCA soddisfa $b\mu^2 + (a - c)\mu - b = 0$.
2. Dimostra che $b/a \le \mu \le c/b$: la pendenza è compresa tra la pendenza della retta di regressione di $y$ su $x$ e la pendenza, nello stesso piano, della retta di regressione di $x$ su $y$.
3. Quando sono uguali le tre pendenze?
:::

::: exercise exr:pca-uncorrelated {level=3}
Sia $Q = [\mathbf{q}_1 \cdots \mathbf{q}_d]$ una matrice ortogonale, e supponi che le nuove caratteristiche $X_c\mathbf{q}_1, \dots, X_c\mathbf{q}_d$ siano non correlate.

1. Dimostra che ciascun $\mathbf{q}_j$ è un autovettore di $S$.
2. Dimostra che se gli autovalori di $S$ sono distinti, i $\mathbf{q}_j$ sono le direzioni principali, a meno di segno e ordine.
3. Dai un esempio con autovalori uguali in cui caratteristiche non correlate derivano da assi diversi da quelli che restituisce un programma.
:::

::: exercise exr:pca-eigenfaces {level=4 compute=true source=turk1991}
Turk e Pentland hanno applicato la PCA a immagini di volti. Ogni immagine è una riga di $X$, con una caratteristica per ogni pixel, quindi $d$ è molto più grande di $N$.

1. Sia $\mathbf{u}$ un autovettore unitario della matrice $N \times N$ $X_cX_c^{\mathsf T}$ con autovalore $\mu > 0$. Dimostra che $\mathbf{w} = X_c^{\mathsf T}\mathbf{u}/\sqrt{\mu}$ è un autovettore unitario di $X_c^{\mathsf T}X_c$ con lo stesso autovalore. Perché questa strada è più conveniente quando $d \gg N$?
2. In Go, genera $N = 40$ immagini di $32 \times 32$ pixel: l'immagine $i$ è $a_iF + b_iG + E_i$, dove $F$ è un disco luminoso, $G$ una barra orizzontale, $a_i$ e $b_i$ sono numeri casuali, ed $E_i$ è un piccolo rumore casuale. Esegui `PCA`. Quante varianze spiccano? Disegna $\mathbf{w}_1$ e $\mathbf{w}_2$ come immagini.
3. Leggi come Turk e Pentland riconoscono un volto dai punteggi sulle prime direzioni, e descrivi il metodo in un paragrafo.
:::

::: exercise exr:pca-history {level=4 source=pearson1901}
Leggi l'articolo di Pearson [@pearson1901] e le prime sezioni dell'articolo di Hotelling [@hotelling1933].

1. Pearson trovò la retta e il piano migliori in $\mathbb{R}^3$ a partire dagli assi di un ellissoide. Quale matrice di questo capitolo dà quell'ellissoide? Dimostra con il @thm:best-subspace che il piano migliore è perpendicolare a $\mathbf{w}_3$.
2. Hotelling cercò la combinazione delle variabili con la varianza massima. Spiega con l'@eq:pca-distance perché i due problemi hanno la stessa risposta.
3. Hotelling lavorò con le correlazioni, Pearson con le coordinate così come sono. Usa la @sec:iris per spiegare quando la differenza conta.
:::

## Parliamone

- Spiega a un compagno, con i cinque punti e un disegno, perché la direzione di varianza massima e la retta più vicina ai punti coincidono. Poi lascia che il tuo compagno ti spieghi perché la retta di regressione è una retta diversa.
- Prendi un insieme di dati che conosci, come i voti di una classe in diverse materie. Indovina la prima direzione principale prima di calcolarla. Che cosa significherebbe il suo punteggio?
- Discuti quando standardizzare prima della PCA e quando no. Trova un esempio in cui la standardizzazione nasconde qualcosa di importante.
- Un piccolo progetto: raccogli le altezze e le aperture delle braccia di dieci persone, esegui `PCA` in Go, e confronta la retta migliore con la retta di regressione. Quale retta useresti per prevedere l'apertura delle braccia dall'altezza?
