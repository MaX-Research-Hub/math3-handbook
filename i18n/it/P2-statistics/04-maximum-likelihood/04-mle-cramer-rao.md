---
title: Il limite di Cramér-Rao
source: content/P2-statistics/04-maximum-likelihood/04-mle-cramer-rao.md
source_hash: "38903bc4"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha confrontato gli stimatori non distorti attraverso le loro varianze, trovando il migliore in alcuni modelli grazie al teorema di Lehmann e Scheffé. Questa sezione dà un limite inferiore per la varianza di ogni [[unbiased-estimator|stimatore non distorto]]. Il limite dipende solo dal modello, attraverso l'informazione di Fisher. Quando uno stimatore lo raggiunge, nessun altro stimatore non distorto fa meglio.

## Il limite

::: theorem thm:mle-cramer-rao (Limite di Cramér-Rao)
Supponi le condizioni di regolarità della @sec:mle-information, con $0 < I(\theta) < \infty$. Sia $T = t(X_1, \dots, X_n)$ uno stimatore non distorto di $g(\theta)$ con $\operatorname{Var}_\theta T < \infty$, e supponi che $\frac{d}{d\theta} \int t(x) f_n(x; \theta) \, dx = \int t(x) \frac{\partial}{\partial\theta} f_n(x; \theta) \, dx$, dove $f_n$ è la densità congiunta del campione. Allora $g$ è derivabile, e
$$ \operatorname{Var}_\theta T \ge \frac{g'(\theta)^2}{n \, I(\theta)} \qquad \text{per ogni } \theta \in \Theta . $$
:::

::: proof
Sia $S_n = S_n(\theta)$ il punteggio del campione. Come nella @prop:mle-score-mean-zero, $S_n f_n = \frac{\partial}{\partial\theta} f_n$. Per l'ipotesi su $T$,
$$ g'(\theta) = \frac{d}{d\theta} E_\theta T = \int t(x) \frac{\partial}{\partial\theta} f_n(x; \theta) \, dx = E_\theta (T S_n) . $$
Poiché $E_\theta S_n = 0$, si ha $E_\theta(T S_n) = \operatorname{Cov}_\theta(T, S_n) = E_\theta[(T - g(\theta)) S_n]$. La disuguaglianza di Cauchy-Schwarz (@thm:cauchy-schwarz-expectation) dà
$$ g'(\theta)^2 = \big( E_\theta[(T - g(\theta)) S_n] \big)^2 \le E_\theta (T - g(\theta))^2 \; E_\theta S_n^2 = \operatorname{Var}_\theta T \cdot n I(\theta) , $$
per la @prop:mle-information-additive. Dividi per $n I(\theta) > 0$.
:::

::: lean thm:mle-cramer-rao
:::

Il numero $\frac{g'(\theta)^2}{n I(\theta)}$ è il **limite di Cramér-Rao** per $g(\theta)$. Per $g(\theta) = \theta$ è $\frac{1}{n I(\theta)}$, l'inverso dell'informazione del campione. Il limite usa la non distorsione solo attraverso la derivata $g'(\theta)$ della media. Per uno stimatore con distorsione $b(\theta)$, la stessa dimostrazione dà $\operatorname{Var}_\theta T \ge \frac{(g'(\theta) + b'(\theta))^2}{n I(\theta)}$ (@exr:mle-biased-bound).

::: example ex:mle-poisson-bound
Per i conteggi di Poisson, $I(\lambda) = \frac1\lambda$, quindi ogni stimatore non distorto di $\lambda$ basato su $n$ conteggi ha varianza almeno $\frac{\lambda}{n}$. La media campionaria ha varianza $\frac{\operatorname{Var} X}{n} = \frac\lambda n$, quindi raggiunge il limite. Anche la varianza campionaria $S^2$ è non distorta per $\lambda$, poiché la media e la varianza della legge sono tutte e due $\lambda$. La sua varianza è $\frac{\lambda}{n} + \frac{2\lambda^2}{n-1}$, dal quarto momento centrale della legge di Poisson. La @fig:mle-cramer-rao confronta le due, e la loro media, per $n = 10$. Per $\lambda = 2$ le tre varianze sono $0.2$, $0.42$ e $1.09$.
:::

::: figure fig:mle-cramer-rao {fig=p2-mle-cramer-rao width=1}
Le varianze di tre stimatori non distorti di una media di Poisson basati su $n = 10$ conteggi: la media campionaria $\bar X$, la varianza campionaria $S^2$ e la loro media. La media campionaria ha varianza $\frac\lambda n$, che è il limite di Cramér-Rao.
:::

## Stimatori efficienti

::: definition def:mle-efficient (Stimatore efficiente)
Uno stimatore non distorto $T$ di $g(\theta)$ è uno **stimatore efficiente** quando la sua varianza è uguale al limite di Cramér-Rao $\frac{g'(\theta)^2}{n I(\theta)}$ per ogni $\theta \in \Theta$.
:::

::: lean def:mle-efficient
:::

Uno stimatore efficiente è lo stimatore non distorto a varianza minima del Capitolo 3, ma il viceversa non vale: il miglior stimatore non distorto può non raggiungere il limite. La dimostrazione del @thm:mle-cramer-rao indica quando il limite è raggiunto. L'uguaglianza nella disuguaglianza di Cauchy-Schwarz vale solo quando le due variabili aleatorie sono proporzionali.

::: corollary cor:mle-efficiency (Quando il limite è raggiunto)
Sotto le ipotesi del @thm:mle-cramer-rao, con $g'(\theta) \neq 0$, uno stimatore non distorto $T$ di $g(\theta)$ è efficiente se e solo se esiste una funzione $a(\theta) \neq 0$ tale che
$$ S_n(\theta) = a(\theta) \, \big( T - g(\theta) \big) \qquad \text{con probabilità 1, per ogni } \theta . $$
Se questo vale, il modello è una famiglia esponenziale con statistica sufficiente $T$.
:::

::: proof
L'uguaglianza nella disuguaglianza di Cauchy-Schwarz vale esattamente quando $S_n$ e $T - g(\theta)$ sono linearmente dipendenti con probabilità 1. Nessuno dei due è 0 con probabilità 1: $\operatorname{Var} S_n = nI(\theta) > 0$, e $\operatorname{Var} T > 0$ per il limite. Quindi l'uguaglianza vale esattamente quando $S_n = a(\theta)(T - g(\theta))$ per un numero $a(\theta) \neq 0$. Se questo vale per ogni $\theta$, fissa un punto $\theta_0$ e integra in $\theta$:
$$ \ln f_n(x; \theta) - \ln f_n(x; \theta_0) = T(x) \int_{\theta_0}^\theta a(u) \, du - \int_{\theta_0}^\theta a(u) g(u) \, du . $$
Quindi $f_n(x; \theta) = f_n(x; \theta_0) \exp(\eta(\theta) T(x) - B(\theta))$, che è la forma della @def:pest-exponential-family.
:::

::: lean cor:mle-efficiency
:::

Il corollario spiega l'@ex:mle-information-examples. Nei modelli di Bernoulli, di Poisson e normale con $T = \bar X$, il punteggio è $a(\theta)(\bar X - \theta)$, con $a = \frac{n}{p(1-p)}$, $\frac{n}{\lambda}$ e $\frac{n}{\sigma^2}$. Quindi $\bar X$ è efficiente, la sua varianza è $\frac{1}{nI}$, e $I$ è l'inverso della varianza di un'osservazione.

L'efficienza è rara al di fuori delle famiglie esponenziali, e anche al loro interno vale solo per una funzione $g$ a meno di una trasformazione affine. Per il modello di Poisson e $g(\lambda) = e^{-\lambda}$, il limite è $\frac{\lambda e^{-2\lambda}}{n}$. Il punteggio $\frac{n}{\lambda}(\bar X - \lambda)$ non è della forma $a(\lambda)(T - e^{-\lambda})$ per nessuna statistica $T$, quindi nessuno stimatore non distorto di $e^{-\lambda}$ raggiunge il limite, benché esista un migliore per il Capitolo 3.

::: pitfall pit:mle-cr-regularity (Il limite richiede le condizioni di regolarità)
Nel modello uniforme su $(0, \theta)$, lo stimatore $T = \frac{n+1}{n} \max_i X_i$ è non distorto con varianza $\frac{\theta^2}{n(n+2)}$. Questa decresce come $\frac{1}{n^2}$, più rapidamente di qualsiasi limite della forma $\frac{c(\theta)}{n}$. Non c'è contraddizione: il supporto $(0, \theta)$ dipende da $\theta$, e lo scambio tra derivata e integrale non è lecito. L'«informazione» formale $E S^2 = \frac{1}{\theta^2}$, calcolata da $\ln f = -\ln\theta$ sul supporto, darebbe un limite $\frac{\theta^2}{n}$ che $T$ supera per ogni $n$. Verifica le condizioni prima di citare il limite.
:::

::: check chk:mle-cramer-rao
1. Trova il limite di Cramér-Rao per $p$ da $n$ prove di Bernoulli. Quale stimatore lo raggiunge?
2. Per un campione normale con $\sigma = 2$ noto, qual è il limite per $\mu$ con $n = 25$?
3. $X_1$ è uno stimatore efficiente di una media di Poisson quando $n = 5$? Confronta la sua varianza con il limite.
:::
