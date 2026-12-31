---
title: Soluzioni
source: content/P2-statistics/10-least-squares-regression/solutions.md
source_hash: "77b53f81"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ols-line
1. $\bar x = 1$, $\bar y = 2$, $S_{xx} = 2$ e $S_{xy} = 1$, quindi la pendenza è $0.5$, l'intercetta è $2 - 0.5 = 1.5$ e la retta è $y = 1.5 + 0.5x$.
2. Per il figlio si prevedono $0.5 \cdot 14 = 7$ cm sopra la media dei figli.
3. L'intercetta è $\bar y - \hat\beta_1\bar x$, quindi la retta assume il valore $\bar y$ in $\bar x$.
:::

::: answer chk:ols-model
1. Le righe sono $(1, -1, 1)$, $(1, 0, 0)$, $(1, 1, 1)$ e $(1, 2, 4)$. Il rango è 3, poiché tre valori distinti di $x$ fissano un polinomio di secondo grado.
2. I valori previsti sono le medie dei gruppi: 5, 5, 5, 8, 8, 8.
3. Il primo no, poiché non è lineare in $\beta_1$. Il secondo sì, con il regressore $e^{x_i}$.
:::

::: answer chk:ols-estimator
1. $X^{\mathsf T}X = \begin{bmatrix} 5 & 15 \\ 15 & 55 \end{bmatrix}$ e $X^{\mathsf T}\mathbf{y} = (20, 69)$. L'inversa è $\frac{1}{50}\begin{bmatrix} 55 & -15 \\ -15 & 5 \end{bmatrix}$, e $\hat{\boldsymbol{\beta}} = \frac{1}{50}(1100 - 1035, -300 + 345) = (1.3, 0.9)$.
2. $(I - H)^2 = I - 2H + H^2 = I - H$, poiché $H^2 = H$.
3. $\operatorname{tr} H = 4$, quindi il valore medio di leva è $\frac{4}{20} = 0.2$.
:::

::: answer chk:ols-moments
1. $\hat\beta_0 = \bar Y$, con varianza $\frac{\sigma^2}{n}$, e $s^2$ è la varianza campionaria.
2. Cinque carichi a 0 kg e cinque a 10 kg: così $S_{xx} = 250$ è il più grande possibile. Questo disegno non permette di verificare che la risposta sia lineare nell'intervallo.
3. Il valore previsto in $x$ ha varianza $\sigma^2\big(\frac1n + \frac{(x - \bar x)^2}{S_{xx}}\big)$, minima in $\bar x = 5.5$.
:::

::: answer chk:ols-inference
1. $t_2 = \frac{1.8}{0.6} = 3$, con $25 - 3 = 22$ gradi di libertà.
2. La sua varianza $\sigma^2(1 + q_0)$ aggiunge la varianza del nuovo errore alla varianza $\sigma^2q_0$ del valore previsto.
3. Le parti 2 e 4 usano $s^2 = \frac{\operatorname{RSS}}{n - p}$. Quando $p = n$, l'adattamento passa per ogni punto, $\operatorname{RSS} = 0$, e non resta niente per stimare $\sigma^2$.
:::

::: answer chk:ols-diagnostics
1. $\frac{2p}{n} = 0.2$, e $0.45 > 0.2$, quindi sì.
2. $D_i = \frac{4}{2} \cdot \frac{0.5}{0.5} = 2$.
3. Per una retta, $R^2 = r^2$, e la correlazione è simmetrica in $x$ e $y$.
:::

::: answer chk:ols-ridge
1. $\frac{1}{1 - 0.9} = 10$.
2. Tende a $\mathbf{0}$ per $\lambda \to \infty$, e a $\hat{\boldsymbol{\beta}}$ per $\lambda \to 0$.
3. Poiché $\frac{d_j^2}{d_j^2 + \lambda} = \frac{0.01}{1.01} \approx 0.0099$: quella componente quasi scompare.
:::

::: answer chk:ols-model-choice
1. $\bar R^2 = 1 - 0.40 \cdot \frac{39}{35} = 0.554$.
2. $\frac{0.3}{1 - 0.9} = 3$.
3. Ogni termine $\frac{e_i^2}{(1 - h_{ii})^2}$ è almeno $e_i^2$, poiché $0 \le h_{ii} < 1$.
:::

::: answer chk:ols-computing
1. Circa 12 delle 16 cifre con le equazioni normali, poiché $\kappa(X^{\mathsf T}X) = 10^{12}$, e circa 6 con QR.
2. $X^{\mathsf T}X = VD^2V^{\mathsf T}$, quindi i suoi valori singolari sono i $d_j^2$, e il rapporto tra il più grande e il più piccolo viene elevato al quadrato.
3. $\sum_i h_{ii}$ è la somma dei quadrati degli elementi di $Q_1$, cioè $\operatorname{tr}(Q_1^{\mathsf T}Q_1) = \operatorname{tr} I_p = p$.
:::

