---
title: Esercizi
source: content/P2-statistics/03-point-estimation/exercises.md
source_hash: "bdc98bc0"
translator: agent
reviewed_by: ""
---

::: exercise exr:pest-three-biases {level=1}
Siano $X_1, \dots, X_n$ un campione con media $\mu$ e varianza $\sigma^2$, con $n \ge 2$. Considera gli stimatori $T_1 = X_1$, $T_2 = \frac{X_1 + X_2}{2}$ e $T_3 = \frac{1}{n+1} \sum_{i=1}^n X_i$ di $\mu$.

1. Trova la distorsione e la varianza di ogni stimatore.
2. Trova l'errore quadratico medio di ogni stimatore e di $\bar X_n$.
3. Per $n = 9$ e $\sigma = 1$, per quali $\mu$ vale che $T_3$ ha un errore quadratico medio minore di $\bar X_n$?
:::

::: exercise exr:pest-mse-mean {level=1}
Siano $X_1, \dots, X_n$ variabili di Bernoulli indipendenti con parametro $p$.

1. Trova l'errore quadratico medio di $\bar X_n$ come stimatore di $p$.
2. Trova il suo valore massimo al variare di $p \in [0, 1]$.
3. Quanto deve essere grande $n$ affinché l'errore quadratico medio sia al più $0.001$ per ogni $p$?
:::

::: exercise exr:pest-poisson-moments {level=1}
Kenji conta le automobili che passano davanti alla sua finestra in 8 periodi di un minuto: 2, 0, 3, 1, 1, 4, 2, 3.

1. Supponi un modello di Poisson. Trova lo stimatore di $\lambda$ ottenuto dal metodo dei momenti usando il primo momento.
2. Anche la legge di Poisson ha varianza $\lambda$. Trova lo stimatore $\hat\sigma_n^2$ della varianza. Il secondo momento dà lo stesso stimatore di $\lambda$?
3. Stima la probabilità che in un minuto non passi nessuna automobile, sostituendo in $e^{-\lambda}$ la stima della parte 1.
:::

::: exercise exr:pest-s2-normal-mse {level=2}
Siano $X_1, \dots, X_{10}$ un campione normale con $\sigma^2 = 9$, e $W = \sum_i (X_i - \bar X)^2$.

1. Trova la distorsione, la varianza e l'errore quadratico medio di $\frac W9$, $\frac{W}{10}$ e $\frac{W}{11}$ come stimatori di $\sigma^2$.
2. Di che percentuale l'errore quadratico medio di $\frac{W}{11}$ è inferiore a quello di $S^2$?
3. Dimostra che per ogni $n \ge 2$ il rapporto tra gli errori quadratici medi di $\frac{W}{n+1}$ e $S_n^2$ è $\frac{n-1}{n+1}$.
:::

::: exercise exr:pest-uniform-multiple {level=2}
1. Nel modello uniforme su $(0, \theta)$, trova la costante $c$ che minimizza l'errore quadratico medio di $cM_n$, e dimostra che l'errore minimo è $\frac{\theta^2}{(n+1)^2}$. Confronta con $\frac{\theta^2}{n(n+2)}$ dello stimatore non distorto.
2. Nel modello dei numeri di serie, usa $E_N M(M+1) = \frac{n(N+1)(N+2)}{n+2}$ dalla dimostrazione della @prop:pest-uniform-max per dimostrare che
$$ \operatorname{Var}_N M = \frac{n(N + 1)(N - n)}{(n + 1)^2 (n + 2)} , $$
e deduci la varianza di $(1 + \frac1n)M - 1$.
:::

::: exercise exr:pest-factorization-four {level=2}
Usa il @thm:pest-factorization per trovare una statistica sufficiente in ogni modello, per un campione $X_1, \dots, X_n$.

1. $\mathcal{N}(\mu, 1)$ con $\mu$ incognito.
2. $\mathcal{N}(0, \sigma^2)$ con $\sigma^2$ incognito.
3. La legge gamma con forma $\alpha$ nota e tasso $\beta$ incognito.
4. La legge uniforme su $(\theta, \theta + 1)$ con $\theta \in \mathbb{R}$. Qui la statistica sufficiente ha due componenti, benché $\theta$ ne abbia una sola.
:::

