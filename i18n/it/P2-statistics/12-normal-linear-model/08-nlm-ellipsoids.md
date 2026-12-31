---
title: "Ellissoidi di confidenza"
source: content/P2-statistics/12-normal-linear-model/08-nlm-ellipsoids.md
source_hash: "52276ee6"
translator: agent
reviewed_by: ""
---

Un [[confidence-interval|intervallo di confidenza]] per ogni coefficiente risponde a una domanda alla volta. Spesso si vuole un enunciato su più coefficienti insieme: quali coppie $(\beta_0, \beta_1)$ sono compatibili con i dati, o quali rette potrebbero essere la retta vera. Invertendo il test $F$ si ottiene una regione in $\mathbb{R}^p$ per l'intero vettore $\boldsymbol{\beta}$. La regione è un ellissoide e le sue ombre sulle rette danno intervalli che valgono per tutte le combinazioni lineari insieme.

## L'ellissoide

Scrivi $G = (X^{\mathsf T}X)^{-1}$, come nella @sec:nlm-f-test.

::: definition def:nlm-confidence-ellipsoid (Ellissoide di confidenza)
Nel modello lineare normale, l'**ellissoide di confidenza** per $\boldsymbol{\beta}$ al livello $1 - \alpha$ è l'insieme
$$ E_\alpha = \big\{\mathbf{b} \in \mathbb{R}^p : (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \mathbf{b}) \le p\,s^2F_{p, n-p, \alpha}\big\} . $$ {#eq:nlm-ellipsoid}
Per $q$ combinazioni indipendenti $C\boldsymbol{\beta}$, l'ellissoide è $\{\mathbf{d} \in \mathbb{R}^q : (C\hat{\boldsymbol{\beta}} - \mathbf{d})^{\mathsf T}M^{-1}(C\hat{\boldsymbol{\beta}} - \mathbf{d}) \le q\,s^2F_{q, n-p, \alpha}\}$, con $M = CGC^{\mathsf T}$.
:::

::: lean def:nlm-confidence-ellipsoid
:::

::: proposition prop:nlm-ellipsoid (L'ellissoide ha la copertura giusta)
Nel modello lineare normale, $\mathbb{P}(\boldsymbol{\beta} \in E_\alpha) = 1 - \alpha$ per ogni $\boldsymbol{\beta}$ e $\sigma^2$. Lo stesso vale per l'ellissoide di $C\boldsymbol{\beta}$.
:::

::: proof
Per il @thm:ols-normal-inference, $\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} \sim \mathcal{N}_p(\mathbf{0}, \sigma^2G)$. Quindi $\frac{1}{\sigma^2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}) = \lVert\sigma^{-1}G^{-1/2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})\rVert^2 \sim \chi^2(p)$, poiché il vettore interno è normale standard. È una funzione di $\hat{\boldsymbol{\beta}}$, quindi è indipendente da $\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$. Il rapporto
$$ \frac{(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})/p}{s^2} $$
quindi ha legge $F(p, n - p)$, e $\boldsymbol{\beta} \in E_\alpha$ esattamente quando è al più $F_{p, n-p, \alpha}$. Per $C\boldsymbol{\beta}$, usa $C\hat{\boldsymbol{\beta}} - C\boldsymbol{\beta} \sim \mathcal{N}_q(\mathbf{0}, \sigma^2M)$ nello stesso modo.
:::

::: lean prop:nlm-ellipsoid
:::

L'ellissoide è l'insieme dei valori $\mathbf{b}$ che il test $F$ di $H_0 : \boldsymbol{\beta} = \mathbf{b}$ non rifiuta, come nella dualità tra test e insiemi di confidenza (@thm:hyt-duality). Per l'@eq:nlm-split, è anche l'insieme dei $\mathbf{b}$ con $\lVert\mathbf{y} - X\mathbf{b}\rVert^2 \le \operatorname{RSS}(1 + \frac{p}{n - p}F_{p, n-p, \alpha})$: i vettori di coefficienti il cui adattamento non è molto peggiore del migliore.