## Esercizi

::: solution exr:ols-five-points
1. $\bar x = 2$, $\bar y = 5$, $S_{xx} = 10$ e $S_{xy} = 17$, quindi $\hat\beta_1 = 1.7$, $\hat\beta_0 = 5 - 3.4 = 1.6$, e la retta è $y = 1.6 + 1.7x$.
2. I valori previsti sono $1.6, 3.3, 5.0, 6.7, 8.4$, e i residui sono $0.4, -0.3, 0, -0.7, 0.6$. La loro somma è 0, e $\sum_i x_ie_i = 0 - 0.3 + 0 - 2.1 + 2.4 = 0$.
3. $\operatorname{RSS} = 0.16 + 0.09 + 0 + 0.49 + 0.36 = 1.10$ e $s^2 = \frac{1.10}{3} = 0.367$.
:::

::: solution exr:ols-design
1. Le righe sono $(1, 0, 0)$ due volte, $(1, 1, 0)$ due volte e $(1, 0, 1)$ due volte. Il rango è 3.
2. Le righe sono $(1, 1, 0, 0)$, $(1, 0, 1, 0)$ e $(1, 0, 0, 1)$, ognuna due volte. La somma delle tre colonne indicatrici è la prima colonna, quindi il rango è 3, non 4.
3. Una colonna $(1, 2, 3, 4, 5, 6)$, di rango 1.

Il modello 2 ha un indicatore di troppo, come nel @pit:ols-dummy-trap, e non esiste una stima unica.
:::

::: solution exr:ols-r-squared
1. $\operatorname{TSS} = 9 + 4 + 0 + 1 + 16 = 30$ e $R^2 = 1 - \frac{1.1}{30} = 0.963$. Inoltre $r = \frac{17}{\sqrt{10 \cdot 30}} = 0.981$ e $r^2 = 0.963$.
2. $\bar R^2 = 1 - \frac{1.1/3}{30/4} = 0.951$.
3. $R^2 = 1 - \frac{0.457}{30} = 0.985$ e $\bar R^2 = 1 - \frac{0.457/2}{30/4} = 0.970$. Anche la seconda misura aumenta, quindi preferisce la curva. Con cinque punti, questa è una prova debole.
:::

::: solution exr:ols-hat-projection
1. $(X^{\mathsf T}X)^{-1}$ è simmetrica, quindi $H^{\mathsf T} = H$. $H^2 = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H$, e nello stesso modo $HX = X$. $\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T}X)^{-1}X^{\mathsf T}X\big) = \operatorname{tr} I_p = p$.
2. $(I - H)^{\mathsf T} = I - H$, $(I - H)^2 = I - 2H + H^2 = I - H$, e $\operatorname{tr}(I - H) = n - p$.
3. $X^{\mathsf T}\mathbf{e} = X^{\mathsf T}(I - H)\mathbf{Y} = (X - HX)^{\mathsf T}\mathbf{Y} = \mathbf{0}$. Con una colonna dell'intercetta, i residui hanno somma 0.
:::

::: solution exr:ols-covariance
1. $\operatorname{Cov}(\hat{\boldsymbol{\beta}}, \mathbf{e}) = (X^{\mathsf T}X)^{-1}X^{\mathsf T}(\sigma^2I)(I - H) = \sigma^2(X^{\mathsf T}X)^{-1}(X - HX)^{\mathsf T} = 0$.
2. Per una retta, $(X^{\mathsf T}X)^{-1} = \frac{1}{nS_{xx}}\begin{bmatrix} \sum x_i^2 & -\sum x_i \\ -\sum x_i & n \end{bmatrix}$, e l'elemento $(1, 2)$ moltiplicato per $\sigma^2$ è $-\frac{\bar x\sigma^2}{S_{xx}}$.
3. Esattamente quando $\bar x = 0$. Nella @fig:ols-sampling, $\bar x = 5.5 > 0$: le rette ruotano attorno a un punto vicino a $x = 5.5$, quindi una retta più ripida incontra l'asse $x = 0$ più in basso.
:::

::: solution exr:ols-rss-mean
1. $\mathbf{Y}^{\mathsf T}A\mathbf{Y} = \operatorname{tr}(A\mathbf{Y}\mathbf{Y}^{\mathsf T})$ e $E\,\mathbf{Y}\mathbf{Y}^{\mathsf T} = \Sigma + \boldsymbol{\mu}\boldsymbol{\mu}^{\mathsf T}$.
2. Poni $A = I - H$, $\Sigma = \sigma^2I$ e $\boldsymbol{\mu} = X\boldsymbol{\beta}$. Allora $\operatorname{tr}(A\Sigma) = (n - p)\sigma^2$ e $(I - H)X\boldsymbol{\beta} = \mathbf{0}$.
3. No. La radice quadrata è strettamente concava, quindi $E s < \sqrt{E s^2} = \sigma$ a meno che $s$ non sia costante.
:::

