---
title: Collinearità e regressione ridge
source: content/P2-statistics/10-least-squares-regression/07-ols-ridge.md
source_hash: "dd7244f1"
translator: agent
reviewed_by: ""
---

Quando due regressori si muovono insieme, i dati non riescono a separarne gli effetti. L'adattamento resta buono, ma i coefficienti diventano instabili: una piccola variazione nei dati fa salire uno e scendere l'altro. Questa sezione misura il problema e propone un rimedio, uno stimatore distorto con un errore minore.

## Colonne collineari

La matrice del disegno ha **multicollinearità** quando le sue colonne sono quasi linearmente dipendenti. La condizione di rango della @def:ols-linear-model vale ancora, ma $X^{\mathsf T}X$ è quasi singolare e la sua inversa, che è la matrice di covarianza di $\hat{\boldsymbol{\beta}}$ a meno di $\sigma^2$, ha elementi grandi. Nel linguaggio di A1, il valore singolare minimo di $X$ è piccolo e il rapporto tra il valore singolare massimo e quello minimo, il numero di condizione della @def:condition-number, è grande.

La @fig:ols-collinear mostra l'effetto. In tutti e due i riquadri, il modello è $Y = 1 + x_1 + x_2 + \varepsilon$ con $n = 20$ e $\sigma = 1$, e ogni punto è la coppia $(\hat\beta_1, \hat\beta_2)$ di un insieme di dati simulato. Quando le due colonne hanno correlazione $0.97$, la nube è un'ellisse lunga e sottile lungo la retta $\hat\beta_1 + \hat\beta_2 = 2$. La somma dei due coefficienti è ben determinata, ma ognuno da solo non lo è. La varianza di $\hat\beta_1$ è circa undici volte più grande rispetto al caso delle colonne con correlazione $0.32$.

::: figure fig:ols-collinear {fig=p2-ols-collinear width=0.8}
Le stime $(\hat\beta_1, \hat\beta_2)$ da 200 insiemi di dati simulati, con l'ellisse al 95% della loro legge normale, per due disegni. (a) Le colonne hanno correlazione $0.32$. (b) Le colonne hanno correlazione $0.97$ e l'ellisse si allunga lungo la retta $\hat\beta_1 + \hat\beta_2 = 2$.
:::

## Inflazione della varianza

Quanto costa la collinearità a un coefficiente? Fai la regressione della colonna $j$ di $X$ sulle altre colonne, compresa l'intercetta, e sia $R_j^2$ l'$R^2$ di quell'adattamento. Sia $S_{jj} = \sum_i (x_{ij} - \bar x_j)^2$.

::: proposition prop:ols-vif (Inflazione della varianza)
Nel modello della @def:ols-linear-model con una colonna dell'intercetta, per ogni regressore $j$ diverso dall'intercetta,
$$ \operatorname{Var}\hat\beta_j = \frac{\sigma^2}{S_{jj}(1 - R_j^2)} . $$
:::

::: proof
Sia $X_{-j}$ la matrice $X$ priva della colonna $\mathbf{x}_j$, sia $H_{-j}$ la sua matrice cappello e sia $\mathbf{u} = (I - H_{-j})\mathbf{x}_j$, il residuo della regressione di $\mathbf{x}_j$ sulle altre colonne. Allora $\mathbf{u} \ne \mathbf{0}$, perché $X$ ha rango $p$, e $\mathbf{u}$ appartiene a $C(X)$ ed è ortogonale a $C(X_{-j})$. Scrivi $X\hat{\boldsymbol{\beta}} = X_{-j}\boldsymbol{\gamma} + \hat\beta_j\mathbf{x}_j$. Poiché $\mathbf{e}$ è ortogonale a $C(X)$, si ha $\mathbf{u}^{\mathsf T}\mathbf{Y} = \mathbf{u}^{\mathsf T}X\hat{\boldsymbol{\beta}} = \hat\beta_j\mathbf{u}^{\mathsf T}\mathbf{x}_j = \hat\beta_j\lVert\mathbf{u}\rVert^2$. Quindi $\hat\beta_j = \frac{\mathbf{u}^{\mathsf T}\mathbf{Y}}{\lVert\mathbf{u}\rVert^2}$ e $\operatorname{Var}\hat\beta_j = \frac{\sigma^2}{\lVert\mathbf{u}\rVert^2}$. Infine $\lVert\mathbf{u}\rVert^2$ è la somma dei quadrati dei residui della regressione di $\mathbf{x}_j$ su $X_{-j}$, che vale $S_{jj}(1 - R_j^2)$ per la @prop:ols-r2-decomposition.
:::

::: lean prop:ols-vif
:::