La sua forma dipende da $X^{\mathsf T}X$. Siano $\mathbf{u}_1, \dots, \mathbf{u}_p$ autovettori ortonormali di $X^{\mathsf T}X$ con autovalori $\lambda_1, \dots, \lambda_p$ (@cor:principal-axes). Gli assi di $E_\alpha$ hanno le direzioni degli $\mathbf{u}_j$, e il semiasse $j$ è lungo $\sqrt{p\,s^2F_{p, n-p, \alpha}/\lambda_j}$. Gli autovalori piccoli danno assi lunghi: i dati non riescono a distinguere i vettori $\mathbf{b}$ che differiscono lungo $\mathbf{u}_j$.

::: example ex:nlm-spring-ellipse (L'ellisse della molla)
Per la molla, $X^{\mathsf T}X = \begin{pmatrix} 5 & 15 \\ 15 & 55 \end{pmatrix}$ ha autovalori $0.845$ e $59.155$. Con $s^2 = 0.633$ e $F_{2, 3, 0.05} = 9.552$, il secondo membro è $2 \cdot 0.633 \cdot 9.552 = 12.10$. I semiassi sono $\sqrt{12.10/0.845} = 3.78$ e $\sqrt{12.10/59.155} = 0.452$. L'asse lungo ha la direzione di $(-0.964, 0.267)$: un'intercetta maggiore con una pendenza minore si adatta quasi altrettanto bene, perché tutti i carichi sono positivi.
:::

## Intervalli per tutte le combinazioni

::: proposition prop:nlm-scheffe-shadows (Intervalli di Scheffé)
Nel modello lineare normale, con probabilità $1 - \alpha$, ogni $\mathbf{a} \in \mathbb{R}^p$ soddisfa
$$ \big|\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}} - \mathbf{a}^{\mathsf T}\boldsymbol{\beta}\big| \le \sqrt{p\,F_{p, n-p, \alpha}}\;s\sqrt{\mathbf{a}^{\mathsf T}G\mathbf{a}} . $$ {#eq:nlm-scheffe}
L'intervallo $\{\mathbf{a}^{\mathsf T}\mathbf{b} : \mathbf{b} \in E_\alpha\}$ è l'ombra dell'ellissoide sulla direzione $\mathbf{a}$, ed è l'intervallo dell'@eq:nlm-scheffe.
:::

::: proof
Sia $k = p\,s^2F_{p, n-p, \alpha}$ e $\mathbf{u} = \mathbf{b} - \hat{\boldsymbol{\beta}}$. Su $\mathbb{R}^p$, $\langle\mathbf{v}, \mathbf{w}\rangle = \mathbf{v}^{\mathsf T}G^{-1}\mathbf{w}$ è un prodotto interno, perché $G^{-1} = X^{\mathsf T}X$ è definito positivo. Con questo prodotto, $\mathbf{a}^{\mathsf T}\mathbf{u} = \langle G\mathbf{a}, \mathbf{u}\rangle$ e $\langle G\mathbf{a}, G\mathbf{a}\rangle = \mathbf{a}^{\mathsf T}G\mathbf{a}$. Per la disuguaglianza di Cauchy e Schwarz (@thm:cauchy-schwarz),
$$ |\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{\mathbf{a}^{\mathsf T}G\mathbf{a}}\,\sqrt{\mathbf{u}^{\mathsf T}G^{-1}\mathbf{u}} , $$
con uguaglianza quando $\mathbf{u}$ è un multiplo di $G\mathbf{a}$. Quindi il valore massimo di $\mathbf{a}^{\mathsf T}\mathbf{u}$ su $\mathbf{u}^{\mathsf T}G^{-1}\mathbf{u} \le k$ è $\sqrt{k\,\mathbf{a}^{\mathsf T}G\mathbf{a}}$, e questo dimostra l'enunciato sull'ombra. Se $\boldsymbol{\beta} \in E_\alpha$, allora $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ appartiene a ogni ombra, quindi l'@eq:nlm-scheffe vale per tutti gli $\mathbf{a}$. Viceversa, se l'@eq:nlm-scheffe vale per tutti gli $\mathbf{a}$, prendi $\mathbf{a} = G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})$: allora $\mathbf{a}^{\mathsf T}G\mathbf{a} = Q$ e $|\mathbf{a}^{\mathsf T}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})| = Q$, dove $Q = (\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})$, quindi $Q \le \sqrt{kQ}$ e $Q \le k$. I due eventi sono uguali, e il primo ha probabilità $1 - \alpha$ per la @prop:nlm-ellipsoid.
:::