::: solution exr:ols-slope-interval
1. $s = \sqrt{0.367} = 0.606$ e $\operatorname{se}_1 = \frac{s}{\sqrt{S_{xx}}} = \frac{0.606}{\sqrt{10}} = 0.192$.
2. $1.7 \pm 3.182 \cdot 0.192 = 1.7 \pm 0.61$, cioè $[1.09, 2.31]$.
3. $t = \frac{1.7 - 2}{0.192} = -1.57$, e $|t| < 3.182$. Il valore 2 rientra nell'intervallo, quindi è compatibile con i dati.
:::

::: solution exr:ols-line-hat-values
1. Con l'inversa indicata nell'@exr:ols-covariance, $h_{ii} = \frac{\sum_j x_j^2 - 2x_i\sum_j x_j + nx_i^2}{nS_{xx}}$. Poni $\sum_j x_j^2 = S_{xx} + n\bar x^2$ per ottenere la formula.
2. $h_{ii} = 0.2 + \frac{(x_i - 2)^2}{10}$ dà $0.6, 0.3, 0.2, 0.3, 0.6$, con somma 2.
3. $C(X)$ contiene $\mathbf{1}$, quindi $H - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$ è la proiezione ortogonale sulla parte di $C(X)$ ortogonale a $\mathbf{1}$. I suoi elementi diagonali $h_{ii} - \frac1n$ sono lunghezze al quadrato, quindi sono almeno 0.
:::

::: hint exr:ols-compute
1. Aspettati un errore relativo vicino a $10^{-6}$ da `Fit` e superiore a 1 da `NormalEquations`, come nell'@ex:ols-ill-conditioned.
2. Tutti e due i metodi danno circa 14 cifre corrette, poiché $\kappa = 14.7$.
3. Le due colonne di CV coincidono a meno degli arrotondamenti. Nelle nostre esecuzioni, il grado 3 ha generalmente la CV più piccola, non il vero grado 4: su $[10, 11]$, un polinomio di terzo grado approssima $x^4$ a meno di $0.008$, ben al di sotto del rumore.
:::

::: solution exr:ols-delete-one-sm
1. Moltiplica $A - \mathbf{x}\mathbf{x}^{\mathsf T}$ per il secondo membro, e usa il fatto che $\mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}$ è un numero.
2. Poni $h = \mathbf{x}_i^{\mathsf T}A^{-1}\mathbf{x}_i$, e usa $X^{\mathsf T}\mathbf{Y} = A\hat{\boldsymbol{\beta}}$. Il prodotto è $\hat{\boldsymbol{\beta}} - A^{-1}\mathbf{x}_iY_i + \frac{A^{-1}\mathbf{x}_i(\hat Y_i - hY_i)}{1 - h} = \hat{\boldsymbol{\beta}} - \frac{A^{-1}\mathbf{x}_i(Y_i - \hat Y_i)}{1 - h}$.
3. Moltiplica per $\mathbf{x}_i^{\mathsf T}$: $Y_i - \hat y_{(i)} = e_i + \frac{h_{ii}e_i}{1 - h_{ii}} = \frac{e_i}{1 - h_{ii}}$. Eleva al quadrato, somma e dividi per $n$.
:::

::: solution exr:ols-inference-rotation
1. $\mathbf{W} \sim \mathcal{N}_n(Q^{\mathsf T}X\boldsymbol{\beta}, \sigma^2Q^{\mathsf T}Q) = \mathcal{N}_n(Q^{\mathsf T}X\boldsymbol{\beta}, \sigma^2I)$ per il @thm:sdist-mvn-affine. Poiché $Q_1^{\mathsf T}X = R$ e $Q_2^{\mathsf T}X = 0$, le medie sono $R\boldsymbol{\beta}$ e poi $n - p$ zeri.
2. $X^{\mathsf T}X = R^{\mathsf T}R$ e $X^{\mathsf T}\mathbf{Y} = R^{\mathsf T}Q_1^{\mathsf T}\mathbf{Y}$. Inoltre $H = Q_1Q_1^{\mathsf T}$, quindi $I - H = Q_2Q_2^{\mathsf T}$, e $\lVert(I - H)\mathbf{Y}\rVert = \lVert Q_2^{\mathsf T}\mathbf{Y}\rVert$.
3. $\hat{\boldsymbol{\beta}}$ dipende dalle prime $p$ componenti di $\mathbf{W}$ e $\operatorname{RSS}$ dalle ultime $n - p$, che sono indipendenti. $\frac{\operatorname{RSS}}{\sigma^2}$ è una somma dei quadrati di $n - p$ variabili normali standard.
:::

