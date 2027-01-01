---
title: Esercizi
source: content/C5-data-analysis/01-data-as-matrices/exercises.md
source_hash: "da91c52f"
translator: agent
reviewed_by: ""
---

::: exercise exr:dmx-encode-three {level=1}
Una colonna contiene i colori rosso, verde, blu, verde, rosso, rosso. Scrivi la sua codifica one-hot $E$. Di quante colonne ha bisogno una matrice del disegno con un'intercetta e questa variabile, e qual è il rango di $[\mathbf{1} \ E]$?
:::

::: exercise exr:dmx-mahalanobis-2x2 {level=1}
Sia $S = \begin{bmatrix} 4 & 2 \\ 2 & 3 \end{bmatrix}$, $x = (2, 1)$ e $y = (0, 0)$. Calcola $d_M(x, y)$ e confrontala con $\lVert x - y \rVert_2$. Perché la distanza di Mahalanobis è minore?
:::

::: exercise exr:dmx-rescaled-copy {level=1}
Sia $u \in \mathbb{R}^n$ una colonna con varianza positiva, e sia $v = a u + b \mathbf{1}$ con $a \ne 0$. Dimostra che la correlazione campionaria tra $u$ e $v$ è il segno di $a$.
:::

::: exercise exr:dmx-one-hot-rank {level=2}
Dimostra di nuovo la @prop:dmx-one-hot-rank a partire dalla matrice di Gram di $[\mathbf{1} \ E]$. Poi siano $E$ e $F$ le codifiche one-hot di due variabili con $k$ e $l$ livelli, dove tutte le $kl$ coppie di livelli compaiono. Dimostra che $[\mathbf{1} \ E \ F]$ ha rango $k + l - 1$.
:::

::: exercise exr:dmx-mahalanobis-invariance {level=2}
Dimostra il @thm:dmx-mahalanobis-invariance con un secondo metodo. Sbianca $X$ e $Y$ con i fattori di Cholesky $L_X$ e $L_Y$, e dimostra che $Q = L_Y^{-1} A L_X$ è ortogonale.
:::

::: exercise exr:dmx-gram-distance {level=2}
Dimostra il @thm:dmx-gram-distance partendo da $d_{ij} = (e_i - e_j)^{\mathsf T} G (e_i - e_j)$, con i vettori della base canonica $e_i$ di $\mathbb{R}^n$. Poi dimostra che $J \mathbf{1} = 0$ e deduci $-\frac12 J D J = J G J = X_c X_c^{\mathsf T}$.
:::

::: exercise exr:dmx-mean-imputation {level=2}
Nella @prop:dmx-mean-imputation, riempi gli $n - m$ buchi con una costante $c$ invece di $\bar{x}_m$. Dimostra che la somma dei quadrati degli scarti della colonna riempita dalla sua media è $(m - 1) s_m^2 + \frac{m(n - m)}{n} (\bar{x}_m - c)^2$. Quale $c$ dà la varianza minima?
:::

::: exercise exr:dmx-distance-concentration {level=3}
Nel @thm:dmx-distance-concentration sia $n = n_d$ che cresce con $d$. Dimostra che la conclusione vale per $n_d / d \to 0$. Se $\xi$ è limitata, usa la disuguaglianza di Hoeffding per dimostrare che $\log(n_d)/d \to 0$ è sufficiente.
:::

::: exercise exr:dmx-whitening {level=3}
Dimostra la @prop:dmx-whitening. Dimostra inoltre che lo sbiancamento PCA $\Lambda^{-1/2} V^{\mathsf T}(x_i - \bar{x})$ differisce dallo sbiancamento di Cholesky per una matrice ortogonale.
:::

::: exercise exr:dmx-ball-volume {level=3}
Dimostra la @prop:dmx-ball-volume. Dimostra che $V_d = V_{d-2} \cdot 2\pi/d$ integrando sulle prime due coordinate in forma polare, e verifica la formula per $d = 1$ e $d = 2$. Deduci $V_d \to 0$ e $V_d/2^d \to 0$ dalla formula di Stirling.
:::

::: exercise exr:dmx-star {level=3}
Considera la stella con centro $c$ e foglie $a_1, a_2, a_3$, con distanze sul cammino pari a 1 dal centro a una foglia e 2 tra le foglie. Dimostra che queste distanze soddisfano la disuguaglianza triangolare. Dimostra che nessun punto di uno spazio euclideo le realizza, usando il caso di uguaglianza nella disuguaglianza triangolare.
:::

::: exercise exr:dmx-schoenberg {level=4 source=schoenberg1935}
Sia $D$ una matrice di dissimilarità di dimensione $n$. Dimostra il teorema di Schoenberg: esistono punti $x_1, \ldots, x_n \in \mathbb{R}^k$ con $d_{ij} = \lVert x_i - x_j \rVert_2^2$ se e solo se $-\frac12 J D J$ è semidefinita positiva con rango al più $k$.
:::

::: exercise exr:dmx-rubin {level=4 source=rubin1976}
Sia la legge dei dati parametrizzata da $\theta$ e la legge di $R$ dati i dati parametrizzata da $\phi$ distinto. Dimostra che nel caso MAR la verosimiglianza di $\theta$ da $X_{\mathrm{obs}}$ e $R$ è proporzionale alla verosimiglianza da $X_{\mathrm{obs}}$ ignorando $R$. Dai un esempio MNAR in cui ignorare $R$ distorce la stima di una media.
:::

::: exercise exr:dmx-compute-shares {level=2 compute=true}
Usa `examples/C5/describe` per calcolare le quote di varianza delle quattro misure dei pinguini per i dati grezzi, per i dati standardizzati e per i dati con la massa in chilogrammi. Interpreta ciascuna prima direzione principale.
:::

::: exercise exr:dmx-lean {level=2 lean=true}
Dimostra in Lean, con Mathlib, che $X^{\mathsf T} X$ è semidefinita positiva per ogni matrice reale $X$. Usa `Matrix.posSemidef_conjTranspose_mul_self`.
:::

::: lean exr:dmx-lean
:::

::: exercise exr:dmx-iris-correlation {level=1 compute=true}
Calcola la matrice di correlazione campionaria delle quattro misure dell'iris. Quale coppia ha la correlazione maggiore? Calcolala di nuovo all'interno di ciascuna specie e confronta.
:::

::: exercise exr:dmx-penguin-mahalanobis {level=2 compute=true}
Per ciascuna specie di pinguino, calcola la distanza di Mahalanobis di ogni uccello dalla media della sua specie, con la covarianza di quella specie. Quale uccello di ogni specie è il più lontano, ed è un errore o un uccello reale?
:::

::: exercise exr:dmx-digits-ratio {level=2 compute=true}
La @sec:dmx-dimension trova un rapporto mediano pari a 4.12 tra la distanza maggiore e la minore per le immagini delle cifre. Prendi 1797 punti con $d$ coordinate uniformi indipendenti su $[0, 1]$. Trova il più piccolo $d$ per cui il rapporto mediano scende sotto 4.12, e spiega cosa ci dice questo $d$ sulle cifre.
:::

## Approfondimento

- Un collega standardizza ogni colonna prima di ogni analisi. Quando gli chiederesti di smettere?
- L'imputazione della media è l'opzione predefinita di molti programmi. Cosa controlleresti prima di accettarla?
- I dati non possono distinguere MAR da MNAR. Come sosterresti una delle due ipotesi in una tua relazione?
