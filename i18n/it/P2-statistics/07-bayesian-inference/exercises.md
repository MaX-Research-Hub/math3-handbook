---
title: "Esercizi"
source: content/P2-statistics/07-bayesian-inference/exercises.md
source_hash: "04e75a0f"
translator: agent
reviewed_by: ""
---

::: exercise exr:conj-beta-data {level=1}
Lan segue 25 pazienti con un nuovo medicinale e 7 di loro riferiscono un mal di testa. La sua legge a priori per il tasso $p$ è $\operatorname{Beta}(1, 4)$. Trova la legge a posteriori, il suo valore medio e la sua moda, e confrontali con lo stimatore di massima verosimiglianza.
:::

::: exercise exr:conj-weights {level=1}
Una legge a priori $\operatorname{Beta}(6, 4)$ riceve 30 successi su 40 prove. Scrivi la media della legge a posteriori come media pesata della media della legge a priori e di $\frac kn$. Quante prove fanno sì che il peso dei dati sia 0.95?
:::

::: exercise exr:conj-gamma-rate {level=1}
Tom conta le email che arrivano in cinque ore: 3, 5, 2, 4 e 6. Modella i conteggi come una legge di Poisson con tasso $\lambda$ per ora e prende la legge a priori $\operatorname{Gamma}(4, 1)$. Trova la legge a posteriori, il suo valore medio e la sua deviazione standard.
:::

::: exercise exr:conj-bus-more {level=1}
Lan dell'@ex:conj-bus misura altri 5 intervalli, con somma 30 minuti. Aggiorna la sua legge a posteriori $\operatorname{Gamma}(12, 105)$ e trova il nuovo valore medio della legge a posteriori e la deviazione standard di $\lambda$. Verifica che il risultato sia lo stesso di un solo aggiornamento dalla legge a priori $\operatorname{Gamma}(2, 20)$ con tutti i 15 intervalli.
:::

::: exercise exr:conj-normal-posterior {level=2}
Sara pesa un campione con una bilancia con errore normale di deviazione standard 2 mg. La sua legge a priori per il peso vero è $\operatorname{N}(20, 1)$ mg. Quattro letture hanno media 22.5 mg.

1. Trova la legge a posteriori e un intervallo di credibilità al 95%.
2. Quante letture rendono la deviazione standard della legge a posteriori al più 0.2 mg, indipendentemente dalle letture?
:::

::: exercise exr:conj-equal-tailed {level=2}
1. Sia $p \sim \operatorname{Beta}(a, b)$. Dimostra che $\frac{b\,p}{a(1 - p)}$ ha legge $F(2a, 2b)$. (Scrivi $p = \frac{U}{U + V}$ con $U \sim \operatorname{Gamma}(a, 1)$ e $V \sim \operatorname{Gamma}(b, 1)$ indipendenti.)
2. Kenji osserva 4 successi su 10 prove, con la legge a priori uniforme. Usa la parte 1 e i valori $F_{10, 14, 0.025} = 3.147$ e $F_{14, 10, 0.025} = 3.550$ per trovare l'intervallo al 95% a code uguali.
:::

::: exercise exr:conj-predictive-prob {level=2}
Nel @pit:conj-succession-zero, 30 pazienti non hanno avuto effetti collaterali e la legge a posteriori è $\operatorname{Beta}(1, 31)$. Trova la probabilità predittiva che anche i prossimi 10 pazienti non ne abbiano. Confrontala con la risposta che si ottiene sostituendo $\hat p = 0$.
:::

::: exercise exr:conj-odds {level=2}
La legge a posteriori di $p$ è $\operatorname{Beta}(a, b)$ con $b > 1$.

