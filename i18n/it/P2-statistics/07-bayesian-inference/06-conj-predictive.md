---
title: "Previsione"
source: content/P2-statistics/07-bayesian-inference/06-conj-predictive.md
source_hash: "9f1e732f"
translator: agent
reviewed_by: ""
---

Spesso ci interessa meno $\theta$ che le prossime osservazioni. Minh vuole sapere quanti dei suoi prossimi 10 semi germoglieranno. Dato $\theta$, il modello risponde. Poiché $\theta$ è incerto, si fa la media del modello rispetto alla legge a posteriori.

::: definition def:conj-predictive (Legge predittiva a posteriori)
Sia $Y$ una nuova osservazione, indipendente da $X$ dato $\theta$, con funzione di massa o di densità $g(y \mid \theta)$. La **legge predittiva a posteriori** di $Y$ ha funzione di massa o di densità
$$ p(y \mid x) = \int_\Theta g(y \mid \theta) \, \pi(\theta \mid x) \, d\theta . $$
:::

::: lean def:conj-predictive
:::

Questa è la legge di $Y$ dato $X = x$ rispetto alla legge congiunta di $(\theta, X, Y)$. La regola di successione (@prop:conj-rule-of-succession) è il caso di una sola prova di Bernoulli.

::: proposition prop:conj-beta-binomial-predictive (La legge beta-binomiale)
Sia la legge a posteriori $\operatorname{Beta}(a, b)$ e sia $Y$ dato $p$ con legge $\operatorname{Bin}(m, p)$. Allora per $j = 0, \dots, m$,
$$ P(Y = j \mid x) = \binom{m}{j} \frac{\mathrm{B}(a + j, b + m - j)}{\mathrm{B}(a, b)} . $$
Questa è la **legge beta-binomiale** $\operatorname{BetaBin}(m, a, b)$. La sua media è $\frac{ma}{a+b}$ e la sua varianza è $m \frac{ab}{(a+b)^2} \frac{a + b + m}{a + b + 1}$.
:::

::: proof
Per definizione,
$$ P(Y = j \mid x) = \int_0^1 \binom mj p^j (1-p)^{m-j} \frac{p^{a-1}(1-p)^{b-1}}{\mathrm{B}(a, b)} \, dp = \binom mj \frac{\mathrm{B}(a + j, b + m - j)}{\mathrm{B}(a, b)} , $$
poiché l'integrale di $p^{a+j-1}(1-p)^{b+m-j-1}$ è $\mathrm{B}(a + j, b + m - j)$. Dato $p$, $Y$ ha media $mp$ e varianza $mp(1-p)$. Per la regola della torre, $E(Y \mid x) = m E(p \mid x) = \frac{ma}{a+b}$. Per la legge della varianza totale, $\operatorname{Var}(Y \mid x) = m E(p(1-p) \mid x) + m^2 \operatorname{Var}(p \mid x)$. Con $E(p(1-p)) = \frac{ab}{(a+b)(a+b+1)}$ e $\operatorname{Var} p = \frac{ab}{(a+b)^2(a+b+1)}$, si ottiene la varianza indicata.
:::

::: lean prop:conj-beta-binomial-predictive
:::

La varianza ha il fattore $\frac{a+b+m}{a+b+1} > 1$ rispetto a una legge binomiale con $p = \frac{a}{a+b}$. La dispersione aggiuntiva deriva dall'incertezza su $p$. Per $a + b \to \infty$ a media fissa, il fattore tende a 1 e la legge predittiva tende alla legge binomiale.

::: example ex:conj-next-seeds (I dieci semi successivi)
Con la legge a posteriori $\operatorname{Beta}(16, 8)$, il numero $Y$ di semi germogliati su 10 nuovi ha legge $\operatorname{BetaBin}(10, 16, 8)$. La sua media è $6.67$ e la sua varianza è $3.02$. La legge binomiale $\operatorname{Bin}(10, 0.7)$ nella stima di massima verosimiglianza ha varianza $2.10$. La probabilità che ne germoglino almeno 8 è $0.339$ sotto la legge predittiva e $0.383$ sotto la legge binomiale. La legge predittiva mette più massa in tutte e due le code (@fig:conj-predictive).
:::

::: figure fig:conj-predictive {fig=p2-conj-predictive width=0.8}
Il numero di semi germogliati su 10 nuovi. Barre scure: la legge predittiva $\operatorname{BetaBin}(10, 16, 8)$. Barre chiare: la legge binomiale $\operatorname{Bin}(10, 0.7)$ ottenuta sostituendo la stima. La legge predittiva è più larga, con più massa da 0 a 4 e meno su 7 e 8.
:::

