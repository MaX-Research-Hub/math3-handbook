---
title: Normalità asintotica
source: content/P2-statistics/04-maximum-likelihood/06-mle-asymptotic.md
source_hash: "eaba792d"
translator: agent
reviewed_by: ""
---

La consistenza dice che l'MLE si avvicina a $\theta_0$. Per ottenere un errore standard bisogna sapere di quanto si avvicina e con quale legge. La risposta è la stessa in ogni modello regolare: l'errore è approssimativamente normale, con varianza $\frac{1}{n I(\theta_0)}$. Questo è il limite di Cramér-Rao della @sec:mle-cramer-rao, quindi per campioni grandi nessuno stimatore regolare non distorto fa meglio.

::: definition def:mle-asymptotic-normal (Stimatore asintoticamente normale)
Una successione di stimatori $\hat\theta_n$ è uno **stimatore asintoticamente normale** di $\theta$ con varianza asintotica $v(\theta) > 0$ quando
$$ \sqrt n \, (\hat\theta_n - \theta) \to \mathcal N(0, v(\theta)) \quad \text{in distribuzione sotto } P_\theta , \text{ per ogni } \theta \in \Theta . $$
:::

::: lean def:mle-asymptotic-normal
:::

La media campionaria di una legge con varianza $\sigma^2$ è asintoticamente normale con $v = \sigma^2$, per il teorema del limite centrale (@thm:clt). Uno stimatore asintoticamente normale è consistente, poiché $\hat\theta_n - \theta = \frac{1}{\sqrt n} \cdot \sqrt n(\hat\theta_n - \theta)$ tende a 0 in probabilità.

## Il teorema

