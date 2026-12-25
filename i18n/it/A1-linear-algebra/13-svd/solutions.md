---
title: Soluzioni
source: content/A1-linear-algebra/13-svd/solutions.md
source_hash: "588bad4f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:svd-circle
1. $A^{\mathsf T}A = \begin{bmatrix} 9 & 0 \\ 0 & 4 \end{bmatrix}$, quindi i valori singolari sono 3 e 2. La lunghezza $\lVert A\mathbf{x} \rVert$ è massima in $\mathbf{x} = \pm\mathbf{e}_1$, dove $A\mathbf{x} = \pm(0, 3)$.
2. Qui $p = \min(1, 2) = 1$. $AA^{\mathsf T} = 25$, quindi $\sigma_1 = 5$, la lunghezza della riga.
3. L'ellisse ha semiassi 4 e 1, quindi la sua area è $4\pi$.
:::

::: answer chk:svd-decomposition
1. $A^{\mathsf T}A = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}$ ha autovalori 4 e 0, quindi $\sigma_1 = 2$ e $\sigma_2 = 0$. Con $\mathbf{v}_1 = (1, 1)/\sqrt2$, si ha $\mathbf{u}_1 = A\mathbf{v}_1/2 = (1, 1)/\sqrt2$. Si completa con $\mathbf{v}_2 = \mathbf{u}_2 = (-1, 1)/\sqrt2$. La forma completa è $U = V = \frac{1}{\sqrt2}\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ e $\Sigma = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$. La forma ridotta è $A = 2\mathbf{u}_1\mathbf{v}_1^{\mathsf T}$.
2. $A\mathbf{v}_2 = (-3, 1)/\sqrt2 = \sqrt5\,(-3, 1)/\sqrt{10}$, poiché $\sqrt5/\sqrt{10} = 1/\sqrt2$. Inoltre $A^{\mathsf T}\mathbf{u}_2 = (-9 + 4, 5)/\sqrt{10} = 5(-1, 1)/\sqrt{10} = \sqrt5\,(-1, 1)/\sqrt2$.
3. Gli autovalori sono $1$ e $10^{-20}$. Gli elementi di $A^{\mathsf T}A$ calcolata hanno errori di arrotondamento di circa $10^{-16}$, diecimila volte l'autovalore piccolo, quindi nessuna sua cifra sopravvive.
:::

::: answer chk:svd-reading
1. Il rango è 2. Lo spazio delle righe ha dimensione 2 e lo spazio nullo 1, entrambi in $\mathbb{R}^3$. Lo spazio delle colonne ha dimensione 2 e lo spazio nullo sinistro 3, entrambi in $\mathbb{R}^5$.
2. Lo spazio nullo sinistro è generato da $\mathbf{u}_3$. Lo spazio nullo è $\{\mathbf{0}\}$, quindi non serve nessuna colonna di $V$: entrambe corrispondono ai valori singolari positivi.
3. $|\det A| = 5 \cdot 2 \cdot 0.1 = 1$. Il valore singolare massimo di $A^{-1}$ è $1/0.1 = 10$.
:::

::: answer chk:svd-norms
1. I valori singolari sono 4, 2, 1. Quindi $\lVert A \rVert = 4$, $\lVert A \rVert_F = \sqrt{21}$ e $\kappa(A) = 4$.
2. Tutti i valori singolari sono 1, quindi $\lVert Q \rVert = 1$ e $\kappa(Q) = 1$.
3. Circa $10 - 6 = 4$ cifre.
:::

::: answer chk:svd-pinv
1. La matrice nulla di dimensione $n \times m$.
2. $A^{+} = \operatorname{diag}(\tfrac12, 0, -\tfrac15)$.
3. $B^{+}\mathbf{b} = \tfrac13(2 - 1 + 2, 2 + 2 - 1) = (1, 1)$, e $B(1, 1) = (2, 1, 1) = \mathbf{b}$. Qui $\mathbf{b}$ appartiene allo spazio delle colonne, poiché $b_1 = b_2 + b_3$.
:::

