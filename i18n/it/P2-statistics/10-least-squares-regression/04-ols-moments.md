---
title: La media e la covarianza dello stimatore
source: content/P2-statistics/10-least-squares-regression/04-ols-moments.md
source_hash: "02f492f0"
translator: agent
reviewed_by: ""
---

Ripeti l'esperimento di Lan con gli stessi carichi: le letture cambiano, quindi cambia anche la retta adattata. La @fig:ols-sampling mostra trenta adattamenti di un modello. Le rette si disperdono attorno alla retta vera, di più agli estremi che in mezzo. Questa sezione calcola la media e la matrice di covarianza di $\hat{\boldsymbol{\beta}}$ e trova uno stimatore non distorto di $\sigma^2$.

## Media e covarianza

Usiamo due regole per un vettore aleatorio $\mathbf{Z}$ e una matrice fissa $A$: $E(A\mathbf{Z}) = A\,E\mathbf{Z}$ e $\operatorname{Cov}(A\mathbf{Z}) = A \operatorname{Cov}(\mathbf{Z}) A^{\mathsf T}$. Tutte e due vengono dalla linearità della media, voce per voce.

::: theorem thm:ols-moments (Media e covarianza dello stimatore dei minimi quadrati)
Nel modello della @def:ols-linear-model,
$$ E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} , \qquad \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 (X^{\mathsf T}X)^{-1} . $$
Inoltre $E\mathbf{e} = \mathbf{0}$ e $\operatorname{Cov}\mathbf{e} = \sigma^2(I - H)$, quindi $\operatorname{Var} e_i = \sigma^2(1 - h_{ii})$, dove $h_{ii}$ è l'elemento $(i, i)$ di $H$.
:::

::: proof
Sia $A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$. Allora $AX = I_p$, quindi
$$ \hat{\boldsymbol{\beta}} = A(X\boldsymbol{\beta} + \boldsymbol{\varepsilon}) = \boldsymbol{\beta} + A\boldsymbol{\varepsilon} . $$
Quindi $E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} + A\,E\boldsymbol{\varepsilon} = \boldsymbol{\beta}$ e
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = A(\sigma^2 I)A^{\mathsf T} = \sigma^2 (X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1} = \sigma^2(X^{\mathsf T}X)^{-1} . $$
Per i residui, $(I - H)X = 0$ dà $\mathbf{e} = (I - H)\mathbf{Y} = (I - H)\boldsymbol{\varepsilon}$. Quindi $E\mathbf{e} = \mathbf{0}$ e $\operatorname{Cov}\mathbf{e} = \sigma^2(I - H)(I - H)^{\mathsf T} = \sigma^2(I - H)$, per la @prop:ols-hat-properties.
:::

::: lean thm:ols-moments
:::

Quindi $\hat{\boldsymbol{\beta}}$ è uno stimatore non distorto di $\boldsymbol{\beta}$ (@def:pest-bias). La matrice di covarianza dipende dal disegno attraverso $(X^{\mathsf T}X)^{-1}$ e dal rumore attraverso $\sigma^2$. I residui non hanno varianze uguali: un punto con $h_{ii}$ grande ha un residuo con varianza piccola. La @sec:ols-diagnostics torna su questo fatto.

## Uno stimatore non distorto della varianza

La varianza $\sigma^2$ è la media di $\varepsilon_i^2$. Gli errori non sono osservati, quindi usiamo i residui. I loro quadrati sono in media più piccoli, perché l'adattamento tira la retta verso i punti.

::: proposition prop:ols-rss-expectation (La media della somma dei quadrati dei residui)
Nel modello della @def:ols-linear-model, $E\operatorname{RSS} = (n - p)\sigma^2$. Quindi
$$ s^2 = \frac{\operatorname{RSS}}{n - p} $$
è uno stimatore non distorto di $\sigma^2$.
:::

::: proof
Con la stessa dimostrazione del @thm:ols-moments, $\mathbf{e} = (I - H)\boldsymbol{\varepsilon}$. Poiché $I - H$ è simmetrica e idempotente, $\operatorname{RSS} = \boldsymbol{\varepsilon}^{\mathsf T}(I - H)\boldsymbol{\varepsilon} = \sum_{i,j} (I - H)_{ij} \varepsilon_i \varepsilon_j$. Ora $E\varepsilon_i\varepsilon_j = \sigma^2$ quando $i = j$ e 0 altrimenti. Quindi
$$ E\operatorname{RSS} = \sigma^2 \sum_i (I - H)_{ii} = \sigma^2 \operatorname{tr}(I - H) = (n - p)\sigma^2 , $$
per la @prop:ols-hat-properties.
:::

::: lean prop:ols-rss-expectation
:::

Il divisore $n - p$ conta le dimensioni rimaste per i residui dopo che l'adattamento ne ha usate $p$. Per $p = 1$ e $X = \mathbf{1}$, i valori previsti sono tutti $\bar Y$ e $s^2$ è la varianza campionaria con divisore $n - 1$. La radice quadrata $s$ stima $\sigma$ e si chiama **errore standard residuo**. L'errore standard di $\hat\beta_j$ è $\operatorname{se}_j = s\sqrt{c_{jj}}$, dove $c_{jj}$ è l'elemento $(j, j)$ di $(X^{\mathsf T}X)^{-1}$.

