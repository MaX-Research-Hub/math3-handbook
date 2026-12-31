---
title: Esercizi
source: content/P2-statistics/04-maximum-likelihood/exercises.md
source_hash: "b5cc5b8a"
translator: agent
reviewed_by: ""
---

::: exercise exr:mle-three-models {level=1}
Trova l'MLE in ogni caso e verifica con la derivata seconda che si tratti di un massimo.

1. Prove di Bernoulli con 7 successi su 20.
2. Conteggi di Poisson 2, 0, 3, 1, 1, 4, 2, 3.
3. Le durate di quattro batterie, in anni, modellate come esponenziali di tasso $\lambda$: 3.1, 5.4, 2.2, 4.3.
:::

::: exercise exr:mle-uniform-max {level=1}
Siano $X_1, \dots, X_n$ uniformi su $(0, \theta)$ e sia $M = \max_i X_i$.

1. Dimostra che $P(M \le t) = (\frac t\theta)^n$ per $0 \le t \le \theta$ e che $E M = \frac{n}{n+1}\theta$.
2. Trova l'MLE della media $\frac\theta2$ della legge per i dati di Tom 2.1, 4.7, 0.8, 3.9, 3.2 e confrontala con $\bar x$.
3. L'MLE di $\theta$ è non distorto? È consistente?
:::

::: exercise exr:mle-bernoulli-information {level=1}
1. Dimostra che una prova di Bernoulli ha informazione $I(p) = \frac{1}{p(1-p)}$.
2. Per quale $p$ l'informazione è minima e quanto vale in quel punto?
3. Quante prove servono perché l'errore standard asintotico di $\hat p$ sia al più $0.02$ per ogni $p$?
:::

::: exercise exr:mle-normal-hessian {level=2}
Siano $x_1, \dots, x_n$ un campione da $\mathcal N(\mu, v)$, con $v = \sigma^2$.

1. Trova l'MLE di $(\mu, v)$ risolvendo le due equazioni di verosimiglianza.
2. Calcola l'hessiana di $\ell_n(\mu, v)$ nell'MLE e mostra che è definita negativa.
3. Calcola l'hessiana nelle coordinate $(\mu, \sigma)$ nell'MLE e confronta con l'@ex:mle-normal.
:::

::: exercise exr:mle-function {level=2}
Usa le durate delle batterie dell'@exr:mle-three-models con il modello esponenziale.

1. Trova l'MLE della mediana delle durate $\frac{\ln 2}{\lambda}$.
2. Trova l'MLE della probabilità che una batteria duri più di 5 anni.
3. Usa il metodo delta per trovare la varianza asintotica dello stimatore della parte 2.
:::

::: exercise exr:mle-normal-information {level=2}
1. Per $\mathcal N(\mu, \sigma^2)$ con $\sigma$ noto, mostra che $I(\mu) = \frac{1}{\sigma^2}$ e che $\bar X$ è efficiente.
2. Per $\mathcal N(0, v)$ con $v$ incognito, trova $I(v)$, l'MLE $\hat v$ e la sua varianza. $\hat v$ è efficiente?
3. Per $\mathcal N(0, \sigma^2)$, trova l'informazione su $\sigma$ usando la regola per un cambio di parametro.
:::

::: exercise exr:mle-poisson-cr {level=2}
Siano $X_1, \dots, X_n$ di Poisson con media $\lambda$ e sia $T = \sum_i X_i$.

1. Trova il limite di Cramér-Rao per $\lambda$ e per $g(\lambda) = e^{-\lambda}$.
2. Mostra che $\big(1 - \frac1n\big)^T$ è non distorto per $e^{-\lambda}$, usando la funzione generatrice $E s^T = e^{n\lambda(s - 1)}$.
3. Mostra che la sua varianza è $e^{-2\lambda}(e^{\lambda/n} - 1)$ e che questa è superiore al limite.
:::

