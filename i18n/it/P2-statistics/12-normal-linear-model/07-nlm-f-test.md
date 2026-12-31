---
title: Il test F di un'ipotesi lineare
source: content/P2-statistics/12-normal-linear-model/07-nlm-f-test.md
source_hash: "7d2a4a2f"
translator: agent
reviewed_by: ""
---

Tutte le domande all'inizio del capitolo hanno la stessa forma: alcune combinazioni lineari dei coefficienti sono nulle. Questa sezione le scrive come un'unica ipotesi, trova la legge esatta della statistica $F$ con il teorema di Cochran e mostra che il test $F$ è il test del rapporto di verosimiglianza.

## Ipotesi lineari

::: definition def:nlm-linear-hypothesis (Ipotesi lineare generale)
Nel modello lineare normale, sia $C$ una matrice nota $q \times p$ di rango $q$, con $1 \le q \le p$. L'ipotesi $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ è un'**ipotesi lineare generale** con $q$ vincoli.
:::

::: lean def:nlm-linear-hypothesis
:::

Tre casi coprono quasi tutti gli usi. L'ipotesi $\beta_j = 0$ ha $q = 1$ e $C = \mathbf{e}_j^{\mathsf T}$. L'ipotesi che tutti i coefficienti tranne l'intercetta siano nulli ha $q = p - 1$. L'ipotesi che $k$ medie di gruppo siano uguali, $\mu_1 = \mu_2 = \dots = \mu_k$, ha $q = k - 1$ vincoli $\mu_1 - \mu_i = 0$. Un'ipotesi $C\boldsymbol{\beta} = \mathbf{d}$ con $\mathbf{d} \ne \mathbf{0}$ si riduce a questa forma: scegli $\boldsymbol{\beta}_0$ con $C\boldsymbol{\beta}_0 = \mathbf{d}$ e sostituisci $\mathbf{Y}$ con $\mathbf{Y} - X\boldsymbol{\beta}_0$.

Sotto $H_0$, la media $X\boldsymbol{\beta}$ appartiene al sottospazio $L_0 = \{X\mathbf{b} : C\mathbf{b} = \mathbf{0}\}$ dello spazio delle colonne $L$ di $X$. Il nucleo di $C$ ha dimensione $p - q$ e $X$ è iniettiva, quindi $\dim L_0 = p - q$. Il modello ridotto è a sua volta un modello lineare, con una matrice del disegno le cui $p - q$ colonne generano $L_0$. Sia $\operatorname{RSS}_0$ la sua somma dei quadrati dei residui, il valore minimo di $\lVert\mathbf{y} - X\mathbf{b}\rVert^2$ sui vettori $\mathbf{b}$ con $C\mathbf{b} = \mathbf{0}$.

## Il teorema

Scrivi $G = (X^{\mathsf T}X)^{-1}$ e $M = CGC^{\mathsf T}$, una matrice $q \times q$ definita positiva (@exr:nlm-m-positive).

