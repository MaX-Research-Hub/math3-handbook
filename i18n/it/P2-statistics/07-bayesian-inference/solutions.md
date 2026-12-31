---
title: "Soluzioni"
source: content/P2-statistics/07-bayesian-inference/solutions.md
source_hash: "76562459"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:conj-posterior
1. Non contiene $p$, quindi si semplifica tra il numeratore e $m(x)$.
2. $\frac{0.01 \cdot 0.9}{0.01 \cdot 0.9 + 0.99 \cdot 0.05} = \frac{0.009}{0.0585} = 0.154$.
:::

::: answer chk:conj-beta-binomial
1. $\operatorname{Beta}(11, 5)$, con media $\frac{11}{16} = 0.6875$ e $w_{10} = \frac{10}{20} = 0.5$.
2. La verosimiglianza $p^k(1-p)^{n-k}$ dipende solo dai conteggi.
:::

::: answer chk:conj-families
1. $\operatorname{Gamma}(3 + 15, 1 + 5) = \operatorname{Gamma}(18, 6)$, con una media di 3 chiamate all'ora.
2. $\operatorname{N}(\bar x, \frac{\sigma^2}{n})$: la precisione a priori tende a 0.
:::

::: answer chk:conj-summaries
1. La lunghezza $w(u)$ è simmetrica rispetto a $u = \frac\alpha2$ e ha un solo minimo, quindi il minimo si trova in $\frac\alpha2$.
2. Non sempre. Se il livello $c$ incontra tutti e due i picchi, l'insieme è unione di due intervalli.
:::

::: answer chk:conj-decision
1. La varianza a posteriori.
2. La media a posteriori $\frac{124}{202} = 0.614$.
:::

::: answer chk:conj-predictive
1. $\frac{\mathrm{B}(26, 8)}{\mathrm{B}(16, 8)} = \prod_{i=0}^{9} \frac{16 + i}{24 + i} = 0.035$, un po' più di $0.7^{10} = 0.028$.
2. Il nuovo valore ha il proprio rumore $\sigma^2$ e $\mu$ è incerto, il che aggiunge $\tau_n^2$.
:::

::: answer chk:conj-priors
1. Non è propria, poiché $\int_{\mathbb{R}} 1 \, d\mu = \infty$. La sua legge a posteriori $\operatorname{N}(\bar x, \frac{\sigma^2}{n})$ è propria per $n \ge 1$.
2. $\pi_J(\lambda) \propto \frac1\lambda$.
:::

::: answer chk:conj-normal-gamma
1. $\mu_n \to \bar x$ e $\kappa_n \to n$: la media a priori perde il suo peso.
2. Dato $\tau$, $\mu$ è normale, ma $\tau$ è incerto. Una miscela di leggi normali con precisione gamma ha code più pesanti.
:::

::: answer chk:conj-large-samples
1. La maggiorazione di $v_n$ è algebra. Il limite $m_n \to p_0$ richiede la legge forte dei grandi numeri.
2. $\int_0^1 \binom nk p^k(1-p)^{n-k}\,dp = \binom nk \mathrm{B}(k + 1, n - k + 1) = \frac{1}{n+1}$ per ogni $k$, per la @prop:cl-beta-function.
:::

## Esercizi

::: solution exr:conj-beta-data
La legge a posteriori è $\operatorname{Beta}(1 + 7, 4 + 18) = \operatorname{Beta}(8, 22)$. La sua media è $\frac{8}{30} = 0.267$ e la sua moda è $\frac{7}{28} = 0.25$. Lo stimatore di massima verosimiglianza è $\frac{7}{25} = 0.28$. La legge a priori, con media 0.2, abbassa tutte e due le sintesi.
:::

::: solution exr:conj-weights
La legge a posteriori è $\operatorname{Beta}(36, 14)$, con media $\frac{36}{50} = 0.72 = 0.8 \cdot 0.75 + 0.2 \cdot 0.6$. Il peso dei dati è $\frac{n}{n + 10}$, che vale 0.95 per $n = 190$.
:::