Se la colonna $j$ fosse ortogonale alle altre dopo la centratura, $R_j^2$ sarebbe 0 e la varianza sarebbe $\frac{\sigma^2}{S_{jj}}$, come per una retta. Il fattore
$$ \operatorname{VIF}_j = \frac{1}{1 - R_j^2} $$
è il **fattore di inflazione della varianza** del regressore $j$. Un valore 10 significa che la collinearità moltiplica la varianza per 10 e l'errore standard per circa $3.2$. Nella @fig:ols-collinear, $R_1^2 = 0.97^2$ nel riquadro (b), quindi il fattore è circa 20.

Per la previsione dentro l'intervallo dei dati, la collinearità non fa danno. Per i coefficienti separati, aiutano le righe in cui $x_1$ e $x_2$ non si muovono insieme. Un'altra opzione è accettare una piccola distorsione.

## Regressione ridge

::: definition def:ols-ridge (Stimatore ridge)
Sia $\lambda > 0$. Lo stimatore di **regressione ridge** è
$$ \hat{\boldsymbol{\beta}}_\lambda = (X^{\mathsf T}X + \lambda I_p)^{-1}X^{\mathsf T}\mathbf{Y} . $$
È l'unico minimo di $\lVert\mathbf{Y} - X\mathbf{b}\rVert^2 + \lambda\lVert\mathbf{b}\rVert^2$.
:::

::: lean def:ols-ridge
:::

La matrice $X^{\mathsf T}X + \lambda I$ è definita positiva, quindi è invertibile anche quando $X$ ha rango minore. La penalità $\lambda\lVert\mathbf{b}\rVert^2$ spinge i coefficienti verso 0. La penalità dipende dalle unità delle colonne, quindi in pratica centriamo $\mathbf{Y}$ e le colonne, ridimensioniamo ogni colonna alla stessa lunghezza ed escludiamo l'intercetta dalla penalità. Arthur Hoerl e Robert Kennard la proposero nel 1970 [@hoerl1970].

La decomposizione ai valori singolari mostra che cosa fa la penalità. Sia $X = UDV^{\mathsf T}$ con $U$ di dimensione $n \times p$ a colonne ortonormali $\mathbf{u}_j$, $V$ ortogonale a colonne $\mathbf{v}_j$ e $D = \operatorname{diag}(d_1, \dots, d_p)$ con $d_1 \ge \dots \ge d_p > 0$ (@thm:svd).

::: proposition prop:ols-ridge-svd (Regressione ridge in coordinate singolari)
Con questa decomposizione,
$$ \hat{\boldsymbol{\beta}} = \sum_{j=1}^p \frac{\mathbf{u}_j^{\mathsf T}\mathbf{Y}}{d_j}\,\mathbf{v}_j , \qquad \hat{\boldsymbol{\beta}}_\lambda = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} \cdot \frac{\mathbf{u}_j^{\mathsf T}\mathbf{Y}}{d_j}\,\mathbf{v}_j . $$
:::

::: proof
Qui $X^{\mathsf T}X = VD^2V^{\mathsf T}$ e $X^{\mathsf T}X + \lambda I = V(D^2 + \lambda I)V^{\mathsf T}$, quindi $(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}\mathbf{Y} = V(D^2 + \lambda I)^{-1}DU^{\mathsf T}\mathbf{Y}$. Leggi questa colonna per colonna. Poni $\lambda = 0$ per $\hat{\boldsymbol{\beta}}$.
:::

::: lean prop:ols-ridge-svd
:::

Quindi la regressione ridge moltiplica la componente di $\hat{\boldsymbol{\beta}}$ lungo $\mathbf{v}_j$ per il fattore $\frac{d_j^2}{d_j^2 + \lambda}$. Il fattore è vicino a 1 per un $d_j$ grande e vicino a 0 per un $d_j$ piccolo. I valori singolari piccoli sono le direzioni in cui i dati dicono poco e in cui $\hat{\boldsymbol{\beta}}$ ha la sua varianza grande, quindi la regressione ridge riduce di più le direzioni rumorose.

## Distorsione contro varianza

La riduzione vale la distorsione che porta? Misura uno stimatore $\mathbf{T}$ di $\boldsymbol{\beta}$ con l'errore quadratico medio totale $E\lVert\mathbf{T} - \boldsymbol{\beta}\rVert^2$, la somma degli errori quadratici medi dei suoi elementi (@def:pest-mse). Per $\hat{\boldsymbol{\beta}}$ vale $\sigma^2\operatorname{tr}(X^{\mathsf T}X)^{-1} = \sigma^2\sum_j d_j^{-2}$, che è grande quando un $d_j$ è piccolo.

