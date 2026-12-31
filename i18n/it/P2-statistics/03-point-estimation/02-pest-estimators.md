---
title: Stimatori
source: content/P2-statistics/03-point-estimation/02-pest-estimators.md
source_hash: "e93cb1d0"
translator: agent
reviewed_by: ""
---

Una fabbrica numera le sue macchine $1, 2, \dots, N$ nell'ordine in cui le produce. Sara vede cinque macchine, con i numeri 14, 61, 33, 87 e 52. Quante macchine ha prodotto la fabbrica? Vengono in mente due risposte. I numeri sono distribuiti uniformemente su $1, \dots, N$, quindi la loro media dovrebbe essere vicina al valore centrale $\frac{N+1}{2}$. La media è 49.4 e questo porta a $2 \cdot 49.4 - 1 = 97.8$. Oppure si può partire dal numero più grande, 87. I cinque numeri dividono $1, \dots, N$ in tratti, e il tratto sopra 87 dovrebbe essere lungo circa quanto la media degli intervalli tra i numeri. Questo porta a $87 + \frac{87}{5} - 1 = 103.4$. Di quale regola dovrebbe fidarsi Sara? Per rispondere, consideriamo ogni regola come una variabile aleatoria e chiediamo come si comporta su tutti i campioni che avrebbero potuto verificarsi.

## Stimatori e distorsione

::: definition def:pest-estimator (Stimatore)
Sia $\{P_\theta : \theta \in \Theta\}$ un modello per i dati $X$ e sia $g(\theta)$ il numero che si vuole conoscere. Uno **stimatore** di $g(\theta)$ è una statistica $T = t(X)$ usata per stimare $g(\theta)$. Qui $t$ è una funzione nota sullo spazio campionario e non dipende da $\theta$. Il valore $t(x)$ sui dati osservati è la stima.
:::

::: lean def:pest-estimator
:::

La definizione chiede poco: la costante $T = 7$ è uno stimatore. La qualità di uno stimatore non sta nella definizione. Dipende dalla legge di $T$ sotto ogni $P_\theta$, che il Capitolo 2 chiama [[sampling-distribution|distribuzione campionaria]] di $T$ (@def:sdist-sampling-distribution). Uno stimatore di $\theta$ si scrive spesso $\hat\theta$, e $\hat\theta_n$ quando si vuole indicare la dimensione $n$ del campione.

::: definition def:pest-bias (Distorsione e stimatori non distorti)
Sia $T$ uno stimatore di $g(\theta)$ con $E_\theta |T| < \infty$ per ogni $\theta$. La **distorsione** di $T$ è la funzione
$$ b_T(\theta) = E_\theta T - g(\theta) , \qquad \theta \in \Theta . $$
Lo stimatore è **non distorto** quando $b_T(\theta) = 0$ per ogni $\theta \in \Theta$.
:::

::: lean def:pest-bias
:::

::: example ex:pest-mean-variance-bias
Siano $X_1, \dots, X_n$ un campione da una qualsiasi legge con media $\mu$ e varianza $\sigma^2$. La [[sample-mean|media campionaria]] $\bar X_n$ ha $E \bar X_n = \mu$ per il @thm:linearity-expectation, quindi è uno stimatore non distorto di $\mu$. La sua varianza è $\frac{\sigma^2}{n}$ per il @thm:variance-of-sum.

Per la varianza, poni $W = \sum_{i=1}^n (X_i - \bar X_n)^2 = \sum_{i=1}^n X_i^2 - n \bar X_n^2$. Con $E X_i^2 = \sigma^2 + \mu^2$ e $E \bar X_n^2 = \frac{\sigma^2}{n} + \mu^2$ (@prop:variance-formula),
$$ E W = n(\sigma^2 + \mu^2) - n \Big( \frac{\sigma^2}{n} + \mu^2 \Big) = (n - 1) \sigma^2 . $$
Quindi la [[sample-variance|varianza campionaria]] $S_n^2 = \frac{W}{n-1}$ del Capitolo 1 (@def:desc-sample-variance) è non distorta per $\sigma^2$. La varianza con divisore $n$, $\hat\sigma_n^2 = \frac{W}{n}$, ha media $\frac{n-1}{n} \sigma^2$ e distorsione $-\frac{\sigma^2}{n}$. In media è troppo piccola. Il motivo è che gli scarti si prendono rispetto a $\bar X_n$, che è più vicino ai dati di quanto non sia $\mu$.
:::