::: answer chk:svd-low-rank
1. Nella norma spettrale $\sigma_3 = 1$, mentre nella norma di Frobenius $\sqrt{1 + 0.25} \approx 1.118$.
2. Entrambi i valori singolari sono 5, quindi il @thm:eckart-young dà la stima $\sigma_2 = 5$. La matrice migliore non è unica: $B = 5\mathbf{w}\mathbf{w}^{\mathsf T}$ ha errore $\lVert 5(I - \mathbf{w}\mathbf{w}^{\mathsf T}) \rVert = 5$ per ogni versore $\mathbf{w}$.
3. $k(m + n + 1)$ numeri: $k$ vettori di lunghezza $m$, $k$ di lunghezza $n$ e $k$ valori singolari.
:::

::: answer chk:svd-picture
1. $10 \cdot 257 = 2570$ numeri, circa il 15.7% di $128^2 = 16384$.
2. Il rango è 1, a meno che l'immagine non sia tutta nera. In tal caso $A_1 = A$, con errore 0.
3. Tutti gli elementi sono positivi e di grandezza simile, quindi $A$ è vicina alla matrice di rango uno i cui elementi sono tutti uguali al valore medio di grigio. Con $\mathbf{x} = \mathbf{y} = (1, \dots, 1)/\sqrt{128}$, si ha $\sigma_1 \ge \mathbf{y}^{\mathsf T}A\mathbf{x}$, che vale 128 volte la media, mentre $\lVert A \rVert_F$ è 128 volte la radice quadrata della media dei quadrati degli elementi. I due valori sono vicini quando gli elementi variano poco.
:::

## Esercizi

::: solution exr:svd-two-by-two
$A^{\mathsf T}A = \begin{bmatrix} 5 & 3 \\ 3 & 5 \end{bmatrix}$ ha autovalori 8 e 2, con $\mathbf{v}_1 = (1, 1)/\sqrt2$ e $\mathbf{v}_2 = (-1, 1)/\sqrt2$. Quindi $\sigma_1 = 2\sqrt2$ e $\sigma_2 = \sqrt2$. Inoltre $A\mathbf{v}_1 = (4, 0)/\sqrt2 = 2\sqrt2\,\mathbf{e}_1$ e $A\mathbf{v}_2 = (0, 2)/\sqrt2 = \sqrt2\,\mathbf{e}_2$, quindi $\mathbf{u}_1 = \mathbf{e}_1$ e $\mathbf{u}_2 = \mathbf{e}_2$:
$$ A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 2\sqrt2 & 0 \\ 0 & \sqrt2 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
L'ellisse ha il suo asse maggiore, di semilunghezza $2\sqrt2$, lungo l'asse $x$ e il suo asse minore, di semilunghezza $\sqrt2$, lungo l'asse $y$.
:::

::: solution exr:svd-rank-one
1. $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 2 & 4 \end{bmatrix}$. Tutte le righe sono multipli di $(1, 2)$, quindi il rango è 1.
2. $A = \lVert \mathbf{a} \rVert\,\lVert \mathbf{b} \rVert\,\frac{\mathbf{a}}{\lVert \mathbf{a} \rVert}\frac{\mathbf{b}^{\mathsf T}}{\lVert \mathbf{b} \rVert}$, quindi $\sigma_1 = \lVert \mathbf{a} \rVert\,\lVert \mathbf{b} \rVert = 3\sqrt5$, $\mathbf{u}_1 = (1, 2, 2)/3$ e $\mathbf{v}_1 = (1, 2)/\sqrt5$.
3. $\mathbf{v}_2 = (-2, 1)/\sqrt5$. Per $U$ serve una base ortonormale del piano $x + 2y + 2z = 0$, per esempio $\mathbf{u}_2 = (2, -1, 0)/\sqrt5$ e $\mathbf{u}_3 = (2, 4, -5)/(3\sqrt5)$, il prodotto vettoriale tra $3\mathbf{u}_1$ e $\sqrt5\,\mathbf{u}_2$ diviso per la sua lunghezza.
:::