::: theorem thm:ols-ridge-mse (La regressione ridge può battere i minimi quadrati)
Nel modello della @def:ols-linear-model, sia $\boldsymbol{\theta} = V^{\mathsf T}\boldsymbol{\beta}$. L'errore quadratico medio totale dello stimatore ridge è
$$ M(\lambda) = E\lVert\hat{\boldsymbol{\beta}}_\lambda - \boldsymbol{\beta}\rVert^2 = \sum_{j=1}^p \frac{\sigma^2 d_j^2 + \lambda^2\theta_j^2}{(d_j^2 + \lambda)^2} , \qquad \lambda \ge 0 . $$
Esiste un $\lambda_0 > 0$ tale che $M(\lambda) < M(0) = E\lVert\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}\rVert^2$ per ogni $0 < \lambda < \lambda_0$.
:::

::: proof
La matrice $V$ è ortogonale, quindi $\lVert\hat{\boldsymbol{\beta}}_\lambda - \boldsymbol{\beta}\rVert^2 = \sum_j (\mathbf{v}_j^{\mathsf T}\hat{\boldsymbol{\beta}}_\lambda - \theta_j)^2$. Per la @prop:ols-ridge-svd, $\mathbf{v}_j^{\mathsf T}\hat{\boldsymbol{\beta}}_\lambda = \frac{d_j}{d_j^2 + \lambda}\mathbf{u}_j^{\mathsf T}\mathbf{Y}$. Poiché $\mathbf{u}_j^{\mathsf T}X\boldsymbol{\beta} = d_j\theta_j$, il numero $\mathbf{u}_j^{\mathsf T}\mathbf{Y}$ ha media $d_j\theta_j$ e varianza $\sigma^2$. Quindi la componente $j$ ha varianza $\frac{\sigma^2 d_j^2}{(d_j^2 + \lambda)^2}$ e distorsione $\frac{d_j^2\theta_j}{d_j^2 + \lambda} - \theta_j = -\frac{\lambda\theta_j}{d_j^2 + \lambda}$. Somma la varianza e la distorsione al quadrato (@thm:pest-bias-variance) e somma su $j$. La funzione $M$ è derivabile su $[0, \infty)$. La derivata del termine di varianza in $\lambda = 0$ è $-\frac{2\sigma^2}{d_j^4}$ e quella del termine di distorsione è 0, perché ha il fattore $\lambda^2$. Quindi $M'(0) = -2\sigma^2\sum_j d_j^{-4} < 0$ e $M$ è minore di $M(0)$ su un intervallo $(0, \lambda_0)$.
:::

::: lean thm:ols-ridge-mse
:::

Il teorema dice che qualche stimatore ridge batte i minimi quadrati per ogni $\boldsymbol{\beta}$ e $\sigma^2$, ma il $\lambda$ migliore dipende da questi parametri. La @fig:ols-ridge-path mostra un caso con tre regressori, due dei quali con correlazione $0.97$. I minimi quadrati hanno errore quadratico medio totale $1.11$, mentre il miglior stimatore ridge, vicino a $\lambda = 5$, ha $0.10$. In pratica scegli $\lambda$ dai dati, per esempio con la validazione incrociata (@sec:ols-model-choice). La regressione ridge non contraddice il teorema di Gauss e Markov del Capitolo 12, che confronta solo stimatori non distorti.

::: figure fig:ols-ridge-path {fig=p2-ols-ridge-path width=0.8}
Regressione ridge per un disegno simulato con tre regressori ridimensionati, due dei quali fortemente correlati, $\boldsymbol{\beta} = (1, 1, 1)$ e $\sigma = 1$. (a) Le stime ridge di un insieme di dati in funzione di $\log_{10}\lambda$. A sinistra coincidono con le stime dei minimi quadrati; al crescere di $\lambda$, tutte e tre si riducono a 0. (b) L'errore quadratico medio totale esatto, con le sue due componenti.
:::

::: pitfall pit:ols-ridge-scale (La regressione ridge dipende dalle unità)
I minimi quadrati danno gli stessi valori previsti in centimetri e in metri. La regressione ridge no: una colonna misurata in metri ha un coefficiente 100 volte più grande che in centimetri, e la penalità la tratta in modo diverso. Centra e ridimensiona le colonne prima dell'adattamento, e riporta i coefficienti nelle unità originali dopo.
:::

::: check chk:ols-ridge
1. Un regressore ha $R_j^2 = 0.9$. Qual è il suo fattore di inflazione della varianza?
2. Quanto vale $\hat{\boldsymbol{\beta}}_\lambda$ per $\lambda \to \infty$? E per $\lambda \to 0$?
3. In coordinate singolari, una direzione ha $d_j = 0.1$ e $\lambda = 1$. Per quale fattore la regressione ridge moltiplica quella componente di $\hat{\boldsymbol{\beta}}$?
:::