::: exercise exr:pest-beta-family {level=2}
1. Scrivi la legge beta con densità $\frac{x^{\alpha - 1}(1 - x)^{\beta - 1}}{B(\alpha, \beta)}$ su $(0, 1)$ (@def:beta-law) come famiglia esponenziale a due parametri. Identifica $h$, $T$, $\eta$ e $B(\theta)$.
2. Trova una statistica sufficiente per un campione di dimensione $n$.
3. Con $\beta = 1$ fisso, trova $A(\eta)$ per il parametro naturale $\eta = \alpha$ e usa la @prop:pest-expfam-moments per trovare $E \ln X$.
:::

::: exercise exr:pest-s2-consistent {level=2}
Siano $X_1, X_2, \dots$ un campione con $E X_1^4 < \infty$, varianza $\sigma^2$ e quarto momento centrale $\mu_4$. Si può dimostrare che
$$ \operatorname{Var} S_n^2 = \frac1n \Big( \mu_4 - \frac{n - 3}{n - 1} \sigma^4 \Big) . $$

1. Usa questa formula e la @prop:pest-mse-consistent per dimostrare che $S_n^2$ è consistente per $\sigma^2$.
2. Verifica la formula per dati normali, dove $\mu_4 = 3\sigma^4$, confrontandola con la @prop:pest-s2-mse.
:::

::: exercise exr:pest-compute {level=2 compute=true}
Usa il pacchetto `examples/P2/estimate` con il generatore `Uniform(1)`, $n = 10$ e $R = 100000$ ripetizioni per stimare la distorsione, la varianza e l'errore quadratico medio di quattro stimatori di $\theta = 1$: $2\bar X_n$, $M_n$, $\frac{n+1}{n} M_n$ e $\frac{n+2}{n+1} M_n$. Scrivi quest'ultimo e $2\bar X_n$ come piccole funzioni del tipo `Estimator`.

1. Confronta ogni stima con il valore esatto della @prop:pest-uniform-max e dell'@exr:pest-uniform-multiple. Le differenze sono entro 3 errori standard?
2. Ripeti con $n = 100$. Come variano con $n$ gli errori quadratici medi?
3. Esegui lo stesso programma con il generatore `Normal(0, 1)` al posto di `Uniform(1)` e con gli stimatori $\bar X_n$ e `Median` di $\mu = 0$, per $n = 11$. Confronta il rapporto tra le varianze con il limite $\frac2\pi$ e con il valore esatto nel @pit:pest-efficiency-asymptotic.
:::

::: exercise exr:pest-rb-convex {level=3}
Sia $L$ una funzione convessa su $\mathbb{R}$, e definisci il rischio $R_\delta(\theta) = E_\theta L\big(\delta - g(\theta)\big)$. Sia $T$ una statistica sufficiente e $\delta^* = E(\delta \mid T)$.

1. Dimostra che $R_{\delta^*}(\theta) \le R_\delta(\theta)$ per ogni $\theta$, usando la forma condizionata della disuguaglianza di Jensen, $L(E(Y \mid T)) \le E(L(Y) \mid T)$.
2. Deduci la parte 2 del @thm:pest-rao-blackwell, come disuguaglianza, dalla parte 1.
3. Dai un esempio di funzione di perdita non convessa per cui la conclusione non vale. (Prova con $L(u) = 1\{|u| > c\}$ nel modello di Bernoulli.)
:::

