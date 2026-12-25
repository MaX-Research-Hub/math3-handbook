---
title: Soluzioni
source: content/A1-linear-algebra/14-data-pca/solutions.md
source_hash: "373cb927"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pca-data-matrix
1. La media è $(4, 2)$ e le righe di $X_c$ sono $(-2, -2)$, $(0, -1)$, $(2, 3)$. Le somme delle colonne sono $-2 + 0 + 2 = 0$ e $-2 - 1 + 3 = 0$.
2. $s_1^2 = (4 + 0 + 4)/2 = 4$ e $s_2^2 = (4 + 1 + 9)/2 = 7$.
3. Una lunghezza in mm è 10 volte la lunghezza in cm, quindi la varianza è $100 \cdot 4 = 400\ \text{mm}^2$.
:::

::: answer chk:pca-covariance
1. $X_c^{\mathsf T}X_c = \begin{bmatrix} 8 & 10 \\ 10 & 14 \end{bmatrix}$, quindi $S = \begin{bmatrix} 4 & 5 \\ 5 & 7 \end{bmatrix}$. La correlazione è $5/(2\sqrt7) \approx 0.945$.
2. No. Per il @thm:covariance-psd serve $N \ge d + 1 = 4$.
3. La correlazione sta tra $-1$ e $1$, quindi $|s_{12}| \le s_1s_2 = 2 \cdot 3 = 6$. La covarianza sta tra $-6$ e $6$, ed entrambi gli estremi si raggiungono per punti su una retta.
:::

::: answer chk:pca-principal
1. $\mathbf{w}_1 = (0, 1)$ con varianza 7 e $\mathbf{w}_2 = (1, 0)$ con varianza 3. La prima spiega $7/10 = 70\%$.
2. Lungo $(1, 0)$ la varianza è $s_1^2 = 5$. Lungo $(3, 4)/5$ è $(5 \cdot 9 + 8 \cdot 12 + 5 \cdot 16)/25 = 221/25 = 8.84$. Entrambe sono minori di 9, come dice il @thm:pca-variance.
3. $(5 + 3)/10 = 80\%$.
:::

::: answer chk:pca-svd
1. $N - 1 = 10$, quindi le varianze sono $100/10 = 10$, $25/10 = 2.5$ e $0$. La varianza totale è $12.5$.
2. Al più $\min(N - 1, d) = 2$.
3. La riga 4 di $6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T}$ è $6 \cdot \frac{2}{3\sqrt2} \cdot \frac{1}{\sqrt2}(1, 1) = (2, 2)$ e la riga 4 di $2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$ è $2 \cdot \frac{1}{\sqrt2} \cdot \frac{1}{\sqrt2}(-1, 1) = (-1, 1)$. La somma è $(1, 3)$.
:::

::: answer chk:pca-best-subspace
1. Qui $N - 1 = 20$. La retta migliore ha somma $20(2 + 0.5) = 50$ e il piano migliore $20 \cdot 0.5 = 10$.
2. I punteggi su $\mathbf{w}_3$ hanno varianza 0 e media 0, quindi sono tutti uguali a 0. Ciascun punto centrato è $z_{i1}\mathbf{w}_1 + z_{i2}\mathbf{w}_2$, un punto del piano, e la proiezione non lo sposta.
3. La distanza da quella retta è $|y_i - 5|$, quindi la somma è $9 + 1 + 0 + 9 + 1 = 20$. È $(N - 1)\,\mathbf{e}_2^{\mathsf T}S\mathbf{e}_2 = 4 \cdot 5$, cinque volte la somma minima 4.
:::

::: answer chk:pca-iris
1. $1.7\% + 0.5\% = 2.2\%$, oppure $(0.0782 + 0.0238)/4.573 \approx 2.2\%$.
2. La somma degli autovalori è la traccia. Ogni caratteristica standardizzata ha varianza 1, quindi la traccia di $R$ è $1 + 1 + 1 + 1 = 4$.
3. La media dei dodici punti è $\mathbf{0}$, poiché le somme di $\cos 30k°$ e di $\sin 30k°$ su un giro completo sono 0. Le somme $\sum\cos^2 30k°$ e $\sum\sin^2 30k°$ sono uguali, con totale 12, quindi ciascuna vale 6. La somma $\sum\cos 30k°\sin 30k° = \frac12\sum\sin 60k°$ è 0. Quindi $X_c^{\mathsf T}X_c = 6I$ e $S = \frac{6}{11}I$.
:::

