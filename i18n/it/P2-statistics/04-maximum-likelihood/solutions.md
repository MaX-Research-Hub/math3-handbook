---
title: Soluzioni
source: content/P2-statistics/04-maximum-likelihood/solutions.md
source_hash: "fead2c44"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mle-likelihood
1. $L_4(\lambda) = \prod_i e^{-\lambda} \frac{\lambda^{x_i}}{x_i!} \propto \lambda^6 e^{-4\lambda}$, poiché i conteggi danno un totale di 6.
2. $L_2(3) = 0$, perché il valore 5 è impossibile quando $\theta = 3$. $L_2(6) = \frac{1}{6^2} = \frac{1}{36}$.
3. $\frac{L(0.2)}{L(0.5)} = 0.4^7 \cdot 1.6^{13} \approx 0.74$, quindi $p = 0.5$ è più verosimile, di un fattore circa 1.36.
:::

::: answer chk:mle-estimators
1. $\hat\lambda = \bar x = 1.5$, e per la @prop:mle-invariance l'MLE di $e^{-\lambda}$ è $e^{-1.5} \approx 0.22$.
2. $\ell_n(v) = -\frac n2 \ln v - \frac{1}{2v} \sum x_i^2$ raggiunge il massimo in $\hat v = \frac1n \sum_i x_i^2$.
3. $L_5(\theta) = \theta^{-5}$ quando $\theta < \min_i x_i = 0.8$ e $2\theta > \max_i x_i = 4.7$, e 0 altrimenti. Nessun $\theta$ soddisfa tutte e due le condizioni, quindi $L_5 = 0$ ovunque: i dati contraddicono il modello e non esiste un MLE.
:::

::: answer chk:mle-information
1. $\ln f = \ln\lambda - \lambda x$, quindi $S(\lambda; x) = \frac1\lambda - x$, e $I(\lambda) = \operatorname{Var} X = \frac{1}{\lambda^2}$.
2. $E\big(\frac X\lambda - 1\big)^2 = \frac{\operatorname{Var} X}{\lambda^2} = \frac{1}{\lambda}$, come nell'esempio.
3. $I_{40}(0.1) = \frac{40}{0.1 \cdot 0.9} \approx 444$, per la @prop:mle-information-additive.
:::

::: answer chk:mle-cramer-rao
1. Il limite è $\frac{p(1-p)}{n}$, e $\bar X$ lo raggiunge.
2. $\frac{\sigma^2}{n} = \frac{4}{25} = 0.16$.
3. No. $\operatorname{Var} X_1 = \lambda$, cinque volte il limite $\frac\lambda5$.
:::

::: answer chk:mle-consistency
1. $D = \frac12 \ln 2 + \frac12 \ln\frac23 \approx 0.144$. Nell'altro ordine, $\frac14 \ln\frac12 + \frac34 \ln\frac32 \approx 0.131$.
2. Se $f_{\theta_j} = f_{\theta_0}$, allora $\ell_n(\theta_j) = \ell_n(\theta_0)$ per ogni campione, e la verosimiglianza non può distinguere i due valori.
3. Sì: $\ell_n(\mu) = -\frac12 \sum_i (x_i - \mu)^2 + c$ ha $\ell_n'' = -n < 0$.
:::

::: answer chk:mle-asymptotic
1. $\frac{1}{I(p)} = p(1-p)$. Per $g(p) = \ln\frac{p}{1-p}$, $g'(p) = \frac{1}{p(1-p)}$, quindi la varianza asintotica è $\frac{g'(p)^2}{I(p)} = \frac{1}{p(1-p)}$.
2. Con $g(\lambda) = e^{-\lambda}$ e $I = \frac1\lambda$, il limite è $\mathcal N(0, \lambda e^{-2\lambda})$.
3. Il supporto $(0, \theta)$ dipende da $\theta$, quindi le condizioni di regolarità non sono soddisfatte. L'MLE converge al tasso $\frac1n$, non $\frac{1}{\sqrt n}$.
:::