::: solution exr:conj-gamma-rate
Qui $s = 20$ e $n = 5$, quindi la legge a posteriori è $\operatorname{Gamma}(24, 6)$, con media 4 email all'ora e deviazione standard $\frac{\sqrt{24}}{6} = 0.82$.
:::

::: solution exr:conj-bus-more
Per la parte 2 della @prop:conj-gamma-poisson, la nuova legge a posteriori è $\operatorname{Gamma}(12 + 5, 105 + 30) = \operatorname{Gamma}(17, 135)$. La sua media è $\frac{17}{135} = 0.126$ autobus al minuto e la sua deviazione standard è $\frac{\sqrt{17}}{135} = 0.031$. Dalla legge a priori con tutti i 15 intervalli, la somma è $85 + 30 = 115$ e la legge a posteriori è $\operatorname{Gamma}(2 + 15, 20 + 115) = \operatorname{Gamma}(17, 135)$, la stessa legge.
:::

::: solution exr:conj-normal-posterior
1. La precisione a priori è 1 e la precisione dei dati è $\frac{4}{4} = 1$. Quindi $\tau_n^2 = 0.5$ e $\mu_n = \frac{20 + 22.5}{2} = 21.25$ mg. L'intervallo al 95% è $21.25 \pm 1.96 \sqrt{0.5} = [19.86, 22.64]$ mg.
2. La varianza a posteriori $\frac{1}{1 + n/4}$ non dipende dalle letture. È al massimo $0.04$ quando $1 + \frac n4 \ge 25$, cioè per $n \ge 96$.
:::

::: solution exr:conj-equal-tailed
1. Con $p = \frac{U}{U+V}$, si ha $\frac{p}{1-p} = \frac UV$. Poiché $2U \sim \chi^2(2a)$ e $2V \sim \chi^2(2b)$, la quantità $\frac{bp}{a(1-p)} = \frac{2U/(2a)}{2V/(2b)}$ ha legge $F(2a, 2b)$.
2. La legge a posteriori è $\operatorname{Beta}(5, 7)$ e $X = \frac{7p}{5(1-p)} \sim F(10, 14)$. Il suo quantile 0.025 è $\frac{1}{F_{14, 10, 0.025}} = 0.2817$ e il suo quantile 0.975 è $3.147$. Poiché $p = \frac{5X}{7 + 5X}$ è crescente in $X$, l'intervallo è $[0.168, 0.692]$.
:::

::: solution exr:conj-predictive-prob
Per la @prop:conj-beta-binomial-predictive con $m = 10$ e $j = 0$, la probabilità è $\frac{\mathrm{B}(1, 41)}{\mathrm{B}(1, 31)} = \frac{1/41}{1/31} = \frac{31}{41} = 0.756$. La risposta per sostituzione è 1, e ignora l'incertezza su $p$.
:::

::: solution exr:conj-odds
1. $E\big(\frac{p}{1-p}\big) = \frac{1}{\mathrm{B}(a, b)} \int_0^1 p^{a}(1-p)^{b-2} \, dp = \frac{\mathrm{B}(a + 1, b - 1)}{\mathrm{B}(a, b)} = \frac{a}{b-1}$, per $\mathrm{B}(a, b) = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}$ e $\Gamma(z + 1) = z\Gamma(z)$. L'integrale è finito poiché $b - 1 > 0$.
2. $\frac{16}{7} = 2.29$, contro $\frac{0.667}{0.333} = 2.00$. La media a posteriori di una funzione convessa è maggiore della funzione della media a posteriori.
3. Il logaritmo è crescente, quindi l'intervallo è $[\ln 0.890, \ln 5.11] = [-0.117, 1.630]$.
:::