::: example ex:pest-uniform-max-bias
Nel modello uniforme su $(0, \theta)$, l'osservazione massima $M_n = \max_i X_i$ non può mai superare $\theta$. Quindi $M_n < \theta$ con probabilità 1, e $E_\theta M_n < \theta$: lo stimatore $M_n$ è distorto. La sua funzione di ripartizione è $P_\theta(M_n \le m) = P_\theta(X_1 \le m)^n = (m/\theta)^n$ per $0 \le m \le \theta$, quindi $M_n$ ha densità $\frac{n m^{n-1}}{\theta^n}$ e
$$ E_\theta M_n = \int_0^\theta m \, \frac{n m^{n-1}}{\theta^n} \, dm = \frac{n}{n+1} \theta . $$
Perciò $\frac{n+1}{n} M_n$ è non distorto.
:::

::: pitfall pit:pest-bias-not-invariant (Non distorto per $\sigma^2$ non significa non distorto per $\sigma$)
Se $T$ è non distorto per $\theta$, allora in generale $h(T)$ è distorto per $h(\theta)$. La deviazione standard campionaria $S_n = \sqrt{S_n^2}$ è distorta per $\sigma$. La radice quadrata è concava, quindi la disuguaglianza di Jensen (@thm:jensen) dà $E S_n \le \sqrt{E S_n^2} = \sigma$, con uguaglianza solo quando $S_n$ è costante. Per un campione normale di dimensione 2, $S_2 = |X_1 - X_2| / \sqrt 2$, e $E S_2 = \frac{2\sigma}{\sqrt{2\pi}} \approx 0.80\,\sigma$.
:::

## L'errore quadratico medio

La distorsione misura l'errore in media, ma un piccolo errore medio può nascondere errori grandi in tutte e due le direzioni. Serve una misura che tenga conto di tutte e due.

::: definition def:pest-mse (Errore quadratico medio)
L'**errore quadratico medio** di uno stimatore $T$ di $g(\theta)$ è la funzione
$$ \operatorname{MSE}_T(\theta) = E_\theta \big( T - g(\theta) \big)^2 , \qquad \theta \in \Theta . $$
:::

::: lean def:pest-mse
:::

La radice quadrata della varianza di $T$ è l'[[standard-error|errore standard]] di $T$. Il teorema successivo scompone l'errore quadratico medio in una parte dovuta alla distorsione e una parte dovuta alla varianza.

::: theorem thm:pest-bias-variance (Distorsione e varianza)
Se $E_\theta T^2 < \infty$, allora
$$ \operatorname{MSE}_T(\theta) = \operatorname{Var}_\theta T + b_T(\theta)^2 . $$
:::

::: proof
Fissa $\theta$ e poni $m = E_\theta T$. Allora $T - g(\theta) = (T - m) + b_T(\theta)$, dove $b_T(\theta) = m - g(\theta)$ è un numero. Eleva al quadrato e prendi la media:
$$ E_\theta (T - g(\theta))^2 = E_\theta (T - m)^2 + 2 b_T(\theta) \, E_\theta (T - m) + b_T(\theta)^2 . $$
Il termine centrale è 0, perché $E_\theta(T - m) = 0$. Il primo termine è $\operatorname{Var}_\theta T$ (@def:variance).
:::

::: lean thm:pest-bias-variance
:::

Quindi uno stimatore può fallire in due modi. I suoi valori possono essere centrati lontano dall'obiettivo, oppure possono essere molto dispersi attorno al loro centro. La @fig:pest-bias-variance mostra i quattro casi. Per uno stimatore non distorto l'errore quadratico medio è la varianza.