## Esercizi

::: solution exr:pca-covariance-small
1. $\mathbf{m} = (2, 2)$. Le righe di $X_c$ sono $(-1, -1)$, $(0, 1)$, $(1, 0)$, quindi $X_c^{\mathsf T}X_c = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ e $S = \begin{bmatrix} 1 & 0.5 \\ 0.5 & 1 \end{bmatrix}$.
2. $\mathbf{w}_1 = (1, 1)/\sqrt2$ con varianza $1.5$ e $\mathbf{w}_2 = (-1, 1)/\sqrt2$ con varianza $0.5$. La prima spiega $1.5/2 = 75\%$.
3. $\mathbf{z}_1 = X_c\mathbf{w}_1 = (-2, 1, 1)/\sqrt2$ e $\mathbf{z}_2 = (0, 1, -1)/\sqrt2$. Il loro prodotto scalare è $(0 + 1 - 1)/2 = 0$.
:::

::: solution exr:pca-centring
1. $\mathbf{m} = (5, 13)$ e le righe di $X_c$ sono $(-3, -3)$, $(-1, 1)$, $(1, -1)$, $(3, 3)$. Entrambe le colonne hanno somma 0.
2. La matrice di centraggio ha $\frac34$ sulla diagonale e $-\frac14$ altrove. La riga 1 del prodotto con $X$ è $\frac34(2, 10) - \frac14(4 + 6 + 8, 14 + 12 + 16) = (1.5 - 4.5, 7.5 - 10.5) = (-3, -3)$ e le altre righe seguono allo stesso modo. Applicata a $X_c$, prende le medie di colonna, che sono 0, quindi non cambia nulla.
3. Entrambe le colonne di $X_c$ hanno quadrato della lunghezza 20, quindi entrambe le varianze valgono $20/3$. La covarianza è $(9 - 1 - 1 + 9)/3 = 16/3$ e $S = \frac13\begin{bmatrix} 20 & 16 \\ 16 & 20 \end{bmatrix}$.
:::

::: solution exr:pca-two-by-two
1. $\mathbf{w}_1 = (0, 1)$ con varianza 9 e $\mathbf{w}_2 = (1, 0)$ con varianza 4. La quota è $9/13 \approx 69\%$. La varianza maggiore viene prima, anche se si tratta della seconda caratteristica.
2. Il polinomio caratteristico è $\lambda^2 - 7\lambda + 6$, con radici 6 e 1. Allora $\mathbf{w}_1 = (2, 1)/\sqrt5$ e $\mathbf{w}_2 = (-1, 2)/\sqrt5$, e la quota è $6/7 \approx 86\%$.
3. Ogni versore è un autovettore con autovalore 2. Qualsiasi coppia ortonormale va bene e la quota della prima è del 50%.
:::

::: solution exr:pca-correlation
1. $r_{12} = 4/\sqrt{5 \cdot 5} = 0.8$, quindi la matrice è $\begin{bmatrix} 1 & 0.8 \\ 0.8 & 1 \end{bmatrix}$.
2. Per il primo insieme, le colonne centrate sono $(-1, 0, 1)$ e $(-2, 0, 2)$ e $r = 4/\sqrt{2 \cdot 8} = 1$. Per il secondo sono $(-1, 0, 1)$ e $(1, 0, -1)$ e $r = -1$. Entrambi gli insiemi stanno su una retta.
3. La covarianza $s_{12}$ e la deviazione standard $s_1$ diventano entrambe 10 volte più grandi e i fattori 10 si semplificano in $s_{12}/(s_1s_2)$.
:::

::: solution exr:pca-units
1. I nuovi dati centrati sono $X_cD$, quindi la nuova matrice di covarianza è $DX_c^{\mathsf T}X_cD/(N - 1) = DSD$. Il suo elemento $(j, k)$ è $c_jc_ks_{jk}$: la varianza della caratteristica $j$ viene moltiplicata per $c_j^2$ e la covarianza tra $j$ e $k$ per $c_jc_k$.
2. $DSD = \begin{bmatrix} 500 & 40 \\ 40 & 5 \end{bmatrix}$, con autovalori $(505 \pm \sqrt{251425})/2$, circa $503.2$ e $1.79$. La prima direzione è circa $(0.997, 0.080)$, con un angolo di $4.6°$ rispetto al primo asse, e spiega il $99.6\%$. L'unità ha ruotato la prima direzione da $45°$ quasi sul primo asse.
:::

