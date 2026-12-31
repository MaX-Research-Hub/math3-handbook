---
title: Soluzioni
source: content/P2-statistics/03-point-estimation/solutions.md
source_hash: "6d38c3ec"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pest-models
1. I dati sono il numero $X$ di teste, con $\mathcal{X} = \{0, 1, \dots, 20\}$. Il modello è $\{\operatorname{Bin}(20, p) : p \in [0, 1]\}$, quindi $\theta = p$ e $\Theta = [0, 1]$.
2. No: $\theta$ e $-\theta$ danno la stessa legge $\mathcal{N}(\theta^2, 1)$. Su $[0, \infty)$ l'applicazione $\theta \mapsto \theta^2$ è iniettiva, quindi il modello è identificabile.
3. $\frac{nM}{k} = \frac{600}{7} \approx 85.7$ non è un numero intero, quindi la probabilità è massima in $N = 85$, la parte intera.
:::

::: answer chk:pest-estimators
1. $E \frac{X_1 + 3X_2}{4} = \frac{\mu + 3\mu}{4} = \mu$, quindi è non distorto. La sua varianza è $\frac{1 + 9}{16}\sigma^2 = 0.625\,\sigma^2$, maggiore della varianza $0.5\,\sigma^2$ di $\bar X_2$.
2. $0.2^2 + 0.3^2 = 0.13$, per il @thm:pest-bias-variance.
3. Con $M = 41$ e $n = 3$ ottieni $\frac43 \cdot 41 - 1 \approx 53.7$. La media è $\frac{73}{3}$, quindi $2\bar X - 1 \approx 47.7$.
:::

::: answer chk:pest-consistency
1. No, a meno che $X_1$ non sia costante. La probabilità $P(|X_1 - \mu| > \varepsilon)$ non dipende da $n$, quindi non tende a 0.
2. $\bar X_n \to p$ in probabilità per la legge debole, e $h(u) = u(1 - u)$ è continua, quindi il @lem:pest-continuous-map dà $\bar X_n(1 - \bar X_n) \to p(1 - p)$.
3. La distorsione è $-\frac{3\mu}{n+3} + \frac5n \to 0$ e la varianza è $\frac{n^2}{(n+3)^2} \cdot \frac{\sigma^2}{n} \to 0$. Applica la @prop:pest-mse-consistent.
:::

::: answer chk:pest-moments
1. $\frac{1}{\hat p} = \bar X_n$, quindi $\hat p = \frac{1}{\bar X_n}$.
2. $\frac{\hat\alpha}{\hat\alpha + 1} = \bar X_n$ dà $\hat\alpha = \frac{\bar X_n}{1 - \bar X_n}$.
3. $\hat\alpha = \frac{9}{4.5} = 2$ e $\hat\beta = \frac{3}{4.5} \approx 0.67$ per millimetro.
:::

::: answer chk:pest-sufficiency
1. $P_p(X = (1, 0) \mid X_1 = 1) = P_p(X_2 = 0) = 1 - p$, che dipende da $p$. Quindi $X_1$ non è sufficiente.
2. $\prod_i (1 - p)^{x_i - 1} p = p^n (1 - p)^{\sum_i x_i - n}$, quindi $\sum_i X_i$ è sufficiente.
3. La densità congiunta è $(2\pi\sigma^2)^{-n/2} \exp\big( -\frac{1}{2\sigma^2} \sum_i (x_i - \mu)^2 \big)$, quindi $\sum_i (X_i - \mu)^2$ è sufficiente.
:::

::: answer chk:pest-exponential-families
1. $(1 - p)^{k-1} p = \exp\big( k \ln(1 - p) + \ln\frac{p}{1-p} \big)$. Quindi $T(k) = k$, $h = 1$ su $\{1, 2, \dots\}$, $\eta = \ln(1 - p) < 0$ e $A(\eta) = \ln\frac{1-p}{p} = \eta - \ln(1 - e^\eta)$.
2. $A'(\eta) = \frac{e^\eta}{1 + e^\eta} = p$ e $A''(\eta) = \frac{e^\eta}{(1 + e^\eta)^2} = p(1 - p)$.
3. Sì. La densità è $\frac{1}{\sqrt{2\pi}} \exp\big( \frac x\theta - \frac{x^2}{2\theta^2} - \frac12 - \ln\theta \big)$, con $T(x) = (x, x^2)$ e $\eta = (\frac1\theta, -\frac{1}{2\theta^2})$. Il parametro naturale percorre una curva, non un insieme aperto di $\mathbb{R}^2$.
:::

