---
title: "Beta e binomiale"
source: content/P2-statistics/07-bayesian-inference/02-conj-beta-binomial.md
source_hash: "84879d3b"
translator: agent
reviewed_by: ""
---

Per una probabilità $p$, le leggi beta della @def:beta-law sono una famiglia flessibile di leggi a priori su $[0, 1]$. Scrivi $\operatorname{Beta}(a, b)$ con $a, b > 0$, per riservare $\alpha$ ai livelli. La legge ha media $\frac{a}{a+b}$ e varianza $\frac{ab}{(a+b)^2(a+b+1)}$. Con una legge a priori beta e dati binomiali, la legge a posteriori è di nuovo una legge beta.

::: theorem thm:conj-beta-binomial (Legge a priori beta, dati binomiali)
Sia $p \sim \operatorname{Beta}(a, b)$ e sia $K$ dato $p$ con legge $\operatorname{Bin}(n, p)$. Dato $K = k$, la legge a posteriori di $p$ è $\operatorname{Beta}(a + k, b + n - k)$. Lo stesso vale per $n$ prove di Bernoulli($p$) indipendenti con $k$ successi, in qualsiasi ordine.
:::

::: proof
Per l'@eq:conj-proportional, per $0 < p < 1$,
$$ \pi(p \mid k) \propto p^{a-1}(1-p)^{b-1} \cdot \binom{n}{k} p^k (1-p)^{n-k} \propto p^{a+k-1}(1-p)^{b+n-k-1} . $$
Il secondo membro è la densità beta con parametri $a + k$ e $b + n - k$, a meno di una costante. Due densità proporzionali sono uguali, poiché l'integrale di tutte e due è 1. Una sequenza di prove di Bernoulli con $k$ successi ha verosimiglianza $p^k(1-p)^{n-k}$, che differisce da quella binomiale per il fattore $\binom nk$.
:::

::: lean thm:conj-beta-binomial
:::

L'aggiornamento somma il numero di successi a $a$ e il numero di insuccessi a $b$. Quindi $a$ e $b$ funzionano come conteggi di successi e insuccessi precedenti, e $a + b$ è il peso della legge a priori espresso in unità di osservazioni. La legge a priori $\operatorname{Beta}(1, 1)$ è uniforme e conta come due osservazioni, una di ogni tipo.

::: example ex:conj-seeds (Semi di Minh)
La legge a priori di Minh è $\operatorname{Beta}(2, 2)$, con media $\frac12$: Minh ritiene che un tasso vicino a $\frac12$ sia più probabile di un tasso vicino a 0 o 1. Dopo 14 semi germogliati su 20, la legge a posteriori è $\operatorname{Beta}(16, 8)$ (@fig:conj-opening). La sua media è $\frac{16}{24} = 0.667$, la sua moda è $\frac{15}{22} = 0.682$ e la sua deviazione standard è $0.094$. La deviazione standard della legge a priori era $0.224$.
:::

::: proposition prop:conj-posterior-mean-weights (La media a posteriori è una media pesata)
Nel @thm:conj-beta-binomial, la media a posteriori è
$$ E(p \mid k) = \frac{a + k}{a + b + n} = w_n \frac{k}{n} + (1 - w_n) \frac{a}{a + b} , \qquad w_n = \frac{n}{a + b + n} . $$
:::

::: proof
Scrivi $a + k = n \cdot \frac{k}{n} + (a + b) \cdot \frac{a}{a+b}$ e dividi per $a + b + n$.
:::

::: lean prop:conj-posterior-mean-weights
:::

La media a posteriori si trova tra la stima di massima verosimiglianza $\frac kn$ e la media della legge a priori, e i dati ricevono il peso $w_n$. Nell'@ex:conj-seeds, $w_{20} = \frac{20}{24}$ e $0.667 = \frac{5}{6} \cdot 0.7 + \frac16 \cdot 0.5$. Al crescere di $n$, $w_n \to 1$, e la legge a priori conta sempre meno (@fig:conj-weights). La varianza a posteriori è al più $\frac{1}{4(a + b + n + 1)}$, quindi tende a 0. La @sec:conj-large-samples trasforma questi due fatti in una dimostrazione che la legge a posteriori si concentra sul vero $p$.

::: figure fig:conj-weights {fig=p2-conj-weights width=0.8}
Lanci simulati con il vero $p = 0.3$ e la legge a priori $\operatorname{Beta}(10, 10)$. La media a posteriori (linea continua) parte dalla media della legge a priori 0.5 e si avvicina alla proporzione corrente $\frac kn$ (punti). Il peso $w_n = \frac{n}{n + 20}$ dei dati è $\frac12$ a $n = 20$ e $0.91$ a $n = 200$. La fascia mostra la media a posteriori più e meno due deviazioni standard a posteriori.
:::