::: figure fig:pest-bias-variance {fig=p2-pest-bias-variance width=1}
Quattro densità della distribuzione campionaria di uno stimatore di $\theta = 0$, ognuna normale con distorsione $b$ e deviazione standard $s$. L'errore quadratico medio $s^2 + b^2$ vale 0.09 per $b = 0$, $s = 0.3$; 0.73 per $b = 0.8$, $s = 0.3$; 0.64 per $b = 0$, $s = 0.8$; e 1.28 per $b = 0.8$, $s = 0.8$.
:::

## Distorsione contro varianza: stima di una varianza normale

Per un campione normale la legge di $W = \sum_i (X_i - \bar X_n)^2$ è nota. Il Capitolo 2 dimostra che $W / \sigma^2$ ha la [[chi-squared-distribution|legge chi-quadrato]] con $n - 1$ gradi di libertà (@thm:sdist-normal-sample). Questa è la legge gamma con forma $\frac{n-1}{2}$ e tasso $\frac12$, quindi $E W = (n - 1)\sigma^2$ e $\operatorname{Var} W = 2(n - 1)\sigma^4$ per il @thm:gamma-mean-variance.

::: proposition prop:pest-s2-mse (Stimatori di una varianza normale)
Siano $X_1, \dots, X_n$ un campione normale con $n \ge 2$ e per $d > 0$ sia $V_d = W / d$. Allora
$$ \operatorname{MSE}_{V_d}(\sigma^2) = \frac{2(n - 1) + (n - 1 - d)^2}{d^2} \, \sigma^4 . $$
In particolare $S_n^2 = V_{n-1}$ ha errore quadratico medio $\frac{2\sigma^4}{n-1}$, e $\hat\sigma_n^2 = V_n$ ha $\frac{2n - 1}{n^2} \sigma^4$, che è minore. Tra tutti i $V_d$, l'errore quadratico medio più piccolo è $\frac{2\sigma^4}{n+1}$, per $d = n + 1$.
:::

::: proof
$V_d$ ha varianza $\frac{2(n-1)\sigma^4}{d^2}$ e distorsione $\frac{(n-1)\sigma^2}{d} - \sigma^2 = \frac{(n - 1 - d)\sigma^2}{d}$. Somma la varianza e il quadrato della distorsione (@thm:pest-bias-variance). Per il minimo, poni $u = \frac1d$. L'errore quadratico medio diviso $\sigma^4$ è
$$ 2(n - 1)u^2 + \big( (n - 1)u - 1 \big)^2 = (n^2 - 1) u^2 - 2(n - 1) u + 1 , $$
un polinomio di secondo grado in $u$ con minimo in $u = \frac{n-1}{n^2 - 1} = \frac{1}{n+1}$. Il valore minimo è $1 - \frac{n-1}{n+1} = \frac{2}{n+1}$. Infine $\frac{2n-1}{n^2} < \frac{2}{n-1}$, perché $(2n - 1)(n - 1) = 2n^2 - 3n + 1 < 2n^2$.
:::

::: lean prop:pest-s2-mse
:::

Con $n = 5$ e $\sigma^2 = 4$, la varianza campionaria ha errore quadratico medio $\frac{2 \cdot 16}{4} = 8$, mentre $\hat\sigma_5^2$ ha $\frac{9 \cdot 16}{25} = 5.76$. Lo stimatore distorto è migliore di circa il 28%: accetta una piccola distorsione e in cambio la sua varianza cala del fattore $\big(\frac{n-1}{n}\big)^2$. La @fig:pest-s2-mse mostra i tre errori per $n$ da 2 a 20.

::: figure fig:pest-s2-mse {fig=p2-pest-s2-mse width=0.75}
Gli errori quadratici medi di $W/(n-1)$, $W/n$ e $W/(n+1)$ come stimatori di $\sigma^2 = 1$ per campioni normali di dimensione $n = 2, \dots, 20$. Il divisore $n + 1$ è il migliore dei tre per ogni $n$, e il divisore non distorto $n - 1$ è il peggiore.
:::

## Il problema dei numeri di serie