::: solution exr:pca-read-shares
1. Il totale è $10$ e le quote sono 60%, 30%, 6% e 4%.
2. Due direzioni danno il 90%. Tre danno il 96%, quindi ne servono tre per arrivare al 95%.
3. Un autovalore 0 con autovettore $\mathbf{w}_4$ significa che tutti i punteggi su $\mathbf{w}_4$ sono nulli: ogni punto soddisfa $\mathbf{w}_4 \cdot (\mathbf{x}_i - \mathbf{m}) = 0$. I dati stanno in un iperpiano di $\mathbb{R}^4$ e una combinazione delle caratteristiche è costante.
:::

::: solution exr:pca-plane-cloud
1. $\mathbf{m} = (1, 2, 3)$ e le righe di $X_c$ sono $(4, 5, 2)$, $(0, 3, 6)$, $(0, -3, -6)$, $(-4, -5, -2)$. Per esempio, l'elemento $(1, 2)$ di $X_c^{\mathsf T}X_c$ è $20 + 0 + 0 + 20 = 40$.
2. $X_c(2, -2, 1) = (8 - 10 + 2, 0 - 6 + 6, 0 + 6 - 6, -8 + 10 - 2) = \mathbf{0}$. Quindi $2x - 2y + z$ ha lo stesso valore in tutti e quattro i punti, il valore $2 - 4 + 3 = 1$ nella media. Il piano è $2x - 2y + z = 1$.
3. $X_c^{\mathsf T}X_c(1, 2, 2) = (144, 288, 288)$ e $X_c^{\mathsf T}X_c(2, 1, -2) = (72, 36, -72)$, quindi gli autovalori sono 144 e 36 e il terzo è 0. Con $N - 1 = 3$: $\mathbf{w}_1 = (1, 2, 2)/3$ con varianza 48, $\mathbf{w}_2 = (2, 1, -2)/3$ con varianza 12 e $\mathbf{w}_3 = (2, -2, 1)/3$ con varianza 0. I punteggi sono $\mathbf{z}_1 = (6, 6, -6, -6)$, $\mathbf{z}_2 = (3, -3, 3, -3)$ e $\mathbf{z}_3 = \mathbf{0}$.
4. Lo fa il test `TestPlaneCloud` del pacchetto. Il programma restituisce le varianze 48, 12 e un terzo numero dell'ordine degli errori di arrotondamento, e le stesse direzioni entro gli arrotondamenti.
:::

::: solution exr:pca-standardized
1. $r = 6/(10 \cdot 1) = 0.6$ e la matrice di covarianza dei dati standardizzati è $\begin{bmatrix} 1 & 0.6 \\ 0.6 & 1 \end{bmatrix}$.
2. Grezzi: gli autovalori sono $(101 \pm \sqrt{9945})/2$, circa $100.36$ e $0.64$. La prima direzione è circa $(0.998, 0.060)$, quasi solo la prima caratteristica, con quota $99.4\%$. Standardizzati: gli autovalori sono $1.6$ e $0.4$, la prima direzione è $(1, 1)/\sqrt2$ e la sua quota è 80%.
3. Per una massa e una lunghezza le unità non sono confrontabili e il risultato grezzo dice solo che i grammi sono unità piccole; conviene dare il risultato standardizzato. Per due lunghezze in cm il risultato grezzo ha senso: la prima caratteristica varia 10 volte di più e la PCA lo dice.
:::

::: solution exr:pca-scores-svd
1. $Z = U\Sigma$, quindi $\mathbf{z}_k = \sigma_k\mathbf{u}_k$. I $\mathbf{u}_k$ sono ortonormali, quindi i $\mathbf{z}_k$ sono ortogonali con $\lVert \mathbf{z}_k \rVert = \sigma_k$. La somma degli elementi è $\mathbf{1}^{\mathsf T}X_c\mathbf{w}_k = 0$, poiché $\mathbf{1}^{\mathsf T}X_c = \mathbf{0}^{\mathsf T}$.
2. $\sigma_k^2 = 2\lambda_k$, quindi $\sigma_1 = \sqrt3$ e $\sigma_2 = 1$. Allora $\mathbf{u}_1 = \mathbf{z}_1/\sqrt3 = (-2, 1, 1)/\sqrt6$ e $\mathbf{u}_2 = \mathbf{z}_2 = (0, 1, -1)/\sqrt2$.
:::