## Aggiornare un'osservazione alla volta

Supponi che i dati arrivino in due parti, prima $x$ e poi $y$, indipendenti dato $\theta$. Puoi trovare la legge a posteriori da tutti i dati in una volta sola. Puoi anche trovare prima $\pi(\theta \mid x)$ e usarla come legge a priori per $y$.

::: proposition prop:conj-sequential (Aggiornamento sequenziale)
Se $X$ e $Y$ sono indipendenti dato $\theta$, allora
$$ \pi(\theta \mid x, y) \propto \pi(\theta \mid x) \, f(y \mid \theta) . $$
Quindi la legge a posteriori dopo $y$, con legge a priori $\pi(\cdot \mid x)$, è la legge a posteriori dopo $(x, y)$ con legge a priori $\pi$.
:::

::: proof
Per l'indipendenza $f(x, y \mid \theta) = f(x \mid \theta) f(y \mid \theta)$. Quindi $\pi(\theta \mid x, y) \propto \pi(\theta) f(x \mid \theta) f(y \mid \theta) \propto \pi(\theta \mid x) f(y \mid \theta)$, poiché $\pi(\theta \mid x)$ è $\pi(\theta) f(x \mid \theta)$ diviso per una costante.
:::

::: lean prop:conj-sequential
:::

Con la legge a priori beta, ogni successo aggiunge 1 a $a$ e ogni insuccesso aggiunge 1 a $b$. Dopo tutte le prove, l'ordine non conta. La legge a posteriori di ieri è la legge a priori di oggi, e chi aggiorna ogni giorno arriva alla stessa legge di chi aspetta tutti i dati. La @fig:conj-sequential mostra la legge a posteriori dopo 0, 1, 5, 20 e 100 lanci.

::: figure fig:conj-sequential {fig=p2-conj-sequential width=0.8}
La legge a posteriori per la probabilità $p$ di testa di una moneta simulata con il vero $p = 0.6$, a partire dalla legge a priori uniforme. Dopo 0, 1, 5, 20 e 100 lanci la legge a posteriori è $\operatorname{Beta}(1, 1)$, $\operatorname{Beta}(2, 1)$, $\operatorname{Beta}(4, 3)$, $\operatorname{Beta}(13, 9)$ e $\operatorname{Beta}(61, 41)$. Ogni curva è più stretta della precedente, e l'ultima ha deviazione standard 0.048.
:::

## La regola di successione

Qual è la probabilità che la prossima prova abbia successo? Dato $p$, vale $p$. Dati i dati, si fa la media rispetto alla legge a posteriori: $P(\text{successo} \mid k) = E(p \mid k)$, per la legge della probabilità totale.

::: proposition prop:conj-rule-of-succession (Regola di successione di Laplace)
Con la legge a priori uniforme, dopo $k$ successi su $n$ prove indipendenti, la probabilità che la prova $n + 1$ abbia successo è $\frac{k + 1}{n + 2}$.
:::

::: proof
La legge a posteriori è $\operatorname{Beta}(k + 1, n - k + 1)$, con media $\frac{k+1}{n+2}$. Dato $p$ e i dati, la prova $n + 1$ ha successo con probabilità $p$, quindi la probabilità predittiva è $\int_0^1 p \, \pi(p \mid k) \, dp = E(p \mid k)$.
:::

::: lean prop:conj-rule-of-succession
:::

Dopo 14 semi germogliati su 20, la regola dà $\frac{15}{22} = 0.682$. Dopo $n$ successi su $n$ prove, dà $\frac{n+1}{n+2}$, non 1. La memoria di Laplace del 1774 risolve questo problema per estrazioni da un'urna con proporzione ignota di gettoni bianchi [@laplace1774; @stigler1986, Capitolo 3]. La regola suppone una legge a priori uniforme, e vale solo quanto quell'ipotesi.

::: pitfall pit:conj-succession-zero (Zero successi non significa probabilità nulla)
Un nuovo farmaco non provoca nessun effetto collaterale in 30 pazienti. La stima $\hat p = 0$ dice che il rischio è 0. La regola di successione dà $\frac{1}{32}$, e la legge a posteriori $\operatorname{Beta}(1, 31)$ dà $P(p > 0.05 \mid \text{dati}) = 0.95^{31} = 0.20$. Trenta risultati senza effetti non dimostrano che il rischio sia piccolo.
:::

::: check chk:conj-beta-binomial
1. Una legge a priori $\operatorname{Beta}(3, 7)$ riceve 8 successi su 10 prove. Dai la legge a posteriori, la sua media e il peso $w_n$.
2. Perché l'ordine di successi e insuccessi non cambia la legge a posteriori?
:::
