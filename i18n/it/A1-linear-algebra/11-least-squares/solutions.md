---
title: Soluzioni
source: content/A1-linear-algebra/11-least-squares/solutions.md
source_hash: "092c1bc8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:inconsistent-systems
1. La media è $3$. Gli errori sono $-2$, $-1$ e $3$, quindi la somma minima è $4 + 1 + 9 = 14$.
2. Il punto $(0, 0)$ dà $c = 0$, e poi $(1, 1)$ dà $d = 1$. Il punto $(2, 1)$ richiede $c + 2d = 1$, ma $c + 2d = 2$.
3. Allora $A^{\mathsf T}\mathbf{b} = \mathbf{0}$ e $\mathbf{p} = \mathbf{0}$. Le soluzioni ai minimi quadrati sono gli $\mathbf{x}$ con $A\mathbf{x} = \mathbf{0}$, cioè lo spazio nullo $N(A)$, e $\mathbf{x} = \mathbf{0}$ è una di queste.
:::

::: answer chk:normal-equations
1. $A$ ha righe $(1, 0)$, $(0, 1)$ e $(1, 1)$, e $\mathbf{b} = (1, 1, 0)$. Le equazioni normali sono $2x_1 + x_2 = 1$ e $x_1 + 2x_2 = 1$, quindi $\hat{\mathbf{x}} = (\tfrac13, \tfrac13)$.
2. $(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}(A^{\mathsf T})^{\mathsf T} = A^{\mathsf T}A$ per la @prop:transpose-product.
3. Le soluzioni formano $\hat{\mathbf{x}} + N(A)$, e $\dim N(A) = 3 - 2 = 1$ per il @thm:rank-nullity. Quindi formano una retta in $\mathbb{R}^3$.
4. $A^{\mathsf T}A = \begin{bmatrix} 4 & 2 \\ 2 & 2 \end{bmatrix}$ ha determinante $4$, quindi l'area è $2$.
:::

::: answer chk:fitting
1. $\bar t = 1$ e $\bar y = \tfrac23$. Le somme sono $\sum (t_i - \bar t)(y_i - \bar y) = \tfrac23 + 0 + \tfrac13 = 1$ e $\sum (t_i - \bar t)^2 = 2$, quindi $\hat d = \tfrac12$, $\hat c = \tfrac16$ e la retta è $y = \tfrac16 + \tfrac12 t$.
2. La prima equazione normale dice che i residui hanno somma 0, e dividendo per $m$ si ottiene $\bar y - \hat c - \hat d\,\bar t = 0$.
3. Le righe sono $(1, t_i, t_i^2)$: $(1, -1, 1)$, $(1, 0, 0)$, $(1, 1, 1)$ e $(1, 2, 4)$.
4. Le righe $(2x_i, 2y_i, 1)$ e i termini noti $x_i^2 + y_i^2$ danno $c = 0$, $4a + c = 4$, $4b + c = 4$ e $4a + 4b + c = 8$. Questo sistema ha soluzione esatta $a = b = 1$ e $c = 0$: i quattro punti stanno sulla circonferenza di centro $(1, 1)$ e raggio $\sqrt2$.
:::

::: answer chk:least-squares-qr
1. $Q^{\mathsf T}\mathbf{b} = \tfrac12(1 + 0 + 1 + 2, 1 - 0 + 1 - 2) = (2, 0)$. La sostituzione all'indietro in $2x_1 + x_2 = 2$, $x_2 = 0$ dà $\hat{\mathbf{x}} = (1, 0)$.
2. $\lVert \mathbf{c}_2 \rVert^2$ è la somma minima dei quadrati degli errori, e vale $0$ quando $\mathbf{b}$ appartiene a $C(A)$. Quindi $\mathbf{c}_2 = \mathbf{0}$.
3. Accanto a $1$, i numeri in doppia precisione distano tra loro $2^{-52} \approx 2.2 \cdot 10^{-16}$. Il numero $1 + 10^{-16}$ è sopra $1$ di meno di mezzo passo, quindi viene arrotondato a $1$. Il numero $1 + 10^{-8}$ è milioni di passi sopra $1$.
:::