::: solution exr:pca-two-points
1. $\mathbf{m} = (\mathbf{p} + \mathbf{q})/2$, quindi le righe di $X_c$ sono $\mathbf{a}^{\mathsf T}$ e $-\mathbf{a}^{\mathsf T}$ con $\mathbf{a} = (\mathbf{p} - \mathbf{q})/2$. Allora $X_c^{\mathsf T}X_c = 2\mathbf{a}\mathbf{a}^{\mathsf T}$ e con $N - 1 = 1$ si ha $S = 2\mathbf{a}\mathbf{a}^{\mathsf T} = \frac12(\mathbf{p} - \mathbf{q})(\mathbf{p} - \mathbf{q})^{\mathsf T}$.
2. $S$ ha rango uno. Il suo autovettore con autovalore positivo è $\mathbf{w}_1 = (\mathbf{p} - \mathbf{q})/\lVert \mathbf{p} - \mathbf{q} \rVert$ e $S\mathbf{w}_1 = \frac12\lVert \mathbf{p} - \mathbf{q} \rVert^2\mathbf{w}_1$. La varianza è $\frac12\lVert \mathbf{p} - \mathbf{q} \rVert^2$.
3. La retta $\mathbf{m} + t\mathbf{w}_1$, cioè la retta per $\mathbf{p}$ e $\mathbf{q}$. La sua somma delle distanze al quadrato è 0.
:::

::: solution exr:pca-best-line-small
1. $\mathbf{m} = (1.5, 1.5)$ e le righe di $X_c$ sono $(-1.5, -1.5)$, $(-0.5, 0.5)$, $(0.5, -0.5)$, $(1.5, 1.5)$. Quindi $X_c^{\mathsf T}X_c = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$, con autovalori 9 e 1 e $\mathbf{w}_1 = (1, 1)/\sqrt2$. Le varianze sono 3 e $\frac13$. La retta migliore è $y = x$ e per l'@eq:pca-best-sum la somma delle distanze al quadrato è $(N - 1)\lambda_2 = 3 \cdot \frac13 = 1$.
2. La pendenza è $4/5 = 0.8$, quindi la retta di regressione è $y = 1.5 + 0.8(x - 1.5) = 0.3 + 0.8x$. Gli scarti sono $-0.3$, $0.9$, $-0.9$, $0.3$, con somma dei quadrati $1.8$.
3. Gli scarti verticali rispetto a $y = x$ sono $0, 1, -1, 0$, con somma dei quadrati 2, più di 1.8. Le distanze perpendicolari dalla retta di regressione hanno somma dei quadrati $1.8/1.64 \approx 1.10$, più di 1.
:::

::: solution exr:pca-reconstruct
1. I prodotti $z_{i1}\mathbf{w}_1$ sono $(-3, -3)$, $(-1, -1)$, $(0, 0)$, $(2, 2)$, $(2, 2)$. Aggiungendo la media, i nuovi punti sono $(1, 2)$, $(3, 4)$, $(4, 5)$, $(6, 7)$, $(6, 7)$.
2. Il quarto punto passa da $(5, 8)$ a $(6, 7)$ e il quinto da $(7, 6)$ a $(6, 7)$, ciascuno con distanza al quadrato 2. La somma è 4, che è $(N - 1)\lambda_2 = 4 \cdot 1$.
3. I primi tre punti non si muovono. I loro secondi punteggi sono 0: stanno sulla retta migliore $y = x + 1$.
:::