::: theorem thm:nlm-f-test (Il test F di un'ipotesi lineare)
Nel modello lineare normale, sia $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ un'ipotesi lineare generale con $q$ vincoli.

1. $\operatorname{RSS}_0 - \operatorname{RSS} = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}(C\hat{\boldsymbol{\beta}})$.
2. La statistica
$$ F = \frac{(\operatorname{RSS}_0 - \operatorname{RSS})/q}{\operatorname{RSS}/(n - p)} $$ {#eq:nlm-f}
ha legge $F(q, n - p, \lambda)$, con noncentralità $\lambda = \frac{1}{\sigma^2}(C\boldsymbol{\beta})^{\mathsf T}M^{-1}(C\boldsymbol{\beta})$.
3. Sotto $H_0$, $\lambda = 0$ e $F \sim F(q, n - p)$. Il test che rifiuta $H_0$ quando $F > F_{q, n-p, \alpha}$ ha livello $\alpha$, e la sua potenza è $\mathbb{P}(F(q, n - p, \lambda) > F_{q, n-p, \alpha})$.
:::

::: proof
1. Per l'@eq:nlm-split, $\lVert\mathbf{y} - X\mathbf{b}\rVert^2 = \operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \mathbf{b})$, quindi rendiamo minimo l'ultimo termine con il vincolo $C\mathbf{b} = \mathbf{0}$. Sia $\tilde{\boldsymbol{\beta}} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$. Allora $C\tilde{\boldsymbol{\beta}} = C\hat{\boldsymbol{\beta}} - MM^{-1}C\hat{\boldsymbol{\beta}} = \mathbf{0}$. Per ogni $\mathbf{b}$ con $C\mathbf{b} = \mathbf{0}$, scrivi $\hat{\boldsymbol{\beta}} - \mathbf{b} = (\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}}) + (\tilde{\boldsymbol{\beta}} - \mathbf{b})$. Il termine misto è
$$ (\tilde{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}G^{-1}GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = \big(C(\tilde{\boldsymbol{\beta}} - \mathbf{b})\big)^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = 0 , $$
quindi il minimo è in $\mathbf{b} = \tilde{\boldsymbol{\beta}}$ e vale $(\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}}) = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}CGG^{-1}GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$.
2. Siano $P_0$ e $H$ le matrici di proiezione su $L_0$ e su $L$. Allora $\operatorname{RSS} = \mathbf{Y}^{\mathsf T}(I - H)\mathbf{Y}$ e $\operatorname{RSS}_0 - \operatorname{RSS} = \mathbf{Y}^{\mathsf T}(H - P_0)\mathbf{Y}$. La decomposizione dell'@eq:nlm-three-pieces ha ranghi $p - q$, $q$ e $n - p$, di somma $n$. Per l'@eq:nlm-cochran-noncentral le due forme divise per $\sigma^2$ sono indipendenti, $\frac{\operatorname{RSS}}{\sigma^2}$ ha legge $\chi^2(n - p)$ perché $(I - H)X\boldsymbol{\beta} = \mathbf{0}$, e $\frac{\operatorname{RSS}_0 - \operatorname{RSS}}{\sigma^2} \sim \chi^2(q, \lambda)$ con $\lambda = \frac{1}{\sigma^2}\lVert(H - P_0)X\boldsymbol{\beta}\rVert^2$. Per la @def:nlm-noncentral-chi-squared, $F \sim F(q, n - p, \lambda)$. Infine, $\lVert(H - P_0)X\boldsymbol{\beta}\rVert^2 = \lVert X\boldsymbol{\beta} - P_0X\boldsymbol{\beta}\rVert^2$ è il valore della parte 1 per i dati $\mathbf{y} = X\boldsymbol{\beta}$, che hanno $\hat{\boldsymbol{\beta}} = \boldsymbol{\beta}$ e $\operatorname{RSS} = 0$. Quindi vale $(C\boldsymbol{\beta})^{\mathsf T}M^{-1}C\boldsymbol{\beta}$.
3. Sotto $H_0$, $C\boldsymbol{\beta} = \mathbf{0}$, quindi $\lambda = 0$. Il resto segue dalla parte 2.
:::

::: lean thm:nlm-f-test
:::

La parte 1 calcola il test da un solo adattamento: il numeratore misura quanto $C\hat{\boldsymbol{\beta}}$ si allontana da $\mathbf{0}$, nella metrica della sua stessa covarianza $\sigma^2 M$. Questa forma è la **statistica di Wald**. La parte 2 dà lo stesso numero come differenza di due adattamenti. Nella @fig:nlm-opening, il numeratore è il cateto $\lVert\hat{\mathbf{y}} - \hat{\mathbf{y}}_0\rVert^2$ e il denominatore viene dal residuo $\lVert\mathbf{y} - \hat{\mathbf{y}}\rVert^2$.

## Tre casi particolari

::: corollary cor:nlm-t-test (Un coefficiente)
Per $H_0 : \beta_j = 0$, la statistica dell'@eq:nlm-f vale $T_j^2$, dove $T_j = \frac{\hat\beta_j}{\operatorname{se}_j}$ è la statistica $t$ del @thm:ols-normal-inference. Il test $F$ di $H_0$ e il test $t$ bilaterale di $H_0$ rifiutano con gli stessi dati.
:::

::: proof
Con $C = \mathbf{e}_j^{\mathsf T}$, $M = c_{jj}$, l'elemento $(j, j)$ di $G$. La parte 1 del @thm:nlm-f-test dà $\operatorname{RSS}_0 - \operatorname{RSS} = \frac{\hat\beta_j^2}{c_{jj}}$, quindi $F = \frac{\hat\beta_j^2}{s^2c_{jj}} = T_j^2$. Poiché $F_{1, n-p, \alpha} = t_{n-p, \alpha/2}^2$ (@prop:sdist-t-squared-f), le regioni di rifiuto coincidono.
:::