::: answer chk:mle-computing
1. $S_n = \frac T\lambda - n$ e $\ell_n'' = -\frac{T}{\lambda^2}$, quindi il metodo di Newton dà $\lambda_1 = 2\lambda_0 - \frac{n\lambda_0^2}{T}$, che è $\bar x$ solo se $\lambda_0 = \bar x$. Lo scoring con $I_n = \frac n\lambda$ dà $\lambda_1 = \frac Tn = \bar x$ da qualsiasi punto di partenza.
2. Tra i massimi $\ell$ è convessa, con $\ell'' > 0$, e il passo di Newton $-\frac{S}{\ell''}$ punta allora verso il basso, verso un minimo. Il passo dello scoring $\frac{S}{I_n}$ ha il segno di $S$, quindi punta verso l'alto.
3. Ogni $r_i$ è vicino a 1, quindi $w_{k+1}$ è vicino a 1 qualunque sia $w_k$.
:::

::: answer chk:mle-standard-errors
1. $I_4(\hat\lambda) = \frac{4}{1.5}$ e $J_4(\hat\lambda) = \frac{T}{\hat\lambda^2} = \frac{6}{2.25} = \frac{4}{1.5}$, quindi tutti e due danno $\operatorname{se} = \sqrt{0.375} \approx 0.61$.
2. $I^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$, quindi la varianza asintotica è 1. Con $\theta_2$ noto è $\frac{1}{2}$.
3. Per $\sigma$ grande il termine $-10\ln\sigma$ decresce lentamente; per $\sigma$ piccolo il termine $-\frac{W}{2\sigma^2}$ decresce rapidamente. La curva è più ripida a sinistra.
:::

## Esercizi

::: solution exr:mle-three-models
1. $\hat p = \frac{7}{20} = 0.35$, con $\ell'' < 0$ come nell'@ex:mle-bernoulli.
2. $\ell_8(\lambda) = 16 \ln\lambda - 8\lambda + c$, quindi $\hat\lambda = 2$, e $\ell_8'' = -\frac{16}{\lambda^2} < 0$.
3. La somma è 15, quindi $\ell_4(\lambda) = 4\ln\lambda - 15\lambda$ e $\hat\lambda = \frac{4}{15} \approx 0.267$ all'anno, con $\ell_4'' = -\frac{4}{\lambda^2} < 0$.
:::

::: solution exr:mle-uniform-max
1. $M \le t$ esattamente quando ogni $X_i \le t$, quindi $P(M \le t) = (\frac t\theta)^n$. La densità è $\frac{n t^{n-1}}{\theta^n}$, e $E M = \int_0^\theta \frac{n t^n}{\theta^n} \, dt = \frac{n}{n+1}\theta$.
2. Per l'invarianza, l'MLE di $\frac\theta2$ è $\frac{4.7}{2} = 2.35$. La media campionaria è $2.94$, che è la stima dei momenti di $\frac\theta2$.
3. È distorto, poiché $E M < \theta$. È consistente: $P(M \le \theta - \varepsilon) = (1 - \frac\varepsilon\theta)^n \to 0$.
:::

::: solution exr:mle-bernoulli-information
1. Vedi l'@ex:mle-information-examples.
2. $p(1-p)$ è massimo in $p = \frac12$, quindi l'informazione è minima lì, con valore 4.
3. L'errore standard è $\sqrt{\frac{p(1-p)}{n}} \le \frac{1}{2\sqrt n}$, che è al più $0.02$ quando $n \ge 625$.
:::

::: solution exr:mle-normal-hessian
1. $\ell_n = -\frac n2 \ln v - \frac{1}{2v}\sum_i (x_i - \mu)^2 + c$. Le equazioni $\frac1v \sum_i (x_i - \mu) = 0$ e $-\frac{n}{2v} + \frac{1}{2v^2} \sum_i (x_i - \mu)^2 = 0$ danno $\hat\mu = \bar x$ e $\hat v = \frac Wn$.
2. Le derivate seconde sono $-\frac nv$, $-\frac{1}{v^2}\sum_i(x_i - \mu)$ e $\frac{n}{2v^2} - \frac{1}{v^3}\sum_i (x_i - \mu)^2$. Nell'MLE valgono $-\frac{n}{\hat v}$, $0$ e $-\frac{n}{2\hat v^2}$. Una matrice diagonale a elementi negativi è definita negativa.
3. In $(\mu, \sigma)$ l'hessiana nell'MLE è diagonale con elementi $-\frac{n}{\hat\sigma^2}$ e $-\frac{2n}{\hat\sigma^2}$. Tutti e due sono negativi, come nell'@ex:mle-normal.
:::

