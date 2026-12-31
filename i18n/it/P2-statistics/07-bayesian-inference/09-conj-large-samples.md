---
title: "Campioni grandi e fattori di Bayes"
source: content/P2-statistics/07-bayesian-inference/09-conj-large-samples.md
source_hash: "71474125"
translator: agent
reviewed_by: ""
---

Nell'@ex:conj-sensitivity, tre leggi a priori hanno dato leggi a posteriori quasi identiche dopo 100 prove. Questa sezione dimostra che la legge a posteriori si concentra sul valore vero, mostra la forma normale che assume e poi passa al confronto tra due modelli.

## La legge a posteriori si concentra

::: proposition prop:conj-concentration (Concentrazione nel modello beta-binomiale)
Siano $X_1, X_2, \dots$ prove di Bernoulli($p_0$) indipendenti, sia $K_n = X_1 + \dots + X_n$ e sia la legge a priori $\operatorname{Beta}(a, b)$. Per ogni $\varepsilon > 0$, con probabilità 1,
$$ P(|p - p_0| > \varepsilon \mid K_n) \to 0 \quad \text{per } n \to \infty . $$
:::

::: proof
La legge a posteriori è $\operatorname{Beta}(a + K_n, b + n - K_n)$. Siano $m_n$ e $v_n$ la sua media e la sua varianza. La disuguaglianza di Chebyshev (@thm:chebyshev-inequality), applicata alla legge a posteriori, dà
$$ P(|p - p_0| > \varepsilon \mid K_n) \le \frac{E((p - p_0)^2 \mid K_n)}{\varepsilon^2} = \frac{v_n + (m_n - p_0)^2}{\varepsilon^2} . $$
Una legge beta $\operatorname{Beta}(c, d)$ ha varianza $\frac{c}{c+d}\frac{d}{c+d}\frac{1}{c+d+1} \le \frac{1}{4(c + d + 1)}$, quindi $v_n \le \frac{1}{4(a + b + n + 1)} \to 0$. Per la @prop:conj-posterior-mean-weights, $m_n = w_n \frac{K_n}{n} + (1 - w_n)\frac{a}{a+b}$ con $w_n \to 1$. Per la legge forte dei grandi numeri (@thm:strong-law), $\frac{K_n}{n} \to p_0$ con probabilità 1, quindi $m_n \to p_0$. Così la maggiorazione tende a 0.
:::

::: lean prop:conj-concentration
:::

Lo stesso vale per una vasta classe di modelli e di leggi a priori, purché la legge a priori assegni massa positiva a ogni intorno del valore vero. Il @pit:conj-zero-prior mostra perché questa condizione è necessaria.

## La forma normale

La legge a posteriori non solo si concentra, ma diventa anche normale. Per la legge a priori uniforme, la legge a posteriori $\operatorname{Beta}(K_n + 1, n - K_n + 1)$ ha media $\frac{K_n + 1}{n + 2}$ e varianza vicina a $\frac{\hat p(1 - \hat p)}{n}$, dove $\hat p = \frac{K_n}{n}$. Questa vale $\frac{1}{n I(\hat p)}$, con informazione di Fisher $I(p) = \frac{1}{p(1-p)}$. Quindi la legge a posteriori è vicina a $\operatorname{N}(\hat p, \frac{1}{n I(\hat p)})$ (@fig:conj-bvm). Questa è la legge che ha lo stimatore di massima verosimiglianza per campioni grandi (@thm:mle-asymptotic-normal), con i ruoli di $\hat p$ e $p$ scambiati.

::: figure fig:conj-bvm {fig=p2-conj-bvm width=0.8}
La legge a posteriori di $p$ con legge a priori uniforme (tratto pieno) e la legge normale $\operatorname{N}(\hat p, \frac{\hat p(1-\hat p)}{n})$ (tratteggiata). (a) 6 successi su 20 prove: la legge a posteriori $\operatorname{Beta}(7, 15)$ è asimmetrica a destra. (b) 60 successi su 200 prove: le due curve quasi coincidono.
:::

Il teorema di Bernstein-von Mises rende preciso questo fatto. Per un modello regolare con parametro a dimensione finita e una legge a priori con densità continua e positiva nel valore vero, la legge a posteriori e $\operatorname{N}(\hat\theta_n, \frac{1}{n I(\theta_0)})$ sono vicine in variazione totale, con probabilità tendente a 1. P7 lo dimostra. Una conseguenza è che per campioni grandi un intervallo di credibilità è vicino all'intervallo di Wald del Capitolo 5 e ha quindi una copertura quasi pari a quella dichiarata.

## Fattori di Bayes