## Regressione semplice

Per una retta l'inversa di $X^{\mathsf T}X$ ha una forma chiusa e le formule mostrano come il disegno influisce sulle stime.

::: proposition prop:ols-simple-formulas (Le formule della regressione semplice)
Sia $X$ con righe $(1, x_i)$, con $S_{xx} = \sum_i (x_i - \bar x)^2 > 0$. Allora
$$ (X^{\mathsf T}X)^{-1} = \begin{bmatrix} \frac1n + \frac{\bar x^2}{S_{xx}} & -\frac{\bar x}{S_{xx}} \\ -\frac{\bar x}{S_{xx}} & \frac{1}{S_{xx}} \end{bmatrix} , \qquad h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}} . $$
In particolare $\operatorname{Var}\hat\beta_1 = \frac{\sigma^2}{S_{xx}}$, $\operatorname{Var}\hat\beta_0 = \sigma^2\big(\frac1n + \frac{\bar x^2}{S_{xx}}\big)$ e $\operatorname{Cov}(\hat\beta_0, \hat\beta_1) = -\frac{\sigma^2\bar x}{S_{xx}}$.
:::

::: proof
Qui $X^{\mathsf T}X$ ha elementi $n$, $\sum x_i = n\bar x$ e $\sum x_i^2 = S_{xx} + n\bar x^2$. Il suo determinante è $n(S_{xx} + n\bar x^2) - n^2\bar x^2 = nS_{xx}$ e la formula segue dall'inversa di una matrice $2 \times 2$. Inoltre $h_{ii} = (1, x_i)(X^{\mathsf T}X)^{-1}(1, x_i)^{\mathsf T} = \frac1n + \frac{\bar x^2 - 2x_i\bar x + x_i^2}{S_{xx}}$. Le varianze seguono dal @thm:ols-moments.
:::

::: lean prop:ols-simple-formulas
:::

La varianza della pendenza cala quando $S_{xx}$ cresce. Per misurare bene una pendenza, distribuisci gli $x_i$ in modo ampio. L'intercetta e la pendenza sono correlate negativamente quando $\bar x > 0$: una retta troppo ripida deve partire troppo in basso per passare vicino al punto medio. Se centri gli $x_i$, in modo che $\bar x = 0$, le due stime sono non correlate.

::: example ex:ols-spring-se (Errori standard per la molla)
Nell'@ex:ols-spring, $n = 5$, $p = 2$, $\operatorname{RSS} = 1.9$, quindi $s^2 = \frac{1.9}{3} = 0.6333$ e $s = 0.796$. Con $S_{xx} = 10$ e $\bar x = 3$,
$$ \operatorname{se}(\hat\beta_1) = \sqrt{\frac{0.6333}{10}} = 0.252 , \qquad \operatorname{se}(\hat\beta_0) = \sqrt{0.6333\Big(\frac15 + \frac{9}{10}\Big)} = 0.835 . $$
La correlazione tra le due stime è $\frac{-0.3}{\sqrt{1.1 \cdot 0.1}} = -0.905$. I valori di leva sono $h_{ii} = 0.2 + \frac{(x_i - 3)^2}{10} = 0.6, 0.3, 0.2, 0.3, 0.6$.
:::

::: figure fig:ols-sampling {fig=p2-ols-sampling width=0.8}
Trenta insiemi di dati dal modello $Y = 1 + 0.5x + \varepsilon$ con $x = 1, \dots, 10$ e $\sigma = 1$. (a) Le trenta rette adattate e la retta vera. Si incontrano vicino al punto medio e si disperdono agli estremi. (b) Le trenta coppie $(\hat\beta_0, \hat\beta_1)$ e l'ellisse che contiene la coppia con probabilità $0.95$. La correlazione tra le due stime è $-0.886$.
:::

::: pitfall pit:ols-moment-conditions (Le formule richiedono condizioni sugli errori)
La media $E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta}$ richiede solo $E\boldsymbol{\varepsilon} = \mathbf{0}$. La covarianza $\sigma^2(X^{\mathsf T}X)^{-1}$ richiede inoltre varianze uguali e assenza di correlazione. I dati raccolti nel tempo sono spesso correlati e gli errori spesso crescono con la media. Allora lo stimatore resta non distorto, ma gli errori standard di questa sezione sono sbagliati e spesso troppo piccoli.
:::

::: check chk:ols-moments
1. Nel modello con $X = \mathbf{1}$, quanto valgono $\hat\beta_0$, la sua varianza e $s^2$?
2. Minh può misurare una pendenza con 10 carichi tra 0 e 10 kg. Quale scelta dei carichi rende $\operatorname{Var}\hat\beta_1$ più piccola?
3. Perché le rette adattate della @fig:ols-sampling sono più vicine tra loro vicino a $x = 5.5$?
:::