::: solution exr:mle-function
1. $\hat\lambda = \frac{4}{15}$, quindi l'MLE della mediana è $3.75 \ln 2 \approx 2.60$ anni.
2. $P(X > 5) = e^{-5\lambda}$, con l'MLE $e^{-5 \cdot 4/15} = e^{-4/3} \approx 0.264$.
3. Con $g(\lambda) = e^{-5\lambda}$, $g'(\lambda) = -5e^{-5\lambda}$ e $I(\lambda) = \frac{1}{\lambda^2}$, la varianza asintotica di $\sqrt n(g(\hat\lambda) - g(\lambda))$ è $25\lambda^2 e^{-10\lambda}$. L'errore standard stimato per $n = 4$ è circa $0.18$.
:::

::: solution exr:mle-normal-information
1. La derivata seconda di $\ln f$ rispetto a $\mu$ è $-\frac{1}{\sigma^2}$, quindi $I = \frac{1}{\sigma^2}$, e $\operatorname{Var}\bar X = \frac{\sigma^2}{n}$ è il limite.
2. $\ln f = -\frac12 \ln v - \frac{x^2}{2v} + c$ ha derivata seconda $\frac{1}{2v^2} - \frac{x^2}{v^3}$, con valore atteso $-\frac{1}{2v^2}$. Quindi $I(v) = \frac{1}{2v^2}$. L'MLE è $\hat v = \frac1n \sum_i X_i^2$, non distorto con varianza $\frac{2v^2}{n}$, che è il limite. È efficiente.
3. Con $v = \sigma^2$, $\frac{dv}{d\sigma} = 2\sigma$, quindi $I(\sigma) = \frac{4\sigma^2}{2\sigma^4} = \frac{2}{\sigma^2}$.
:::

::: solution exr:mle-poisson-cr
1. $\frac\lambda n$ per $\lambda$, e $\frac{\lambda e^{-2\lambda}}{n}$ per $e^{-\lambda}$.
2. $E(1 - \frac1n)^T = e^{n\lambda(-1/n)} = e^{-\lambda}$.
3. $E(1 - \frac1n)^{2T} = e^{n\lambda((1 - 1/n)^2 - 1)} = e^{-2\lambda + \lambda/n}$, quindi la varianza è $e^{-2\lambda}(e^{\lambda/n} - 1)$. Poiché $e^u - 1 > u$ per $u > 0$, è maggiore di $e^{-2\lambda}\frac\lambda n$.
:::

::: solution exr:mle-kl-normal
1. $\ln\frac{f_1}{f_2} = \ln\frac{\sigma_2}{\sigma_1} - \frac{(x - \mu_1)^2}{2\sigma_1^2} + \frac{(x - \mu_2)^2}{2\sigma_2^2}$. Sotto $f_1$, $E(X - \mu_1)^2 = \sigma_1^2$ e $E(X - \mu_2)^2 = \sigma_1^2 + (\mu_1 - \mu_2)^2$. Prendi il valore atteso.
2. $\frac{(\mu_1 - \mu_2)^2}{2\sigma^2}$.
3. $D(\mathcal N(0, 1) \,\|\, \mathcal N(0, 4)) = \ln 2 + \frac18 - \frac12 \approx 0.318$, e nell'altro ordine $-\ln 2 + 2 - \frac12 \approx 0.807$.
:::