::: answer chk:pest-rao-blackwell
1. Per simmetria $E(X_i \mid T)$ è lo stesso per ogni $i$, e la loro somma è $E(T \mid T) = T$. Quindi $E(X_1 \mid T) = \frac Tn = \bar X_n$.
2. $E_p T(T - 1) = \operatorname{Var} T + (E T)^2 - E T = np(1 - p) + n^2 p^2 - np = n(n - 1)p^2$. La statistica $T$ è completa e sufficiente, per il risultato sulle famiglie esponenziali, quindi si applica il @thm:pest-lehmann-scheffe.
3. $0.9^4 \approx 0.656$ e $e^{-0.4} \approx 0.670$.
:::

::: answer chk:pest-comparison
1. $0.81 + 0.01\,\theta^2 < 1$ esattamente quando $|\theta| < \sqrt{19} \approx 4.36$.
2. Circa $101 \cdot \frac2\pi \approx 64$ osservazioni.
3. $f(0) = \frac14$, quindi l'efficienza è $4 \cdot \frac{1}{16} \cdot \frac{\pi^2}{3} = \frac{\pi^2}{12} \approx 0.82$.
:::

## Esercizi

::: solution exr:pest-three-biases
1. $T_1$ e $T_2$ sono non distorti, con varianze $\sigma^2$ e $\frac{\sigma^2}{2}$. $T_3 = \frac{n}{n+1}\bar X_n$ ha media $\frac{n}{n+1}\mu$, quindi la distorsione è $-\frac{\mu}{n+1}$, e la varianza è $\frac{n\sigma^2}{(n+1)^2}$.
2. Gli errori quadratici medi sono $\sigma^2$, $\frac{\sigma^2}{2}$, $\frac{n\sigma^2 + \mu^2}{(n+1)^2}$ e $\frac{\sigma^2}{n}$ per $\bar X_n$.
3. Con $n = 9$ e $\sigma = 1$, $T_3$ ha errore $\frac{9 + \mu^2}{100}$ e $\bar X_9$ ha $\frac19$. Il primo è minore quando $\mu^2 < \frac{100}{9} - 9 = \frac{19}{9}$, cioè $|\mu| < 1.45$.
:::

::: solution exr:pest-mse-mean
1. $\bar X_n$ è non distorto, quindi il suo errore è la sua varianza $\frac{p(1 - p)}{n}$.
2. $p(1 - p)$ è massima in $p = \frac12$, quindi l'errore massimo è $\frac{1}{4n}$.
3. $\frac{1}{4n} \le 0.001$ quando $n \ge 250$.
:::

::: solution exr:pest-poisson-moments
1. La somma è 16, quindi $\hat\lambda = \bar X = 2$.
2. La somma dei quadrati è 44, quindi $\hat m_2 = 5.5$ e $\hat\sigma_n^2 = 5.5 - 4 = 1.5$. Uguagliare la varianza dà $\hat\lambda = 1.5$, non 2. Il metodo dei momenti dipende dalla scelta dei momenti.
3. $e^{-2} \approx 0.135$.
:::

::: solution exr:pest-s2-normal-mse
1. Qui $\sigma^4 = 81$, $E W = 81$ e $\operatorname{Var} W = 2 \cdot 9 \cdot 81 = 1458$. Per $\frac W9$: distorsione 0, varianza 18, errore 18. Per $\frac{W}{10}$: distorsione $-0.9$, varianza 14.58, errore 15.39. Per $\frac{W}{11}$: distorsione $\frac{81}{11} - 9 \approx -1.64$, varianza $\frac{1458}{121} \approx 12.05$, errore $\frac{162}{11} \approx 14.73$.
2. $1 - \frac{14.73}{18} \approx 18$ per cento.
3. Per la @prop:pest-s2-mse gli errori sono $\frac{2\sigma^4}{n+1}$ e $\frac{2\sigma^4}{n-1}$, con rapporto $\frac{n-1}{n+1}$.
:::