::: solution exr:svd-diagonal
1. $A^{\mathsf T}A = \operatorname{diag}(9, 25)$, quindi $\sigma_1 = 5$ con $\mathbf{v}_1 = \mathbf{e}_2$, e $\sigma_2 = 3$ con $\mathbf{v}_2 = \mathbf{e}_1$. Allora $\mathbf{u}_1 = A\mathbf{e}_2/5 = -\mathbf{e}_2$ e $\mathbf{u}_2 = \mathbf{e}_1$:
$$ A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}\begin{bmatrix} 5 & 0 \\ 0 & 3 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
2. $A^{\mathsf T}A = \operatorname{diag}(1, 4)$, quindi $\sigma_1 = 2$ con $\mathbf{v}_1 = \mathbf{e}_2$, e $\sigma_2 = 1$ con $\mathbf{v}_2 = \mathbf{e}_1$. Allora $\mathbf{u}_1 = A\mathbf{e}_2/2 = -\mathbf{e}_1$ e $\mathbf{u}_2 = A\mathbf{e}_1 = \mathbf{e}_2$:
$$ A = \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
:::

::: solution exr:svd-read
1. Il rango è 2. Per il @thm:svd-rank, $\mathbf{v}_1, \mathbf{v}_2$ è una base dello spazio delle righe, $\mathbf{v}_3$ dello spazio nullo, $\mathbf{u}_1, \mathbf{u}_2$ dello spazio delle colonne e $\mathbf{u}_3, \mathbf{u}_4$ dello spazio nullo sinistro.
2. $\lVert A \rVert = 6$ e $\lVert A \rVert_F = \sqrt{36 + 4} = 2\sqrt{10}$.
3. $A\mathbf{x} = \mathbf{0}$ esattamente per $\mathbf{x} = c\,\mathbf{v}_3$. Poiché $A\mathbf{v}_1 = 6\mathbf{u}_1$, le soluzioni di $A\mathbf{x} = \mathbf{u}_1$ sono $\mathbf{x} = \mathbf{v}_1/6 + c\,\mathbf{v}_3$. Il vettore $\mathbf{u}_3$ è ortogonale allo spazio delle colonne e non è nullo, quindi $A\mathbf{x} = \mathbf{u}_3$ non ha soluzioni.
:::

::: solution exr:svd-norm-condition
1. $A^{\mathsf T}A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$ ha polinomio caratteristico $\lambda^2 - 3\lambda + 1$ e autovalori $(3 \pm \sqrt5)/2$. Poiché $\varphi^2 = (6 + 2\sqrt5)/4 = (3 + \sqrt5)/2$ e $\varphi^{-2} = (3 - \sqrt5)/2$, i valori singolari sono $\varphi \approx 1.618$ e $1/\varphi \approx 0.618$.
2. $\lVert A \rVert = \varphi$, $\kappa(A) = \varphi^2 \approx 2.618$ e $\lVert A \rVert_F = \sqrt{1 + 1 + 1} = \sqrt3$. Verifica: $\varphi^2 + \varphi^{-2} = 3$.
3. Un autovalore indica solo come $A$ agisce sui suoi autovettori. Lo scorrimento lascia ferma la retta di $\mathbf{e}_1$, quindi l'autovalore è 1, ma dilata altre direzioni, come $\mathbf{v}_1$, fino a $\varphi$. Il prodotto dei valori singolari è $\det A = 1$, come per gli autovalori.
:::

::: solution exr:svd-pinv-small
1. $A = \mathbf{e}_1\mathbf{e}_1^{\mathsf T}$ con $\sigma_1 = 1$, quindi $A^{+} = \mathbf{e}_1\mathbf{e}_1^{\mathsf T} = A$, e $AA^{+}A = A^3 = A$.
2. $\sigma_1 = \sqrt2$, $\mathbf{u}_1 = (1, 1)/\sqrt2$ e $v_1 = 1$. Quindi $A^{+} = v_1\mathbf{u}_1^{\mathsf T}/\sqrt2 = \begin{bmatrix} \tfrac12 & \tfrac12 \end{bmatrix}$, e $AA^{+}A = A \cdot 1 = A$.
3. $\sigma_1 = 3$, $u_1 = 1$ e $\mathbf{v}_1 = (1, 2, 2)/3$. Quindi $A^{+} = (1, 2, 2)^{\mathsf T}/9$, $AA^{+} = 9/9 = 1$, e $AA^{+}A = A$.
4. $\sigma_1 = 2$ e $\mathbf{u}_1 = \mathbf{v}_1 = (1, 1)/\sqrt2$, quindi $A^{+} = \tfrac12\mathbf{v}_1\mathbf{u}_1^{\mathsf T} = A/4$. Poiché $A^2 = 2A$, si ha $AA^{+}A = A^3/4 = 4A/4 = A$.
:::