1. Dimostra che $E\big(\frac{p}{1-p} \bigm| x\big) = \frac{a}{b - 1}$.
2. Per la legge $\operatorname{Beta}(16, 8)$ di Minh, confronta questo valore medio a posteriori della quota con la quota $\frac{E(p \mid x)}{1 - E(p \mid x)}$ della media a posteriori.
3. Dai l'intervallo al 95% a code uguali per il logaritmo della quota $\ln\frac{p}{1-p}$ a partire dall'intervallo dell'@ex:conj-odds.
:::

::: exercise exr:conj-median {level=2}
Dimostra la @prop:conj-posterior-median. (Per $a < c$, confronta $|\theta - c| - |\theta - a|$ con $c - a$ nelle tre parti $\theta \le a$, $a < \theta < c$ e $\theta \ge c$.)
:::

::: exercise exr:conj-jeffreys-poisson {level=2}
Per il modello di Poisson, $I(\lambda) = \frac1\lambda$. Trova la legge a priori di Jeffreys e la legge a posteriori dopo i conteggi $x_1, \dots, x_n$ con somma $s$. Dimostra che la legge a posteriori è propria per ogni $s$, a differenza della legge a posteriori del @pit:conj-improper-posterior.
:::

::: exercise exr:conj-bus-predictive {level=2}
Siano i tempi di attesa $\operatorname{Exp}(\lambda)$ e sia la legge a posteriori di $\lambda$ pari a $\operatorname{Gamma}(a, b)$, come nell'@ex:conj-bus.

1. Dimostra che la densità predittiva del prossimo tempo di attesa è $\frac{a b^a}{(b + t)^{a+1}}$ per $t > 0$.
2. Dimostra che il suo valore atteso è $\frac{b}{a - 1}$ per $a > 1$.
3. Per la densità a posteriori di Lan $\operatorname{Gamma}(12, 105)$, confronta questo valore atteso con $\frac{1}{E(\lambda \mid x)}$ e con la media campionaria degli intervalli $8.5$ minuti.
:::

::: exercise exr:conj-expfam {level=3}
1. Dimostra il @thm:conj-expfam-conjugate.
2. Per il modello di Bernoulli con $\eta = \ln\frac{p}{1-p}$ e $A(\eta) = \ln(1 + e^\eta)$, cambia variabile da $\eta$ a $p$ nella legge a priori $\pi(\eta \mid \nu, n_0)$ e mostra che $p \sim \operatorname{Beta}(\nu, n_0 - \nu)$. Per quali $(\nu, n_0)$ è propria?
:::

::: exercise exr:conj-normal-gamma-proof {level=3}
Dimostra la parte 1 del @thm:conj-normal-gamma. (Usa $\kappa_0(\mu - \mu_0)^2 + n(\mu - \bar x)^2 = \kappa_n(\mu - \mu_n)^2 + \frac{\kappa_0 n}{\kappa_n}(\bar x - \mu_0)^2$.)
:::

::: exercise exr:conj-concentration {level=3}
Enuncia e dimostra l'analogo della @prop:conj-concentration per dati Poisson($\lambda_0$) e una legge a priori $\operatorname{Gamma}(a, b)$.
:::

::: exercise exr:conj-flat-logit {level=3}
1. Sia $p \sim \operatorname{Unif}(0, 1)$. Dimostra che $\eta = \ln\frac{p}{1-p}$ ha densità $\frac{e^\eta}{(1 + e^\eta)^2}$ su $\mathbb{R}$. Questa legge a priori è piatta?
2. Sia $p \sim \operatorname{Beta}(\frac12, \frac12)$. Trova la densità di $\eta$ e verifica la @prop:conj-jeffreys-invariant con $I(\eta) = \frac{e^\eta}{(1 + e^\eta)^2}$.
:::

::: exercise exr:conj-unbiased-bayes {level=3}
Sia $\delta(X) = E(\theta \mid X)$ con $E\theta^2 < \infty$ e supponi che $\delta$ sia non distorto: $E(\delta(X) \mid \theta) = \theta$. Calcola $E(\delta(X)\theta)$ in due modi, con la regola della torre condizionando prima a $X$ e poi a $\theta$, e mostra che il rischio di Bayes $E(\delta(X) - \theta)^2$ è 0.
:::