::: solution exr:pest-uniform-multiple
1. $E(cM_n - \theta)^2 = c^2 \frac{n}{n+2}\theta^2 - 2c \frac{n}{n+1}\theta^2 + \theta^2$. Questo polinomio di secondo grado in $c$ è minimo in $c = \frac{n+2}{n+1}$, con valore $\theta^2 \big( 1 - \frac{n(n+2)}{(n+1)^2} \big) = \frac{\theta^2}{(n+1)^2}$. Poiché $(n + 1)^2 > n(n + 2)$, questo è leggermente inferiore a $\frac{\theta^2}{n(n+2)}$.
2. $\operatorname{Var} M = E M(M+1) - E M - (E M)^2 = \frac{n(N+1)(N+2)}{n+2} - \frac{n(N+1)}{n+1} - \frac{n^2(N+1)^2}{(n+1)^2}$. Raccogli $\frac{n(N+1)}{(n+1)^2(n+2)}$. Ciò che resta è $(N + 2)(n + 1)^2 - (n + 1)(n + 2) - n(n + 2)(N + 1) = N - n$. Quindi $\operatorname{Var}\big( (1 + \frac1n)M - 1 \big) = \frac{(n+1)^2}{n^2} \operatorname{Var} M = \frac{(N+1)(N-n)}{n(n+2)}$.
:::

::: solution exr:pest-factorization-four
1. $\prod_i \varphi(x_i - \mu) = (2\pi)^{-n/2} e^{-\sum_i x_i^2/2} \cdot e^{\mu \sum_i x_i - n\mu^2/2}$, quindi $\sum_i X_i$ è sufficiente.
2. $(2\pi\sigma^2)^{-n/2} e^{-\sum_i x_i^2/(2\sigma^2)}$, quindi $\sum_i X_i^2$ è sufficiente.
3. $\prod_i \frac{\beta^\alpha}{\Gamma(\alpha)} x_i^{\alpha-1} e^{-\beta x_i} = \frac{\prod_i x_i^{\alpha - 1}}{\Gamma(\alpha)^n} \cdot \beta^{n\alpha} e^{-\beta \sum_i x_i}$, quindi $\sum_i X_i$ è sufficiente.
4. La densità congiunta è $1\{\theta < \min_i x_i\} \, 1\{\max_i x_i < \theta + 1\}$, funzione di $\theta$ e della coppia $(\min_i X_i, \max_i X_i)$, che è sufficiente.
:::

::: solution exr:pest-beta-family
1. $f(x) = \frac{1}{x(1 - x)} \exp\big( \alpha \ln x + \beta \ln(1 - x) - \ln B(\alpha, \beta) \big)$ su $(0, 1)$. Quindi $h(x) = \frac{1}{x(1-x)}$, $T(x) = (\ln x, \ln(1 - x))$, $\eta = (\alpha, \beta)$ e $B(\theta) = \ln B(\alpha, \beta)$.
2. $\big( \sum_i \ln X_i, \sum_i \ln(1 - X_i) \big)$, per la @prop:pest-expfam-sufficient.
3. Con $\beta = 1$, $f(x) = \alpha x^{\alpha - 1} = \frac1x \exp(\alpha \ln x + \ln\alpha)$, quindi $A(\eta) = -\ln\eta$. Allora $E \ln X = A'(\alpha) = -\frac1\alpha$.
:::

::: solution exr:pest-s2-consistent
1. $S_n^2$ è non distorta, e la sua varianza tende a 0, quindi il suo errore tende a 0 e si applica la @prop:pest-mse-consistent.
2. Con $\mu_4 = 3\sigma^4$, la parentesi è $\big( 3 - \frac{n-3}{n-1} \big)\sigma^4 = \frac{2n}{n-1}\sigma^4$, e la varianza è $\frac{2\sigma^4}{n-1}$, come nella @prop:pest-s2-mse.
:::

::: solution exr:pest-compute
Lo stimatore $2\bar X_n$ è la funzione `func(x []float64) float64 { return 2 * estimate.Mean(x) }`, e i multipli di $M_n$ usano `estimate.Max` nello stesso modo. Ogni stimatore viene passato a `MonteCarlo` con `Uniform(1)`, $n = 10$ e $\theta = 1$.