::: lean cor:nlm-t-test
:::

::: corollary cor:nlm-anova-f (Il test F globale e lo schema a una via)
1. Se la prima colonna di $X$ è $\mathbf{1}$, il test di $\beta_2 = \dots = \beta_p = 0$ ha $\operatorname{RSS}_0 = \operatorname{TSS}$ e
$$ F = \frac{(\operatorname{TSS} - \operatorname{RSS})/(p - 1)}{\operatorname{RSS}/(n - p)} = \frac{R^2/(p - 1)}{(1 - R^2)/(n - p)} \sim F(p - 1, n - p) \text{ sotto }  H_0 . $$
2. Nello schema a una via dell'@ex:nlm-one-way-cochran, il test di uguaglianza delle medie dei gruppi usa
$$ F = \frac{\sum_i n_i(\bar{Y}_i - \bar{Y})^2/(k - 1)}{\sum_{i,j}(Y_{ij} - \bar{Y}_i)^2/(n - k)} \sim F(k - 1, n - k, \lambda) , \qquad \lambda = \frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2 . $$
:::

::: proof
1. Il modello ridotto ha la singola colonna $\mathbf{1}$, il suo adattamento è $\bar y\mathbf{1}$ e la sua somma dei quadrati dei residui è $\operatorname{TSS}$. Dividi il numeratore e il denominatore per $\operatorname{TSS}$ e usa $R^2 = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}}$.
2. Il modello ridotto è $L_0 = \operatorname{span}\{\mathbf{1}\}$ e il modello completo è lo spazio generato dagli indicatori di gruppo, quindi $p = k$ e $q = k - 1$. Le somme dei quadrati e la noncentralità sono quelle dell'@ex:nlm-one-way-cochran.
:::

::: lean cor:nlm-anova-f
:::

La parte 2 è il [[f-test|test F]] dell'analisi della varianza nel Capitolo 11 (@thm:anova-f-null), ora con la sua legge sotto ogni alternativa. La @fig:nlm-cochran mostra le sue tre parti.

::: example ex:nlm-hooke (La molla obbedisce alla legge di Hooke?)
La legge di Hooke dice che l'allungamento è proporzionale al carico, quindi la retta passa per l'origine: $H_0 : \beta_0 = 0$. L'adattamento completo dell'@ex:nlm-spring-mle ha $\operatorname{RSS} = 1.9$. Il modello ridotto $y = \beta_1 x$ ha la stima $\frac{\sum x_iy_i}{\sum x_i^2} = \frac{69}{55}$ e $\operatorname{RSS}_0 = \sum y_i^2 - \frac{69^2}{55} = 90 - 86.564 = 3.436$. Con $q = 1$ e $n - p = 3$,
$$ F = \frac{3.436 - 1.9}{1.9/3} = 2.426 , $$
e $\sqrt{2.426} = 1.558 = \frac{1.3}{0.835}$ è la statistica $t$ dell'intercetta, come dice il @cor:nlm-t-test. Il valore $p$ è $\mathbb{P}(F(1, 3) > 2.426) = 0.217$ e $F_{1, 3, 0.05} = 10.13$. I dati sono compatibili con la legge di Hooke. Il test globale di $\beta_1 = 0$ dà $F = \frac{(10 - 1.9)/1}{1.9/3} = 12.79$, con valore $p$ pari a $0.037$.
:::

## Potenza

La parte 2 del @thm:nlm-f-test dà la potenza del test prima di raccogliere i dati, a partire dal disegno e da valori ipotizzati per $\boldsymbol{\beta}$ e $\sigma$. La funzione `FPower` di `linmodel` calcola $\mathbb{P}(F(q, m, \lambda) > F_{q, m, \alpha})$ con la serie di Poisson della @prop:nlm-noncentral-mean.

