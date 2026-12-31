---
title: "Lo stimatore dei minimi quadrati"
source: content/P2-statistics/10-least-squares-regression/03-ols-estimator.md
source_hash: "f53b81e9"
translator: agent
reviewed_by: ""
---

La retta dei minimi quadrati della @sec:ols-line minimizza una somma di quadrati. La stessa idea funziona per ogni matrice del disegno. In forma matriciale la somma di quadrati è il quadrato della lunghezza di un vettore, e il minimo è una proiezione ortogonale, come in A1. Questa sezione scrive lo stimatore, dà un nome alla matrice della proiezione ed elenca le sue proprietà.

## Lo stimatore

::: definition def:ols-estimator (Stimatore dei minimi quadrati)
Nel modello della @def:ols-linear-model, lo **stimatore dei minimi quadrati** di $\boldsymbol{\beta}$ è il vettore $\hat{\boldsymbol{\beta}}$ che minimizza
$$ S(\mathbf{b}) = \lVert \mathbf{Y} - X\mathbf{b} \rVert^2 = \sum_{i=1}^n (Y_i - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2 , \qquad \mathbf{b} \in \mathbb{R}^p . $$
:::

::: lean def:ols-estimator
:::

La definizione richiede un minimo. Il teorema seguente dice che esiste, che è unico e come calcolarlo.

::: theorem thm:ols-estimator-formula (Lo stimatore dei minimi quadrati)
Sia $X$ una matrice $n \times p$ di rango $p$. Per ogni $\mathbf{Y}$, la funzione $S$ ha esattamente un minimo, in
$$ \hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y} . $$ {#eq:ols-estimator}
Il vettore $X\hat{\boldsymbol{\beta}}$ è la proiezione ortogonale di $\mathbf{Y}$ sullo spazio delle colonne $C(X)$, e $X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = \mathbf{0}$.
:::

::: proof
La matrice $X^{\mathsf T}X$ è invertibile, per il @thm:ata-invertible, quindi $\hat{\boldsymbol{\beta}}$ è definito. Soddisfa le equazioni normali $X^{\mathsf T}X\hat{\boldsymbol{\beta}} = X^{\mathsf T}\mathbf{Y}$, quindi $X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = \mathbf{0}$. Sia $\mathbf{b} \in \mathbb{R}^p$. Scrivi $\mathbf{Y} - X\mathbf{b} = (\mathbf{Y} - X\hat{\boldsymbol{\beta}}) + X(\hat{\boldsymbol{\beta}} - \mathbf{b})$. Il termine misto del quadrato della lunghezza è
$$ 2(\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = 0 , $$
quindi
$$ S(\mathbf{b}) = S(\hat{\boldsymbol{\beta}}) + \lVert X(\hat{\boldsymbol{\beta}} - \mathbf{b}) \rVert^2 \ge S(\hat{\boldsymbol{\beta}}) . $$
L'uguaglianza vale esattamente quando $X(\hat{\boldsymbol{\beta}} - \mathbf{b}) = \mathbf{0}$. Poiché le colonne di $X$ sono indipendenti, questo significa $\mathbf{b} = \hat{\boldsymbol{\beta}}$. Il vettore $\mathbf{Y} - X\hat{\boldsymbol{\beta}}$ è ortogonale a ogni colonna di $X$, quindi $X\hat{\boldsymbol{\beta}}$ è la proiezione ortogonale di $\mathbf{Y}$ su $C(X)$ (@prop:lsq-projection).
:::

::: lean thm:ols-estimator-formula
:::

Sui dati osservati $\mathbf{y}$, la stima $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$ è la soluzione dei minimi quadrati di $X\mathbf{b} = \mathbf{y}$ nel senso di A1 (@thm:least-squares-unique). La novità è il punto di vista. Prima che i dati siano osservati, $\hat{\boldsymbol{\beta}}$ è un vettore aleatorio, uno [[estimator|stimatore]] di $\boldsymbol{\beta}$, e si può chiedere quale sia la sua legge. La definizione non usa probabilità: lo stimatore dei minimi quadrati è definito per dati qualsiasi. Il modello entra in gioco nella @sec:ols-moments, dove dà allo stimatore le sue proprietà.

Per il modello semplice, l'@eq:ols-estimator ridà l'@eq:ols-line. Il Capitolo 12 mostra che con errori normali lo stimatore dei minimi quadrati è anche lo stimatore di massima verosimiglianza di $\boldsymbol{\beta}$ (@def:mle-mle).

## La matrice cappello

::: definition def:ols-hat-matrix (Matrice cappello)
La **matrice cappello** di una matrice del disegno $X$ di rango $p$ è la matrice $n \times n$
$$ H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T} . $$
:::

::: lean def:ols-hat-matrix
:::

Il nome deriva dalla formula $\hat{\mathbf{Y}} = H\mathbf{Y}$: la matrice $H$ mette il cappello su $\mathbf{Y}$. È la matrice della proiezione ortogonale su $C(X)$ e dipende solo da quel sottospazio (@prop:orth-projection-matrix).

::: definition def:ols-fitted-residual (Valori previsti e residui)
I **valori previsti** sono le componenti di $\hat{\mathbf{Y}} = X\hat{\boldsymbol{\beta}} = H\mathbf{Y}$. I **residui** sono le componenti di $\mathbf{e} = \mathbf{Y} - \hat{\mathbf{Y}} = (I - H)\mathbf{Y}$. La **somma dei quadrati dei residui** è $\operatorname{RSS} = \lVert \mathbf{e} \rVert^2 = \sum_i e_i^2$.
:::

::: lean def:ols-fitted-residual
:::

I [[residual|residui]] $e_i$ non sono gli errori $\varepsilon_i$. Gli errori sono le distanze dalla retta vera e non si possono osservare. I residui sono le distanze dalla retta prevista e si calcolano dai dati.

::: proposition prop:ols-hat-properties (Proprietà della matrice cappello)
Sia $X$ una matrice $n \times p$ di rango $p$ e sia $H$ la sua matrice cappello. Allora

1. $H^{\mathsf T} = H$ e $H^2 = H$;
2. $HX = X$ e $(I - H)X = 0$;
3. $\operatorname{tr} H = p$ e $\operatorname{tr}(I - H) = n - p$;
4. $X^{\mathsf T}\mathbf{e} = \mathbf{0}$ e $\hat{\mathbf{Y}}^{\mathsf T}\mathbf{e} = 0$; se $X$ ha una colonna dell'intercetta, i residui hanno somma 0.
:::

::: proof
La matrice $X^{\mathsf T}X$ è simmetrica, lo è anche la sua inversa, e $H^{\mathsf T} = X(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H$. Inoltre,
$$ H^2 = X(X^{\mathsf T}X)^{-1}(X^{\mathsf T}X)(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H , \qquad HX = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}X = X . $$
Per la traccia, $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ dà $\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T}X)^{-1}X^{\mathsf T}X\big) = \operatorname{tr} I_p = p$, e $\operatorname{tr}(I - H) = n - p$. Infine $X^{\mathsf T}\mathbf{e} = X^{\mathsf T}(I - H)\mathbf{Y} = \big((I - H)X\big)^{\mathsf T}\mathbf{Y} = \mathbf{0}$, e $\hat{\mathbf{Y}}^{\mathsf T}\mathbf{e} = \hat{\boldsymbol{\beta}}^{\mathsf T}X^{\mathsf T}\mathbf{e} = 0$. Se la prima colonna di $X$ è $\mathbf{1}$, la prima componente di $X^{\mathsf T}\mathbf{e}$ è $\sum_i e_i = 0$.
:::