::: solution exr:conj-median
Sia $a < c$ e $g(\theta) = |\theta - c| - |\theta - a|$. Allora $g = c - a$ per $\theta \le a$, $g \ge -(c - a)$ per $a < \theta < c$ e $g = -(c - a)$ per $\theta \ge c$. Quindi $g(\theta) \ge (c - a)\big(\mathbb{1}\{\theta \le a\} - \mathbb{1}\{\theta > a\}\big)$ e
$$ \rho(c \mid x) - \rho(a \mid x) \ge (c - a)\big(2P(\theta \le a \mid x) - 1\big) . $$
Se $a$ è la mediana a posteriori, allora $P(\theta \le a \mid x) \ge \frac12$ e il secondo membro è almeno 0. Quindi $\rho(c) \ge \rho(a)$ per $c > a$. Il caso $c < a$ è analogo con l'ordine invertito, usando $P(\theta \ge a \mid x) \ge \frac12$.
:::

::: solution exr:conj-jeffreys-poisson
$\pi_J(\lambda) \propto \lambda^{-1/2}$, una legge a priori impropria. La legge a posteriori è proporzionale a $\lambda^{s - 1/2}e^{-n\lambda}$, la legge $\operatorname{Gamma}(s + \frac12, n)$. La sua forma è positiva per ogni $s \ge 0$, quindi è propria anche per $s = 0$.
:::

::: solution exr:conj-bus-predictive
1. La funzione di sopravvivenza predittiva è $P(Y > t \mid x) = \big(\frac{b}{b+t}\big)^a$, dall'integrale della @sec:conj-predictive. La sua derivata con il segno cambiato è $\frac{a b^a}{(b+t)^{a+1}}$.
2. $E(Y \mid x) = \int_0^\infty P(Y > t \mid x) \, dt = \int_0^\infty \big(\frac{b}{b+t}\big)^a dt = \frac{b}{a - 1}$ per $a > 1$. Un altro modo: $E(Y \mid x) = E\big(E(Y \mid \lambda) \mid x\big) = E(\lambda^{-1} \mid x) = \frac{b}{a-1}$.
3. $\frac{105}{11} = 9.55$ minuti, contro $\frac{105}{12} = 8.75$ e $8.5$. Poiché $\frac1\lambda$ è convessa, $E(\lambda^{-1}) > \frac{1}{E\lambda}$ per la disuguaglianza di Jensen, e la media predittiva è la più grande delle tre.
:::

::: solution exr:conj-expfam
1. La verosimiglianza è $\prod_i h(x_i) \cdot \exp\big(\eta \cdot \sum_i T(x_i) - nA(\eta)\big)$. Moltiplicata per la legge a priori, è proporzionale in $\eta$ a $\exp\big(\eta \cdot (\nu + \sum_i T(x_i)) - (n_0 + n)A(\eta)\big)$. La legge a posteriori è propria poiché $m(x) > 0$, e ha la forma indicata.
2. $e^{\eta\nu}(1 + e^\eta)^{-n_0} = p^\nu(1-p)^{n_0 - \nu}$, poiché $e^\eta = \frac{p}{1-p}$ e $1 + e^\eta = \frac{1}{1-p}$. Con $\frac{d\eta}{dp} = \frac{1}{p(1-p)}$, la densità di $p$ è proporzionale a $p^{\nu - 1}(1-p)^{n_0 - \nu - 1}$. È propria quando $0 < \nu < n_0$.
:::

::: solution exr:conj-normal-gamma-proof
La densità a priori moltiplicata per la verosimiglianza è proporzionale a
$$ \tau^{a_0 + n/2 - 1} e^{-b_0\tau} \cdot \tau^{1/2} \exp\Big(-\frac\tau2\big(\kappa_0(\mu - \mu_0)^2 + n(\mu - \bar x)^2 + q\big)\Big) . $$
Per l'identità suggerita nell'esercizio, la parentesi è $\kappa_n(\mu - \mu_n)^2 + 2(b_n - b_0)$. Quindi l'espressione diventa $\tau^{a_n - 1}e^{-b_n\tau} \cdot \tau^{1/2}e^{-\kappa_n\tau(\mu - \mu_n)^2/2}$, cioè della forma $\operatorname{NG}(\mu_n, \kappa_n, a_n, b_n)$. L'identità segue sviluppando tutti e due i membri come polinomi di secondo grado in $\mu$ e confrontando i coefficienti.
:::

