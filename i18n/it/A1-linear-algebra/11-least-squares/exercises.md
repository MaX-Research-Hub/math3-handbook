---
title: Esercizi
source: content/A1-linear-algebra/11-least-squares/exercises.md
source_hash: "522fc351"
translator: agent
reviewed_by: ""
---

::: exercise exr:lsq-normal-small {level=1}
Scrivi le equazioni normali, trova la soluzione ai minimi quadrati $\hat{\mathbf{x}}$ e il residuo $\mathbf{r}$, e verifica che $A^{\mathsf T}\mathbf{r} = \mathbf{0}$.

1. $A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$ e $\mathbf{b} = (1, 2, 4)$.
2. $A = \begin{bmatrix} 1 & 2 \\ 1 & 0 \\ 1 & 1 \\ 1 & 3 \end{bmatrix}$ e $\mathbf{b} = (3, 1, 2, 5)$.
3. $A$ è la colonna singola $(1, 2, 2)$ e $\mathbf{b} = (3, 0, 3)$.
:::

::: exercise exr:lsq-regression-points {level=1}
Trova la retta di regressione $y = \hat c + \hat d\,t$ dei punti, con le formule dell'@eq:lsq-regression-line, e la somma dei quadrati dei residui.

1. $(1, 1)$, $(2, 3)$ e $(3, 4)$.
2. $(-1, 0)$, $(0, 1)$, $(1, 3)$ e $(2, 4)$.
3. $(0, 5)$, $(1, 3)$, $(2, 2)$, $(3, 0)$ e $(4, 0)$.
:::

::: exercise exr:lsq-is-solution {level=1}
Sia $A$ con colonne $(1, 1, 1)$ e $(0, 1, 2)$, e sia $\mathbf{b} = (0, 3, 3)$. Decidi quali tra $\mathbf{x} = (1, 1)$, $\mathbf{x} = (\tfrac12, \tfrac32)$ e $\mathbf{x} = (0, 2)$ sono soluzioni ai minimi quadrati, senza risolvere le equazioni normali. Usa il criterio $A^{\mathsf T}(\mathbf{b} - A\mathbf{x}) = \mathbf{0}$.
:::

::: exercise exr:lsq-through-origin {level=1}
La legge di Hooke dice che una molla senza peso ha lunghezza 0 oltre la sua lunghezza a riposo, quindi l'allungamento è $y = d\,t$ per il peso $t$. Adatta questo modello ai dati $(1, 0.9)$, $(2, 2.1)$, $(3, 2.9)$ e $(4, 4.2)$ con l'@ex:lsq-through-origin. Poi adatta anche $y = c + d\,t$ e confronta le due somme dei quadrati dei residui. Qual è minore, e perché deve esserlo?
:::

::: exercise exr:lsq-parabola {level=2}
Adatta una parabola $y = c_0 + c_1 t + c_2 t^2$ ai punti $(-1, 2)$, $(0, 0)$, $(1, 1)$ e $(2, 4)$. Scrivi $A$, $A^{\mathsf T}A$ e $A^{\mathsf T}\mathbf{y}$, risolvi le equazioni normali e trova la somma dei quadrati dei residui. Perché è minore della somma per la retta di regressione degli stessi punti?
:::

::: exercise exr:lsq-projection-matrix {level=2}
Sia $A$ con colonne $(1, 1, 1)$ e $(0, 1, 2)$.

1. Calcola $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ e verifica che $P^2 = P$ e $P^{\mathsf T} = P$.
2. Calcola $I - P$ e dimostra che è la matrice di proiezione sulla retta per $(1, -2, 1)$. Perché quella retta è $C(A)^{\perp}$?
3. Usa $P$ per trovare l'approssimazione $A\hat{\mathbf{x}}$ e il residuo per $\mathbf{b} = (0, 3, 3)$.
:::

::: exercise exr:lsq-weighted {level=2}
Nei minimi quadrati pesati l'equazione $i$ ha un peso $w_i > 0$, e $\hat{\mathbf{x}}$ rende minima $\sum_i w_i r_i^2$. Sia $W$ la matrice diagonale dei pesi.

1. Moltiplica l'equazione $i$ per $\sqrt{w_i}$ e dimostra che la soluzione ai minimi quadrati ordinaria del nuovo sistema rende minima $\sum w_i r_i^2$. Deduci le equazioni normali pesate $A^{\mathsf T}WA\hat{\mathbf{x}} = A^{\mathsf T}W\mathbf{b}$.
2. Trova la soluzione ai minimi quadrati pesati di $x = 5.1$, $x = 4.9$, $x = 5.3$ con pesi $1$, $1$ e $2$.
3. Spiega il risultato del @pit:lsq-scaling con i pesi: quale peso assegna l'equazione $2x = 6$ al valore $x = 3$?
:::