::: lean prop:ols-hat-properties
:::

Quindi il vettore dei dati si spezza in due parti ortogonali, $\mathbf{Y} = \hat{\mathbf{Y}} + \mathbf{e}$, con $\hat{\mathbf{Y}}$ in $C(X)$ e $\mathbf{e}$ ortogonale a esso. Per il teorema di Pitagora,
$$ \lVert \mathbf{Y} \rVert^2 = \lVert \hat{\mathbf{Y}} \rVert^2 + \lVert \mathbf{e} \rVert^2 . $$ {#eq:ols-pythagoras}
Il rango di $H$ è $p$, la dimensione di $C(X)$, e il rango di $I - H$ è $n - p$. Questi due numeri riappaiono come gradi di libertà nella @sec:ols-inference.

::: example ex:ols-three-points (Tre punti nello spazio)
Prendi $n = 3$, le colonne $\mathbf{1} = (1, 1, 1)$ e $\mathbf{x} = (1, 2, 3)$, e $\mathbf{y} = (1, 3, 2)$. Allora
$$ X^{\mathsf T}X = \begin{bmatrix} 3 & 6 \\ 6 & 14 \end{bmatrix} , \qquad (X^{\mathsf T}X)^{-1} = \frac16 \begin{bmatrix} 14 & -6 \\ -6 & 3 \end{bmatrix} , \qquad X^{\mathsf T}\mathbf{y} = \begin{bmatrix} 6 \\ 13 \end{bmatrix} , $$
quindi $\hat{\boldsymbol{\beta}} = \frac16 (84 - 78, \, -36 + 39) = (1, 0.5)$. I valori previsti sono $\hat{\mathbf{y}} = (1.5, 2, 2.5)$ e i residui sono $\mathbf{e} = (-0.5, 1, -0.5)$. I residui hanno somma 0, e $\mathbf{e} \cdot \mathbf{x} = -0.5 + 2 - 1.5 = 0$. I quadrati delle lunghezze danno $14 = 12.5 + 1.5$, come dice l'@eq:ols-pythagoras. La diagonale di $H$ è $(\frac56, \frac13, \frac56)$, con somma $2 = p$.
:::

La @fig:ols-geometry rappresenta questo esempio in $\mathbb{R}^3$. Le colonne di $X$ generano un piano. Il vettore previsto è il piede della perpendicolare da $\mathbf{y}$ al piano, e il residuo è la perpendicolare stessa.

::: figure fig:ols-geometry {fig=p2-ols-geometry width=0.8}
Minimi quadrati in $\mathbb{R}^3$ per l'@ex:ols-three-points. Il piano è lo spazio delle colonne di $X$, generato da $\mathbf{1}$ e $\mathbf{x}$. Il vettore previsto $\hat{\mathbf{y}} = H\mathbf{y}$ sta nel piano, e il residuo $\mathbf{e}$ gli è perpendicolare.
:::

::: pitfall pit:ols-inverse (Non calcolare l'inversa)
La formula dell'@eq:ols-estimator serve per le dimostrazioni. Un programma che forma $X^{\mathsf T}X$ e la inverte perde circa il doppio delle cifre rispetto al necessario. La @sec:ols-computing spiega il perché e dà un metodo migliore.
:::

::: check chk:ols-estimator
1. Per la molla dell'@ex:ols-spring, calcola $X^{\mathsf T}X$ e $X^{\mathsf T}\mathbf{y}$, e verifica che l'@eq:ols-estimator dia $(1.3, 0.9)$.
2. Perché $(I - H)^2 = I - H$?
3. Una matrice del disegno ha 20 righe e 4 colonne. Quanto valgono $\operatorname{tr} H$ e la media delle componenti diagonali di $H$?
:::
