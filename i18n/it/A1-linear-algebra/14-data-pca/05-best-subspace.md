---
title: Il sottospazio migliore
source: content/A1-linear-algebra/14-data-pca/05-best-subspace.md
source_hash: "3bc89d88"
translator: agent
reviewed_by: ""
---

Nel 1901 Karl Pearson si pose una domanda di geometria: quale retta è la più vicina a una nuvola di punti data [@pearson1901]? Misurò la vicinanza mediante la somma dei quadrati delle distanze perpendicolari dai punti alla retta. La stessa domanda ha senso per un piano, o per un sottospazio di dimensione qualsiasi $k$. La sua risposta è il sottospazio generato dalle prime $k$ direzioni principali, e la dimostrazione è il teorema di Eckart-Young del Capitolo 13.

Prendiamo i punti centrati $\mathbf{y}_i = \mathbf{x}_i - \mathbf{m}$, le righe di $X_c$, e un sottospazio $V$ di $\mathbb{R}^d$ di dimensione $k$. Siano le colonne della matrice $Q$ di dimensioni $d \times k$ una base ortonormale di $V$. Per la @prop:orth-projection-formula la proiezione di $\mathbf{y}$ su $V$ è $QQ^{\mathsf T}\mathbf{y}$, e per il @thm:best-approximation è il punto di $V$ più vicino a $\mathbf{y}$. Per il teorema di Pitagora,
$$ \operatorname{dist}(\mathbf{y}, V)^2 = \lVert \mathbf{y} - QQ^{\mathsf T}\mathbf{y} \rVert^2 = \lVert \mathbf{y} \rVert^2 - \lVert Q^{\mathsf T}\mathbf{y} \rVert^2 . $$ {#eq:pca-distance}
La riga $i$ della matrice $X_cQQ^{\mathsf T}$ è $(QQ^{\mathsf T}\mathbf{y}_i)^{\mathsf T}$. Quindi la somma dei quadrati delle distanze di tutti i punti è una norma di Frobenius:
$$ \sum_{i=1}^{N} \operatorname{dist}(\mathbf{y}_i, V)^2 = \lVert X_c - X_cQQ^{\mathsf T} \rVert_F^2 . $$ {#eq:pca-distance-sum}

::: theorem thm:best-subspace (Il sottospazio migliore)
Siano $X_c$ i dati centrati di una matrice dei dati $N \times d$, con le direzioni principali $\mathbf{w}_1, \dots, \mathbf{w}_d$ e le varianze $\lambda_1 \ge \dots \ge \lambda_d$. Sia $1 \le k \le d$. Tra tutti i sottospazi $V$ di $\mathbb{R}^d$ di dimensione $k$, la somma dei quadrati delle distanze delle righe di $X_c$ da $V$ è minima per $V_k = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$. La somma minima è
$$ (N - 1)(\lambda_{k+1} + \dots + \lambda_d) = \sigma_{k+1}^2 + \sigma_{k+2}^2 + \dots . $$ {#eq:pca-best-sum}
:::

::: proof
Sia $X_c = U\Sigma W^{\mathsf T}$ come nel @thm:pca-svd, con rango $r$. Per ogni $V$ di dimensione $k$, la matrice $B = X_cQQ^{\mathsf T}$ ha rango al massimo $k$, poiché $QQ^{\mathsf T}$ ha rango $k$. Se $k < r$, la parte di Frobenius del @thm:eckart-young dà
$$ \lVert X_c - B \rVert_F^2 \ge \sigma_{k+1}^2 + \dots + \sigma_r^2 . $$
Per $V = V_k$ prendiamo $Q = W_k = [\mathbf{w}_1 \cdots \mathbf{w}_k]$. Allora $X_cW_k = [\sigma_1\mathbf{u}_1 \cdots \sigma_k\mathbf{u}_k]$ per il punto 3 del @thm:pca-svd, quindi $B = \sigma_1\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{w}_k^{\mathsf T}$ è la SVD troncata di $X_c$, e la disuguaglianza diventa un'uguaglianza. Se $k \ge r$, questa $B$ è proprio $X_c$, e la somma è 0, il minimo possibile. Per l'@eq:pca-distance-sum la somma dei quadrati delle distanze è $\lVert X_c - B \rVert_F^2$, e per il punto 2 del @thm:pca-svd, $\sigma_j^2 = (N - 1)\lambda_j$.
:::

::: lean thm:best-subspace
:::

La dimostrazione mostra che cosa fa la proiezione ai dati. Sostituisci ogni punto centrato con la sua proiezione su $V_k$, descritta dai suoi $k$ punteggi. Il risultato è la matrice $X_cW_kW_k^{\mathsf T}$, la migliore approssimazione di $X_c$ di rango $k$. Conserva la varianza $\lambda_1 + \dots + \lambda_k$, e per l'@eq:pca-distance perde esattamente il resto. Distanze piccole e varianza conservata grande sono lo stesso obiettivo, visto da due lati.

Il teorema tratta sottospazi, che passano per l'origine, e i dati centrati. Una retta o un piano in posizione generale è un sottospazio affine $\mathbf{c} + V$. Il risultato successivo mostra che il migliore passa per la media, quindi centrare non fa perdere nulla.

::: proposition prop:pca-through-mean (Il sottospazio affine migliore passa per la media)
Sia $V$ un sottospazio di $\mathbb{R}^d$ e sia $\mathbf{c}$ un punto. La somma dei quadrati delle distanze di $\mathbf{x}_1, \dots, \mathbf{x}_N$ dal sottospazio affine $\mathbf{c} + V$ non è mai minore della somma dei quadrati delle distanze da $\mathbf{m} + V$, con uguaglianza solo quando $\mathbf{m}$ appartiene a $\mathbf{c} + V$.
:::

::: proof
Sia $P$ la proiezione su $V^{\perp}$. La distanza di $\mathbf{x}$ da $\mathbf{c} + V$ è $\lVert P(\mathbf{x} - \mathbf{c}) \rVert$. Scriviamo $\mathbf{x}_i - \mathbf{c} = (\mathbf{x}_i - \mathbf{m}) + (\mathbf{m} - \mathbf{c})$. Allora
$$ \sum_i \lVert P(\mathbf{x}_i - \mathbf{c}) \rVert^2 = \sum_i \lVert P(\mathbf{x}_i - \mathbf{m}) \rVert^2 + 2\Bigl(P\sum_i (\mathbf{x}_i - \mathbf{m})\Bigr) \cdot P(\mathbf{m} - \mathbf{c}) + N\lVert P(\mathbf{m} - \mathbf{c}) \rVert^2 . $$
Il termine centrale è 0 perché $\sum_i (\mathbf{x}_i - \mathbf{m}) = \mathbf{0}$. L'ultimo termine è almeno 0, ed è 0 solo quando $\mathbf{m} - \mathbf{c}$ appartiene a $V$, cioè quando $\mathbf{m}$ appartiene a $\mathbf{c} + V$.
:::

Quindi il miglior sottospazio affine di dimensione $k$ è $\mathbf{m} + V_k$. Per $k = 0$ è il singolo punto $\mathbf{m}$: la media è il punto più vicino ai dati nel senso della somma dei quadrati, come l'@ex:lsq-mean ha trovato per i numeri.

## La retta migliore e la retta di regressione

Per i cinque punti, la retta migliore è $\mathbf{m} + t\mathbf{w}_1$, la retta $y = x + 1$ per $(4, 5)$ con pendenza 1. Per l'@eq:pca-best-sum la somma dei quadrati delle distanze è $(5 - 1)\lambda_2 = 4$. L'@ex:pca-five-directions lo conferma: i secondi punteggi sono $0, 0, 0, \sqrt2, -\sqrt2$, e i loro quadrati hanno somma 4.

La retta di regressione del Capitolo 11 è una retta diversa. Per l'@eq:lsq-regression-line la sua pendenza è $s_{12}/s_1^2 = 4/5 = 0.8$, e anche questa passa per la media. Rende minima la somma dei quadrati degli scarti verticali: tale somma è 7.2 per la retta di regressione, contro 8 per la retta della PCA. Ogni scarto verticale è $\sqrt{1 + 0.8^2}$ volte la distanza perpendicolare, quindi le distanze perpendicolari dalla retta di regressione hanno somma dei quadrati $7.2/1.64 \approx 4.39$, più di 4. Ogni retta vince nella propria misura. La @fig:best-line mostra entrambe, e anche la retta di regressione di $x$ su $y$, con pendenza $5/4$.

::: figure fig:best-line {fig=a1-best-line width=0.95}
(a) I cinque punti e la retta migliore $y = x + 1$ della PCA, con le distanze perpendicolari; la somma dei loro quadrati è 4. (b) La retta di regressione $y = 0.8x + 1.8$ di $y$ su $x$, con gli scarti verticali; la somma dei loro quadrati è 7.2. La retta tratteggiata è la retta di regressione di $x$ su $y$, con pendenza $1.25$. Tutte e tre le rette passano per la media $(4, 5)$, e la retta della PCA sta tra le due rette di regressione.
:::

La scelta tra le due rette è una scelta sugli errori. La regressione suppone che $x$ sia noto esattamente e che gli errori stiano in $y$, come avverte il @pit:lsq-vertical. Se scambi i ruoli di $x$ e $y$, ottieni un'altra retta. La retta della PCA tratta entrambe le coordinate allo stesso modo, e non cambia quando le scambi. È la scelta giusta quando entrambe le coordinate hanno errori della stessa grandezza, e quando nessuna delle due è la causa dell'altra. È la scelta sbagliata quando le unità delle coordinate non sono confrontabili, poiché un cambio di unità cambia la retta (@pit:pca-units). L'@exr:pca-regression-slopes mostra che la pendenza della PCA sta sempre tra le pendenze delle due rette di regressione.

::: check chk:pca-best-subspace
1. Un insieme di dati di 21 campioni in $\mathbb{R}^3$ ha le varianze 6, 2 e 0.5 lungo le sue direzioni principali. Calcola la somma dei quadrati delle distanze dei punti centrati dalla retta migliore e dal piano migliore.
2. Supponiamo che la terza varianza nella domanda 1 sia 0 al posto di 0.5. Dimostra che le proiezioni sul piano migliore coincidono con i punti centrati.
3. Per i cinque punti, calcola la somma dei quadrati delle distanze dalla retta per la media nella direzione $(1, 0)$, e confrontala con 4.
:::