1. I valori esatti per $n = 10$: $2\bar X_n$ ha distorsione 0 ed errore $\frac{1}{30} \approx 0.0333$. $M_n$ ha distorsione $-\frac{1}{11} \approx -0.091$, varianza $\frac{10}{121 \cdot 12} \approx 0.0069$ ed errore $\frac{2}{132} \approx 0.0152$. $\frac{11}{10}M_n$ ha distorsione 0 ed errore $\frac{1}{120} \approx 0.00833$. $\frac{12}{11}M_n$ ha distorsione $-\frac{1}{121}$ ed errore $\frac{1}{121} \approx 0.00826$. Una differenza superiore a 4 errori standard indica un errore nel codice.
2. Per $n = 100$ l'errore di $2\bar X_n$ è $\frac{1}{300}$, circa 10 volte più piccolo. Gli errori dei multipli di $M_n$ sono circa $\frac{1}{n^2}$, circa 100 volte più piccoli.
3. Il rapporto tra le varianze di $\bar X_{11}$ e della mediana dovrebbe essere vicino al valore esatto $0.66$, leggermente superiore al limite $0.64$.
:::

::: hint exr:pest-rb-convex
Per la parte 1, applica la disuguaglianza di Jensen condizionata a $Y = \delta - g(\theta)$ e prendi la media con la regola della torre. Per la parte 2, usa $L(u) = u^2$. Per la parte 3, prendi $n = 2$, $\delta = X_1$, $\delta^* = \frac{X_1 + X_2}{2}$, $c = 0.4$ e $p = 0.95$: calcola $P(|\delta - p| > c)$ e $P(|\delta^* - p| > c)$.
:::

::: hint exr:pest-order-sufficient
La funzione di massa congiunta $\prod_i f(x_i; \theta)$ non cambia quando si permutano gli $x_i$, quindi è una funzione dei valori ordinati. Dati valori ordinati distinti, ognuna delle $n!$ disposizioni ha probabilità condizionata $\frac{1}{n!}$. Con ripetizioni, conta le disposizioni distinte con il coefficiente multinomiale.
:::

::: hint exr:pest-mvu-poisson-one
Dato $T = t$, $X_1$ ha legge $\operatorname{Bin}(t, \frac1n)$, come nell'@ex:pest-poisson-rao-blackwell. $T$ è completa (@ex:pest-complete-cases). Per la parte 3, deriva $E s^T = e^{n\lambda(s - 1)}$ rispetto a $s$ per ottenere $E\, T s^{T-1}$, e poni $s = 1 - \frac1n$.
:::

::: hint exr:pest-gamma-consistency
Usa il @thm:pest-moments-consistent con l'immagine $U$ dell'applicazione dei momenti trovata nella @sec:pest-moments; la legge gamma ha momenti di ogni ordine. Per la parte 2, $\sum_i X_i$ ha legge gamma con forma $n$ e tasso $\lambda$, e $\int_0^\infty \frac1s \frac{\lambda^n s^{n-1}}{(n-1)!} e^{-\lambda s} \, ds = \frac{\lambda}{n-1}$. Per la parte 3, la somma è completa e sufficiente in una famiglia esponenziale.
:::

::: hint exr:pest-pearson-crabs
La varianza di $Y$ è $\lambda(1 - \lambda)d^2$, e il terzo momento centrale di $Y$ è quello di una variabile di Bernoulli moltiplicato per $d^3$. Con $u = 2\lambda - 1$, le due equazioni danno $\frac{u^2}{1 - u^2} = \frac{k_3^2}{4(v - 1)^3}$, e il segno di $u$ è il segno di $k_3$. Quindi la condizione $\mu < \nu$ lascia una sola soluzione. Per la parte 4, il sesto momento campionario è esso stesso una stima, con il proprio errore.
:::

::: hint exr:pest-tanks
Per la parte 1, $M = 140$ dà $\frac54 \cdot 140 - 1 = 174$, e la media $88.75$ dà $176.5$. Sostituisci le stime nelle varianze della @prop:pest-uniform-max. Per la parte 2, la funzione di massa congiunta è $1/\binom Nn$ sugli insiemi con massimo al più $N$. Per la parte 3, $E_n \phi(M) = \phi(n)$ perché $M = n$ quando $N = n$; procedi per induzione, usando $P_N(M = N) > 0$.
:::