Per confrontare due modelli $M_0$ e $M_1$ sugli stessi dati, ognuno con la propria legge a priori, calcola la densità marginale @eq:conj-marginal dei dati sotto ogni modello.

::: definition def:conj-bayes-factor (Fattore di Bayes)
Siano $m_0(x)$ e $m_1(x)$ le densità marginali dei dati sotto i modelli $M_0$ e $M_1$. Il **fattore di Bayes** di $M_0$ rispetto a $M_1$ è $B_{01}(x) = \frac{m_0(x)}{m_1(x)}$.
:::

::: lean def:conj-bayes-factor
:::

Se i modelli hanno probabilità a priori $P(M_0)$ e $P(M_1)$, la regola di Bayes dà
$$ \frac{P(M_0 \mid x)}{P(M_1 \mid x)} = B_{01}(x) \cdot \frac{P(M_0)}{P(M_1)} : $$
la quota a posteriori è la quota a priori moltiplicata per il fattore di Bayes. Quindi $B_{01}$ misura di quanto i dati cambiano la quota, qualunque sia la quota iniziale. Un'ipotesi puntuale $\theta = \theta_0$ è il modello $M_0$ con tutta la massa a priori concentrata in $\theta_0$, quindi $m_0(x) = f(x \mid \theta_0)$. Nel linguaggio della @sec:hyt-logic, $M_0$ è un'[[null-hypothesis|ipotesi nulla]], e $B_{01}$ misura l'evidenza a favore, mentre un test misura solo l'evidenza contro.

::: example ex:conj-bayes-factor-seeds (Il tasso è un mezzo?)
Per i 14 semi germogliati di Minh su 20, confronta $M_0: p = \frac12$ con $M_1: p \sim \operatorname{Unif}(0, 1)$. Allora $m_0 = \binom{20}{14} 2^{-20}$ e $m_1 = \int_0^1 \binom{20}{14} p^{14}(1-p)^6 \, dp = \frac{1}{21}$. Quindi $B_{01} = 21 \binom{20}{14} 2^{-20} = 0.78$. Con probabilità a priori uguali, $P(M_0 \mid x) = \frac{0.78}{1.78} = 0.44$. I dati favoriscono $M_1$, ma solo leggermente.
:::

## Il paradosso di Lindley

Un fattore di Bayes e un [[p-value|valore p]] possono dire cose opposte. Lindley descrisse l'effetto nel 1957 [@lindley1957].

::: example ex:conj-lindley (Molte prove, un effetto piccolo)
In $n = 10\,000$ prove ci sono $k = 5100$ successi. La statistica $z = \frac{k - n/2}{\sqrt{n}/2} = 2.0$ dà il valore p bilaterale $0.046$, quindi un test al [[significance-level|livello]] del 5% rifiuta $p = \frac12$. Con la legge a priori uniforme sotto $M_1$, il calcolo dell'@ex:conj-bayes-factor-seeds dà
$$ B_{01} = (n + 1)\binom{n}{k}2^{-n} = 10.8 . $$
I dati favoriscono $p = \frac12$ per un fattore 10.8.
:::

Il paradosso ha una causa semplice. Sotto $M_1$, la legge a priori uniforme distribuisce la sua massa su $[0, 1]$ e gran parte di quella massa è su valori come $0.3$ o $0.8$ che i dati escludono. Il punto $\frac12$ ha previsto i dati meglio di questa media. Per la formula di Stirling, $B_{01} \approx \sqrt{\frac{2n}{\pi}} e^{-z^2/2}$ per un $z$ fisso. Quindi per un valore p fisso, $B_{01}$ cresce come $\sqrt n$, e un campione abbastanza grande rende qualsiasi valore p fisso un sostegno a $M_0$.

::: pitfall pit:conj-bayes-factor-prior (Un fattore di Bayes dipende dalla legge a priori)
Una legge a posteriori con una legge a priori piatta è spesso vicina alla verosimiglianza, e la legge a priori conta poco. Un fattore di Bayes è diverso: $m_1(x)$ è una media della verosimiglianza rispetto alla legge a priori, e una legge a priori più ampia la riduce. Una legge a priori impropria sotto $M_1$ rende $B_{01}$ dipendente da una costante arbitraria, e non si può usare.
:::

::: check chk:conj-large-samples
1. Nella dimostrazione della @prop:conj-concentration, quale fatto richiede la legge forte dei grandi numeri e quale richiede solo algebra?
2. Sotto $M_1$ dell'@ex:conj-bayes-factor-seeds, perché $m_1(x) = \frac{1}{21}$ per ogni $k$?
:::
