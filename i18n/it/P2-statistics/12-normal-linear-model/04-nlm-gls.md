---
title: Minimi quadrati generalizzati
source: content/P2-statistics/12-normal-linear-model/04-nlm-gls.md
source_hash: "1cfdcf49"
translator: agent
reviewed_by: ""
---

Il teorema di Gauss-Markov richiede errori non correlati con varianze uguali. In molti insiemi di dati questa ipotesi non vale. Le misure di una grandezza grande hanno spesso una dispersione maggiore di quelle di una grandezza piccola. Letture prese una dopo l'altra nel tempo sono spesso correlate. Le medie di gruppi di dimensioni diverse hanno varianze diverse. Questa sezione tratta errori con uno schema noto qualsiasi di varianze e correlazioni.

## Il modello e lo stimatore

Sia $V$ una matrice $n \times n$ nota e [[positive-definite|definita positiva]], e supponi
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad E\boldsymbol{\varepsilon} = \mathbf{0} , \qquad \operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V , $$
con $\operatorname{rank} X = p$. La scala $\sigma^2$ è ignota, e $V$ fissa la forma della covarianza. Lo stimatore dei minimi quadrati ordinari resta non distorto, poiché $E\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}X\boldsymbol{\beta} = \boldsymbol{\beta}$. Ma la sua covarianza ora è
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 (X^{\mathsf T}X)^{-1}X^{\mathsf T}VX(X^{\mathsf T}X)^{-1} , $$ {#eq:nlm-ols-wrong-cov}
non $\sigma^2(X^{\mathsf T}X)^{-1}$, e gli errori standard del Capitolo 10 sono sbagliati.

::: definition def:nlm-gls (Minimi quadrati generalizzati)
Nel modello con $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V$, lo stimatore dei **minimi quadrati generalizzati** è il vettore $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ che minimizza $(\mathbf{y} - X\mathbf{b})^{\mathsf T}V^{-1}(\mathbf{y} - X\mathbf{b})$, cioè
$$ \hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = (X^{\mathsf T}V^{-1}X)^{-1}X^{\mathsf T}V^{-1}\mathbf{Y} . $$ {#eq:nlm-gls}
Quando $V = \operatorname{diag}(v_1, \dots, v_n)$, minimizza $\sum_i w_i(y_i - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2$ con i pesi $w_i = \frac{1}{v_i}$, e si chiama **minimi quadrati pesati**.
:::

::: lean def:nlm-gls
:::

I pesi dei minimi quadrati pesati sono le inverse delle varianze. Una lettura con varianza doppia conta la metà. L'@eq:nlm-gls segue dal teorema successivo, che trasforma il problema in uno ordinario.

## Sbiancamento

La matrice $V$ è definita positiva, quindi ha una radice quadrata definita positiva $V^{1/2}$, con $V^{1/2}V^{1/2} = V$ (@thm:spec-square-root). Anche l'inversa $V^{-1/2} = (V^{1/2})^{-1}$ è simmetrica. Moltiplica il modello a sinistra per $V^{-1/2}$:
$$ \mathbf{Y}^* = X^*\boldsymbol{\beta} + \boldsymbol{\varepsilon}^* , \qquad \mathbf{Y}^* = V^{-1/2}\mathbf{Y} , \quad X^* = V^{-1/2}X , \quad \boldsymbol{\varepsilon}^* = V^{-1/2}\boldsymbol{\varepsilon} . $$
I nuovi errori hanno media $\mathbf{0}$ e covarianza $\sigma^2 V^{-1/2}VV^{-1/2} = \sigma^2 I_n$. Il passaggio si chiama **sbiancamento**, perché gli errori con covarianza $\sigma^2 I_n$ si chiamano rumore bianco. Il nuovo modello soddisfa le condizioni del Capitolo 10.

::: theorem thm:nlm-aitken (Teorema di Aitken)
Supponi $\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$ con $\operatorname{rank} X = p$, $E\boldsymbol{\varepsilon} = \mathbf{0}$ e $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V$, dove $V$ è nota e definita positiva.

1. Per ogni $\mathbf{a} \in \mathbb{R}^p$, $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ è il miglior stimatore lineare non distorto di $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$.
2. $\operatorname{Cov}\hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = \sigma^2(X^{\mathsf T}V^{-1}X)^{-1}$.
3. La statistica $s_V^2 = \frac{1}{n - p}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}_{\mathrm{GLS}})^{\mathsf T}V^{-1}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}_{\mathrm{GLS}})$ è non distorta per $\sigma^2$.
4. Se gli errori sono normali, i risultati del @thm:ols-normal-inference valgono con $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$, $s_V^2$ e $(X^{\mathsf T}V^{-1}X)^{-1}$ al posto di $\hat{\boldsymbol{\beta}}$, $s^2$ e $(X^{\mathsf T}X)^{-1}$.
:::