::: answer chk:approximation
1. $\mathbf{c}_0 = (1, 1, 1, 1)$, $\mathbf{c}_1 = (1, 0, -1, 0)$ e $\mathbf{s}_1 = (0, 1, 0, -1)$. I tre prodotti scalari sono $1 - 1 = 0$, $1 - 1 = 0$ e $0$.
2. $a_0 = \tfrac14(1 + 2 + 3 + 2) = 2$, $a_1 = \tfrac24(1 - 3) = -1$ e $b_1 = \tfrac24(2 - 2) = 0$.
3. I vettori sono ortogonali, quindi il coefficiente di ciascuno è $(\mathbf{f} \cdot \mathbf{v})/(\mathbf{v} \cdot \mathbf{v})$, che non dipende dagli altri vettori.
:::

::: answer chk:conditioning
1. $\lVert A\mathbf{x} \rVert^2 = 4x_1^2 + 0.0001x_2^2$, quindi $\sigma_{\max} = 2$, $\sigma_{\min} = 0.01$ e $\kappa(A) = 200$.
2. Quando $\mathbf{b}$ è ortogonale a $C(A)$, vale $A^{\mathsf T}\mathbf{b} = \mathbf{0}$. Allora $\hat{\mathbf{x}} = \mathbf{0}$ se le colonne sono indipendenti, e la stima relativa non dice nulla.
3. La fattorizzazione QR perde circa 6 cifre sulle 16 e ne conserva circa 10. Le equazioni normali ne perdono circa 12 e ne conservano circa 4.
:::

## Esercizi

::: solution exr:lsq-normal-small
1. $A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ e $A^{\mathsf T}\mathbf{b} = (5, 6)$, quindi $\hat{\mathbf{x}} = (\tfrac43, \tfrac73)$ e $\mathbf{r} = (-\tfrac13, -\tfrac13, \tfrac13)$. Verifica: $-\tfrac13 + \tfrac13 = 0$ due volte.
2. $A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}$ e $A^{\mathsf T}\mathbf{b} = (11, 23)$, quindi $\hat{\mathbf{x}} = (\tfrac45, \tfrac{13}{10})$ e $\mathbf{r} = (-0.4, 0.2, -0.1, 0.3)$. Verifica: le componenti hanno somma 0, e $2(-0.4) + 0 - 0.1 + 3(0.3) = 0$.
3. $A^{\mathsf T}A = 9$ e $A^{\mathsf T}\mathbf{b} = 9$, quindi $\hat x = 1$ e $\mathbf{r} = (2, -2, 1)$. Verifica: $2 - 4 + 2 = 0$.
:::

::: solution exr:lsq-regression-points
1. $\bar t = 2$, $\bar y = \tfrac83$, $\hat d = 3/2$ e $\hat c = -\tfrac13$. La retta è $y = -\tfrac13 + \tfrac32 t$, con residui $-\tfrac16$, $\tfrac13$, $-\tfrac16$ e somma dei quadrati $\tfrac16$.
2. $\bar t = 0.5$, $\bar y = 2$, $\hat d = 7/5 = 1.4$ e $\hat c = 1.3$. La retta è $y = 1.3 + 1.4t$, con residui $0.1$, $-0.3$, $0.3$, $-0.1$ e somma dei quadrati $0.2$.
3. $\bar t = 2$, $\bar y = 2$, $\hat d = -13/10 = -1.3$ e $\hat c = 4.6$. La retta è $y = 4.6 - 1.3t$, con residui $0.4$, $-0.3$, $0$, $-0.7$, $0.6$ e somma dei quadrati $1.1$.
:::

::: solution exr:lsq-is-solution
$A^{\mathsf T}\mathbf{r}$ ha componenti $r_1 + r_2 + r_3$ e $r_2 + 2r_3$.

1. $\mathbf{x} = (1, 1)$: $\mathbf{r} = (-1, 1, 0)$ e $A^{\mathsf T}\mathbf{r} = (0, 1)$. Non è una soluzione ai minimi quadrati.
2. $\mathbf{x} = (\tfrac12, \tfrac32)$: $\mathbf{r} = (-\tfrac12, 1, -\tfrac12)$ e $A^{\mathsf T}\mathbf{r} = (0, 0)$. È una soluzione ai minimi quadrati, e l'unica, poiché le colonne sono indipendenti.
3. $\mathbf{x} = (0, 2)$: $\mathbf{r} = (0, 1, -1)$ e $A^{\mathsf T}\mathbf{r} = (0, -1)$. Non è una soluzione ai minimi quadrati.
:::