::: solution exr:conj-concentration
Enunciato: con $S_n = X_1 + \dots + X_n$, $P(|\lambda - \lambda_0| > \varepsilon \mid S_n) \to 0$ con probabilità 1. La legge a posteriori $\operatorname{Gamma}(a + S_n, b + n)$ ha media $m_n = \frac{a + S_n}{b + n} \to \lambda_0$ per la legge forte dei grandi numeri, e varianza $v_n = \frac{a + S_n}{(b+n)^2} = \frac{m_n}{b + n} \to 0$. La disuguaglianza di Chebyshev per la legge a posteriori dà la maggiorazione $\frac{v_n + (m_n - \lambda_0)^2}{\varepsilon^2} \to 0$.
:::

::: solution exr:conj-flat-logit
1. $p = \frac{e^\eta}{1 + e^\eta}$ e $\frac{dp}{d\eta} = p(1-p) = \frac{e^\eta}{(1 + e^\eta)^2}$. Questa è la densità di $\eta$. Ha un picco in 0 e tende a 0 a tutte e due le estremità, quindi non è piatta.
2. La densità è $\frac{p^{-1/2}(1-p)^{-1/2}}{\pi} \, p(1-p) = \frac{\sqrt{p(1-p)}}{\pi} = \frac{1}{\pi}\frac{e^{\eta/2}}{1 + e^\eta}$. Questo coincide con $\frac1\pi\sqrt{I(\eta)}$, come dice la proposizione.
:::

::: solution exr:conj-unbiased-bayes
Condizionando a $X$: $E(\delta\theta) = E(\delta E(\theta \mid X)) = E\delta^2$. Condizionando a $\theta$: $E(\delta\theta) = E(\theta E(\delta \mid \theta)) = E\theta^2$. Quindi $E(\delta - \theta)^2 = E\delta^2 - 2E(\delta\theta) + E\theta^2 = 0$.
:::

::: hint exr:conj-bayes-essay
1. $P(K = k) = \int_0^1 \binom nk p^k(1-p)^{n-k}\,dp = \binom nk \mathrm{B}(k+1, n-k+1)$.
2. Usa il @thm:conj-beta-binomial con $a = b = 1$.
3. $P(K = n) = E p^n$ per ogni $n$, quindi la legge a priori ha i momenti $\frac{1}{n+1}$. Una legge su $[0, 1]$ è determinata dai suoi momenti, poiché i polinomi approssimano uniformemente ogni funzione continua su $[0, 1]$.
:::

::: hint exr:conj-jeffreys-essay
1. La matrice dell'informazione è diagonale con elementi $\frac{1}{\sigma^2}$ e $\frac{2}{\sigma^2}$.
2. Ponendo $\tau = \sigma^{-2}$ la legge a priori è $\tau^{-1/2}$. Allora $a_n = \frac n2$, $b_n = \frac q2$ e $\kappa_n = n$ nel @thm:conj-normal-gamma. L'intervallo usa $t_{n, \alpha/2}\frac{\sqrt q}{n}$ al posto di $t_{n-1, \alpha/2}\frac{\sqrt q}{\sqrt{n(n-1)}}$, quindi è un po' più corto e la sua copertura è inferiore al livello dichiarato.
:::

::: hint exr:conj-lindley
1. $\binom nk 2^{-n} \approx \frac{1}{\sqrt{2\pi n/4}}e^{-z^2/2}$ e $B_{01} = (n+1)\binom nk 2^{-n}$.
2. $\sqrt{\frac{2n}{\pi}} = e^{1.96^2/2} = 6.82$ dà $n \approx 73$. Per $n$ più grande lo stesso $z$ favorisce $M_0$.
:::

::: hint exr:conj-compute-hpd
1. Su $C \setminus D$ la densità è almeno $c$, mentre su $D \setminus C$ è minore di $c$. Poiché $P(D) \ge P(C)$, la massa di $D \setminus C$ è almeno quella di $C \setminus D$, quindi anche la sua lunghezza lo è.
2. Usa le funzioni quantile del pacchetto `bayes`. Per $\operatorname{Beta}(3, 11)$ al 95% dovresti trovare $[0.032, 0.421]$.
:::