::: solution exr:svd-symmetric
1. $A^{\mathsf T}A = A^2 = Q\Lambda^2Q^{\mathsf T}$ ha autovalori $\lambda_i^2$, quindi $\sigma_i = \sqrt{\lambda_i^2} = |\lambda_i|$, dopo l'ordinamento.
2. Ordina gli autovalori in modo che $|\lambda_1| \ge \dots \ge |\lambda_n|$ e sia $S$ la matrice diagonale con $s_i = -1$ se $\lambda_i < 0$ e $s_i = 1$ altrimenti. Allora $\Lambda = S|\Lambda|$ e $A = (QS)|\Lambda|Q^{\mathsf T}$ è una SVD, poiché $QS$ è ortogonale. Possiamo prendere $U = V = Q$ quando nessun autovalore è negativo, cioè quando $A$ è semidefinita positiva.
3. $\lambda_1 = 3$ con $\mathbf{q}_1 = (1, 1)/\sqrt2$ e $\lambda_2 = -1$ con $\mathbf{q}_2 = (1, -1)/\sqrt2$. I valori singolari sono 3 e 1, con $V = [\mathbf{q}_1 \; \mathbf{q}_2]$ e $U = [\mathbf{q}_1 \; -\mathbf{q}_2]$.
:::

::: solution exr:svd-orthogonal
1. $Q^{\mathsf T}Q = I$ ha tutti gli autovalori uguali a 1, quindi tutti i valori singolari sono 1. Una SVD è $Q = Q\,I\,I^{\mathsf T}$.
2. Se tutti i valori singolari sono 1, allora $\Sigma = I$ e $A = UV^{\mathsf T}$ è un prodotto di matrici ortogonali, che è ortogonale per la @prop:orth-matrix-group.
3. $(cQ)^{\mathsf T}(cQ) = c^2I$, quindi tutti i valori singolari sono $|c|$.
:::

::: solution exr:svd-tall-full
$A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ha autovalori 3 e 1, con $\mathbf{v}_1 = (1, 1)/\sqrt2$ e $\mathbf{v}_2 = (-1, 1)/\sqrt2$. Quindi $\sigma_1 = \sqrt3$, $\sigma_2 = 1$, $\mathbf{u}_1 = A\mathbf{v}_1/\sqrt3 = (1, 1, 2)/\sqrt6$ e $\mathbf{u}_2 = A\mathbf{v}_2 = (-1, 1, 0)/\sqrt2$. Un versore ortogonale a entrambi è $\mathbf{u}_3 = (1, 1, -1)/\sqrt3$. Allora
$$ A = \begin{bmatrix} 1/\sqrt6 & -1/\sqrt2 & 1/\sqrt3 \\ 1/\sqrt6 & 1/\sqrt2 & 1/\sqrt3 \\ 2/\sqrt6 & 0 & -1/\sqrt3 \end{bmatrix}\begin{bmatrix} \sqrt3 & 0 \\ 0 & 1 \\ 0 & 0 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
La colonna $\mathbf{u}_3$ genera lo spazio nullo sinistro. Verifica: $A^{\mathsf T}\mathbf{y} = (y_1 + y_3, y_2 + y_3) = \mathbf{0}$ dà $\mathbf{y} = c(1, 1, -1)$.
:::