::: solution exr:mle-hardy-weinberg
1. $\ell = (2n_1 + n_2)\ln\theta + (n_2 + 2n_3)\ln(1 - \theta) + c$, la log-verosimiglianza di $2n_1 + n_2$ successi su $2n$ prove. Quindi $\hat\theta = \frac{2n_1 + n_2}{2n}$.
2. Una persona dà il punteggio $\frac{Y}{\theta} - \frac{2 - Y}{1 - \theta}$, dove $Y$, il numero di geni A, ha legge $\operatorname{Bin}(2, \theta)$. La sua varianza è $\frac{2}{\theta(1 - \theta)}$.
3. $\hat\theta = \frac{596 + 489}{2000} = 0.5425$ e $\operatorname{se} = \sqrt{\frac{0.5425 \cdot 0.4575}{2000}} \approx 0.011$.
:::

::: solution exr:mle-gamma-compute
1. Il metodo di Newton su `GammaProfile` e lo scoring di Fisher con l'informazione $\psi'(a) - \frac1a$ compiono gli stessi passi, poiché la curvatura del profilo non dipende dai dati se non attraverso $a$. Partendo dalla stima dei momenti, in una decina di passi si raggiunge la tolleranza $10^{-10}$.
2. Con $\psi'(2.5) \approx 0.490$, la formula dà la varianza $0.111$ per $n = 100$, una deviazione standard di $0.33$. La varianza simulata dovrebbe essere vicina a questo valore e leggermente maggiore, perché $\hat a$ ha una distorsione dell'ordine di $\frac1n$.
3. La formula dà $\frac{2 \cdot 2.5 \cdot 3.5}{100} = 0.175$ per lo stimatore dei momenti. Il rapporto $\frac{0.111}{0.175} \approx 0.63$ è l'efficienza asintotica dello stimatore dei momenti: servono circa $1.6$ volte più osservazioni dell'MLE per la stessa precisione.
:::

::: solution exr:mle-biased-bound
1. Nella dimostrazione del @thm:mle-cramer-rao, sostituisci $g'(\theta)$ con $\frac{d}{d\theta} E_\theta T = g'(\theta) + b'(\theta)$, e $T - g(\theta)$ con $T - E_\theta T$.
2. $T$ ha distorsione $-\frac{\lambda}{n+1}$, quindi $g' + b' = \frac{n}{n+1}$, e il limite è $\frac{n\lambda}{(n+1)^2}$. La varianza di $T$ è $\frac{n^2}{(n+1)^2} \cdot \frac\lambda n$, la stessa cosa. Tutti e due sono minori di $\frac\lambda n$.
3. L'errore quadratico medio è $\frac{n\lambda + \lambda^2}{(n+1)^2}$, che è minore di $\frac\lambda n$ quando $n^2 + n\lambda < (n+1)^2$, cioè $\lambda < 2 + \frac1n$. Il limite $\frac\lambda n$ vale solo per stimatori non distorti.
:::

::: hint exr:mle-gibbs-discrete
1. Applica $\ln u \le u - 1$ con $u = \frac{g(x)}{f(x)}$, moltiplica per $f(x)$ e somma sugli $x$ con $f(x) > 0$. 2. Fissa $p$ e poni $h(q) = D - 2(p - q)^2$. Allora $h(p) = 0$ e $h'(q) = (q - p)\big(\frac{1}{q(1-q)} - 4\big)$, che ha il segno di $q - p$ perché $q(1 - q) \le \frac14$.
:::

::: solution exr:mle-exponential-asymptotic
1. $\sqrt n(\bar X_n - \frac1\lambda) \to \mathcal N(0, \frac{1}{\lambda^2})$, e $g(u) = \frac1u$ ha $g'(\frac1\lambda)^2 = \lambda^4$, quindi il limite è $\mathcal N(0, \lambda^2)$. Il teorema dà $\frac{1}{I(\lambda)} = \lambda^2$, la stessa cosa.
2. Per $G \sim \operatorname{Gamma}(n, \lambda)$, $E G^{-1} = \frac{\lambda}{n-1}$ e $E G^{-2} = \frac{\lambda^2}{(n-1)(n-2)}$, dall'integrale gamma. Moltiplica per $n$ e $n^2$, e sottrai il quadrato della media.
3. $E\frac{n-1}{G} = \lambda$ e $\operatorname{Var}\frac{n-1}{G} = \frac{\lambda^2}{n-2}$, maggiore del limite $\frac{\lambda^2}{n}$. Quindi non è efficiente, ma $n$ volte la sua varianza tende a $\lambda^2$, quindi è asintoticamente efficiente.
:::