::: exercise exr:lsq-qr-hand {level=2}
Sia $A$ con colonne $(1, 2, 2)$ e $(3, 0, 3)$, e sia $\mathbf{b} = (1, 1, 1)$.

1. Trova $A = QR$ con Gram-Schmidt.
2. Risolvi $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ e verifica la risposta con le equazioni normali.
3. Trova la somma minima dei quadrati degli errori come $\lVert \mathbf{b} \rVert^2 - \lVert Q^{\mathsf T}\mathbf{b} \rVert^2$ e spiega questa formula con l'@eq:lsq-qr-split.
:::

::: exercise exr:lsq-exponential {level=2}
Una quantità cresce come $y = C e^{kt}$. I dati sono $(0, 2)$, $(1, 3)$ e $(2, 7)$.

1. Passa ai logaritmi per ottenere il modello lineare $\ln y = \ln C + k\,t$ e adattalo con una retta di regressione. Dai $C$ e $k$ con tre cifre significative.
2. L'approssimazione del punto 1 rende piccoli gli errori di $\ln y$, non quelli di $y$. Spiega perché assegna più peso ai valori piccoli di $y$ rispetto a un'approssimazione diretta di $y$.
:::

::: exercise exr:lsq-fourier-small {level=2}
Prendi $N = 6$ e i campioni $\mathbf{f} = (3, 1, 1, 1, 1, 1)$ in $t_k = k\pi/3$.

1. Trova i coefficienti di Fourier discreti $a_0$, $a_1$, $b_1$, $a_2$ e $b_2$.
2. Trova la somma dei quadrati degli errori dei migliori polinomi trigonometrici di grado 1 e di grado 2, con il @thm:lsq-best-trigonometric.
3. Il resto di $\mathbf{f}$ dopo il grado 2 è un multiplo di $\mathbf{c}_3 = (1, -1, 1, -1, 1, -1)$. Trova il multiplo e spiega con il @pit:lsq-aliasing perché il coefficiente di $\mathbf{c}_3$ è $\frac{1}{N}\mathbf{f} \cdot \mathbf{c}_3$ e non $\frac{2}{N}\mathbf{f} \cdot \mathbf{c}_3$.
:::

::: exercise exr:lsq-gram-volume {level=2}
Trova il volume tridimensionale del parallelepipedo in $\mathbb{R}^4$ con spigoli $(1, 0, 0, 1)$, $(0, 1, 0, 1)$ e $(0, 0, 1, 1)$ con la @prop:lsq-gram-determinant. Poi trova l'area della faccia con i primi due spigoli e verificala con la formula $\lVert \mathbf{a}_1 \rVert^2\lVert \mathbf{a}_2 \rVert^2 - (\mathbf{a}_1 \cdot \mathbf{a}_2)^2$.
:::

::: exercise exr:lsq-condition-diagonal {level=2}
Sia $A$ con colonne $(2, 0, 0)$ e $(0, \tfrac12, 0)$.

1. Trova $\sigma_{\max}$, $\sigma_{\min}$ e $\kappa(A)$.
2. Per $\mathbf{b} = (2, 0, 1)$ trova $\hat{\mathbf{x}}$ e $\mathbf{p}$. Per $\delta\mathbf{b} = (0, 0.01, 0)$ trova $\delta\hat{\mathbf{x}}$ e dimostra che @eq:lsq-sensitivity vale con uguaglianza.
3. Dimostra che una matrice le cui colonne sono ortogonali e tutte della stessa lunghezza ha $\kappa(A) = 1$.
:::

::: exercise exr:lsq-normal-proof {level=3 lean=true}
Dimostra @thm:normal-equations senza @prop:lsq-projection. Sia $\mathbf{r} = \mathbf{b} - A\hat{\mathbf{x}}$ e sviluppa $\lVert \mathbf{b} - A(\hat{\mathbf{x}} + \mathbf{y}) \rVert^2$ per ogni $\mathbf{y}$ in $\mathbb{R}^n$. Dimostra che $\hat{\mathbf{x}}$ è una soluzione ai minimi quadrati esattamente quando $A^{\mathsf T}\mathbf{r} = \mathbf{0}$.
:::

::: exercise exr:lsq-ata-proof {level=3 lean=true}
Dimostra @thm:ata-invertible in dettaglio.