::: solution exr:lsq-through-origin
$\mathbf{t} \cdot \mathbf{y} = 0.9 + 4.2 + 8.7 + 16.8 = 30.6$ e $\mathbf{t} \cdot \mathbf{t} = 30$, quindi $\hat d = 1.02$. I residui sono $-0.12$, $0.06$, $-0.16$ e $0.12$, con somma dei quadrati $0.058$. La retta di regressione completa è $y = -0.15 + 1.07t$, con residui $-0.02$, $0.11$, $-0.16$, $0.07$ e somma dei quadrati $0.043$. L'adattamento completo non è mai peggiore, poiché le rette per l'origine sono un sottoinsieme di tutte le rette: il minimo si cerca su un insieme più grande.
:::

::: solution exr:lsq-parabola
$A$ ha righe $(1, -1, 1)$, $(1, 0, 0)$, $(1, 1, 1)$ e $(1, 2, 4)$, e
$$ A^{\mathsf T}A = \begin{bmatrix} 4 & 2 & 6 \\ 2 & 6 & 8 \\ 6 & 8 & 18 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{y} = \begin{bmatrix} 7 \\ 7 \\ 19 \end{bmatrix} . $$
La soluzione è $(c_0, c_1, c_2) = (\tfrac{3}{20}, -\tfrac{11}{20}, \tfrac54)$. I residui sono $\tfrac{1}{20}$, $-\tfrac{3}{20}$, $\tfrac{3}{20}$ e $-\tfrac{1}{20}$, con somma dei quadrati $\tfrac{1}{20}$. La retta di regressione $y = 1.4 + 0.7t$ ha somma $6.3$. Una retta è una parabola con $c_2 = 0$, quindi la parabola migliore è almeno altrettanto buona.
:::

::: solution exr:lsq-projection-matrix
1. $A^{\mathsf T}A = \begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}$ e $(A^{\mathsf T}A)^{-1} = \tfrac16\begin{bmatrix} 5 & -3 \\ -3 & 3 \end{bmatrix}$, quindi
$$ P = \frac16\begin{bmatrix} 5 & 2 & -1 \\ 2 & 2 & 2 \\ -1 & 2 & 5 \end{bmatrix} . $$
È simmetrica, e moltiplicando si ottiene $P^2 = P$.
2. $I - P = \tfrac16\begin{bmatrix} 1 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 1 \end{bmatrix} = \mathbf{u}\mathbf{u}^{\mathsf T}/(\mathbf{u}^{\mathsf T}\mathbf{u})$ con $\mathbf{u} = (1, -2, 1)$. Il vettore $\mathbf{u}$ è ortogonale a entrambe le colonne, e $C(A)^{\perp}$ ha dimensione $3 - 2 = 1$, quindi è la retta per $\mathbf{u}$.
3. $P\mathbf{b} = (\tfrac12, 2, \tfrac72)$ e $(I - P)\mathbf{b} = (-\tfrac12, 1, -\tfrac12)$, come nell'@exr:lsq-is-solution.
:::

::: solution exr:lsq-weighted
1. Il nuovo sistema ha matrice $W^{1/2}A$ e termine noto $W^{1/2}\mathbf{b}$, dove $W^{1/2}$ è diagonale con elementi $\sqrt{w_i}$. Il suo residuo ha elementi $\sqrt{w_i}\,r_i$ e lunghezza al quadrato $\sum w_i r_i^2$. Le sue equazioni normali sono $(W^{1/2}A)^{\mathsf T}W^{1/2}A\hat{\mathbf{x}} = (W^{1/2}A)^{\mathsf T}W^{1/2}\mathbf{b}$, cioè $A^{\mathsf T}WA\hat{\mathbf{x}} = A^{\mathsf T}W\mathbf{b}$.
2. La media pesata $(5.1 + 4.9 + 2 \cdot 5.3)/4 = 5.15$.
3. Il residuo di $2x = 6$ è $2(3 - x)$ e il suo quadrato è $4(3 - x)^2$. Quindi si tratta di $x = 3$ con peso 4, e la media pesata è $(1 \cdot 1 + 4 \cdot 3)/5 = 2.6$.
:::