::: example ex:nlm-power (Pianificare il confronto di tre gruppi)
Uno studio confronta tre trattamenti con 5 soggetti ognuno. Chi prepara lo studio prevede le medie di gruppo $0$, $1.5$ e $3$, e una deviazione standard dell'errore $\sigma = 2$. Per il @cor:nlm-anova-f, $\lambda = \frac{5(1.5^2 + 0^2 + 1.5^2)}{4} = 5.625$, e il test al livello $0.05$ rifiuta quando $F > F_{2, 12, 0.05} = 3.885$. La potenza è $\mathbb{P}(F(2, 12, 5.625) > 3.885) = 0.449$. Con 10 soggetti per gruppo, $\lambda = 11.25$ e la potenza è $0.817$. Con 20, $\lambda = 22.5$ e la potenza è $0.990$.
:::

Un test con potenza $0.449$ si lascia sfuggire una differenza reale più spesso di quanto la trovi. La @fig:nlm-f-power mostra perché: la legge non centrale è spostata a destra, ma la maggior parte resta sotto il valore critico.

::: figure fig:nlm-f-power {fig=p2-nlm-f-power width=1}
La densità di $F(2, 12)$ e di $F(2, 12, 5.625)$ per il disegno dell'@ex:nlm-power. La regione ombreggiata $F > 3.885$ ha probabilità $0.05$ sotto la prima legge e $0.449$ sotto la seconda.
:::

## Il test F è il test del rapporto di verosimiglianza

::: proposition prop:nlm-f-lrt (Il test $F$ è il test del rapporto di verosimiglianza)
Nel modello lineare normale, il [[likelihood-ratio-test|rapporto di verosimiglianza]] $\Lambda$ di $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ (@def:hyt-lrt) soddisfa
$$ \Lambda = \Big(\frac{\operatorname{RSS}}{\operatorname{RSS}_0}\Big)^{n/2} , \qquad F = \frac{n - p}{q}\big(\Lambda^{-2/n} - 1\big) . $$
Quindi $F$ è una funzione decrescente di $\Lambda$, e il test $F$ di livello $\alpha$ è il test del rapporto di verosimiglianza di livello $\alpha$.
:::

::: proof
Per la @prop:nlm-mle, la log-verosimiglianza massima del modello completo è $-\frac n2(\ln(2\pi\frac{\operatorname{RSS}}{n}) + 1)$. Il modello ridotto è un modello lineare normale con la matrice del disegno di $L_0$, quindi la sua log-verosimiglianza massima è la stessa espressione con $\operatorname{RSS}_0$. La differenza dà $\ln\Lambda = -\frac n2\ln\frac{\operatorname{RSS}_0}{\operatorname{RSS}}$. Allora $\Lambda^{-2/n} = \frac{\operatorname{RSS}_0}{\operatorname{RSS}}$, e $F = \frac{n - p}{q}(\frac{\operatorname{RSS}_0}{\operatorname{RSS}} - 1)$ per l'@eq:nlm-f.
:::

::: lean prop:nlm-f-lrt
:::

Il Capitolo 6 ha usato il [[wilks-theorem|teorema di Wilks]] per dare al test del rapporto di verosimiglianza una legge approssimativamente chi-quadrato. Nel modello lineare normale la legge è esatta. Per $n$ grande, $-2\ln\Lambda = n\ln(1 + \frac{qF}{n - p})$ è vicino a $qF$, e $qF(q, n - p)$ è vicino a $\chi^2(q)$, quindi le due risposte coincidono.

## Calcolo

La funzione `FTest` di `linmodel` adatta tutti e due i modelli con l'@alg:ols-qr e calcola l'@eq:nlm-f, con il valore $p$ ottenuto dalla beta incompleta.

La funzione `WaldF` calcola la stessa statistica da un solo adattamento con la parte 1 del teorema, usando un fattore di Cholesky di $M$ al posto di $M^{-1}$. I test verificano che le due coincidano, che $F = T_0^2$ per la molla, e che 4000 valori simulati di $F$ sotto $H_0$ seguano $F(2, 12)$ entro la soglia di Kolmogorov-Smirnov.

::: check chk:nlm-f-test
1. Un modello con $n = 30$ e $p = 5$ ha $\operatorname{RSS} = 50$, e il modello senza le ultime due colonne ha $\operatorname{RSS}_0 = 62$. Trova $F$ e i suoi gradi di libertà.
2. Perché vale sempre $\operatorname{RSS}_0 \ge \operatorname{RSS}$?
3. Nell'@ex:nlm-power, perché raddoppiare le dimensioni dei gruppi raddoppia $\lambda$?
:::
