---
title: Soluzioni
source: content/P1-probability/09-generating-functions-and-transforms/solutions.md
source_hash: "e88ea771"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gf-pgf
1. $(1 + s)^3 / 8 = (\frac12 + \frac12 s)^3$, la fgp di $\operatorname{Bin}(3, \frac12)$. Il coefficiente di $s^2$ è $\mathbb{P}(X = 2) = \frac38$, e $G'(1) = 3 \cdot 2^2 / 8 = \frac32$.
2. $G(s) = \frac{1}{n + 1} (1 + s + \cdots + s^n) = \dfrac{1 - s^{n+1}}{(n + 1)(1 - s)}$.
3. (a) Sì: $X = 2$ con probabilità 1. (b) No: il coefficiente di $s^2$ è $-\frac12 < 0$, e per la @prop:gf-pgf-properties i coefficienti di una fgp sono probabilità. (c) Sì: $s \, e^{s-1}$ è $s$ volte la fgp di $\operatorname{Poisson}(1)$, quindi è la fgp di $1 + Y$ con $Y \sim \operatorname{Poisson}(1)$.
:::

::: answer chk:gf-sums
1. $(\frac12 + \frac12 s)^3 (\frac12 + \frac12 s)^5 = (\frac12 + \frac12 s)^8$, quindi $X + Y \sim \operatorname{Bin}(8, \frac12)$.
2. $X + Y \sim \operatorname{Poisson}(3)$, quindi $\mathbb{P}(X + Y = 1) = 3 e^{-3} \approx 0.149$.
3. Per la @prop:gf-random-sum, la fgp è $G_N(\frac23 + \frac13 s) = \big( \frac12 + \frac12 (\frac23 + \frac13 s) \big)^{10} = (\frac56 + \frac16 s)^{10}$. Il numero di lettere conservate ha legge $\operatorname{Bin}(10, \frac16)$.
:::

::: answer chk:gf-branching
1. $G(s) = \frac12 + \frac12 s^2$, quindi $\mu = 1$. Qui $p_1 = 0 < 1$, e il @thm:extinction-probability dà $q = 1$.
2. $G(s) = (\frac14 + \frac34 s)^2$. L'equazione $G(s) = s$ è $9s^2 - 10 s + 1 = 0$, con radici $\frac19$ e 1. Quindi $q = \frac19$.
3. Il processo si estingue esattamente quando si estingue ognuna delle tre famiglie. Le tre famiglie sono indipendenti e ognuna si estingue con probabilità $q$.
:::

::: answer chk:gf-mgf
1. $M_X(t) = \frac12 (e^t + e^{-t}) = \cosh t = \sum_k t^{2k} / (2k)!$. Il coefficiente di $t^4$ è $\frac{1}{4!}$, quindi $\mathbb{E}[X^4] = 1$. Si vede anche dal fatto che $X^4 = 1$.
2. $M_X(t) = e^{2t^2}$ per la @prop:mgf-normal. Allora $M_X''(t) = (4 + 16 t^2) e^{2t^2}$, quindi $\mathbb{E}[X^2] = 4$.
3. $M_X'(t) = 6 (1 - 2t)^{-4}$, quindi $\mathbb{E}[X] = 6$. Questa è la fgm di $\operatorname{Gamma}(3, \frac12)$, con media $3 / \frac12 = 6$.
:::

::: answer chk:gf-uniqueness
1. Per il @thm:mgf-sum-independent, $M_Y(t) = e^{5(e^t - 1)} / e^{2(e^t - 1)} = e^{3(e^t - 1)}$, la fgm di $\operatorname{Poisson}(3)$. Per il @thm:mgf-uniqueness, $Y \sim \operatorname{Poisson}(3)$.
2. $e^{2t + 8t^2} = e^{\mu t + \sigma^2 t^2/2}$ con $\mu = 2$ e $\sigma^2 = 16$, quindi $X \sim \mathcal{N}(2, 16)$ per la @prop:mgf-normal e il @thm:mgf-uniqueness.
3. Il teorema richiede una fgm finita su un intervallo $(-h, h)$. La fgm log-normale è infinita per ogni $t > 0$, quindi il teorema non si applica.
:::

::: answer chk:gf-forward
1. $M_X(t) = e^{e^t - 1}$. Con $e^t = 4$, la maggiorazione è $4^{-4} e^{3} = e^3 / 256 \approx 0.078$. Il valore esatto è $1 - e^{-1} (1 + 1 + \frac12 + \frac16) \approx 0.019$.
2. Per la legge di Cauchy $M_X(t) = \infty$ per ogni $t > 0$, quindi la maggiorazione dice solo $\mathbb{P}(X \ge a) \le \infty$.
:::