::: exercise exr:mle-kl-normal {level=2}
1. Mostra che $D\big(\mathcal N(\mu_1, \sigma_1^2) \,\|\, \mathcal N(\mu_2, \sigma_2^2)\big) = \ln\frac{\sigma_2}{\sigma_1} + \frac{\sigma_1^2 + (\mu_1 - \mu_2)^2}{2\sigma_2^2} - \frac12$.
2. Semplifica quando $\sigma_1 = \sigma_2$.
3. Calcola tutte e due le divergenze tra $\mathcal N(0, 1)$ e $\mathcal N(0, 4)$.
:::

::: exercise exr:mle-hardy-weinberg {level=2}
In una popolazione in equilibrio, i genotipi AA, Aa e aa hanno probabilità $\theta^2$, $2\theta(1 - \theta)$ e $(1 - \theta)^2$. Un campione di $n$ persone dà i conteggi $n_1$, $n_2$ e $n_3$.

1. Mostra che l'MLE è $\hat\theta = \frac{2n_1 + n_2}{2n}$, la frazione di A tra i $2n$ geni.
2. Mostra che l'informazione di una persona è $\frac{2}{\theta(1 - \theta)}$.
3. Per i conteggi inventati 298, 489 e 213, calcola $\hat\theta$ e il suo errore standard.
:::

::: exercise exr:mle-gamma-compute {level=2 compute=true}
Usa il pacchetto `examples/P2/mle`.