::: solution exr:svd-ellipse
1. $\mathbf{x} = A^{-1}\mathbf{y}$, quindi $\lVert \mathbf{x} \rVert^2 = \mathbf{y}^{\mathsf T}(A^{-1})^{\mathsf T}A^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y}$.
2. $AA^{\mathsf T} = \begin{bmatrix} 9 & 12 \\ 12 & 41 \end{bmatrix}$, con determinante 225, quindi $(AA^{\mathsf T})^{-1} = \frac{1}{225}\begin{bmatrix} 41 & -12 \\ -12 & 9 \end{bmatrix}$ e l'ellisse è $41y_1^2 - 24y_1y_2 + 9y_2^2 = 225$. Per $\sigma_1\mathbf{u}_1 = 3\sqrt5\,(1, 3)/\sqrt{10} = (3, 9)/\sqrt2$: $(41 \cdot 9 - 24 \cdot 27 + 9 \cdot 81)/2 = (369 - 648 + 729)/2 = 225$.
3. $(AA^{\mathsf T})^{-1} = U\Sigma^{-2}U^{\mathsf T}$, con autovalori $1/\sigma_i^2$ e autovettori $\mathbf{u}_i$. Nelle coordinate del @cor:principal-axes l'equazione è $y_1'^2/\sigma_1^2 + y_2'^2/\sigma_2^2 = 1$, un'ellisse con semiassi $\sigma_1$ lungo $\mathbf{u}_1$ e $\sigma_2$ lungo $\mathbf{u}_2$, come afferma la @prop:ellipse.
:::

::: solution exr:svd-condition-sensitivity
1. Le soluzioni sono $(1, 1)$ e $(0, 2)$. Il termine noto è cambiato di $0.001$, con variazione relativa $0.001/\lVert (2, 2.001) \rVert \approx 3.5 \times 10^{-4}$. La soluzione è cambiata di $\lVert (-1, 1) \rVert = \sqrt2$, con variazione relativa $\sqrt2/\sqrt2 = 1$. Il rapporto è circa 2800.
2. $\sigma_1 \approx 2.0005$ e $\sigma_2 \approx 4.999 \times 10^{-4}$, quindi $\kappa(A) \approx 4002$. Il fattore osservato 2800 è inferiore alla stima solo di un fattore $\sqrt2$: $\mathbf{b}$ ha quasi la direzione di $\mathbf{u}_1 \approx (1, 1)/\sqrt2$ e $\delta\mathbf{b} = (0, 0.001)$ forma un angolo di $45°$ con $\mathbf{u}_2 \approx (1, -1)/\sqrt2$.
3. L'immagine della circonferenza goniometrica è un'ellisse sottile lungo $(1, 1)$, il cui semiasse minore è $5 \times 10^{-4}$. Una piccola variazione di $\mathbf{b}$ attraverso l'ellisse richiede una variazione di $\mathbf{x}$ circa 2000 volte maggiore lungo $\mathbf{v}_2$.
:::

::: solution exr:svd-jacobi-step
Le colonne sono $\mathbf{w}_1 = (3, 4)$ e $\mathbf{w}_2 = (0, 5)$, quindi $\alpha = 25$, $\beta = 25$ e $\gamma = 20$. Allora $\zeta = 0$, $t = 1$ e $c = s = 1/\sqrt2$. Le nuove colonne sono $(\mathbf{w}_1 - \mathbf{w}_2)/\sqrt2 = (3, -1)/\sqrt2$ e $(\mathbf{w}_1 + \mathbf{w}_2)/\sqrt2 = (3, 9)/\sqrt2$, con prodotto scalare $(9 - 9)/2 = 0$ e lunghezze $\sqrt5$ e $3\sqrt5$. Le colonne di $V$ diventano $(1, -1)/\sqrt2$ e $(1, 1)/\sqrt2$. La passata successiva trova colonne ortogonali e si ferma. Dopo l'ordinamento, $\sigma_1 = 3\sqrt5$ con $\mathbf{v}_1 = (1, 1)/\sqrt2$ e $\mathbf{u}_1 = (1, 3)/\sqrt{10}$, e $\sigma_2 = \sqrt5$ con $\mathbf{v}_2 = (1, -1)/\sqrt2$ e $\mathbf{u}_2 = (3, -1)/\sqrt{10}$. Questo è l'@ex:svd-square con i segni di $\mathbf{u}_2$ e $\mathbf{v}_2$ entrambi cambiati.
:::