::: solution exr:lsq-qr-hand
1. $r_{11} = 3$ e $\mathbf{q}_1 = \tfrac13(1, 2, 2)$. Quindi $r_{12} = \mathbf{q}_1 \cdot (3, 0, 3) = 3$, $\mathbf{v}_2 = (3, 0, 3) - (1, 2, 2) = (2, -2, 1)$, $r_{22} = 3$ e $\mathbf{q}_2 = \tfrac13(2, -2, 1)$.
2. $Q^{\mathsf T}\mathbf{b} = (\tfrac53, \tfrac13)$. Quindi $3x_2 = \tfrac13$ dà $x_2 = \tfrac19$, e $3x_1 + 3x_2 = \tfrac53$ dà $x_1 = \tfrac49$. Le equazioni normali $9x_1 + 9x_2 = 5$, $9x_1 + 18x_2 = 6$ danno lo stesso risultato.
3. $3 - \tfrac{25}{9} - \tfrac19 = \tfrac19$. Con la $Q$ ortogonale completa, $\lVert Q^{\mathsf T}\mathbf{b} \rVert^2 = \lVert \mathbf{b} \rVert^2$, quindi $\lVert \mathbf{c}_2 \rVert^2 = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{c}_1 \rVert^2$. Verifica: $\mathbf{r} = (\tfrac29, \tfrac19, -\tfrac29)$ ha $\lVert \mathbf{r} \rVert^2 = \tfrac19$.
:::

::: solution exr:lsq-exponential
1. I dati $\ln 2 = 0.693$, $\ln 3 = 1.099$ e $\ln 7 = 1.946$ in $t = 0, 1, 2$ danno $\hat k = (1.946 - 0.693)/2 = 0.626$ e $\ln C = 1.246 - 0.626 = 0.620$, quindi $C = 1.86$ e $y \approx 1.86\,e^{0.626t}$.
2. Una piccola variazione $\delta y$ cambia $\ln y$ di circa $\delta y / y$. Quindi uno stesso errore in $y$ conta di più in $\ln y$ quando $y$ è piccolo. L'adattamento logaritmico è vicino a un adattamento pesato di $y$ con pesi $1/y_i^2$.
:::

::: solution exr:lsq-fourier-small
1. Con $\cos t_k = 1, \tfrac12, -\tfrac12, -1, -\tfrac12, \tfrac12$ e $\cos 2t_k = 1, -\tfrac12, -\tfrac12, 1, -\tfrac12, -\tfrac12$: $a_0 = \tfrac86 = \tfrac43$, $a_1 = \tfrac26(3 - 1) = \tfrac23$ e $a_2 = \tfrac26(3 - 1) = \tfrac23$. I seni danno $b_1 = b_2 = 0$, perché i campioni $f(t_k)$ e $f(t_{6-k})$ sono uguali e i seni in quei punti sono opposti.
2. $\lVert \mathbf{f} \rVert^2 = 14$ e $6a_0^2 = \tfrac{32}{3}$. Grado 1: $14 - \tfrac{32}{3} - 3 \cdot \tfrac49 = 2$. Grado 2: $2 - \tfrac43 = \tfrac23$.
3. Il resto è $\tfrac13\mathbf{c}_3$: in $t_0$ l'approssimazione è $\tfrac43 + \tfrac23 + \tfrac23 = \tfrac83$ e $3 - \tfrac83 = \tfrac13$, e così via con segni alterni. Il coefficiente è $(\mathbf{f} \cdot \mathbf{c}_3)/(\mathbf{c}_3 \cdot \mathbf{c}_3) = \tfrac26$, e $\mathbf{c}_3 \cdot \mathbf{c}_3 = N$, non $N/2$, perché $\cos^2(3t_k) = 1$ in ogni campione.
:::

::: solution exr:lsq-gram-volume
$A^{\mathsf T}A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$ ha determinante $2 \cdot 3 - 1 \cdot 1 + 1 \cdot (-1) = 4$, quindi il volume è $2$. Per la faccia, $2 \cdot 2 - 1^2 = 3$, e l'area è $\sqrt3$.
:::