## Esercizi

::: solution exr:gf-classic-pgfs
1. $G(s) = \mathbb{E}[s^{X+1}] = s (q + ps)^n$. Allora $G'(s) = (q + ps)^n + nps (q + ps)^{n-1}$, e $G'(1) = 1 + np$.
2. $G(s) = \mathbb{E}[(s^2)^Y] = e^{\lambda (s^2 - 1)}$. Allora $G'(1) = 2\lambda$.
3. Il numero $X$ di insuccessi ha $\mathbb{P}(X = k) = q^k p$ per $k \ge 0$. Quindi $G(s) = \sum_k p (qs)^k = \dfrac{p}{1 - qs}$ per $|s| < 1/q$, e $G'(1) = pq/(1 - q)^2 = q/p$.
:::

::: solution exr:gf-read-pmf
1. $\frac14 (s + s^2)^2 = \frac14 s^2 + \frac12 s^3 + \frac14 s^4$. Quindi $\mathbb{P}(X = 2) = \frac14$, $\mathbb{P}(X = 3) = \frac12$ e $\mathbb{P}(X = 4) = \frac14$, e la media è 3. $X$ è la somma di due variabili indipendenti che valgono 1 o 2 con probabilità $\frac12$ ognuna.
2. $\frac{1}{2 - s} = \frac12 \sum_{k \ge 0} (s/2)^k$. Quindi $\mathbb{P}(X = k) = 2^{-(k+1)}$ per $k \ge 0$: $X + 1 \sim \operatorname{Geom}(\frac12)$. La media è $G'(1) = 1/(2 - 1)^2 = 1$.
:::

::: solution exr:gf-classic-mgfs
1. $M(t) = G(e^t) = (q + p e^t)^n$, finita per ogni $t$.
2. $M(t) = \sum_{k \ge 1} q^{k-1} p e^{tk} = \dfrac{p e^t}{1 - q e^t}$, finita per $q e^t < 1$, cioè $t < \log(1/q)$.
3. Per $|t| < 1$, $M(t) = \frac12 \int_0^\infty e^{(t - 1) x} \, dx + \frac12 \int_0^\infty e^{-(t + 1) x} \, dx = \frac12 \big( \frac{1}{1 - t} + \frac{1}{1 + t} \big) = \frac{1}{1 - t^2}$. Per $|t| \ge 1$ uno degli integrali è infinito. La serie $1 + t^2 + t^4 + \cdots$ dà $\mathbb{E}[X] = 0$ e $\mathbb{E}[X^2] = 2! \cdot 1 = 2$, quindi $\operatorname{Var}(X) = 2$.
:::

::: solution exr:gf-dice-three
Come nell'@ex:gf-three-dice, il coefficiente di $s^9$ in $G(s)^3$ è il coefficiente di $s^6$ in $(1 - 3s^6 + \cdots)(1 - s)^{-3}$, che è $\binom82 - 3 \binom22 = 28 - 3 = 25$. Quindi $\mathbb{P}(\text{somma} = 9) = \frac{25}{216}$, contro $\frac{27}{216}$ per la somma 10. Le sei partizioni non sono equiprobabili: lo sono i 216 esiti ordinati. Una partizione con tre facce diverse, come $6 + 2 + 1$, viene da 6 esiti ordinati, mentre $3 + 3 + 3$ viene da uno solo. Le partizioni di 9 hanno i conteggi $6, 6, 3, 3, 6, 1$, e quelle di 10 hanno $6, 6, 3, 3, 6, 3$.
:::