::: theorem thm:mle-asymptotic-normal (Normalità asintotica dell'MLE) {lean="none: Mathlib has no asymptotic theory of the likelihood; the proof is long"}
Supponi le condizioni di regolarità della @sec:mle-information, con $0 < I(\theta_0) < \infty$. Supponi inoltre che esista la derivata terza $\frac{\partial^3}{\partial\theta^3} \ln f(x; \theta)$, e che esistano $\delta > 0$ e una funzione $K$ con $E_{\theta_0} K(X) < \infty$ e
$$ \Big| \frac{\partial^3}{\partial\theta^3} \ln f(x; \theta) \Big| \le K(x) \qquad \text{per ogni } x \text{ e tutti } |\theta - \theta_0| < \delta . $$
Siano $\hat\theta_n$ degli stimatori con $\hat\theta_n \to \theta_0$ in probabilità e $P_{\theta_0}(S_n(\hat\theta_n) = 0) \to 1$. Allora
$$ \sqrt n \, (\hat\theta_n - \theta_0) \to \mathcal N\Big(0, \frac{1}{I(\theta_0)}\Big) \quad \text{in distribuzione sotto } P_{\theta_0} . $$
:::

::: proof
Sia $B_n$ l'evento che $S_n(\hat\theta_n) = 0$ e $|\hat\theta_n - \theta_0| < \delta$. Per le ipotesi, $P(B_n) \to 1$. Su $B_n$, il teorema di Taylor (@thm:taylor-lagrange) applicato a $S_n$ in $\theta_0$ dà un punto $\theta_n^*$ compreso tra $\theta_0$ e $\hat\theta_n$ tale che
$$ 0 = S_n(\hat\theta_n) = S_n(\theta_0) + (\hat\theta_n - \theta_0) \, S_n'(\theta_0) + \tfrac12 (\hat\theta_n - \theta_0)^2 \, S_n''(\theta_n^*) . $$
Risolvi rispetto all'errore e moltiplica per $\sqrt n$:
$$ \sqrt n \, (\hat\theta_n - \theta_0) = \frac{ \frac{1}{\sqrt n} S_n(\theta_0) }{ -\frac1n S_n'(\theta_0) - \frac12 (\hat\theta_n - \theta_0) \frac1n S_n''(\theta_n^*) } . $$
Troviamo il limite di ogni parte.

1. Il numeratore è $\frac{1}{\sqrt n} \sum_i S(\theta_0; X_i)$, una somma riscalata di termini i.i.d. con media 0 (@prop:mle-score-mean-zero) e varianza $I(\theta_0)$. Per il teorema del limite centrale tende in distribuzione a $\mathcal N(0, I(\theta_0))$.
2. Il primo termine del denominatore è la media dei termini i.i.d. $-\frac{\partial^2}{\partial\theta^2} \ln f(X_i; \theta_0)$. Per la legge debole e per il @thm:mle-information-identity, tende in probabilità a $I(\theta_0)$.
3. Su $B_n$, $|\frac1n S_n''(\theta_n^*)| \le \frac1n \sum_i K(X_i)$, che tende in probabilità a $E K(X)$. È moltiplicato per $\hat\theta_n - \theta_0 \to 0$, quindi il secondo termine del denominatore tende in probabilità a 0.

Quindi il denominatore tende in probabilità a $I(\theta_0) > 0$. Per il [[slutsky-theorem|teorema di Slutsky]] (@thm:sdist-slutsky), il rapporto tende a $\frac{1}{I(\theta_0)} \mathcal N(0, I(\theta_0)) = \mathcal N(0, \frac{1}{I(\theta_0)})$. Fuori da $B_n$ la formula può non valere, ma $P(B_n^c) \to 0$, e una variazione su eventi di probabilità tendente a 0 non cambia un limite in distribuzione.
:::

La dimostrazione mostra il meccanismo. Il punteggio nel valore vero è una somma di termini indipendenti, quindi è approssimativamente normale con varianza $nI$. La pendenza del punteggio è approssimativamente la costante $-nI$, quindi la radice $\hat\theta_n$ del punteggio è approssimativamente $\theta_0 + \frac{S_n(\theta_0)}{nI(\theta_0)}$. L'errore è una variabile normale divisa per $nI$, con varianza $\frac{nI}{(nI)^2} = \frac{1}{nI}$.

::: example ex:mle-exponential-asymptotic
Per il tasso esponenziale, $\ln f = \ln\lambda - \lambda x$ e $\frac{\partial^2}{\partial\lambda^2} \ln f = -\frac{1}{\lambda^2}$, quindi $I(\lambda) = \frac{1}{\lambda^2}$. La derivata terza è $\frac{2}{\lambda^3}$, limitata in un intorno di ogni $\lambda_0 > 0$. Quindi l'MLE $\hat\lambda_n = \frac{1}{\bar X_n}$ soddisfa $\sqrt n(\hat\lambda_n - \lambda) \to \mathcal N(0, \lambda^2)$. Con $n = 50$ e $\lambda = 1$, la deviazione standard di $\hat\lambda$ è circa $\frac{1}{\sqrt{50}} \approx 0.141$.
:::

Qui la legge esatta è nota, il che ci permette di verificare l'approssimazione. La somma $G = \sum_i X_i$ ha legge $\operatorname{Gamma}(n, \lambda)$, e $\hat\lambda = \frac nG$. Per $n = 50$ e $\lambda = 1$, la media esatta di $\hat\lambda$ è $\frac{n}{n-1} \approx 1.020$ e la deviazione standard esatta è $0.147$. La @fig:mle-asymptotic confronta la legge esatta di $Z = \sqrt{50}(\hat\lambda - 1)$ con il limite normale.

::: figure fig:mle-asymptotic {fig=p2-mle-asymptotic width=1}
La legge esatta di $Z = \sqrt{50}\,(\hat\lambda - 1)$ per l'MLE di un tasso esponenziale con $\lambda = 1$ e $n = 50$, in classi di ampiezza 0.5, calcolata dalla legge gamma. La curva è il limite normale $\mathcal N(0, 1)$. La legge esatta è asimmetrica a destra.
:::

::: pitfall pit:mle-asymptotic-tails (Il limite normale è peggiore nelle code)
Nella @fig:mle-asymptotic il centro va bene, ma le code no. Le probabilità esatte sono $P(Z > 2) = 0.050$ e $P(Z < -2) = 0.006$, contro $0.023$ per ognuna nel limite. Il totale $0.056$ è vicino al $0.046$ del limite, ma la ripartizione tra i due lati è sbagliata. L'adattamento è migliore su un'altra scala: $\ln \hat\lambda$ è più vicino alla normale di $\hat\lambda$, e la verosimiglianza di profilo della @sec:mle-standard-errors tiene conto dell'asimmetria.
:::

## Funzioni del parametro

Per invarianza, l'MLE di $g(\theta)$ è $g(\hat\theta_n)$. Se $g$ ha derivata continua con $g'(\theta_0) \neq 0$, il [[delta-method|metodo delta]] (@prop:sdist-delta-method) dà
$$ \sqrt n \, \big( g(\hat\theta_n) - g(\theta_0) \big) \to \mathcal N\Big( 0, \frac{g'(\theta_0)^2}{I(\theta_0)} \Big) . $$
La varianza asintotica è $n$ volte il limite di Cramér-Rao per $g(\theta)$. Per il modello esponenziale e la media $g(\lambda) = \frac1\lambda$, la formula dà $\frac{\lambda^{-4}}{\lambda^{-2}} = \frac{1}{\lambda^2}$, la varianza esatta di $\sqrt n \, \bar X_n$.

Uno stimatore asintoticamente normale la cui varianza asintotica è uguale a $\frac{1}{I(\theta)}$ per ogni $\theta$ è detto asintoticamente efficiente. Il teorema dice che l'MLE è asintoticamente efficiente nei modelli regolari. Il metodo dei momenti non lo è, in generale. Per la forma gamma, lo stimatore dei momenti ha varianza asintotica maggiore dell'MLE; l'@exr:mle-gamma-compute misura la differenza per simulazione.

## Più parametri

Per un parametro in $\mathbb R^k$, la stessa dimostrazione con il gradiente e l'hessiana dà
$$ \sqrt n \, (\hat\theta_n - \theta_0) \to \mathcal N_k\big( 0, I(\theta_0)^{-1} \big) , $$
una legge normale in $\mathbb R^k$ con matrice di covarianza $I(\theta_0)^{-1}$. Per una coordinata $\theta_j$, la varianza asintotica è l'elemento diagonale $(I^{-1})_{jj}$. Questa è almeno $\frac{1}{I_{jj}}$, la varianza che avremmo se le altre coordinate fossero note. I parametri di disturbo ignoti fanno perdere precisione, a meno che la matrice di informazione non sia diagonale, come nel modello normale della @sec:mle-information.

::: check chk:mle-asymptotic
1. Trova la varianza asintotica dell'MLE di $p$ da prove di Bernoulli, e dell'MLE di $\ln\frac{p}{1-p}$.
2. Per il modello di Poisson, trova la legge asintotica di $\sqrt n(e^{-\bar X_n} - e^{-\lambda})$.
3. Perché il modello uniforme su $(0, \theta)$ non soddisfa il @thm:mle-asymptotic-normal?
:::