::: lean prop:nlm-scheffe-shadows
:::

Gli intervalli valgono per tutti gli $\mathbf{a}$, compresi quelli scelti dopo aver guardato i dati. Il prezzo è il moltiplicatore $\sqrt{p\,F_{p, n-p, \alpha}}$ al posto di $t_{n-p, \alpha/2}$. Se le combinazioni che interessano stanno in un sottospazio di dimensione $d$, come lo spazio di dimensione $k - 1$ dei [[contrast|contrasti]] di $k$ medie di gruppo, la stessa dimostrazione dà il moltiplicatore $\sqrt{d\,F_{d, n-p, \alpha}}$. Henry Scheffé pubblicò questo metodo per tutti i contrasti nell'analisi della varianza nel 1953 [@scheffe1953], e il Capitolo 11 lo usa come [[scheffe-method|metodo di Scheffé]] (@thm:anova-scheffe).

::: example ex:nlm-three-intervals (Tre tipi di intervalli per la molla)
Per la molla, $n - p = 3$. Gli intervalli singoli al 95% usano $t_{3, 0.025} = 3.182$. Gli intervalli per i due coefficienti con la correzione di Bonferroni usano $t_{3, 0.0125} = 4.177$. Gli intervalli di Scheffé usano $\sqrt{2 \cdot 9.552} = 4.371$. Con gli errori standard $0.835$ e $0.252$:

| Metodo | Moltiplicatore | $\beta_0$ | $\beta_1$ |
| --- | --- | --- | --- |
| $t$ singolo | 3.182 | $[-1.36, 3.96]$ | $[0.10, 1.70]$ |
| Bonferroni | 4.177 | $[-2.19, 4.79]$ | $[-0.15, 1.95]$ |
| Scheffé | 4.371 | $[-2.35, 4.95]$ | $[-0.20, 2.00]$ |

Per due coefficienti fissi, gli intervalli di Bonferroni sono più corti di quelli di Scheffé. Gli intervalli di Scheffé coprono ogni combinazione $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$, mentre quelli di Bonferroni coprono solo i due scelti in anticipo.
:::

::: pitfall pit:nlm-separate-intervals (Intervalli separati non sono una regione congiunta)
Due intervalli separati al 95% formano un rettangolo, e il rettangolo non ha copertura del 95%. Può arrivare a coprire solo il 90%. Inoltre la forma è sbagliata. Quando $\hat\beta_0$ e $\hat\beta_1$ sono correlati, come nella @fig:nlm-ellipsoid, due angoli del rettangolo contengono coppie che si adattano male ai dati. Il rettangolo lascia fuori anche coppie vicine agli estremi dell'asse lungo che si adattano bene. Per un enunciato congiunto, usa l'ellisse.
:::

::: figure fig:nlm-ellipsoid {fig=p2-nlm-ellipsoid width=1}
L'ellisse di confidenza al 95% per $(\beta_0, \beta_1)$ della molla, centrata in $(1.3, 0.9)$. Il rettangolo tratteggiato è formato dagli intervalli di Scheffé, le ombre dell'ellisse sui due assi, e tocca l'ellisse su tutti e quattro i lati. Il rettangolo punteggiato è formato dagli intervalli di Bonferroni. Due suoi angoli si trovano ben fuori dall'ellisse: sono coppie di valori a cui non corrisponde nessuna retta vicina ai dati.
:::

## La fascia di Working-Hotelling