::: solution exr:svd-best-rank-one
1. $A_1 = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix}$ dalla @sec:reading-the-svd. L'errore $A - A_1$ ha rango uno con l'unico valore singolare $\sqrt5$, quindi entrambi gli errori valgono $\sqrt5 \approx 2.236$.
2. $A - B = \begin{bmatrix} 3 & 0 \\ 0 & 0 \end{bmatrix}$ ha norma 3, maggiore di $\sqrt5$, come afferma il @thm:eckart-young.
:::

::: solution exr:svd-transpose
Da $A = U\Sigma V^{\mathsf T}$ si ottiene $A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$. Qui $V$ e $U$ sono ortogonali e $\Sigma^{\mathsf T}$ è una matrice $n \times m$ con gli stessi numeri positivi $\sigma_1, \dots, \sigma_r$ sulla diagonale. Quindi questa è una SVD di $A^{\mathsf T}$, con le colonne di $V$ come vettori singolari sinistri e le colonne di $U$ come vettori singolari destri. Allora $\lVert A^{\mathsf T} \rVert = \sigma_1 = \lVert A \rVert$ per il @thm:norm-sigma. Per $A$ quadrata invertibile tutti gli $n$ valori singolari coincidono, quindi $\kappa(A^{\mathsf T}) = \sigma_1/\sigma_n = \kappa(A)$.
:::

::: solution exr:svd-norm-sigma
$\lVert A \rVert_F^2 = \operatorname{tr}(A^{\mathsf T}A)$, e per il @thm:trace-det-eigenvalues la traccia è la somma degli autovalori di $A^{\mathsf T}A$. Questi sono $\sigma_1^2, \dots, \sigma_p^2$ e zeri. Un altro modo: $\lVert QB \rVert_F = \lVert B \rVert_F$ per $Q$ ortogonale, perché $Q$ conserva la lunghezza di ogni colonna di $B$. Lo stesso vale per $BR$, per trasposizione. Quindi $\lVert A \rVert_F = \lVert U\Sigma V^{\mathsf T} \rVert_F = \lVert \Sigma \rVert_F$, che è $\sqrt{\sigma_1^2 + \dots + \sigma_p^2}$.
:::

::: solution exr:svd-polar
1. $A = U\Sigma V^{\mathsf T} = (UV^{\mathsf T})(V\Sigma V^{\mathsf T})$. Il primo fattore è ortogonale in quanto prodotto di matrici ortogonali. Il secondo è simmetrico con autovalori $\sigma_i \ge 0$, quindi è semidefinito positivo.
2. Con $V = \frac{1}{\sqrt2}\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ e $U = \frac{1}{\sqrt{10}}\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}$ dell'@ex:svd-square,
$$ S = 3\sqrt5\,\mathbf{v}_1\mathbf{v}_1^{\mathsf T} + \sqrt5\,\mathbf{v}_2\mathbf{v}_2^{\mathsf T} = \sqrt5\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} , \qquad Q = UV^{\mathsf T} = \frac{1}{\sqrt5}\begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix} . $$
Verifica: $QS = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix}\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$. $Q$ è la rotazione dell'angolo la cui tangente è $\tfrac12$.
3. $S^2 = V\Sigma^2V^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}U\Sigma V^{\mathsf T} = A^{\mathsf T}A$. Se $A = QS$ con $Q$ ortogonale e $S$ semidefinita positiva, allora $A^{\mathsf T}A = SQ^{\mathsf T}QS = S^2$, quindi $S$ è la radice quadrata semidefinita positiva di $A^{\mathsf T}A$, che è unica per l'@exr:sym-square-root. Quando $A$ è invertibile, lo è anche $S$, e quindi anche $Q = AS^{-1}$ è unica.
:::

