---
title: Il modello lineare normale
source: content/P2-statistics/12-normal-linear-model/01-nlm-model.md
source_hash: "61dd8cf0"
translator: agent
reviewed_by: ""
---

Il Capitolo 10 ha usato gli errori normali solo alla fine, per trovare le leggi delle statistiche $t$. Questo capitolo mette la legge normale nel modello fin dall'inizio. Il modello ha allora una densità, così possiamo scrivere la sua verosimiglianza, e ogni stimatore e ogni test del capitolo ha una legge esatta per ogni dimensione del campione.

## Il modello

::: definition def:nlm-normal-linear-model (Modello lineare normale)
Sia $X$ una matrice nota $n \times p$ di rango $p$, con $p < n$. Il **modello lineare normale** dice che
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad \boldsymbol{\varepsilon} \sim \mathcal{N}_n(\mathbf{0}, \sigma^2 I_n) , $$
con parametri incogniti $\boldsymbol{\beta} \in \mathbb{R}^p$ e $\sigma^2 > 0$. Equivalentemente, $\mathbf{Y} \sim \mathcal{N}_n(X\boldsymbol{\beta}, \sigma^2 I_n)$.
:::

::: lean def:nlm-normal-linear-model
:::

Questo è il [[linear-regression-model|modello di regressione lineare]] della @def:ols-linear-model con errori normali. La [[design-matrix|matrice del disegno]] $X$ è fissa. Quando i regressori sono aleatori, come in un'indagine, lavoriamo con la legge condizionata ai loro valori osservati, e tutti gli enunciati del capitolo valgono dato $X$.

Il modello dice tre cose sugli errori: hanno media $\mathbf{0}$, covarianza $\sigma^2 I_n$ e legge normale. Solo le prime due servono per il teorema di Gauss e Markov nella @sec:nlm-gauss-markov. La legge normale serve per le leggi esatte della @sec:nlm-cochran e della @sec:nlm-f-test. La @sec:nlm-robustness chiede cosa resta quando la terza o la seconda condizione non vale.

La densità di $\mathbf{Y}$ in $\mathbf{y}$ è
$$ f(\mathbf{y}; \boldsymbol{\beta}, \sigma^2) = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\lVert \mathbf{y} - X\boldsymbol{\beta} \rVert^2}{2\sigma^2} \Big) , $$
dato che le componenti sono indipendenti con varianza $\sigma^2$. L'esponente contiene la somma dei quadrati da rendere minima. Questo è il legame tra la legge normale e i minimi quadrati che Gauss usò nel 1809 [@gauss1809].

## Massima verosimiglianza

Sia $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$ la [[least-squares-estimator|stima dei minimi quadrati]] e $\operatorname{RSS} = \lVert \mathbf{y} - X\hat{\boldsymbol{\beta}} \rVert^2$. Il vettore dei residui $\mathbf{y} - X\hat{\boldsymbol{\beta}}$ è ortogonale alle colonne di $X$ (@thm:normal-equations). Così per ogni $\mathbf{b} \in \mathbb{R}^p$, il teorema di Pitagora dà
$$ \lVert \mathbf{y} - X\mathbf{b} \rVert^2 = \operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T} X^{\mathsf T}X (\hat{\boldsymbol{\beta}} - \mathbf{b}) . $$ {#eq:nlm-split}
Il secondo termine è una [[quadratic-form|forma quadratica]] in $\hat{\boldsymbol{\beta}} - \mathbf{b}$ con la matrice [[positive-definite|definita positiva]] $X^{\mathsf T}X$. È 0 solo in $\mathbf{b} = \hat{\boldsymbol{\beta}}$. Questa identità viene usata di nuovo nella @sec:nlm-ellipsoids, dove i suoi insiemi di livello diventano ellissoidi.

::: proposition prop:nlm-mle (Massima verosimiglianza nel modello lineare normale)
Nel modello della @def:nlm-normal-linear-model, supponi $\operatorname{RSS} > 0$. Gli [[maximum-likelihood-estimator|stimatori di massima verosimiglianza]] sono
$$ \hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y} , \qquad \hat{\sigma}^2 = \frac{\operatorname{RSS}}{n} , $$
e il massimo della log-verosimiglianza è $-\frac{n}{2}\big(\ln(2\pi\hat{\sigma}^2) + 1\big)$.
:::

::: proof
La log-verosimiglianza è $\ell(\mathbf{b}, s) = -\frac{n}{2}\ln(2\pi s) - \frac{1}{2s}\lVert \mathbf{y} - X\mathbf{b} \rVert^2$ per $s > 0$. Per ogni $s$ fisso, @eq:nlm-split mostra che $\ell$ è massima in $\mathbf{b} = \hat{\boldsymbol{\beta}}$, che non dipende da $s$. Rendiamo quindi massimo il profilo $\ell(\hat{\boldsymbol{\beta}}, s) = -\frac{n}{2}\ln(2\pi s) - \frac{\operatorname{RSS}}{2s}$, come nella @def:mle-profile. La sua derivata $-\frac{n}{2s} + \frac{\operatorname{RSS}}{2s^2}$ è positiva per $s < \frac{\operatorname{RSS}}{n}$ e negativa dopo. Così il massimo è in $s = \frac{\operatorname{RSS}}{n}$, e il valore lì è $-\frac{n}{2}\ln(2\pi\hat{\sigma}^2) - \frac{n}{2}$.
:::