::: exercise exr:pest-order-sufficient {level=3}
Siano $X_1, \dots, X_n$ indipendenti con una comune funzione di massa $f(x; \theta)$ su un insieme numerabile, e sia $X_{(1)} \le \dots \le X_{(n)}$ il campione ordinato, le [[sample-order-statistic|statistiche d'ordine]] della @def:desc-order-statistics.

1. Dimostra con il @thm:pest-factorization che il campione ordinato è sufficiente per $\theta$, qualunque sia il modello.
2. Calcola direttamente la legge condizionata di $(X_1, \dots, X_n)$ dato il campione ordinato, quando gli $n$ valori sono distinti. Che cosa cambia quando alcuni valori si ripetono?
:::

::: exercise exr:pest-mvu-poisson-one {level=3}
Siano $X_1, \dots, X_n$ un campione di Poisson, $n \ge 2$, e $T = \sum_i X_i$. Vogliamo stimare $g(\lambda) = P_\lambda(X_1 = 1) = \lambda e^{-\lambda}$.

1. Partendo da $\delta = 1\{X_1 = 1\}$, dimostra che $E(\delta \mid T) = \frac Tn \big( 1 - \frac1n \big)^{T - 1}$.
2. Dimostra che questo è lo stimatore non distorto a varianza minima di $\lambda e^{-\lambda}$.
3. Verifica direttamente la non distorsione con la funzione generatrice di probabilità di $T$.
:::

::: exercise exr:pest-gamma-consistency {level=3}
1. Dimostra che gli stimatori $\hat\alpha$ e $\hat\beta$ del metodo dei momenti dell'@ex:pest-gamma-moments sono fortemente consistenti. Indica quali momenti della legge gamma usi.
2. Nel modello esponenziale ($\alpha = 1$ noto), il metodo dei momenti dà $\hat\lambda = \frac{1}{\bar X_n}$. Usando la legge gamma di $\sum_i X_i$ (@thm:gamma-mean-variance e la sua densità), dimostra che $E_\lambda \hat\lambda = \frac{n}{n - 1} \lambda$ per $n \ge 2$.
3. Dimostra che $\frac{n - 1}{\sum_i X_i}$ è lo stimatore non distorto a varianza minima di $\lambda$ e che è consistente.
:::

::: exercise exr:pest-pearson-crabs {level=4 source=pearson1894}
Nel 1894 Karl Pearson adattò una miscela di due distribuzioni normali a misure di granchi facendo coincidere cinque momenti, e ridusse il problema a un'equazione di grado 9. Ecco una versione più piccola. Supponi che un'osservazione abbia densità $\lambda \varphi(x - \mu) + (1 - \lambda) \varphi(x - \nu)$, con varianze note uguali a 1 e $\mu < \nu$, come nell'@ex:pest-mixture-labels.

1. Scrivi $X = Y + Z$, dove $Y$ prende il valore $\mu$ con probabilità $\lambda$ e il valore $\nu$ con probabilità $1 - \lambda$, e $Z \sim \mathcal{N}(0, 1)$ è indipendente da $Y$. Trova la media $m$, la varianza $v$ e il terzo momento centrale $k_3$ di $X$ in termini di $\lambda$, $\mu$ e $d = \nu - \mu$.
2. Dimostra che $v - 1 = \lambda(1 - \lambda) d^2$ e $k_3 = \lambda(1 - \lambda)(2\lambda - 1) d^3$. Risolvi rispetto a $\lambda$, $d$ e $\mu$ quando $v > 1$ e $k_3 \ne 0$. Quante soluzioni ci sono?
3. Che cosa succede quando il campione dà $\hat v \le 1$? Confronta con il @pit:pest-moments-outside.
4. Con varianze incognite, Pearson aveva bisogno di cinque momenti e dell'equazione di grado 9, che può avere più di una radice ammissibile [@amendola2016]. Spiega perché un sesto momento può scegliere tra due radici, e perché anche questa scelta è casuale.
:::

::: exercise exr:pest-tanks {level=4 source=ruggles1947}
Durante la Seconda guerra mondiale, gli analisti dell'Ambasciata americana a Londra stimarono la produzione tedesca di pneumatici, carri armati e altro equipaggiamento a partire dai numeri di serie degli oggetti catturati [@ruggles1947]. Dopo la guerra le stime furono confrontate con i registri tedeschi, e risultarono più precise di quelle dei normali servizi di informazione [@simon2023].

1. Supponi che i numeri di serie di 4 carri armati catturati in un mese siano 31, 116, 68 e 140, tra $1, \dots, N$. Calcola i due stimatori non distorti della @prop:pest-uniform-max e i loro errori standard stimati.
2. Dimostra che il massimo $M$ è sufficiente per $N$ nel modello dei numeri di serie.
3. Dimostra che $M$ è completa.
4. Concludi che $(1 + \frac1n)M - 1$ è lo stimatore non distorto a varianza minima di $N$. Come cambia il modello quando più stabilimenti usano intervalli separati?
:::

## Approfondimento

- Puoi usare uno stimatore con distorsione 0 e una varianza elevata, oppure uno con una distorsione piccola e una varianza piccola. Quale sceglieresti per stimare la dimensione di una popolazione ittica per fissare una quota di pesca? La risposta dipende da chi paga per un errore in ognuna delle due direzioni?
- La sufficienza dice che l'ordine dei lanci di una moneta non contiene informazioni su $p$. Discuti in gruppo un caso in cui l'ordine dei risultati conta davvero, e che cosa dice questo sul modello.