Torniamo alle macchine di Sara. Nel modello dei numeri di serie, gli $n$ numeri sono estratti senza reinserimento da $1, \dots, N$. Sia $M$ il numero più grande osservato e $\bar X$ la media dei numeri.

::: proposition prop:pest-uniform-max (Stimatori dal massimo) {lean="none: needs the law of the maximum of a sample and of a sample without replacement; the proof is long"}
1. Nel modello uniforme su $(0, \theta)$, lo stimatore $\frac{n+1}{n} M_n$ è non distorto con errore quadratico medio $\frac{\theta^2}{n(n+2)}$, e $2 \bar X_n$ è non distorto con errore quadratico medio $\frac{\theta^2}{3n}$.
2. Nel modello dei numeri di serie, $(1 + \frac1n) M - 1$ e $2 \bar X - 1$ sono stimatori non distorti di $N$, con varianze
$$ \frac{(N - n)(N + 1)}{n(n + 2)} \qquad \text{e} \qquad \frac{(N - n)(N + 1)}{3n} . $$
:::

::: proof
1. La densità di $M_n$ nell'@ex:pest-uniform-max-bias dà $E_\theta M_n^2 = \frac{n}{n+2} \theta^2$, quindi
$$ \operatorname{Var}_\theta \Big( \frac{n+1}{n} M_n \Big) = \frac{(n+1)^2}{n^2} \cdot \frac{n \theta^2}{n+2} - \theta^2 = \frac{(n+1)^2 - n(n+2)}{n(n+2)} \, \theta^2 = \frac{\theta^2}{n(n+2)} . $$
La legge uniforme su $(0, \theta)$ ha media $\frac\theta2$ e varianza $\frac{\theta^2}{12}$ (@prop:cl-uniform-facts), quindi $2\bar X_n$ ha media $\theta$ e varianza $\frac{4}{n} \cdot \frac{\theta^2}{12} = \frac{\theta^2}{3n}$.

2. L'evento $\{M = m\}$ significa che $m$ viene estratto e gli altri $n - 1$ numeri vengono da $1, \dots, m - 1$, quindi $P_N(M = m) = \binom{m-1}{n-1} / \binom{N}{n}$ per $n \le m \le N$. Poiché $m \binom{m-1}{n-1} = n \binom{m}{n}$, e la somma di $\binom{m}{n}$ su $m = n, \dots, N$ è $\binom{N+1}{n+1}$ per la regola del bastone da hockey del triangolo di Pascal,
$$ E_N M = \frac{n}{\binom Nn} \sum_{m=n}^N \binom mn = \frac{n \binom{N+1}{n+1}}{\binom Nn} = \frac{n(N+1)}{n+1} . $$
Quindi $(1 + \frac1n) M - 1 = \frac{n+1}{n} M - 1$ ha media $N$. Allo stesso modo $m(m+1)\binom{m-1}{n-1} = n(n+1)\binom{m+1}{n+1}$ dà $E_N M(M+1) = \frac{n(N+1)(N+2)}{n+2}$, e la varianza segue dopo qualche passaggio algebrico (@exr:pest-uniform-multiple). Per la media, ogni numero è uniforme su $1, \dots, N$, con media $\frac{N+1}{2}$ e varianza $\frac{N^2 - 1}{12}$. Le estrazioni non sono indipendenti, ma ogni coppia ha la stessa covarianza $c$. Se si estraessero tutti gli $N$ numeri, la loro somma sarebbe la costante $\frac{N(N+1)}{2}$, quindi $0 = N \frac{N^2 - 1}{12} + N(N - 1)c$ e $c = -\frac{N+1}{12}$. Per $n$ estrazioni, il @thm:variance-of-sum dà allora $\operatorname{Var}(n \bar X) = n \frac{N^2 - 1}{12} + n(n - 1)c = \frac{n(N + 1)(N - n)}{12}$, come nella legge ipergeometrica (@prop:dl-hypergeometric-mean-variance). Quindi $\operatorname{Var}(2\bar X) = \frac{4}{n^2} \cdot \frac{n(N + 1)(N - n)}{12} = \frac{(N - n)(N + 1)}{3n}$.
:::