::: solution exr:pca-covariance-psd
1. Vedi il @thm:covariance-psd: $S^{\mathsf T} = S$ e $\mathbf{w}^{\mathsf T}S\mathbf{w} = \lVert X_c\mathbf{w} \rVert^2/(N - 1) \ge 0$.
2. Una matrice semidefinita positiva è invertibile esattamente quando è definita positiva, poiché entrambe le condizioni significano che 0 non è un autovalore. Per il teorema ciò vale quando lo spazio nullo di $X_c$ è $\{\mathbf{0}\}$, cioè quando $\operatorname{rank} X_c = d$. Il rango è al massimo $N - 1$, perché le colonne stanno nel sottospazio dei vettori con somma 0. Se $N \le d$, allora $\operatorname{rank} X_c \le N - 1 < d$ e $S$ è singolare.
3. Se $S\mathbf{w} = \mathbf{0}$, allora $\lVert X_c\mathbf{w} \rVert^2 = (N - 1)\mathbf{w}^{\mathsf T}S\mathbf{w} = 0$, quindi $X_c\mathbf{w} = \mathbf{0}$. I suoi elementi sono $(\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}$, quindi ogni punto sta nell'iperpiano. Viceversa, se tutti questi elementi sono 0, allora $X_c\mathbf{w} = \mathbf{0}$ e $S\mathbf{w} = X_c^{\mathsf T}X_c\mathbf{w}/(N - 1) = \mathbf{0}$.
:::

::: solution exr:pca-trace
1. L'elemento diagonale $j$ di $X_c^{\mathsf T}X_c$ è la quadrato della lunghezza della colonna $j$ di $X_c$. La somma su $j$ è la somma dei quadrati di tutti gli elementi, $\lVert X_c \rVert_F^2$. La traccia è anche la somma degli autovalori, vedi il Capitolo 8.
2. La media delle righe $Q^{\mathsf T}\mathbf{x}_i$ è $Q^{\mathsf T}\mathbf{m}$, quindi i dati centrati sono $X_cQ$. La loro matrice di covarianza è $Q^{\mathsf T}X_c^{\mathsf T}X_cQ/(N - 1) = Q^{\mathsf T}SQ$. Allora $\operatorname{tr}(Q^{\mathsf T}SQ) = \operatorname{tr}(SQQ^{\mathsf T}) = \operatorname{tr} S$, per $\operatorname{tr}(AB) = \operatorname{tr}(BA)$.
:::

::: solution exr:pca-regression-slopes
1. La direzione $(1, \mu)$ è un autovettore: $a + b\mu = \lambda$ e $b + c\mu = \lambda\mu$. Moltiplica la prima equazione per $\mu$ e sottrai la seconda: $a\mu + b\mu^2 - b - c\mu = 0$. La prima direzione ha $\lambda = \lambda_1 > a$, poiché $\lambda_1 \ge \mathbf{e}_1^{\mathsf T}S\mathbf{e}_1 = a$ con uguaglianza solo per $b = 0$. Quindi $\mu = (\lambda_1 - a)/b > 0$, la radice positiva.
2. Sia $f(\mu) = b\mu^2 + (a - c)\mu - b$. Allora $f(b/a) = b(b^2 - ac)/a^2 \le 0$ e $f(c/b) = (ac - b^2)/b \ge 0$, poiché $b^2 \le ac$ per la disuguaglianza di Cauchy-Schwarz. Il grafico di $f$ è una parabola con concavità verso l'alto e $f(0) = -b < 0$, quindi la sua radice positiva sta tra $b/a$ e $c/b$.
3. Le tre pendenze sono uguali esattamente quando $b^2 = ac$, cioè quando la correlazione è 1 e i punti stanno su una retta.
:::

::: solution exr:pca-uncorrelated
1. La matrice di covarianza delle nuove caratteristiche è $Q^{\mathsf T}SQ$. Se sono non correlate, è una matrice diagonale $D$. Allora $SQ = QD$ e la colonna $j$ dice $S\mathbf{q}_j = d_j\mathbf{q}_j$.
2. Se gli autovalori sono distinti, ogni autospazio è una retta, quindi ogni autovettore unitario è $\pm\mathbf{w}_k$ per un certo $k$. I $\mathbf{q}_j$ sono $d$ autovettori unitari distinti, quindi sono i $\pm\mathbf{w}_k$ in qualche ordine.
3. I dodici punti sulla circonferenza della @fig:pca-fails hanno $S = \frac{6}{11}I$. Ogni coppia ortonormale di assi dà caratteristiche non correlate, per esempio gli assi a $30°$ e $120°$, mentre un programma potrebbe restituire $\mathbf{e}_1$ e $\mathbf{e}_2$.
:::