::: solution exr:svd-penrose
Scrivi $A = U\Sigma V^{\mathsf T}$ e $X = V\Sigma^{+}U^{\mathsf T}$. Allora $AXA = U\Sigma\Sigma^{+}\Sigma V^{\mathsf T} = A$, perché $\sigma \cdot \sigma^{-1} \cdot \sigma = \sigma$ sulla diagonale e gli zeri restano zero. Allo stesso modo $XAX = V\Sigma^{+}\Sigma\Sigma^{+}U^{\mathsf T} = X$. Inoltre $AX = U(\Sigma\Sigma^{+})U^{\mathsf T}$, e $\Sigma\Sigma^{+}$ è diagonale con $r$ uni e zeri, quindi $AX$ è simmetrica. Lo è anche $XA = V(\Sigma^{+}\Sigma)V^{\mathsf T}$.

Per l'unicità, supponi che $X$ e $Y$ soddisfino entrambe le quattro equazioni. Usandole a turno,
$$ X = XAX = X(AX)^{\mathsf T} = XX^{\mathsf T}A^{\mathsf T} = XX^{\mathsf T}A^{\mathsf T}Y^{\mathsf T}A^{\mathsf T} = X(AX)^{\mathsf T}(AY)^{\mathsf T} = XAXAY = XAY , $$
$$ Y = YAY = (YA)^{\mathsf T}Y = A^{\mathsf T}Y^{\mathsf T}Y = A^{\mathsf T}X^{\mathsf T}A^{\mathsf T}Y^{\mathsf T}Y = (XA)^{\mathsf T}(YA)^{\mathsf T}Y = XAYAY = XAY . $$
Quindi $X = Y$.
:::

::: solution exr:svd-eigen-bound
1. Sia $A\mathbf{x} = \lambda\mathbf{x}$ con un autovettore reale unitario $\mathbf{x}$. Allora $\lambda^2 = \lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x}$, che è compreso tra l'autovalore minimo e quello massimo di $A^{\mathsf T}A$ per il @thm:rayleigh, cioè tra $\sigma_n^2$ e $\sigma_1^2$.
2. Per il @thm:trace-det-eigenvalues, $\det A$ è il prodotto degli autovalori, e per l'@eq:svd-det, $|\det A| = \sigma_1\cdots\sigma_n$.
3. Gli autovalori sono entrambi pari a 1, mentre $\sigma_1 \approx 10.099$ e $\sigma_2 \approx 0.099$, con prodotto 1. Le potenze sono $A^k = \begin{bmatrix} 1 & 10k \\ 0 & 1 \end{bmatrix}$, quindi $\lVert A^k \rVert$ cresce come $10k$, molto più lentamente della stima $\sigma_1^k$. Gli autovalori determinano la crescita di $A^k$ per $k$ grande; i valori singolari determinano la massima dilatazione in un passo.
:::

::: solution exr:svd-randomized
1. Il test stampa gli errori relativi peggiori $1.2 \times 10^{-1}$, $2.2 \times 10^{-2}$ e $3.6 \times 10^{-3}$ per $q = 0, 1, 2$.
2. $(AA^{\mathsf T})^qA = U\Sigma^{2q+1}V^{\mathsf T}$, con i valori singolari $\sigma_i^{2q+1}$ e gli stessi vettori singolari. Il campione $Y$ è una combinazione casuale dei $\sigma_i^{2q+1}\mathbf{u}_i$. Le componenti lungo $\mathbf{u}_i$ con $i > k + p$ sono più piccole del fattore $(\sigma_i/\sigma_k)^{2q+1}$, quindi $Y$ si trova più vicino al sottospazio generato da $\mathbf{u}_1, \dots, \mathbf{u}_k$. I valori singolari dell'immagine decrescono lentamente dopo $\sigma_{20}$, quindi il rapporto $\sigma_{31}/\sigma_{20}$ non è piccolo e le potenze aiutano.
3. Con $l = k + p$, i prodotti $A\Omega$ e $Q^{\mathsf T}A$ costano $mnl$ ciascuno, ogni passo di potenza costa $2mnl$ e le ortonormalizzazioni costano circa $2ml^2$ ciascuna. La SVD della matrice $l \times n$ è economica per $l$ piccolo. Per $m = n = 128$, $l = 30$ e $q = 2$ si tratta di circa $3 \times 10^6$ moltiplicazioni. Una passata dell'@alg:svd-jacobi richiede $n(n - 1)/2$ rotazioni per circa $7m + 4n$ operazioni, cioè circa $10^7$, e per l'immagine ne servono 13.
:::