::: proof
La matrice $X^* = V^{-1/2}X$ ha rango $p$, poiché $V^{-1/2}$ è invertibile. Il suo stimatore dei minimi quadrati è
$$ (X^{*\mathsf T}X^*)^{-1}X^{*\mathsf T}\mathbf{Y}^* = (X^{\mathsf T}V^{-1/2}V^{-1/2}X)^{-1}X^{\mathsf T}V^{-1/2}V^{-1/2}\mathbf{Y} = \hat{\boldsymbol{\beta}}_{\mathrm{GLS}} , $$
poiché $V^{-1/2}V^{-1/2} = V^{-1}$. Minimizza $\lVert \mathbf{y}^* - X^*\mathbf{b} \rVert^2 = (\mathbf{y} - X\mathbf{b})^{\mathsf T}V^{-1}(\mathbf{y} - X\mathbf{b})$, e questo dimostra l'@eq:nlm-gls.

1. Uno stimatore lineare $\mathbf{c}^{\mathsf T}\mathbf{Y}$ è uguale a $(V^{1/2}\mathbf{c})^{\mathsf T}\mathbf{Y}^*$, e $\mathbf{c} \mapsto V^{1/2}\mathbf{c}$ è una biiezione di $\mathbb{R}^n$. Quindi gli stimatori lineari non distorti di $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ da $\mathbf{Y}$ e da $\mathbf{Y}^*$ sono le stesse variabili aleatorie. Nel modello sbiancato si applica il @thm:nlm-gauss-markov.
2. Per il @thm:ols-moments nel modello sbiancato, la covarianza è $\sigma^2(X^{*\mathsf T}X^*)^{-1} = \sigma^2(X^{\mathsf T}V^{-1}X)^{-1}$.
3. La statistica è la somma dei quadrati dei residui del modello sbiancato divisa per $n - p$, che è non distorta per la @prop:ols-rss-expectation.
4. Se $\boldsymbol{\varepsilon}$ è normale, anche $\boldsymbol{\varepsilon}^* = V^{-1/2}\boldsymbol{\varepsilon}$ lo è (@thm:sdist-mvn-affine), con covarianza $\sigma^2 I_n$. Applica il @thm:ols-normal-inference al modello sbiancato.
:::

::: lean thm:nlm-aitken
:::

Qualsiasi $L$ invertibile con $LL^{\mathsf T} = V$ sbianca ugualmente: $L^{-1}\boldsymbol{\varepsilon}$ ha covarianza $\sigma^2 L^{-1}VL^{-\mathsf T} = \sigma^2 I_n$, e la dimostrazione funziona. Un programma usa il [[cholesky-factorization|fattore di Cholesky]] del @thm:cholesky, che è triangolare e costa poco, invece della radice quadrata simmetrica.

::: example ex:nlm-spring-wls (La molla con una dispersione che cresce con il carico)
Supponi che l'errore della lettura della molla al carico $x_i$ abbia varianza $\sigma^2 x_i$, quindi $V = \operatorname{diag}(1, 2, 3, 4, 5)$ e i pesi sono $w_i = \frac{1}{x_i}$. Allora
$$ X^{\mathsf T}V^{-1}X = \begin{pmatrix} 2.2833 & 5 \\ 5 & 15 \end{pmatrix} , \qquad X^{\mathsf T}V^{-1}\mathbf{y} = \begin{pmatrix} 7.3667 \\ 20 \end{pmatrix} , $$
e l'@eq:nlm-gls dà $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = (1.135, 0.955)$. La sua covarianza è $\sigma^2\begin{pmatrix} 1.622 & -0.541 \\ -0.541 & 0.247 \end{pmatrix}$. Con la stessa $V$, l'@eq:nlm-ols-wrong-cov dà la covarianza $\sigma^2\begin{pmatrix} 2.1 & -0.7 \\ -0.7 & 0.3 \end{pmatrix}$ per i minimi quadrati ordinari, e la differenza è semidefinita positiva, come dice il teorema. Dai dati, $s_V^2 = 0.191$, e gli errori standard sono $0.556$ per l'intercetta e $0.217$ per la pendenza.
:::

