---
title: "Perdita e stimatori di Bayes"
source: content/P2-statistics/07-bayesian-inference/05-conj-decision.md
source_hash: "cceba06a"
translator: agent
reviewed_by: ""
---

Quale singolo numero dovrebbe riassumere una legge a posteriori? La risposta dipende dal costo di un errore. Una funzione di perdita esprime questo costo, e il miglior stimatore è quello con la perdita attesa minima.

::: definition def:conj-loss (Perdita e rischio)
Una **funzione di perdita** è una funzione $L(\theta, a) \ge 0$ che dà il costo della stima $a$ quando il parametro è $\theta$. La perdita quadratica è $(\theta - a)^2$, e la perdita assoluta è $|\theta - a|$. Per uno stimatore $\delta$, il rischio è $R(\theta, \delta) = E_\theta L(\theta, \delta(X))$. Dati i dati, la perdita attesa a posteriori di $a$ è $\rho(a \mid x) = E(L(\theta, a) \mid x)$.
:::

::: lean def:conj-loss
:::

Per la perdita quadratica, il rischio è l'errore quadratico medio della @def:pest-mse. Il rischio è una funzione di $\theta$, e due stimatori hanno di solito rischi i cui grafici si incrociano. Una legge a priori riduce il rischio a un solo numero.

::: definition def:conj-bayes-estimator (Rischio di Bayes e stimatore di Bayes)
Il **rischio di Bayes** di uno stimatore $\delta$ rispetto alla legge a priori $\pi$ è
$$ r(\pi, \delta) = \int_\Theta R(\theta, \delta) \, \pi(\theta) \, d\theta = E\, L(\theta, \delta(X)) , $$
dove la seconda media è calcolata rispetto alla legge congiunta di $(\theta, X)$. Uno stimatore che minimizza $r(\pi, \delta)$ su tutti gli stimatori è uno **stimatore di Bayes** per $\pi$ e $L$.
:::

::: lean def:conj-bayes-estimator
:::

::: theorem thm:conj-posterior-mean-optimal (La media a posteriori è lo stimatore di Bayes per la perdita quadratica)
Sia $E(\theta^2) < \infty$.

1. Per ogni $x$, $\rho(a \mid x) = E((\theta - a)^2 \mid x)$ è minimo in $a = E(\theta \mid x)$, e il suo valore minimo è la varianza a posteriori.
2. Lo stimatore $\delta^*(x) = E(\theta \mid x)$ è uno stimatore di Bayes per la perdita quadratica: $r(\pi, \delta^*) \le r(\pi, \delta)$ per ogni stimatore $\delta$ con rischio di Bayes finito.
:::

::: proof
1. Scrivi $m = E(\theta \mid x)$. Allora $\theta - a = (\theta - m) + (m - a)$, e $E(\theta - m \mid x) = 0$, quindi
$$ E((\theta - a)^2 \mid x) = \operatorname{Var}(\theta \mid x) + (m - a)^2 . $$
Il secondo membro è minimo in $a = m$.

2. Per la regola della torre (@thm:tower-rule), $r(\pi, \delta) = E\big(E((\theta - \delta(X))^2 \mid X)\big) = E \rho(\delta(X) \mid X)$. Per la parte 1, $\rho(\delta(x) \mid x) \ge \rho(\delta^*(x) \mid x)$ per ogni $x$. Prendi la media rispetto a $X$.
:::

::: lean thm:conj-posterior-mean-optimal
:::

La dimostrazione dà una ricetta generale. Per minimizzare il rischio di Bayes, minimizza la perdita attesa a posteriori separatamente per ogni $x$. La stessa ricetta dà altri stimatori per altre perdite.

::: proposition prop:conj-posterior-median (La mediana a posteriori per la perdita assoluta)
Se $E|\theta| < \infty$, allora $\rho(a \mid x) = E(|\theta - a| \mid x)$ è minimo quando $a$ è una mediana della legge a posteriori. Quindi una mediana a posteriori è uno stimatore di Bayes per la perdita assoluta.
:::