::: solution exr:gf-normal-sum
1. Per il @thm:mgf-sum-independent e la @prop:mgf-normal, $M_{X+Y}(t) = e^{(\mu_1 + \mu_2) t + (\sigma_1^2 + \sigma_2^2) t^2 / 2}$, la fgm di $\mathcal{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$. Questa fgm è finita per ogni $t$, quindi il @thm:mgf-uniqueness dà la legge.
2. $-Y \sim \mathcal{N}(-\mu_2, \sigma_2^2)$ per il @thm:normal-affine, ed è indipendente da $X$. Quindi $X - Y \sim \mathcal{N}(\mu_1 - \mu_2, \sigma_1^2 + \sigma_2^2)$. Le varianze si sommano anche per una differenza.
3. Siano $W$ e $H$ le altezze. Allora $W - H \sim \mathcal{N}(-13, 113)$, e $\mathbb{P}(W > H) = \mathbb{P}(W - H > 0) = 1 - \Phi(13 / \sqrt{113}) \approx 1 - \Phi(1.22) \approx 0.11$.
:::

::: solution exr:gf-exponential-moments
1. Per $|t| < \lambda$, $M(t) = \frac{1}{1 - t/\lambda} = \sum_n t^n / \lambda^n$. Per il @thm:mgf-moments il coefficiente di $t^n$ è $\mathbb{E}[X^n] / n!$, quindi $\mathbb{E}[X^n] = n! / \lambda^n$.
2. Sia $m_n = \mathbb{E}[X^n] = \int_0^\infty x^n \lambda e^{-\lambda x} \, dx$. L'integrazione per parti con $u = x^n$ e $dv = \lambda e^{-\lambda x} dx$ dà $m_n = [-x^n e^{-\lambda x}]_0^\infty + n \int_0^\infty x^{n-1} e^{-\lambda x} \, dx = \frac{n}{\lambda} m_{n-1}$ per $n \ge 1$. Con $m_0 = 1$, l'induzione dà $m_n = n! / \lambda^n$.
3. Con $m = 1/\lambda$, $\mathbb{E}[(X - m)^3] = \mathbb{E}[X^3] - 3m \mathbb{E}[X^2] + 3m^2 \mathbb{E}[X] - m^3 = \frac{6}{\lambda^3} - \frac{6}{\lambda^3} + \frac{3}{\lambda^3} - \frac{1}{\lambda^3} = \frac{2}{\lambda^3}$. Il valore positivo mostra la lunga coda a destra.
:::

::: solution exr:gf-pgf-variance
1. $G(s) = ps/(1 - qs)$, $G'(s) = p/(1 - qs)^2$ e $G''(s) = 2pq/(1 - qs)^3$. Quindi $G'(1) = 1/p$ e $G''(1) = 2q/p^2$, e $\operatorname{Var}(X) = \frac{2q}{p^2} + \frac1p - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$.
2. Sia $H = G^r$. Allora $H' = r G^{r-1} G'$ e $H'' = r(r-1) G^{r-2} (G')^2 + r G^{r-1} G''$. In $s = 1$, con $G(1) = 1$: $H'(1) = r/p$ e $H''(1) = r(r-1)/p^2 + 2rq/p^2$. Quindi la media è $r/p$, e la varianza è $\frac{r(r-1) + 2rq}{p^2} + \frac{r}{p} - \frac{r^2}{p^2} = \frac{r(2q + p - 1)}{p^2} = \frac{rq}{p^2}$.
:::

::: solution exr:gf-branching-compute
1. `Law{0.25, 0.25, 0.5}.Extinction(1e-12, 1000)` restituisce 0.5, e `Frequency` con il seme del test, $n = 100$, $M = 1000$ e 10000 esecuzioni restituisce 0.5026.
2. Costruisci la legge con $p_k = e^{-1.5} 1.5^k / k!$ per $k < 20$ e il resto su 20. L'iterazione raggiunge $q = 0.41719$ dopo 55 passi con la tolleranza $10^{-12}$. La simulazione con le stesse impostazioni dà 0.4130. La deviazione standard di una frazione su 10000 esecuzioni è circa $\sqrt{0.42 \cdot 0.58 / 10000} \approx 0.005$, quindi la differenza è entro una deviazione standard.
3. `Extinction(0, n)` esegue $n$ passi e restituisce $q_n$. I valori $1 - q_n$ sono 0.158, 0.0194 e 0.00199, contro $2/n = 0.2$, 0.02 e 0.002. Nel caso critico $1 - q_n$ decresce a 0 lentamente, come $2/(\sigma^2 n)$, e qui $\sigma^2 = 1$. Con il seme del test e 10000 esecuzioni, la frazione di sopravvissuti dopo 100 generazioni è 0.0181, vicino a $1 - q_{100} = 0.0194$.
:::

::: solution exr:gf-lean-mgf-normal
Il teorema prende in ipotesi la legge e il punto $t$:

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {X : Ω → ℝ}
    (μ : ℝ) (v : NNReal) (hX : HasLaw X (gaussianReal μ v) P) (t : ℝ) :
    mgf X P t = Real.exp (μ * t + v * t ^ 2 / 2) :=
  mgf_gaussianReal hX t
```

La varianza $v$ è in `NNReal`, il tipo dei numeri reali $\ge 0$, e Lean la converte in $\mathbb{R}$ nella formula. Con $v = 0$ la legge `gaussianReal μ 0` è la massa puntuale in $\mu$, e la formula dà $e^{\mu t}$, la fgm della costante $\mu$. Il libro richiede $\sigma > 0$ nella @def:normal-law, quindi l'enunciato di Mathlib è un po' più generale.
:::

::: solution exr:gf-binary-branching
1. $G(s) = q + ps^2$ e $\mu = 2p$. L'equazione $ps^2 - s + q = 0$ ha radici $s = 1$ e $s = q/p$, perché la loro somma è $1/p$ e il loro prodotto è $q/p$.
2. Per il @thm:extinction-probability, $q_{\text{est}}$ è il più piccolo punto fisso in $[0, 1]$. Se $p \le \frac12$, allora $q/p \ge 1$, e il più piccolo punto fisso in $[0, 1]$ è 1. Se $p > \frac12$, è $q/p < 1$. In tutti e due i casi è $\min(1, q/p)$.
3. Per $p = 0.6$ la probabilità di estinzione è $0.4 / 0.6 = \frac23$. Alla seconda generazione è $q_2 = G(G(0)) = G(0.4) = 0.4 + 0.6 \cdot 0.16 = 0.496$.
:::

::: solution exr:gf-random-sum-mean
1. $G_S = G_N \circ G_X$, quindi $G_S'(s) = G_N'(G_X(s)) \, G_X'(s)$. Fai tendere $s$ a 1. Allora $G_X(s) \to 1$, e per la @prop:gf-pgf-moments $\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$.
2. $G_S'' = G_N''(G_X) (G_X')^2 + G_N'(G_X) \, G_X''$. Con $m = \mathbb{E}[X_1]$, in $s = 1$ questo dà $\mathbb{E}[S(S - 1)] = \mathbb{E}[N(N - 1)] m^2 + \mathbb{E}[N] \, \mathbb{E}[X_1 (X_1 - 1)]$. Per la @prop:gf-pgf-moments,
$$ \operatorname{Var}(S) = \mathbb{E}[N(N-1)] m^2 + \mathbb{E}[N] \, \mathbb{E}[X_1(X_1 - 1)] + \mathbb{E}[N] m - \mathbb{E}[N]^2 m^2 . $$
Poni $\mathbb{E}[N(N-1)] = \operatorname{Var}(N) + \mathbb{E}[N]^2 - \mathbb{E}[N]$ e $\mathbb{E}[X_1(X_1 - 1)] = \operatorname{Var}(X_1) + m^2 - m$. I termini con $\mathbb{E}[N]^2 m^2$, $\mathbb{E}[N] m^2$ e $\mathbb{E}[N] m$ si semplificano, e $\operatorname{Var}(S) = \mathbb{E}[N] \operatorname{Var}(X_1) + \operatorname{Var}(N) m^2$.
3. Con $N \sim \operatorname{Poisson}(\lambda)$ e $X_i \sim \operatorname{Ber}(p)$: $\lambda p (1 - p) + \lambda p^2 = \lambda p$, la varianza di $\operatorname{Poisson}(\lambda p)$.
:::

::: hint exr:gf-extinction-markov
1. $\mathbb{P}(Z_n \ge 1) \le \mathbb{E}[Z_n] = \mu^n \to 0$, e $\{Z_n \ge 1\}$ decresce all'evento di non estinzione. Per il tempo $T$ di estinzione, $\mathbb{E}[T] = \sum_{n \ge 0} \mathbb{P}(T > n) \le \sum_n \mu^n$ per la @prop:tail-formula.
2. $H(s) = G(s) - s$ ha $H(1) = 0$ e $H'(s) = G'(s) - 1 < G'(1) - 1 = 0$ su $[0, 1)$, perché $G'$ è strettamente crescente quando $p_k > 0$ per qualche $k \ge 2$. Se $p_k = 0$ per ogni $k \ge 2$, allora $\mu = p_1 < 1$. Quindi $H$ è strettamente decrescente, e $H(s) > 0$ per $s < 1$. Il limite $q$ di $q_n$ è un punto fisso, quindi $q = 1$.
3. $H(1) = 0$ e $H'(1) = \mu - 1 > 0$, quindi $H(s) < 0$ per $s < 1$ vicino a 1. Poiché $H(0) = p_0 \ge 0$, il @thm:intermediate-value dà un punto fisso $s_0 < 1$, e $q_n \le s_0$ per ogni $n$ per induzione, poiché $G$ è crescente.
:::

::: hint exr:gf-mgf-sum
1. Per il @thm:mgf-sum-independent, $M_{\bar X}(t) = \mathbb{E}[e^{(t/n)(X_1 + \cdots + X_n)}] = M(t/n)^n$.
2. $\big( e^{\mu t/n + \sigma^2 t^2 / (2n^2)} \big)^n = e^{\mu t + (\sigma^2/n) t^2/2}$, quindi $\bar X \sim \mathcal{N}(\mu, \sigma^2/n)$. Per la legge esponenziale, $(1 - t/(n\lambda))^{-n}$ è la fgm di $\operatorname{Gamma}(n, n\lambda)$.
3. $n \log M(t/n) = n \big( mt/n + O(1/n^2) \big) \to mt$, per il @thm:mgf-moments e $\log(1 + x) = x + O(x^2)$. Il limite $e^{mt}$ è la fgm della costante $m$: la media $\bar X$ tende a $m$. Il Capitolo 10 dimostra questa legge dei grandi numeri, e il Capitolo 11 usa il termine successivo della serie.
:::

::: hint exr:gf-generation-variance
1. $G_{n+1}'(s) = G_n'(G(s)) \, G'(s)$ e $G_{n+1}''(s) = G_n''(G(s)) \, G'(s)^2 + G_n'(G(s)) \, G''(s)$. In $s = 1$ usa $G_n''(1) = v_n + \mu^{2n} - \mu^n$ e $G''(1) = \sigma^2 + \mu^2 - \mu$.
2. Verifica che la formula soddisfa la ricorsione e che $v_1 = \sigma^2$.
3. $Z_n$ vale 0 con probabilità vicina a 1, ed è grande su un evento di piccola probabilità. La media $1 = \mathbb{E}[Z_n]$ deriva dai valori grandi e rari.
:::

::: hint exr:gf-loaded-dice-impossible
La somma avrebbe fgp $s^2 a(s) \, b(s) = \frac{1}{11} s^2 (1 + s + \cdots + s^{10})$. Per $s \ne 1$, $1 + s + \cdots + s^{10} = (1 - s^{11})/(1 - s)$, che non è 0, e in $s = 1$ il valore è 11. Quindi $a(s) \, b(s)$ non ha radici reali. Il coefficiente di $s^{10}$ è $a_5 b_5 = \frac{1}{11} > 0$, quindi sia $a$ sia $b$ hanno grado 5. Un polinomio reale di grado dispari ha una radice reale (@thm:intermediate-value), una contraddizione.
:::

::: hint exr:gf-sicherman-dice
1. La fgp del primo dado è $\frac16 (s + 2s^2 + 2s^3 + s^4) = \frac16 s (1 + s)(1 + s + s^2)$, e quella del secondo è $\frac16 s (1 + s)(1 + s + s^2)(1 - s + s^2)^2$. Il prodotto è $\big( \frac16 s (1 + s)(1 + s + s^2)(1 - s + s^2) \big)^2$.
2. Ogni fgp, moltiplicata per 6, è un prodotto di quattro fattori con esponenti interi. Il valore 6 in $s = 1$ impone un fattore $1 + s$ e un fattore $1 + s + s^2$, e facce positive impongono un fattore $s$. Solo l'esponente di $1 - s + s^2$ è libero, con valori 0, 1 o 2.
:::

::: hint exr:gf-family-names
1. $\sum_{k \ge 1} \frac15 (\frac35)^{k-1} = \frac15 \cdot \frac52 = \frac12$. Quindi $G(s) = \frac12 + \frac{s}{5 - 3s}$, e $\mu = G'(1) = \frac{5}{(5 - 3)^2} = \frac54$.
2. $G(s) = s$ dà $(5 - 3s)(s - \frac12) = s$, cioè $6s^2 - 11s + 5 = 0$, con radici $\frac56$ e 1. Quindi $q = \frac56$.
3. $q^m = (\frac56)^m$. Per $m = 10$ questo è circa 0.16.
4. Watson ha mostrato che $q$ è un punto fisso di $G$, e ha preso il punto fisso 1. Il @thm:extinction-probability mostra che $q$ è il più piccolo punto fisso, ed è minore di 1 quando $\mu > 1$.
:::