::: solution exr:lsq-condition-diagonal
1. $\lVert A\mathbf{x} \rVert^2 = 4x_1^2 + \tfrac14 x_2^2$, quindi $\sigma_{\max} = 2$, $\sigma_{\min} = \tfrac12$ e $\kappa(A) = 4$.
2. $\hat{\mathbf{x}} = (1, 0)$ e $\mathbf{p} = (2, 0, 0)$. La variazione dà $\delta\hat{\mathbf{x}} = (0, 0.02)$. Il membro di sinistra dell'@eq:lsq-sensitivity è $0.02$, e quello destro è $4 \cdot 0.01/2 = 0.02$.
3. Se le colonne sono ortogonali con lunghezza $L$, allora $\lVert A\mathbf{x} \rVert^2 = \sum_j x_j^2 L^2 = L^2\lVert \mathbf{x} \rVert^2$, quindi ogni dilatazione è $L$, e $\kappa(A) = L/L = 1$.
:::

::: hint exr:lsq-normal-proof
Lo sviluppo è $\lVert \mathbf{r} - A\mathbf{y} \rVert^2 = \lVert \mathbf{r} \rVert^2 - 2\,\mathbf{y} \cdot A^{\mathsf T}\mathbf{r} + \lVert A\mathbf{y} \rVert^2$. Se $A^{\mathsf T}\mathbf{r} = \mathbf{0}$, il termine centrale si annulla. Se non è così, prendi $\mathbf{y} = s\,A^{\mathsf T}\mathbf{r}$ con $s > 0$ piccolo: il termine centrale è $-2s\lVert A^{\mathsf T}\mathbf{r} \rVert^2$ e l'ultimo è $s^2$ moltiplicato per una costante.
:::

::: hint exr:lsq-ata-proof
1. Vedi la dimostrazione del @thm:ata-invertible: $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ dà $\lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = 0$.
2. Entrambe le matrici hanno $n$ colonne.
3. $C(A^{\mathsf T}A) \subseteq C(A^{\mathsf T})$ perché $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}(A\mathbf{x})$. Entrambe hanno dimensione $\operatorname{rank} A$, per il punto 2 e perché $\operatorname{rank} A^{\mathsf T} = \operatorname{rank} A$.
:::

::: hint exr:lsq-mean-minimizes
1. Scrivi $b_i - x = (b_i - \bar b) - (x - \bar b)$ e usa $\sum (b_i - \bar b) = 0$.
2. La proiezione di $\mathbf{b}$ sulla retta per $\mathbf{1}$ è $\frac{\mathbf{b} \cdot \mathbf{1}}{\mathbf{1} \cdot \mathbf{1}}\mathbf{1} = \bar b\,\mathbf{1}$.
3. Con $\bar t = 0$, $\mathbf{1} \cdot \mathbf{t} = m\bar t = 0$, e $A^{\mathsf T}A$ è diagonale.
:::

::: hint exr:lsq-residual-fit
1. $\mathbf{p}$ appartiene a $C(A)$ e $\mathbf{r}$ a $C(A)^{\perp}$. Poi usa il teorema di Pitagora.
2. Se $\mathbf{1}$ appartiene a $C(A)$, allora $\mathbf{1} \cdot \mathbf{r} = 0$.
3. Prova con i punti $(1, 1)$ e $(2, 1)$: la pendenza è $\tfrac35$.
:::

::: hint exr:lsq-history
1. Legendre: una regola semplice che bilancia gli errori e dà la media per un'incognita. Gauss: i valori più probabili quando gli errori seguono la legge normale.
2. Gauss chiese quale legge degli errori rende la media il valore più probabile, e trovò la legge normale. Con quella legge i valori più probabili rendono minima $\sum r_i^2$, per l'esponente della densità.
3. Consulta la discussione di Stigler sui taccuini di Gauss, le sue lettere e i resoconti di altri astronomi.
:::

::: hint exr:lsq-outlier
1. Per l'@eq:lsq-regression-line la lettura errata sposta la pendenza di $20(t_9 - \bar t)/\sum (t_i - \bar t)^2 = 20 \cdot 4.5/82.5 \approx 1.1$.
2. Ci sono 45 coppie. La migliore si muove appena quando $y_9$ cambia, poiché può passare per due punti buoni e pagare $|r_9|$ una sola volta.
3. Nei minimi quadrati l'effetto di un punto cresce senza limite con il suo errore. Con i minimi valori assoluti è limitato.
:::