::: exercise exr:conj-bayes-essay {level=4 source=bayes1763}
Nel saggio di Bayes, si lancia una palla $W$ su un tavolo piano e la sua posizione $p$ lungo un lato è uniforme su $[0, 1]$. Poi si lancia una seconda palla $n$ volte e ogni lancio si ferma a sinistra di $W$ con probabilità $p$, in modo indipendente.

1. Sia $K$ il numero di lanci a sinistra. Dimostra che $P(K = k) = \frac{1}{n+1}$ per $k = 0, \dots, n$.
2. Dimostra che, dato $K = k$, la posizione $p$ ha legge $\operatorname{Beta}(k + 1, n - k + 1)$.
3. Bayes ragionò in senso inverso: se, prima di qualsiasi lancio, ogni $k$ è ugualmente probabile, allora la legge a priori uniforme è quella giusta. Dimostra che una legge a priori con $P(K = k) = \frac{1}{n+1}$ per ogni $n$ e $k$ ha tutti i momenti uguali a quelli della legge uniforme, e concludi che è uniforme.
:::

::: exercise exr:conj-jeffreys-essay {level=4 source=jeffreys1946}
L'articolo di Jeffreys estende la regola a più parametri con $\pi(\theta) \propto \sqrt{\det I(\theta)}$.

1. Per $\operatorname{N}(\mu, \sigma^2)$ con tutti e due i parametri ignoti, mostra che $\det I(\mu, \sigma) = \frac{2}{\sigma^4}$, quindi la regola dà $\pi(\mu, \sigma) \propto \frac{1}{\sigma^2}$.
2. Dimostra che questa legge a priori dà $\frac{\mu - \bar x}{\sqrt{q}/n} \sim t(n)$, con $q = \sum_i(x_i - \bar x)^2$. Confronta l'intervallo con l'intervallo $t$ che la legge a priori $\frac1\sigma$ dà nel @cor:conj-flat-t.
:::

::: exercise exr:conj-lindley {level=4 source=lindley1957}
Nel contesto dell'@ex:conj-lindley, sia $k = \frac n2 + \frac z2 \sqrt n$ per un $z$ fissato.

1. Usa l'approssimazione normale della probabilità binomiale $\binom nk 2^{-n}$ per mostrare che $B_{01} \approx \sqrt{\frac{2n}{\pi}} e^{-z^2/2}$.
2. Per $z = 1.96$, trova il valore di $n$ per cui $B_{01} \approx 1$. Spiega la frase «un valore p fisso significa meno evidenza con un campione più grande».
:::

::: exercise exr:conj-compute-hpd {level=3 compute=true}
(Al computer)

1. Sia $\pi$ una densità continua e sia $C = \{\theta : \pi(\theta) \ge c\}$ con probabilità $1 - \alpha$. Dimostra che ogni insieme $D$ con $P(\theta \in D) \ge 1 - \alpha$ ha lunghezza maggiore o uguale a quella di $C$. (Confronta $\pi$ su $C \setminus D$ e su $D \setminus C$.)
2. Programma l'@alg:conj-hpd. Trova gli intervalli HPD al 90% e al 95% di $\operatorname{Beta}(3, 11)$ e di $\operatorname{Gamma}(124, 202)$ e confrontali con gli intervalli a code uguali. Verifica che le densità ai due estremi coincidano.
:::

## Approfondimento

- Due medici con a priori diversi osservano lo stesso studio clinico. Quando dovrebbero concordare sulle loro leggi a posteriori e cosa dovrebbero riportare quando non lo fanno?
- Un intervallo di credibilità e un intervallo di confidenza danno gli stessi numeri per i dati sul sonno. Ha importanza quale lettura usi in un articolo?
- Un ente regolatore dovrebbe accettare uno studio clinico su un farmaco analizzato con una legge a priori informativa?