::: lean prop:conj-posterior-median
:::

La dimostrazione è nell'@exr:conj-median. Per la perdita $L(\theta, a) = 1$ quando $|\theta - a| > \varepsilon$, e 0 altrimenti, lo stimatore di Bayes tende alla moda a posteriori per $\varepsilon \to 0$. Quindi le tre sintesi della @sec:conj-summaries sono le risposte a tre perdite.

::: example ex:conj-loss (Due perdite per una legge a posteriori asimmetrica)
Per la legge a posteriori $\operatorname{Beta}(3, 11)$ di Kenji, la perdita quadratica attesa è $0.01122$ nella media $0.214$ e $0.01142$ nella mediana $0.200$. La perdita assoluta attesa è $0.08428$ nella mediana e $0.08497$ nella media. Ogni stima vince sotto la propria perdita (@fig:conj-loss).
:::

::: figure fig:conj-loss {fig=p2-conj-loss width=0.8}
Le perdite attese a posteriori per $\operatorname{Beta}(3, 11)$, in funzione della stima $a$. (a) La perdita quadratica è una parabola con minimo nella media a posteriori 0.214. (b) La perdita assoluta è una curva convessa liscia con minimo nella mediana a posteriori 0.200. L'altra sintesi è indicata con un punto su ogni curva.
:::

## Gli stimatori di Bayes sono distorti

La media a posteriori del @thm:conj-beta-binomial è $\delta(K) = \frac{a + K}{a + b + n}$. La sua media sotto $p$ è $\frac{a + np}{a + b + n}$, quindi la sua distorsione (@def:pest-bias) è $\frac{a - (a + b)p}{a + b + n}$. La distorsione è 0 solo per $p = \frac{a}{a+b}$. Questo vale in generale: uno stimatore di Bayes per la perdita quadratica con rischio di Bayes finito è non distorto solo quando il suo rischio di Bayes è 0 (@exr:conj-unbiased-bayes).

La distorsione è il prezzo di una varianza minore. Con $a = b = 2$ e $n = 20$, l'errore quadratico medio di $\delta$ è $\frac{20p(1-p) + (2 - 4p)^2}{576}$. Confrontalo con $\frac{p(1-p)}{20}$ per $\hat p = \frac{K}{20}$:

| $p$ | 0.5 | 0.7 | 0.9 |
| --- | --- | --- | --- |
| Stimatore di Bayes | 0.0087 | 0.0084 | 0.0076 |
| $\hat p$ | 0.0125 | 0.0105 | 0.0045 |

Lo stimatore di Bayes è migliore per $p$ vicino alla media a priori e peggiore vicino agli estremi. Il suo rischio di Bayes è $\frac{20 \cdot 0.2 + 16 \cdot 0.05}{576} = 0.0083$, minore del rischio di Bayes $\frac{0.2}{20} = 0.01$ di $\hat p$, come dice il @thm:conj-posterior-mean-optimal. Qui $0.2 = E\,p(1-p)$ e $0.05 = \operatorname{Var} p$ sotto $\operatorname{Beta}(2, 2)$.

::: pitfall pit:conj-bayes-risk-average (Il rischio di Bayes è una media)
Uno stimatore di Bayes ha il rischio medio minimo rispetto alla propria legge a priori, non il rischio minimo in ogni $\theta$. Se la legge a priori è sbagliata, lo stimatore può essere peggiore di $\hat p$ nel valore vero, come per $p = 0.9$ qui sopra.
:::

::: check chk:conj-decision
1. Sotto la perdita quadratica, qual è la perdita attesa a posteriori dello stimatore di Bayes?
2. Per la legge a posteriori $\operatorname{Gamma}(124, 202)$, quale stima minimizza la perdita quadratica attesa?
:::
