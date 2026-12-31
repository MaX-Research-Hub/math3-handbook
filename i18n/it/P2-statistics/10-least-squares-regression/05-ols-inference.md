---
title: Inferenza con errori normali
source: content/P2-statistics/10-least-squares-regression/05-ols-inference.md
source_hash: "21972666"
translator: agent
reviewed_by: ""
---

Un errore standard dice quanto una stima tende a essere lontana dal valore vero. Per trasformarlo in un intervallo con copertura nota, serve la legge dello stimatore, non solo la sua varianza. Quando gli errori sono normali, le leggi sono esatte per ogni $n$. Questa sezione le dimostra con il teorema di proiezione del Capitolo 2 e costruisce tre tipi di intervalli.

## Le leggi degli stimatori

::: theorem thm:ols-normal-inference (Inferenza nel modello lineare normale)
Supponi il modello della @def:ols-linear-model con errori normali, e sia $c_{jj}$ l'elemento $(j, j)$ di $(X^{\mathsf T}X)^{-1}$. Allora

1. $\hat{\boldsymbol{\beta}} \sim \mathcal{N}_p\big(\boldsymbol{\beta}, \sigma^2(X^{\mathsf T}X)^{-1}\big)$;
2. $\frac{(n - p)s^2}{\sigma^2} = \frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$;
3. $\hat{\boldsymbol{\beta}}$ e $s^2$ sono indipendenti;
4. per ogni $j$, $T_j = \frac{\hat\beta_j - \beta_j}{s\sqrt{c_{jj}}} \sim t(n - p)$.
:::

::: proof
Sia $\mathbf{Z} = \frac{\boldsymbol{\varepsilon}}{\sigma}$, un vettore normale standard di $\mathbb{R}^n$.

1. Lo stimatore $\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} + A\boldsymbol{\varepsilon}$, con $A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$, è un'immagine affine di un vettore normale. Per il @thm:sdist-mvn-affine è normale, con la media e la covarianza del @thm:ols-moments.
2. La matrice cappello è la matrice di proiezione su $C(X)$, un sottospazio di dimensione $p$, con $1 \le p < n$. Per la dimostrazione della @prop:ols-rss-expectation, $\frac{\operatorname{RSS}}{\sigma^2} = \lVert (I - H)\mathbf{Z} \rVert^2$. Per il @thm:sdist-projection-chi-squared con $P = H$, questa ha legge $\chi^2(n - p)$.
3. Poiché $X^{\mathsf T}H = X^{\mathsf T}$, si ha $A = AH$, quindi $\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} = \sigma A H\mathbf{Z}$ è una funzione di $H\mathbf{Z}$. Inoltre $s^2$ è una funzione di $(I - H)\mathbf{Z}$. Lo stesso teorema dice che $H\mathbf{Z}$ e $(I - H)\mathbf{Z}$ sono indipendenti, quindi anche le loro funzioni sono indipendenti.
4. Per la parte 1, $U = \frac{\hat\beta_j - \beta_j}{\sigma\sqrt{c_{jj}}} \sim \mathcal{N}(0, 1)$. Sia $V = \frac{(n - p)s^2}{\sigma^2}$. Allora $T_j = \frac{U}{\sqrt{V/(n - p)}}$, con $U$ e $V$ indipendenti per la parte 3, e $V \sim \chi^2(n - p)$ per la parte 2. Questa è la legge $t$ della @def:sdist-t.
:::

::: lean thm:ols-normal-inference
:::

La parte 4 è la forma di regressione della media studentizzata di un campione normale (@cor:sdist-t-normal-sample). Il $\sigma$ incognito si semplifica, al prezzo delle code più pesanti di $t(n - p)$.

## Intervalli e test per un coefficiente