Per una retta, $p = 2$, e le combinazioni $\beta_0 + \beta_1x$ per ogni reale $x$ sono i valori della retta vera. Gli intervalli di Scheffé per queste combinazioni formano una fascia che vale per tutta la retta insieme.

::: proposition prop:nlm-working-hotelling (La fascia di Working-Hotelling)
Nel modello normale $Y_i = \beta_0 + \beta_1x_i + \varepsilon_i$, con $q(x) = \frac1n + \frac{(x - \bar x)^2}{S_{xx}}$, la probabilità che
$$ \beta_0 + \beta_1x \in \hat\beta_0 + \hat\beta_1x \pm \sqrt{2F_{2, n-2, \alpha}}\;s\sqrt{q(x)} \quad\text{per ogni }  x \in \mathbb{R} $$
sia almeno $1 - \alpha$.
:::

::: proof
Prendi $\mathbf{a} = (1, x)$ nella @prop:nlm-scheffe-shadows con $p = 2$. Allora $\mathbf{a}^{\mathsf T}G\mathbf{a} = q(x)$ per la @prop:ols-mean-response. L'evento della @prop:nlm-scheffe-shadows ha probabilità $1 - \alpha$, e implica l'evento della fascia.
:::

::: lean prop:nlm-working-hotelling
:::

L'insieme di tutte le rette che restano dentro la fascia è l'insieme di tutte le rette con $(\beta_0, \beta_1)$ nell'ellisse, come mostra la @fig:nlm-working-hotelling per la molla. La **fascia di Working-Hotelling** fu data da Holbrook Working e Harold Hotelling nel 1929 [@working1929].

::: figure fig:nlm-working-hotelling {fig=p2-nlm-working-hotelling width=1}
I dati della molla, la retta dei minimi quadrati, gli intervalli puntuali al 95% per la risposta media (fascia interna) e la fascia di Working-Hotelling al 95% (fascia esterna). Tutte e due le fasce sono più strette in $\bar x = 3$. Le rette sottili vengono da punti sul bordo dell'ellisse di confidenza, e ognuna resta dentro la fascia esterna.
:::

In $x = 3$, $q = 0.2$ e le semiampiezze sono $3.182 \cdot 0.796 \cdot \sqrt{0.2} = 1.133$ per l'intervallo puntuale e $4.371 \cdot 0.796 \cdot \sqrt{0.2} = 1.556$ per la fascia. In $x = 0$ e $x = 6$, $q = 1.1$, e sono $2.656$ e $3.648$. La fascia è più larga del fattore $\frac{4.371}{3.182} = 1.37$ in ogni $x$.

## Calcolo

La funzione `Ellipse` di `linmodel` disegna il bordo dell'ellisse per $(\beta_i, \beta_j)$. Sia $S$ il blocco $2 \times 2$ di $s^2G$ per questi due coefficienti, $L$ il suo fattore di Cholesky, e $r = \sqrt{2F_{2, n-p, \alpha}}$. L'applicazione $\mathbf{w} \mapsto L\mathbf{w}$ manda la circonferenza di raggio $r$ sull'ellisse $\mathbf{u}^{\mathsf T}S^{-1}\mathbf{u} = r^2$, perché $(L\mathbf{w})^{\mathsf T}(LL^{\mathsf T})^{-1}L\mathbf{w} = \lVert\mathbf{w}\rVert^2$.

Le funzioni `Scheffe` e `WorkingHotelling` calcolano l'@eq:nlm-scheffe e la fascia. Un test verifica che il valore massimo di $\beta_1$ sui punti dell'ellisse sia l'estremo superiore dell'intervallo di Scheffé per $\beta_1$.

::: check chk:nlm-ellipsoids
1. Un modello ha $p = 3$, $n = 23$ e $F_{3, 20, 0.05} = 3.10$. Trova il moltiplicatore di Scheffé e confrontalo con $t_{20, 0.025} = 2.086$.
2. Perché l'ellisse di confidenza dell'@ex:nlm-spring-ellipse è lunga e sottile?
3. La fascia di Working-Hotelling in un solo $x$ fisso è più larga o più stretta dell'intervallo puntuale?
:::