::: solution exr:svd-interlacing
$B^{\mathsf T}B$ è $A^{\mathsf T}A$ senza l'ultima riga e l'ultima colonna. Indichiamo con $\lambda_k$ e $\mu_k$ gli autovalori di $A^{\mathsf T}A$ e $B^{\mathsf T}B$, e identifichiamo $\mathbb{R}^{n-1}$ con il sottospazio $H$ di $\mathbb{R}^n$ formato dai vettori con ultima componente pari a 0. Per $\mathbf{x}$ in $H$, i due quozienti di Rayleigh coincidono, poiché $B\mathbf{x}' = A\mathbf{x}$.

Per l'@exr:sym-courant-fischer, $\mu_k$ è il massimo, al variare dei sottospazi $W$ di $H$ di dimensione $k$, del minimo del quoziente di Rayleigh su $W$. Questi $W$ sono tra i sottospazi di $\mathbb{R}^n$ di dimensione $k$, quindi $\mu_k \le \lambda_k$. Sia poi $V$ un qualsiasi sottospazio di $\mathbb{R}^n$ di dimensione $k + 1$. Allora $V \cap H$ ha dimensione almeno $k$, quindi contiene un sottospazio $W$ di dimensione $k$. Il minimo del quoziente su $V$ è al massimo quello su $W$, che a sua volta è al massimo $\mu_k$. Prendendo il massimo su $V$ si ha $\lambda_{k+1} \le \mu_k$. Le radici quadrate conservano l'ordine, quindi $\sigma_k(A) \ge \sigma_k(B) \ge \sigma_{k+1}(A)$.

Nell'esempio, $\sigma(A) = \sqrt7, 1, 1$ e $\sigma(B) = \sqrt5, 1$, e $\sqrt7 \ge \sqrt5 \ge 1 \ge 1 \ge 1$.
:::

::: hint exr:svd-two-by-two
$A^{\mathsf T}A$ ha elementi diagonali uguali, quindi i suoi autovettori sono $(1, 1)$ e $(-1, 1)$.
:::

::: hint exr:svd-rank-one
Per una matrice $\mathbf{a}\mathbf{b}^{\mathsf T}$, dividi $\mathbf{a}$ e $\mathbf{b}$ per le loro lunghezze.
:::

::: hint exr:svd-diagonal
I valori singolari non sono mai negativi. Metti il segno in una colonna di $U$.
:::

::: hint exr:svd-norm-condition
La sezione aurea soddisfa $\varphi^2 = \varphi + 1$.
:::

::: hint exr:svd-symmetric
Calcola $A^{\mathsf T}A = A^2$ dalla decomposizione spettrale.
:::

::: hint exr:svd-ellipse
Scrivi $\mathbf{x} = A^{-1}\mathbf{y}$ e usa $(A^{-1})^{\mathsf T}A^{-1} = (AA^{\mathsf T})^{-1}$.
:::

::: hint exr:svd-polar
Inserisci $V^{\mathsf T}V = I$ tra $U$ e $\Sigma$.
:::

::: hint exr:svd-penrose
Per l'unicità, usa le quattro equazioni per passare da $X$ a $XAY$ e da $Y$ a $XAY$.
:::

::: hint exr:svd-eigen-bound
Prendi un autovettore unitario $\mathbf{x}$ e calcola $\lVert A\mathbf{x} \rVert$ in due modi.
:::

::: hint exr:svd-randomized
Scrivi i $q$ passi di potenza con la SVD di $A$.
:::

::: hint exr:svd-interlacing
$B^{\mathsf T}B$ è una sottomatrice principale di $A^{\mathsf T}A$. Usa due volte il principio minimax dell'@exr:sym-courant-fischer.
:::