La @fig:nlm-gls mostra che cosa fanno i pesi. I punti a destra sono rumorosi, e con i minimi quadrati ordinari riescono a spostare la retta. I minimi quadrati pesati ascoltano soprattutto i punti tranquilli a sinistra. Tutti e due gli stimatori sono non distorti, ma la pendenza pesata ha dispersione minore, come prevede il @thm:nlm-aitken.

::: figure fig:nlm-gls {fig=p2-nlm-gls width=1}
Quaranta punti simulati con $Y_i = 2 + 0.5x_i + \varepsilon_i$ e $\operatorname{sd}\varepsilon_i = 0.25x_i$, quindi la dispersione cresce con $x$ (seme 7). Il riquadro (a) mostra i dati, la retta vera, la retta dei minimi quadrati ordinari e la retta dei minimi quadrati pesati con i pesi $x_i^{-2}$. Il riquadro (b) mostra le distribuzioni campionarie dei due stimatori della pendenza su 2000 insiemi di dati simulati: tutti e due sono centrati in $0.5$, e quello pesato è più stretto.
:::

## Calcolo

::: algorithm alg:nlm-gls (Minimi quadrati generalizzati per sbiancamento)
In ingresso: una matrice $X$ di dimensioni $n \times p$ e di rango $p$, $\mathbf{y} \in \mathbb{R}^n$ e una matrice definita positiva $V$. In uscita: $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ e i suoi errori standard.

1. Calcola il fattore di Cholesky $L$ di $V$, triangolare inferiore con $LL^{\mathsf T} = V$. Se un pivot non è positivo, fermati: $V$ non è definita positiva.
2. Risolvi $L X^* = X$ colonna per colonna, e $L\mathbf{y}^* = \mathbf{y}$, per sostituzione in avanti.
3. Fai la regressione di $\mathbf{y}^*$ su $X^*$ con i minimi quadrati ordinari, con l'@alg:ols-qr.
4. Restituisci i coefficienti, $s_V^2$ e gli errori standard dell'adattamento sbiancato.
:::

Il passo 2 non calcola mai $V^{-1}$. Ecco come appare in `GLS` del pacchetto `linmodel`, che a sua volta chiama `regress.Fit` del Capitolo 10:

```go file=examples/P2/linmodel/linmodel.go region=whiten
    p := len(X[0])
    Xw := make([][]float64, n)
    for i := range Xw {
        Xw[i] = make([]float64, p)
    }
    col := make([]float64, n)
    for j := 0; j < p; j++ { // solve L x* = x for each column x of X
        for i := range col {
            col[i] = X[i][j]
        }
        for i, v := range forward(L, col) {
            Xw[i][j] = v
        }
    }
    yw := forward(L, y) // Cov(L^{-1} Y) = sigma^2 L^{-1} V L^{-T} = sigma^2 I
```

Per i minimi quadrati pesati, $L = \operatorname{diag}(\sqrt{v_i})$, e il passo 2 moltiplica la riga $i$ di $X$ e $y_i$ per $\sqrt{w_i}$. La funzione `WLS` lo fa senza risolvere il sistema generale. Un test verifica che `GLS` con $V = I$ dia l'adattamento ordinario, e che `GLS` con una $V$ diagonale dia lo stesso adattamento di `WLS`.

::: pitfall pit:nlm-estimated-v (Una V stimata non è una V nota)
In pratica $V$ è raramente nota. Una ricetta comune usa i minimi quadrati ordinari, ricava dai residui un modello per le varianze e poi ripete l'adattamento con i pesi stimati. Il risultato è utile, ma il @thm:nlm-aitken non si applica: i pesi dipendono dai dati, lo stimatore non è più lineare e i suoi errori standard ignorano l'errore nei pesi. Se il modello di varianza è sbagliato, possono essere davvero troppo piccoli. Gli errori standard sandwich della @sec:nlm-robustness non richiedono un modello per le varianze.
:::

Alexander Aitken diede lo stimatore dell'@eq:nlm-gls, e la dimostrazione che è il migliore, in un articolo del 1936 [@aitken1936].

::: check chk:nlm-gls
1. Tre letture hanno varianze $\sigma^2$, $4\sigma^2$ e $4\sigma^2$, e la stessa media $\mu$. Trova i pesi del miglior stimatore lineare non distorto di $\mu$.
2. Perché nel modello sbiancato vale $\operatorname{Cov}\boldsymbol{\varepsilon}^* = \sigma^2 I_n$?
3. Nell'@ex:nlm-spring-wls, quale stimatore della pendenza ha varianza minore, e di quale fattore?
:::