::: lean prop:nlm-mle
:::

Lo stimatore di $\boldsymbol{\beta}$ è lo stesso del Capitolo 10: con errori normali, i minimi quadrati coincidono con la massima verosimiglianza. Lo stimatore di $\sigma^2$ non è $s^2 = \frac{\operatorname{RSS}}{n - p}$ ma $\hat{\sigma}^2 = \frac{\operatorname{RSS}}{n}$. Per la @prop:ols-rss-expectation, $E\operatorname{RSS} = (n - p)\sigma^2$, quindi
$$ E\hat{\sigma}^2 = \frac{n - p}{n}\sigma^2 . $$
La distorsione è $-\frac{p}{n}\sigma^2$. L'adattamento usa $p$ direzioni di $\mathbb{R}^n$ per seguire i dati, e i residui stanno nelle altre $n - p$ direzioni, così sono più piccoli degli errori.

::: example ex:nlm-spring-mle (La molla per massima verosimiglianza)
Per la molla dell'@ex:ols-spring, con i carichi $x = 1, \dots, 5$ e le lunghezze $y = 2, 3, 5, 4, 6$, i minimi quadrati danno $\hat{\boldsymbol{\beta}} = (1.3, 0.9)$ e $\operatorname{RSS} = 1.9$. Quindi $\hat{\sigma}^2 = \frac{1.9}{5} = 0.38$, mentre $s^2 = \frac{1.9}{3} = 0.633$. Il massimo della log-verosimiglianza è $-2.5\,(\ln(2\pi \cdot 0.38) + 1) = -4.676$. Con cinque punti e due coefficienti, lo stimatore di massima verosimiglianza di $\sigma^2$ è più piccolo del $40$ per cento di quello non distorto.
:::

## Sufficienza

Sviluppa l'esponente della densità con l'@eq:nlm-split in $\mathbf{b} = \boldsymbol{\beta}$:
$$ f(\mathbf{y}; \boldsymbol{\beta}, \sigma^2) = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})}{2\sigma^2} \Big) . $$
I dati entrano solo attraverso $\hat{\boldsymbol{\beta}}$ e $\operatorname{RSS}$. Per il teorema di fattorizzazione (@thm:pest-factorization), la coppia $(\hat{\boldsymbol{\beta}}, \operatorname{RSS})$ è sufficiente per $(\boldsymbol{\beta}, \sigma^2)$. La densità è anche una famiglia esponenziale di rango pieno nelle statistiche $X^{\mathsf T}\mathbf{y}$ e $\lVert \mathbf{y} \rVert^2$ (@def:pest-exponential-family), così la coppia è completa. La @sec:nlm-gauss-markov usa questo fatto per confrontare i minimi quadrati con tutti gli stimatori non distorti, non solo con quelli lineari.

Il @thm:ols-normal-inference ha dato le leggi di queste due statistiche: $\hat{\boldsymbol{\beta}} \sim \mathcal{N}_p(\boldsymbol{\beta}, \sigma^2(X^{\mathsf T}X)^{-1})$ e $\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$, indipendenti. La dimostrazione usava una sola proiezione. Il test $F$ richiede più proiezioni contemporaneamente, e la @sec:nlm-cochran dà lo strumento generale.

::: pitfall pit:nlm-mle-variance (La varianza di massima verosimiglianza è troppo piccola quando p/n è grande)
Il fattore di distorsione $\frac{n - p}{n}$ è vicino a 1 solo quando $p$ è piccolo rispetto a $n$. Un modello con $n = 20$ osservazioni e $p = 10$ coefficienti ha $E\hat{\sigma}^2 = \frac{\sigma^2}{2}$. Ogni intervallo costruito da $\hat{\sigma}^2$ è allora troppo corto. Usa $s^2$ per intervalli e test. La distorsione di $\hat{\sigma}^2$ non si annulla quando $p$ cresce con $n$ a rapporto fisso.
:::

::: check chk:nlm-model
1. Un modello lineare normale ha $n = 12$, $p = 4$ e $\operatorname{RSS} = 24$. Calcola $\hat{\sigma}^2$ e $s^2$.
2. Perché la stima di massima verosimiglianza di $\boldsymbol{\beta}$ non dipende da $\sigma^2$?
3. Nell'@eq:nlm-split, perché il termine misto $2(\mathbf{y} - X\hat{\boldsymbol{\beta}})^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \mathbf{b})$ è nullo?
:::