::: solution exr:ols-indicator-t
1. Sia $n = n_1 + n_2$. $X^{\mathsf T}X = \begin{bmatrix} n & n_2 \\ n_2 & n_2 \end{bmatrix}$ e $X^{\mathsf T}\mathbf{y} = (\sum_i y_i, \sum_{\text{gruppo 2}} y_i)$. Risolvendo si ottiene il risultato.
2. I valori previsti sono le medie dei gruppi, quindi $\operatorname{RSS} = (n_1 - 1)s_1^2 + (n_2 - 1)s_2^2$, con $n - 2$ gradi di libertà.
3. L'elemento $(2, 2)$ di $(X^{\mathsf T}X)^{-1}$ è $\frac{n}{n_1n_2} = \frac{1}{n_1} + \frac{1}{n_2}$. Nell'@ex:ols-indicator, $s = 1$ e $t_1 = \frac{3}{\sqrt{2/3}} = 3.67$.
:::

::: solution exr:ols-ridge-svd
1. Il disegno con le righe in più ha matrice di Gram $X^{\mathsf T}X + \lambda I$ e prodotto $X^{\mathsf T}\mathbf{Y}$ con la risposta.
2. $S_\lambda = UD(D^2 + \lambda I)^{-1}DU^{\mathsf T}$, e $\operatorname{tr}(UMU^{\mathsf T}) = \operatorname{tr} M$. I limiti sono $p$ e 0: la traccia conta il numero effettivo di parametri.
:::

::: solution exr:ols-add-column
1. Ogni $X_1\mathbf{b}$ è uguale a $X_2(\mathbf{b}, 0)$, quindi il minimo sull'insieme più grande non è maggiore.
2. Poni $\tilde{\mathbf{z}} = (I - H_1)\mathbf{z} \ne \mathbf{0}$. Allora $C(X_2)$ è $C(X_1)$ più la retta generata da $\tilde{\mathbf{z}}$, ortogonale a $C(X_1)$, e $\operatorname{RSS}_2 = \operatorname{RSS}_1 - \frac{(\mathbf{e}_1^{\mathsf T}\tilde{\mathbf{z}})^2}{\lVert\tilde{\mathbf{z}}\rVert^2}$.
3. $R^2 = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}}$ non diminuisce. $\bar R^2$ può diminuire, poiché il fattore $\frac{n - 1}{n - p}$ cresce con $p$.
:::

::: solution exr:ols-legendre
1. $\sum_i(y_i - \mu)^2$ ha derivata $-2\sum_i(y_i - \mu)$, che è 0 in $\bar y$.
2. Il gradiente in $\mathbf{c}$ è $-2\sum_i(\mathbf{p}_i - \mathbf{c})$, che è $\mathbf{0}$ nella media dei punti.
3. $\ell(\boldsymbol{\beta}, \sigma^2) = -\frac n2\ln(2\pi\sigma^2) - \frac{\lVert\mathbf{y} - X\boldsymbol{\beta}\rVert^2}{2\sigma^2}$. Per ogni $\sigma^2$, è massima in $\hat{\boldsymbol{\beta}}$. Allora $\hat\sigma^2 = \frac{\operatorname{RSS}}{n} = \frac{n - p}{n}s^2$, che è distorta verso il basso.
:::

::: solution exr:ols-galton
1. Siano $P$ la media dei genitori e $C$ il figlio. $\operatorname{Var} P = \frac{\sigma^2}{2}$ e $\operatorname{Cov}(C, P) = \rho\sigma^2$, quindi la pendenza è $2\rho$, e $\rho = \frac13$ dà $\frac23$.
2. $\frac{\operatorname{Cov}(C, P)}{\operatorname{Var} C} = \rho = \frac13$.
3. $\frac{\rho\sigma^2}{\sigma \cdot \sigma/\sqrt2} = \sqrt2\rho \approx 0.47$, più grande di $\rho$: la media di due genitori predice meglio di uno.
:::

::: solution exr:ols-cook
1. Per la parte 1 del @thm:ols-normal-inference e il @thm:sdist-projection-chi-squared, $\frac{1}{\sigma^2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}) \sim \chi^2(p)$. Per le parti 2 e 3, è indipendente da $\frac{(n - p)s^2}{\sigma^2} \sim \chi^2(n - p)$. Il loro rapporto, scalato per $\frac{n - p}{p}$, ha legge $F(p, n - p)$.
2. $D_i$ è il primo membro della disuguaglianza in $\mathbf{b} = \hat{\boldsymbol{\beta}}_{(i)}$, diviso per $ps^2$.
3. Nessuno: il più grande $D_i$ è $0.39 < 0.881$.
:::