::: solution exr:mle-cauchy-two
1. Il punteggio è $\frac{2(-a - \theta)}{1 + (a + \theta)^2} + \frac{2(a - \theta)}{1 + (a - \theta)^2}$. Porlo uguale a 0 e sviluppare dà $2\theta(a^2 - 1 - \theta^2) = 0$.
2. La verosimiglianza è simmetrica rispetto a 0, quindi $\pm\sqrt{a^2 - 1}$ hanno lo stesso valore. In $\theta = 0$ la derivata seconda di $\ell$ è $\frac{4(a^2 - 1)}{(1 + a^2)^2} > 0$, un minimo locale. La verosimiglianza tende a 0 per $|\theta| \to \infty$, quindi gli altri due valori stazionari sono i massimi globali.
3. Per $a \le 1$ l'unica radice è 0, ed è l'unico MLE.
:::

::: solution exr:mle-laplace-median
1. $\ell_n(\theta) = -\sum_i |x_i - \theta| + c$. La pendenza di $\sum_i |x_i - \theta|$ è il numero di $x_i$ minori di $\theta$ meno quello dei maggiori, quindi la somma è minima in una mediana. Per $n$ dispari la mediana è un punto.
2. $E\operatorname{sign}(X - \theta) = P(X > \theta) - P(X < \theta) = 0$, e $\operatorname{sign}^2 = 1$ con probabilità 1, quindi $I = 1$.
3. $f(\theta) = \frac12$ dà $\frac{1}{4f(\theta)^2} = 1 = \frac{1}{I}$. Il teorema non si applica perché $\ln f$ non è derivabile in $x = \theta$.
:::

::: solution exr:mle-fisher-likelihood
1. $\int_0^1 p^7(1-p)^{13} \, dp = \frac{7! \, 13!}{21!}$, e $\binom{20}{7}\frac{7! \, 13!}{21!} = \frac{20!}{21!} = \frac{1}{21}$.
2. La densità a posteriori è il prodotto di una costante e della verosimiglianza, quindi la sua moda è $\hat p = 0.35$.
3. L'MLE di $\phi$ è $\ln\frac{0.35}{0.65} \approx -0.619$ per invarianza. Con $p = \frac{e^\phi}{1 + e^\phi}$ e $\frac{dp}{d\phi} = p(1-p)$, la densità di $\phi$ è proporzionale a $p^8(1-p)^{14}$. La sua moda è in $p = \frac{8}{22}$, cioè $\phi = \ln\frac{8}{14} \approx -0.560$. Una densità cambia con il parametro; una verosimiglianza no.
:::

::: solution exr:mle-rao-cramer
1. $\operatorname{Cov}(T, S_{n,j}) = \frac{\partial}{\partial\theta_j} E_\theta T = u_j$, come nella dimostrazione per un parametro. Prendi la combinazione lineare.
2. Cauchy-Schwarz dà $(c \cdot u)^2 \le \operatorname{Var} T \operatorname{Var}(c \cdot S_n) = \operatorname{Var} T \; c^\top I_n c$. Scegli $c = I_n^{-1} u$: allora $c \cdot u = c^\top I_n c = u^\top I_n^{-1} u$.
3. $I_n = n \operatorname{diag}(\frac{1}{\sigma^2}, \frac{1}{2\sigma^4})$, quindi i limiti sono $\frac{\sigma^2}{n}$ per $\mu$ e $\frac{2\sigma^4}{n}$ per $\sigma^2$. $\bar X$ raggiunge il proprio limite. $S^2$ ha varianza $\frac{2\sigma^4}{n-1}$ e non lo raggiunge, benché sia lo stimatore non distorto a varianza minima.
:::