Sia $t_{k, \alpha/2}$ il numero tale che $P(T > t_{k, \alpha/2}) = \frac\alpha2$ con $T \sim t(k)$. La parte 4 dà $P\big(|T_j| \le t_{n-p, \alpha/2}\big) = 1 - \alpha$, e risolvendo rispetto a $\beta_j$ si ottiene l'[[confidence-interval|intervallo di confidenza]]
$$ \hat\beta_j \pm t_{n-p, \alpha/2} \, \operatorname{se}_j , \qquad \operatorname{se}_j = s\sqrt{c_{jj}} , $$ {#eq:ols-coef-interval}
che copre $\beta_j$ con probabilità $1 - \alpha$.

Per verificare se il regressore $j$ ha qualche effetto, dati gli altri regressori, confronta $t_j = \frac{\hat\beta_j}{\operatorname{se}_j}$ con $t_{n-p, \alpha/2}$. L'[[null-hypothesis|ipotesi]] $\beta_j = 0$ viene rifiutata al [[significance-level|livello]] $\alpha$ esattamente quando 0 non appartiene all'@eq:ols-coef-interval. I programmi di regressione riportano $t_j$ e il [[p-value|valore p]] $2P(T > |t_j|)$, con $T \sim t(n - p)$, accanto a ogni coefficiente. I Capitoli 5 e 6 trattano intervalli e test in generale.

::: example ex:ols-spring-interval (La molla è lineare per l'origine?)
Per la molla, $n - p = 3$ e $t_{3, 0.025} = 3.182$. Con gli errori standard dell'@ex:ols-spring-se, l'intervallo al 95% per la pendenza è $0.9 \pm 3.182 \cdot 0.252 = [0.10, 1.70]$ e per l'intercetta è $1.3 \pm 3.182 \cdot 0.835 = [-1.36, 3.96]$. L'intervallo per l'intercetta contiene 0, quindi le cinque letture sono compatibili con la legge di Hooke. L'intervallo per la pendenza è ampio: cinque letture sono poche.
:::

## La risposta media e una nuova risposta

In una nuova riga $\mathbf{x}_0$, il modello dà la risposta media $\mu_0 = \mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$ e una nuova osservazione $Y_0 = \mu_0 + \varepsilon_0$. Tutte e due si stimano con $\hat y_0 = \mathbf{x}_0^{\mathsf T}\hat{\boldsymbol{\beta}}$, ma per la seconda serve un intervallo più ampio. Scrivi $q_0 = \mathbf{x}_0^{\mathsf T}(X^{\mathsf T}X)^{-1}\mathbf{x}_0$.

::: proposition prop:ols-mean-response (Un intervallo per la risposta media)
Nel modello con errori normali, $\hat y_0 \sim \mathcal{N}(\mu_0, \sigma^2 q_0)$ e
$$ \frac{\hat y_0 - \mu_0}{s\sqrt{q_0}} \sim t(n - p) . $$
Quindi $\hat y_0 \pm t_{n-p, \alpha/2} \, s\sqrt{q_0}$ copre $\mu_0$ con probabilità $1 - \alpha$.
:::

::: proof
Il numero $\hat y_0 = \mathbf{x}_0^{\mathsf T}\hat{\boldsymbol{\beta}}$ è una funzione lineare di un vettore normale, con media $\mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$ e varianza $\sigma^2\mathbf{x}_0^{\mathsf T}(X^{\mathsf T}X)^{-1}\mathbf{x}_0$, per il @thm:sdist-mvn-affine. È indipendente da $s^2$, e si applica il ragionamento della parte 4 del @thm:ols-normal-inference.
:::

::: lean prop:ols-mean-response
:::

::: proposition prop:ols-prediction-interval (Un intervallo per una nuova risposta)
Sia $Y_0 = \mathbf{x}_0^{\mathsf T}\boldsymbol{\beta} + \varepsilon_0$, dove $\varepsilon_0 \sim \mathcal{N}(0, \sigma^2)$ è indipendente da $\boldsymbol{\varepsilon}$. Allora
$$ \frac{Y_0 - \hat y_0}{s\sqrt{1 + q_0}} \sim t(n - p) , $$
e $\hat y_0 \pm t_{n-p, \alpha/2} \, s\sqrt{1 + q_0}$ copre $Y_0$ con probabilità $1 - \alpha$.
:::

::: proof
La differenza $Y_0 - \hat y_0 = \varepsilon_0 - (\hat y_0 - \mu_0)$ è una somma di due variabili normali indipendenti con media 0, quindi è normale con varianza $\sigma^2 + \sigma^2 q_0$. È indipendente da $s^2$, perché lo sono $\varepsilon_0$ e $\hat{\boldsymbol{\beta}}$. Dividi per $\sigma\sqrt{1 + q_0}$ e ragiona come prima.
:::

::: lean prop:ols-prediction-interval
:::

L'intervallo per una nuova risposta è un [[prediction-interval|intervallo di previsione]]. Il suo termine aggiuntivo 1 è la varianza del nuovo errore. Al crescere di $n$, $q_0$ tende a 0, quindi l'intervallo per la media si riduce a un punto, ma l'intervallo di previsione resta largo almeno $\pm t_{n-p, \alpha/2} s$. Per una retta, $q_0 = \frac1n + \frac{(x_0 - \bar x)^2}{S_{xx}}$, per la @prop:ols-simple-formulas: tutti e due gli intervalli sono più stretti in $\bar x$.

::: example ex:ols-anscombe-bands (Fasce per il primo insieme di dati di Anscombe)
Il primo insieme di dati di Anscombe ha $n = 11$, $\bar x = 9$, $S_{xx} = 110$, la retta $\hat y = 3.0001 + 0.5001x$ e $s = 1.2366$. In $x_0 = 10$, $\hat y_0 = 8.001$ e $q_0 = \frac{1}{11} + \frac{1}{110} = 0.1$. Con $t_{9, 0.025} = 2.262$, l'intervallo al 95% per la risposta media è $8.001 \pm 2.262 \cdot 1.2366\sqrt{0.1} = 8.001 \pm 0.885$, e l'intervallo di previsione è $8.001 \pm 2.262 \cdot 1.2366\sqrt{1.1} = 8.001 \pm 2.934$. La pendenza ha errore standard $0.118$ e intervallo $[0.233, 0.767]$.
:::

La @fig:ols-bands disegna i due intervalli per ogni $x_0$. La fascia interna riguarda la retta, quella esterna riguarda i punti.

::: figure fig:ols-bands {fig=p2-ols-bands width=0.8}
Il primo insieme di dati di Anscombe con la retta dei minimi quadrati, la fascia al 95% per la risposta media (interna) e la fascia al 95% per una nuova risposta (esterna). Tutte e due le fasce sono più strette in $\bar x = 9$. Tutti gli undici punti sono dentro la fascia esterna.
:::

::: pitfall pit:ols-extrapolation (Gli intervalli non proteggono da un modello sbagliato)
Gli intervalli presuppongono che il modello valga in $\mathbf{x}_0$. Ben fuori dall'intervallo dei dati, la media vera può non essere affatto una retta, e nessuna formula se ne accorge. La formula per $q_0$ allarga le fasce quando $x_0$ si allontana da $\bar x$, ma misura solo il rumore in $\hat{\boldsymbol{\beta}}$, non l'errore del modello.
:::

::: pitfall pit:ols-normality (Gli intervalli di previsione richiedono errori normali)
Per $n$ grande, il teorema del limite centrale rende la legge di $\hat{\boldsymbol{\beta}}$ vicina a quella normale anche quando gli errori non lo sono, e gli intervalli dell'@eq:ols-coef-interval restano approssimativamente corretti. L'intervallo di previsione non ha questa protezione, perché contiene l'errore singolo $\varepsilon_0$. Con errori asimmetrici, le sue due code hanno probabilità sbagliate per ogni $n$.
:::

::: check chk:ols-inference
1. Una regressione con $n = 25$ e $p = 3$ dà $\hat\beta_2 = 1.8$ e $\operatorname{se}_2 = 0.6$. Calcola $t_2$ e il numero di gradi di libertà.
2. Perché l'intervallo di previsione è sempre più ampio dell'intervallo per la risposta media?
3. Nel @thm:ols-normal-inference, quale punto richiede $p < n$?
:::