1. Estrai 100 valori con `GammaSample` dalla legge gamma con forma 2.5 e tasso 1, con un seme fisso. Adattali con `GammaFit` ed esegui `Newton` su `GammaProfile` con e senza una funzione di informazione. Confronta i percorsi.
2. Ripeti 2000 volte. Confronta la varianza di $\hat a$ con la formula $\frac{a}{n(a\psi'(a) - 1)}$.
3. Calcola lo stimatore dei momenti $\frac{m^2}{v}$ sugli stessi campioni e confronta la sua varianza con la formula $\frac{2a(a+1)}{n}$ ottenuta dal metodo delta. Quale stimatore è migliore e di quanto?
:::

::: exercise exr:mle-biased-bound {level=3}
1. Sia $T$ di media $g(\theta) + b(\theta)$. Dimostra che $\operatorname{Var}_\theta T \ge \frac{(g'(\theta) + b'(\theta))^2}{n I(\theta)}$ nelle ipotesi del @thm:mle-cramer-rao.
2. Per i conteggi di Poisson e $T = \frac{n}{n+1}\bar X$, confronta la varianza di $T$ con questo limite e con $\frac{\lambda}{n}$.
3. Mostra che l'errore quadratico medio di $T$ è inferiore a $\frac\lambda n$ quando $\lambda < 2 + \frac1n$. Perché questo non contraddice il limite di Cramér-Rao?
:::

::: exercise exr:mle-gibbs-discrete {level=3}
1. Dimostra il @thm:mle-gibbs per funzioni di massa usando la disuguaglianza $\ln u \le u - 1$, con uguaglianza solo per $u = 1$, invece della disuguaglianza di Jensen.
2. Per le leggi di Bernoulli, mostra che $D(\operatorname{Ber}(p) \,\|\, \operatorname{Ber}(q)) \ge 2(p - q)^2$.
:::

::: exercise exr:mle-exponential-asymptotic {level=3}
Siano $X_1, \dots, X_n$ esponenziali di parametro $\lambda$ e sia $\hat\lambda_n = \frac{1}{\bar X_n}$.

1. Trova la legge asintotica di $\sqrt n(\hat\lambda_n - \lambda)$ dal teorema del limite centrale e dal metodo delta, e poi direttamente dal @thm:mle-asymptotic-normal.
2. Usando il fatto che $G = \sum_i X_i$ ha legge $\operatorname{Gamma}(n, \lambda)$, mostra che $E \hat\lambda_n = \frac{n\lambda}{n-1}$ e $\operatorname{Var} \hat\lambda_n = \frac{n^2 \lambda^2}{(n-1)^2(n-2)}$ per $n \ge 3$.
3. Mostra che $\frac{n-1}{G}$ è non distorto con varianza $\frac{\lambda^2}{n-2}$. È efficiente? È asintoticamente efficiente?
:::

::: exercise exr:mle-cauchy-two {level=3}
Due osservazioni $-a$ e $a$, con $a > 0$, provengono dalla legge di Cauchy con centro $\theta$ e scala 1.

1. Mostra che il punteggio è 0 esattamente per $\theta = 0$ e, quando $a > 1$, anche per $\theta = \pm\sqrt{a^2 - 1}$.
2. Mostra che per $a > 1$ l'MLE non è unico e che $\theta = 0$ è un minimo locale.
3. Che cosa succede per $a \le 1$?
:::

::: exercise exr:mle-laplace-median {level=3}
La legge di Laplace con centro $\theta$ ha densità $\frac12 e^{-|x - \theta|}$.

1. Mostra che ogni MLE di $\theta$ è una mediana campionaria e che l'MLE è unico quando $n$ è dispari.
2. Il logaritmo della densità non è derivabile in $x = \theta$. Mostra che il punteggio $\operatorname{sign}(x - \theta)$ ha comunque media 0 e che $I(\theta) = 1$.
3. La mediana campionaria di una legge con densità $f$ e mediana $\theta$ ha varianza asintotica $\frac{1}{4f(\theta)^2}$. Mostra che l'MLE è asintoticamente efficiente in questo caso, benché il @thm:mle-asymptotic-normal non sia applicabile.
:::

::: exercise exr:mle-fisher-likelihood {level=4 source=fisher1922}
Fisher introdusse il metodo della massima verosimiglianza nel 1922 [@fisher1922]. Nel decennio precedente la sua giustificazione del metodo cambiò e Fisher abbandonò la probabilità inversa, che tratta $\theta$ come aleatorio con una legge a priori [@aldrich1997]. Questo esercizio mostra che una verosimiglianza si comporta diversamente da una densità di $\theta$. Considera 7 successi su 20 prove.

1. Mostra che $\int_0^1 \binom{20}{7} p^7 (1-p)^{13} \, dp = \frac{1}{21}$.
2. Con la legge uniforme a priori su $p$, la densità a posteriori di $p$ è $21 \binom{20}{7} p^7 (1-p)^{13}$. Mostra che la sua moda è $\hat p = 0.35$.
3. Sia $\phi = \ln\frac{p}{1-p}$. Trova l'MLE di $\phi$. Poi trova la densità di $\phi$ sotto la legge a posteriori della parte 2 e mostra che la sua moda non coincide con l'MLE di $\phi$.
:::

::: exercise exr:mle-rao-cramer {level=4 source=rao1945}
C. R. Rao dimostrò il limite del @thm:mle-cramer-rao nel 1945 con la disuguaglianza di Cauchy-Schwarz e Harald Cramér lo trovò indipendentemente nel suo libro del 1946 [@rao1945; @cramer1946; @kannan2021]. Questo esercizio dimostra la versione per un parametro $\theta \in \mathbb R^k$.

1. Sia $T$ non distorto per $g(\theta)$, con gradiente $u = \nabla g(\theta)$, e sia $I_n$ invertibile. Mostra che $\operatorname{Cov}(T, c \cdot S_n) = c \cdot u$ per ogni $c \in \mathbb R^k$, dove $S_n$ è il vettore punteggio.
2. Deduci che $(c \cdot u)^2 \le \operatorname{Var} T \; c^\top I_n c$ e che $\operatorname{Var} T \ge u^\top I_n^{-1} u$.
3. Per un campione normale con tutti e due i parametri incogniti, trova il limite per $\mu$ e per $\sigma^2$. Quale tra $\bar X$ e $S^2$ raggiunge il proprio limite?
:::

## Approfondimento

- L'MLE di una varianza è distorto, e $S^2$, che è non distorto, non è l'MLE. Quale riporteresti? La risposta cambia se ti serve solo un errore standard?
- Un programma adatta un modello per massima verosimiglianza e stampa una stima con un errore standard. Fai un elenco delle domande da fare prima di fidarti del risultato.
- Il @pit:mle-consistency-model dice che anche un modello sbagliato ha un adattamento migliore degli altri. Discuti quando il miglior adattamento all'interno di un modello sbagliato è utile e quando inganna.