## Previsione normale

Nel @thm:conj-normal-normal, sia il nuovo valore $Y = \mu + \varepsilon$, con $\varepsilon \sim \operatorname{N}(0, \sigma^2)$ indipendente da $\mu$ e dai dati. Dati i dati, $\mu \sim \operatorname{N}(\mu_n, \tau_n^2)$, e la somma di due variabili normali indipendenti è normale. Quindi
$$ Y \mid x \sim \operatorname{N}(\mu_n, \, \sigma^2 + \tau_n^2) . $$
Le due varianze si sommano: $\sigma^2$ per il rumore del nuovo valore e $\tau_n^2$ per l'incertezza su $\mu$. Per il prossimo sacco di riso di Ana (@ex:conj-rice), la deviazione standard predittiva è $\sqrt{16 + 1.485} = 4.18$ g, e $1003.51 \pm 8.20$ g contiene il prossimo sacco con probabilità 0.95. Questo è un [[prediction-interval|intervallo di previsione]]. Per $n \to \infty$, $\tau_n^2 \to 0$ e l'intervallo tende a $\mu \pm 1.96\sigma$.

## Previsione esponenziale

Per gli autobus di Lan (@ex:conj-bus), sia $Y$ il prossimo intervallo. Dato $\lambda$, $P(Y > t \mid \lambda) = e^{-\lambda t}$. Fai la media rispetto alla legge a posteriori $\operatorname{Gamma}(a, b)$:
$$ P(Y > t \mid x) = \int_0^\infty e^{-\lambda t} \frac{b^a}{\Gamma(a)} \lambda^{a-1} e^{-b\lambda} \, d\lambda = \Big(\frac{b}{b + t}\Big)^a . $$
Con $a = 12$ e $b = 105$, la probabilità di un'attesa più lunga di 15 minuti è $\big(\frac{105}{120}\big)^{12} = 0.201$. La legge con parametro sostituito $\operatorname{Exp}(0.118)$ dà $e^{-15 \cdot 10/85} = 0.171$. La coda predittiva è più pesante, come per i semi: l'incertezza su $\lambda$ rende le attese lunghe più probabili (@fig:conj-bus). La coda decade come una potenza di $t$ e non come un'esponenziale, quindi la legge con parametro sostituito sottostima di più le attese lunghe.

::: figure fig:conj-bus {fig=p2-conj-bus width=0.8}
La probabilità $P(Y > t)$ di un'attesa più lunga di $t$ minuti per il prossimo autobus di Lan, su scala logaritmica. La legge predittiva $\big(\frac{105}{105 + t}\big)^{12}$ (linea piena) si allontana dalla legge con parametro sostituito $e^{-10t/85}$ (tratteggiata), una retta. Per $t = 15$ le due probabilità sono $0.201$ e $0.171$; per $t = 60$ sono $0.0044$ e $0.0009$.
:::

## Controllare il modello

La legge predittiva mette anche il modello alla prova. Se i dati sembrano diversi da dati tipici della legge predittiva, il modello o la legge a priori è sospetto. Per i calci di cavallo, lo stesso calcolo della @prop:conj-beta-binomial-predictive, con l'integrale gamma, dà la legge predittiva dei morti in un anno-corpo: $P(Y = j \mid x) = \frac{\Gamma(a + j)}{\Gamma(a) \, j!} \big(\frac{b}{b+1}\big)^a \big(\frac{1}{b+1}\big)^j$ con $a = 124$ e $b = 202$, una legge binomiale negativa. Sotto la legge a posteriori $\operatorname{Gamma}(124, 202)$, 200 anni-corpo darebbero in media questi numeri di anni-corpo con $j$ morti:

| $j$ | 0 | 1 | 2 | 3 | 4 | 5 o più |
| --- | --- | --- | --- | --- | --- | --- |
| osservato | 109 | 65 | 22 | 3 | 1 | 0 |
| previsto | 108.4 | 66.2 | 20.4 | 4.2 | 0.7 | 0.1 |

L'accordo è buono e il modello di Poisson supera questa verifica. Un [[goodness-of-fit-test|test di adattamento]] vero e proprio è l'argomento della @sec:hyt-chi-squared. Nota che gli stessi dati sono stati usati per adattare e per verificare, quindi la verifica è leggera: scopre un adattamento molto cattivo, non piccole differenze.

::: check chk:conj-predictive
1. Qual è la probabilità predittiva che tutti i prossimi 10 semi di Minh germoglino? Confrontala con $0.7^{10}$.
2. Perché la varianza predittiva nel modello normale è maggiore di $\sigma^2$?
:::