1. Dimostra che $N(A^{\mathsf T}A) = N(A)$.
2. Deduci $\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$ dal @thm:rank-nullity.
3. Dimostra che $C(A^{\mathsf T}A) = C(A^{\mathsf T})$, e quindi che $A^{\mathsf T}\mathbf{b}$ appartiene sempre allo spazio delle colonne di $A^{\mathsf T}A$. Spiega perché ciò fornisce una seconda dimostrazione che le equazioni normali hanno sempre una soluzione.
:::

::: exercise exr:lsq-mean-minimizes {level=3}
Siano $b_1, \dots, b_m$ numeri con media $\bar b$.

1. Dimostra che $\sum_i (b_i - x)^2 = \sum_i (b_i - \bar b)^2 + m(x - \bar b)^2$ per ogni numero $x$, e deduci che la media è l'unica soluzione ai minimi quadrati di $x = b_1, \dots, x = b_m$.
2. Dimostra che questo è @thm:best-approximation per la retta per $\mathbf{1} = (1, \dots, 1)$ in $\mathbb{R}^m$.
3. Dimostra che la retta di regressione della @def:regression-line ha $\hat c = \bar y$ quando $\bar t = 0$, e spiega perché traslare $t$ in modo che $\bar t = 0$ rende ortogonali le colonne di $A$.
:::

::: exercise exr:lsq-residual-fit {level=3}
Sia $\hat{\mathbf{x}}$ una soluzione ai minimi quadrati di $A\mathbf{x} = \mathbf{b}$ con approssimazione $\mathbf{p} = A\hat{\mathbf{x}}$ e residuo $\mathbf{r}$.

1. Dimostra che $\mathbf{r} \cdot \mathbf{p} = 0$ e $\lVert \mathbf{b} \rVert^2 = \lVert \mathbf{p} \rVert^2 + \lVert \mathbf{r} \rVert^2$.
2. Dimostra che i residui hanno somma 0 ogni volta che $\mathbf{1}$ appartiene a $C(A)$, per esempio quando il modello ha un termine costante.
3. Dai un esempio di retta $y = d\,t$ i cui residui non hanno somma 0.
:::

::: exercise exr:lsq-history {level=4 source=stigler1981}
Leggi il resoconto di [@stigler1981] sulla scoperta dei minimi quadrati.

1. Legendre e Gauss diedero motivi diversi per il metodo. Spiega ciascun motivo in poche frasi, nel linguaggio di questo capitolo dove puoi.
2. Gauss dedusse la legge normale degli errori dall'ipotesi che la media di più misure di una quantità sia il suo valore più probabile. Spiega come @ex:lsq-mean entra in questo ragionamento.
3. Spiega quali prove esamina Stigler sull'affermazione che Gauss usò il metodo prima del 1805, e a che cosa giunge.
:::

::: exercise exr:lsq-outlier {level=4 compute=true source=huber1981}
Prendi i punti $t_i = 0, 1, \dots, 9$ e $y_i = 1 + 2t_i$, e aggiungi un piccolo errore a ogni $y_i$. Poi aggiungi $20$ a $y_9$, una lettura errata.

1. Adatta la retta di regressione con e senza la lettura errata, e osserva di quanto si sposta.
2. Adatta una retta con i minimi valori assoluti dei residui, che rende minima $\sum |r_i|$. Usa il fatto che una retta ottima, almeno una, passa per due dei punti dati: prova tutte le coppie. Confronta con il punto 1.
3. Spiega la differenza con l'@ex:lsq-other-measures: di quanto può spostare ogni adattamento un singolo punto? [@huber1981] la chiama sensibilità ai valori anomali e costruisce stime intermedie tra i due.
:::

## Parliamone

- Spiega a un amico perché la media di più misure è il valore singolo migliore nei minimi quadrati. Usa l'immagine dei quadrati dei residui nella @fig:residuals-squares.
- Discuti con un compagno quando una curva con una somma dei quadrati dei residui più piccola è un modello peggiore. Usa la @fig:polyfit-degrees e pensa alla previsione di un nuovo punto.
- Spiega perché elevare gli errori al quadrato, e non prendere i loro valori assoluti, produce equazioni lineari per la soluzione migliore.
- Un piccolo progetto: raccogli dieci coppie di numeri che secondo te sono legati, come le ore di luce e la data, o l'altezza e l'apertura delle braccia di persone che conosci. Adatta una retta con l'@alg:polyfit, traccia i residui e decidi se una retta è un buon modello.
