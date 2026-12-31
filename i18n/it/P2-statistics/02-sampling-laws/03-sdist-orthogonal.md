---
title: Applicazioni ortogonali di vettori normali
source: content/P2-statistics/02-sampling-laws/03-sdist-orthogonal.md
source_hash: "2c4ed915"
translator: agent
reviewed_by: ""
---

La densità di un vettore normale standard $\mathbf{Z}$ in $\mathbb{R}^n$ è
$$ \prod_{i=1}^n \frac{1}{\sqrt{2\pi}} e^{-z_i^2/2} = (2\pi)^{-n/2} e^{-\lVert \mathbf{z} \rVert^2 / 2} . $$
Dipende dal punto $\mathbf{z}$ solo attraverso la sua lunghezza. Quindi la legge non ha una direzione privilegiata: una rotazione dello spazio non la modifica. Questa sezione trasforma questa osservazione in uno strumento. Nelle coordinate di una qualsiasi base ortonormale, un vettore normale standard ha ancora coordinate normali standard indipendenti. Questo è il fatto alla base di ogni risultato delle prossime due sezioni.

## Le rotazioni conservano la legge normale standard

::: proposition prop:sdist-orthogonal-invariance (Invarianza ortogonale)
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$ e sia $Q$ una matrice ortogonale $n \times n$. Allora $Q\mathbf{Z}$ è un vettore normale standard. Più in generale, se $\mathbf{X} \sim \mathcal{N}_n(\boldsymbol{\mu}, \sigma^2 I)$, allora $Q\mathbf{X} \sim \mathcal{N}_n(Q\boldsymbol{\mu}, \sigma^2 I)$.
:::

::: proof
Per il @thm:sdist-mvn-affine, $Q\mathbf{X}$ è normale con media $Q\boldsymbol{\mu}$ e matrice di covarianza $Q(\sigma^2 I)Q^{\mathsf T} = \sigma^2 QQ^{\mathsf T} = \sigma^2 I$, poiché $Q$ è ortogonale (@def:orthogonal-matrix). Il primo enunciato è il caso $\boldsymbol{\mu} = \mathbf{0}$, $\sigma = 1$.
:::

::: lean prop:sdist-orthogonal-invariance
:::

La proposizione richiede una matrice di covarianza della forma $\sigma^2 I$. Per una generica $\Sigma$, la matrice di covarianza $Q\Sigma Q^{\mathsf T}$ di $Q\mathbf{X}$ in generale non è $\Sigma$, e una rotazione trasforma gli assi delle ellissi della @fig:sdist-mvn-contours.

Siano $\mathbf{u}_1, \ldots, \mathbf{u}_n$ una base ortonormale di $\mathbb{R}^n$ (@def:orthonormal). Le coordinate di $\mathbf{Z}$ in questa base sono i numeri $\mathbf{u}_i^{\mathsf T}\mathbf{Z}$, e sono le componenti di $Q\mathbf{Z}$, dove $Q$ è la matrice con righe $\mathbf{u}_i^{\mathsf T}$. Questa $Q$ è ortogonale, quindi la proposizione dà:

$$ \text{le coordinate } \mathbf{u}_1^{\mathsf T}\mathbf{Z}, \ldots, \mathbf{u}_n^{\mathsf T}\mathbf{Z} \text{ sono indipendenti e } \mathcal{N}(0, 1) . $$ {#eq:sdist-coordinates}

::: example ex:sdist-sum-difference (La somma e la differenza di due misure)
Sara misura una lunghezza due volte. Le sue due letture $X_1$ e $X_2$ sono indipendenti e $\mathcal{N}(\mu, \sigma^2)$. Prendi la base ortonormale $\mathbf{u}_1 = \frac{1}{\sqrt 2}(1, 1)^{\mathsf T}$, $\mathbf{u}_2 = \frac{1}{\sqrt 2}(1, -1)^{\mathsf T}$, gli assi ruotati di $45^\circ$ e uno di essi invertito. Per la @prop:sdist-orthogonal-invariance le due coordinate
$$ \frac{X_1 + X_2}{\sqrt 2} \sim \mathcal{N}(\sqrt 2 \, \mu, \sigma^2) , \qquad \frac{X_1 - X_2}{\sqrt 2} \sim \mathcal{N}(0, \sigma^2) $$
sono indipendenti. Quindi la media $\overline{X} = \frac{X_1 + X_2}{2}$ è indipendente da $X_1 - X_2$, e quindi da $S^2 = \frac{(X_1 - X_2)^2}{2}$, e $\frac{S^2}{\sigma^2}$ è il quadrato di una variabile normale standard. Questo è il caso $n = 2$ della @sec:sdist-normal-sample.
:::

## Proiezioni su sottospazi ortogonali

Le coordinate dell'@eq:sdist-coordinates possono essere raggruppate. Siano $L_1, \ldots, L_m$ sottospazi di $\mathbb{R}^n$ ortogonali a due a due la cui somma diretta è $\mathbb{R}^n$, cioè $\mathbb{R}^n = L_1 \oplus \cdots \oplus L_m$. Sia $P_j$ la matrice di proiezione su $L_j$ (@prop:orth-projection-matrix). È simmetrica con $P_j^2 = P_j$, e $P_iP_j = 0$ per $i \ne j$, poiché l'immagine di $P_j$ è ortogonale a $L_i$. Un vettore si scompone come $\mathbf{z} = P_1\mathbf{z} + \cdots + P_m\mathbf{z}$, con parti ortogonali.

::: corollary cor:sdist-independent-projections (Le proiezioni su sottospazi ortogonali sono indipendenti)
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$ e siano $P_1, \ldots, P_m$ le matrici di proiezione su sottospazi ortogonali a due a due $L_1, \ldots, L_m$. Allora i vettori $P_1\mathbf{Z}, \ldots, P_m\mathbf{Z}$ sono indipendenti, e $P_j\mathbf{Z} \sim \mathcal{N}_n(\mathbf{0}, P_j)$.
:::

::: proof
Impila i vettori in un unico vettore $B\mathbf{Z}$ di lunghezza $mn$, dove $B$ è la matrice $mn \times n$ con i blocchi $P_1, \ldots, P_m$ uno sopra l'altro. Per il @thm:sdist-mvn-affine, $B\mathbf{Z}$ è normale con matrice di covarianza $BB^{\mathsf T}$, il cui blocco $(i, j)$ è $P_iP_j^{\mathsf T} = P_iP_j$. Per $i \ne j$ questo blocco è 0, quindi i blocchi $P_j\mathbf{Z}$ sono indipendenti per il @thm:sdist-mvn-independence. Il blocco $(j, j)$ è $P_j^2 = P_j$.
:::

::: lean cor:sdist-independent-projections
:::

Per dati normali, parti non correlate dei dati portano informazioni indipendenti. Per un campione con media $\mu\mathbf{1}$, la proiezione sulla retta di $\mathbf{1} = (1, \ldots, 1)^{\mathsf T}$ contiene $\overline{X}$, e la proiezione sul suo complemento ortogonale contiene gli scarti $X_i - \overline{X}$. La @sec:sdist-normal-sample usa esattamente questa decomposizione.

## La matrice di Helmert

Una base ortonormale che inizia con la direzione di $\mathbf{1}$ rende concreta la decomposizione. Il geodeta Friedrich Robert Helmert usò quella seguente nel 1876 per determinare la legge della varianza campionaria di errori normali [@helmert1876].

::: definition def:sdist-helmert-matrix (Matrice di Helmert)
La **matrice di Helmert** di ordine $n \ge 2$ è la matrice $H$ di tipo $n \times n$ con prima riga $\frac{1}{\sqrt n}(1, 1, \ldots, 1)$ e, per $k = 1, \ldots, n - 1$, la riga $k + 1$
$$ \mathbf{h}_{k+1}^{\mathsf T} = \frac{1}{\sqrt{k(k + 1)}} (\underbrace{1, \ldots, 1}_{k}, -k, 0, \ldots, 0) . $$
:::

::: lean def:sdist-helmert-matrix
:::

La matrice è ortogonale. La riga $k + 1$ ha lunghezza al quadrato $\frac{k + k^2}{k(k + 1)} = 1$, e i suoi elementi hanno somma 0, quindi è ortogonale alla prima riga. Per $k < l$, la riga $l + 1$ è costante nelle prime $k + 1$ posizioni, che contengono gli elementi non nulli della riga $k + 1$, quindi le due righe sono ortogonali. Per $n = 4$:
$$ H = \begin{pmatrix} \frac12 & \frac12 & \frac12 & \frac12 \\ \frac{1}{\sqrt 2} & -\frac{1}{\sqrt 2} & 0 & 0 \\ \frac{1}{\sqrt 6} & \frac{1}{\sqrt 6} & -\frac{2}{\sqrt 6} & 0 \\ \frac{1}{\sqrt{12}} & \frac{1}{\sqrt{12}} & \frac{1}{\sqrt{12}} & -\frac{3}{\sqrt{12}} \end{pmatrix} . $$

Sia $\mathbf{Y} = H\mathbf{x}$ per un vettore di dati $\mathbf{x}$. La prima coordinata è $Y_1 = \frac{1}{\sqrt n}\sum_i x_i = \sqrt n \, \overline{x}$. La coordinata $Y_{k+1}$ confronta $x_{k+1}$ con la media di $x_1, \ldots, x_k$: è un multiplo di $\overline{x}_k - x_{k+1}$. Una matrice ortogonale conserva le lunghezze (@prop:orthogonal-matrix), quindi $\sum_i Y_i^2 = \sum_i x_i^2$, e
$$ Y_2^2 + \cdots + Y_n^2 = \sum_{i=1}^n x_i^2 - n\overline{x}^2 = \sum_{i=1}^n (x_i - \overline{x})^2 . $$ {#eq:sdist-helmert-split}
La somma degli scarti quadratici è una somma di $n - 1$ quadrati di coordinate che non contengono $\overline{x}$. La @fig:sdist-helmert mostra la geometria per $n = 3$.

::: figure fig:sdist-helmert {fig=p2-sdist-helmert width=0.8}
Il vettore di dati $\mathbf{x} = (1, 2, 6)^{\mathsf T}$ in $\mathbb{R}^3$, la sua proiezione $\overline{x}\mathbf{1} = (3, 3, 3)^{\mathsf T}$ sulla retta di $\mathbf{1}$, e il residuo $\mathbf{x} - \overline{x}\mathbf{1} = (-2, -1, 3)^{\mathsf T}$, che è ortogonale a $\mathbf{1}$. Le lunghezze al quadrato sono $41 = 27 + 14$, e $14$ è la somma degli scarti quadratici, $2S^2$. Il residuo sta nel piano $x_1 + x_2 + x_3 = 0$, disegnato come un disco chiaro.
:::

Applica $H$ a un campione normale $\mathbf{X} \sim \mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$. Per la @prop:sdist-orthogonal-invariance, $\mathbf{Y} = H\mathbf{X} \sim \mathcal{N}_n(H\mu\mathbf{1}, \sigma^2 I)$. Le righe $2, \ldots, n$ di $H$ sono ortogonali a $\mathbf{1}$, quindi $H\mathbf{1} = \sqrt n \, \mathbf{e}_1$. Quindi $Y_1, \ldots, Y_n$ sono indipendenti, $Y_1 \sim \mathcal{N}(\sqrt n \, \mu, \sigma^2)$, e $Y_2, \ldots, Y_n$ sono $\mathcal{N}(0, \sigma^2)$. Con l'@eq:sdist-helmert-split, questa è la dimostrazione di Helmert della @sec:sdist-normal-sample (@exr:sdist-normal-sample-helmert).

::: check chk:sdist-orthogonal
1. Siano $Z_1, Z_2$ normali standard indipendenti. Trova la legge di $(0.6Z_1 + 0.8Z_2, \, 0.8Z_1 - 0.6Z_2)$.
2. Calcola $H\mathbf{x}$ per la matrice di Helmert di ordine 4 e $\mathbf{x} = (2, 4, 4, 6)^{\mathsf T}$, e verifica l'@eq:sdist-helmert-split.
3. Sia $\mathbf{X} \sim \mathcal{N}_2(\mathbf{0}, \Sigma)$ con $\Sigma$ diagonale di elementi 1 e 4. La legge di $Q\mathbf{X}$ è la stessa della legge di $\mathbf{X}$ per la rotazione $Q$ di $90^\circ$?
:::