::: solution exr:pca-eigenfaces
1. $X_c^{\mathsf T}X_c\mathbf{w} = X_c^{\mathsf T}(X_cX_c^{\mathsf T}\mathbf{u})/\sqrt{\mu} = \mu X_c^{\mathsf T}\mathbf{u}/\sqrt{\mu} = \mu\mathbf{w}$ e $\lVert \mathbf{w} \rVert^2 = \mathbf{u}^{\mathsf T}X_cX_c^{\mathsf T}\mathbf{u}/\mu = 1$. La matrice $N \times N$ ha $N^2$ elementi al posto di $d^2$ e $N$ autovettori al posto di $d$. È la relazione $\mathbf{w}_k = X_c^{\mathsf T}\mathbf{u}_k/\sigma_k$ della SVD.
2. Le immagini centrate sono vicine a combinazioni delle immagini centrate $F$ e $G$, quindi due varianze spiccano e le altre sono al livello del rumore. Le prime due direzioni, disegnate come immagini, sono combinazioni del disco e della barra, e il sottospazio che generano è vicino a quello generato dalle due.
3. Un volto viene centrato e sostituito dai suoi punteggi sulle prime $k$ direzioni, un vettore breve. Una nuova immagine viene riconosciuta come la persona i cui punteggi memorizzati sono più vicini; se l'immagine è lontana dal sottospazio generato dalle direzioni, non è un volto [@turk1991].
:::

::: solution exr:pca-history
1. L'ellissoide è l'ellissoide di covarianza $\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$ della @sec:covariance, oppure un suo multiplo, centrato nella media; i suoi assi sono lungo $\mathbf{w}_1$, $\mathbf{w}_2$, $\mathbf{w}_3$. Per il @thm:best-subspace con $k = 2$, il piano migliore per la media è generato da $\mathbf{w}_1$ e $\mathbf{w}_2$, quindi è perpendicolare all'asse più corto $\mathbf{w}_3$.
2. Per l'@eq:pca-distance, per un versore $\mathbf{w}$ la somma delle distanze al quadrato dalla retta di $\mathbf{w}$ è $\lVert X_c \rVert_F^2 - \lVert X_c\mathbf{w} \rVert^2$. Il primo termine non dipende da $\mathbf{w}$, quindi la somma delle distanze minima e la varianza massima $\lVert X_c\mathbf{w} \rVert^2/(N - 1)$ si ottengono con lo stesso $\mathbf{w}$.
3. Le correlazioni sono le covarianze dei dati standardizzati. Le due risposte differiscono quando le caratteristiche hanno unità diverse o varianze di grandezze diverse, come mostrano i risultati grezzi e standardizzati sui dati iris.
:::

## Suggerimenti

::: hint exr:pca-covariance-psd
Per il punto 3, $\mathbf{w}^{\mathsf T}S\mathbf{w} = 0$ impone $X_c\mathbf{w} = \mathbf{0}$, e gli elementi di $X_c\mathbf{w}$ sono i numeri $\mathbf{w} \cdot (\mathbf{x}_i - \mathbf{m})$.
:::

::: hint exr:pca-trace
Per il punto 2, prima centra i dati: la media delle nuove righe è $Q^{\mathsf T}\mathbf{m}$. Poi usa $\operatorname{tr}(AB) = \operatorname{tr}(BA)$.
:::

::: hint exr:pca-regression-slopes
Scrivi l'equazione dell'autovettore $S(1, \mu) = \lambda(1, \mu)$ come due equazioni ed elimina $\lambda$. Per il punto 2, valuta il polinomio di secondo grado in $b/a$ e in $c/b$.
:::

::: hint exr:pca-uncorrelated
Caratteristiche non correlate significano che $Q^{\mathsf T}SQ$ è diagonale. Moltiplica per $Q$ a sinistra.
:::

::: hint exr:pca-eigenfaces
Moltiplica $X_cX_c^{\mathsf T}\mathbf{u} = \mu\mathbf{u}$ a sinistra per $X_c^{\mathsf T}$.
:::

::: hint exr:pca-history
Confronta il problema della retta più vicina con quello della varianza massima attraverso l'@eq:pca-distance, sommato sui punti.
:::