Tutti e due gli stimatori sono non distorti, ma per $n \ge 2$ quello basato sul massimo ha la varianza minore, perché $n(n + 2) > 3n$. Con $N = 100$ e $n = 5$, le varianze sono $274.1$ e $639.7$: errori standard di circa 17 e 25 macchine. La @fig:pest-serial-numbers mostra le due leggi campionarie esatte. La stima di Sara basata sul massimo, 103.4, è quella migliore.

::: figure fig:pest-serial-numbers {fig=p2-pest-serial-numbers width=1}
Le leggi campionarie esatte di due stimatori non distorti di $N = 100$ da $n = 5$ numeri di serie, come istogrammi con ampiezza di classe 10. Lo stimatore $\frac65 M - 1$ (colore) ha un bordo netto a 119 ed errore standard 16.6. Lo stimatore $2\bar X - 1$ (in grigio) è più largo, con errore standard 25.3.
:::

## Misurare uno stimatore per simulazione

Per la maggior parte degli stimatori la legge campionaria non ha una formula. Allora si simula. Si estraggono molti campioni da $P_\theta$ per un fissato $\theta$, si calcola la stima su ognuno e si confrontano le stime con $g(\theta)$. La legge dei grandi numeri (@thm:strong-law) fa convergere le medie alla distorsione e all'errore quadratico medio.

::: algorithm alg:pest-mse (Distorsione ed errore quadratico medio con il metodo Monte Carlo)
In ingresso: un generatore di campioni da $P_\theta$, uno stimatore $t$, la dimensione del campione $n$, il numero di ripetizioni $R$ e il valore vero $g(\theta)$. In uscita: stime della distorsione e dell'errore quadratico medio, con i rispettivi errori standard.

1. Per $k = 1, \dots, R$, estrai un campione $x^{(k)}$ di dimensione $n$ da $P_\theta$ e poni $e_k = t(x^{(k)})$ e $q_k = (e_k - g(\theta))^2$.
2. Calcola la media $\bar e$ e la varianza campionaria $v_e$ di $e_1, \dots, e_R$, e la media $\bar q$ e la varianza campionaria $v_q$ di $q_1, \dots, q_R$.
3. Restituisci la distorsione $\bar e - g(\theta)$ con errore standard $\sqrt{v_e / R}$, e l'errore quadratico medio $\bar q$ con errore standard $\sqrt{v_q / R}$.
:::

Il pacchetto `examples/P2/estimate` fa questo in Go. Il generatore di campioni e lo stimatore sono funzioni, e `MonteCarlo` restituisce la sintesi.

```go file=examples/P2/estimate/estimate.go region=mse
e := make([]float64, reps)  // the estimates
sq := make([]float64, reps) // the squared errors
for k := range reps {
    e[k] = est(sample(rng, n))
    sq[k] = (e[k] - theta) * (e[k] - theta)
}
m, v := MeanVar(e)
mse, vsq := MeanVar(sq)
r := float64(reps)
return Result{Mean: m, Bias: m - theta, BiasSE: math.Sqrt(v / r), Var: v,
    MSE: mse, MSESE: math.Sqrt(vsq / r)}
```

Gli errori standard derivano dal teorema del limite centrale (@thm:clt) applicato alle $R$ stime indipendenti. Con $R = 200000$ campioni normali di dimensione 5 con $\sigma^2 = 4$, il programma dà l'errore quadratico medio $7.88 \pm 0.04$ per $S_5^2$ e $5.70 \pm 0.02$ per $\hat\sigma_5^2$, dove $\pm$ indica un errore standard. I valori esatti sono 8 e 5.76.

::: check chk:pest-estimators
1. Siano $X_1, X_2$ un campione con media $\mu$. $\frac{X_1 + 3X_2}{4}$ è non distorto per $\mu$? Chi ha varianza minore, lui o $\bar X_2$?
2. Uno stimatore ha distorsione 0.2 ed errore standard 0.3. Trova il suo errore quadratico medio.
3. Sara vede i numeri di serie 23, 9, 41. Calcola tutte e due le stime non distorte di $N$.
:::
