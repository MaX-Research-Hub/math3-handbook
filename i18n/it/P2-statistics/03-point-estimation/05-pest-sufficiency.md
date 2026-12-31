---
title: Sufficienza
source: content/P2-statistics/03-point-estimation/05-pest-sufficiency.md
source_hash: "fe11ae74"
translator: agent
reviewed_by: ""
---

Lan lancia una moneta 5 volte e registra la successione 0, 1, 0, 0, 1, dove 1 indica testa. L'ordine dei risultati le dice qualcosa su $p$, oppure basta il numero di teste? La probabilità della successione è $p^2(1 - p)^3$. Ognuna delle $\binom52 = 10$ successioni con due teste ha la stessa probabilità, e la @fig:pest-sufficiency le mostra tutte. Quindi, dato che ci sono due teste, ognuna delle 10 successioni ha probabilità condizionata
$$ \frac{p^2 (1 - p)^3}{10 \, p^2 (1 - p)^3} = \frac{1}{10} , $$
qualunque sia $p$. Una volta che Lan conosce il conteggio, l'ordine è puro caso con una legge nota. Non può portare informazioni su $p$.

::: figure fig:pest-sufficiency {fig=p2-pest-sufficiency width=0.75}
Le dieci successioni di cinque prove di Bernoulli con somma 2. Un quadrato pieno è un 1. Ogni successione ha probabilità $p^2(1 - p)^3$, quindi, dato il totale, le dieci successioni sono ugualmente probabili per ogni $p$.
:::

## Statistiche sufficienti

::: definition def:pest-sufficient (Statistica sufficiente)
Sia $\{P_\theta : \theta \in \Theta\}$ un modello per i dati $X$. Una statistica $T = t(X)$ è **sufficiente** per $\theta$ quando la legge condizionata di $X$ dato $T$ è la stessa per tutti i $\theta$. Per un modello discreto questo significa che
$$ P_\theta(X = x \mid T = s) \quad \text{non dipende da } \theta , $$
per ogni $x$ e ogni $s$ con $P_\theta(T = s) > 0$. In generale significa che per ogni evento $B$ esiste una funzione $q_B$ tale che $P_\theta(X \in B \mid T) = q_B(T)$ per ogni $\theta$ (@def:conditional-expectation).
:::

::: lean def:pest-sufficient
:::

Ecco un modo per vedere cosa dà la definizione. Supponi che Minh conservi solo il valore $T = s$ e scarti i dati. Poiché la legge condizionata di $X$ dato $T = s$ non dipende da $\theta$, può estrarre con un computer un nuovo insieme di dati $X'$, senza conoscere $\theta$. Allora $X'$ ha la stessa legge congiunta di $X$, per ogni $\theta$:
$$ P_\theta(X' = x) = \sum_s P_\theta(T = s) \, P(X = x \mid T = s) = P_\theta(X = x) . $$
Qualsiasi stimatore calcolato da $X$ ha la stessa legge quando viene calcolato da $X'$. Quindi non si è perso nulla di utile per l'inferenza su $\theta$. La @sec:pest-rao-blackwell trasforma questo in un metodo per migliorare gli stimatori.

L'insieme completo dei dati $X$ è sempre sufficiente, con $T = X$. L'interesse è per le statistiche che riducono i dati, come una somma al posto di $n$ valori. Se $T$ è sufficiente e $T = \phi(T')$ per un'altra statistica $T'$, allora anche $T'$ è sufficiente. In particolare una funzione biunivoca di una statistica sufficiente è sufficiente: $\bar X_n$ è buono quanto $\sum_i X_i$.

::: example ex:pest-poisson-sufficient
Siano $X_1, \dots, X_n$ indipendenti con legge $\operatorname{Poisson}(\lambda)$ e $T = X_1 + \dots + X_n$. Per il @thm:jd-poisson-sum, $T$ ha legge $\operatorname{Poisson}(n\lambda)$. Se $x_1 + \dots + x_n = s$,
$$ P_\lambda(X = x \mid T = s) = \frac{\prod_i e^{-\lambda} \lambda^{x_i} / x_i!}{e^{-n\lambda} (n\lambda)^s / s!} = \frac{s!}{x_1! \cdots x_n!} \Big( \frac1n \Big)^s . $$
Questo non dipende da $\lambda$, quindi $T$ è sufficiente. Dato il totale, i conteggi sono distribuiti sulle $n$ osservazioni come $s$ palline lanciate a caso in $n$ scatole.
:::

## Il teorema di fattorizzazione

Calcolare una legge condizionata richiede lavoro. Il teorema seguente trova le statistiche sufficienti guardando la funzione di massa o la densità congiunta.

::: theorem thm:pest-factorization (Teorema di fattorizzazione)
Supponi che il modello abbia funzioni di massa $f(x; \theta)$ su uno spazio campionario numerabile. Una statistica $T = t(X)$ è sufficiente per $\theta$ se e solo se esistono funzioni $g$ e $h$ tali che
$$ f(x; \theta) = g\big(t(x); \theta\big) \, h(x) \qquad \text{per ogni } x \text{ e tutti } \theta . $$
Lo stesso vale per un modello con densità $f(x; \theta)$ su $\mathbb{R}^n$, con la condizione valida per quasi ogni $x$.
:::

::: proof
Dimostriamo il caso discreto. Supponi che $f$ si fattorizzi. Fissa $s$ e $\theta$ con $P_\theta(T = s) > 0$. Per $x$ con $t(x) \ne s$ la probabilità condizionata è 0. Per $x$ con $t(x) = s$,
$$ P_\theta(X = x \mid T = s) = \frac{f(x; \theta)}{\sum_{y : t(y) = s} f(y; \theta)} = \frac{g(s; \theta) h(x)}{g(s; \theta) \sum_{y : t(y) = s} h(y)} = \frac{h(x)}{\sum_{y : t(y) = s} h(y)} , $$
che non dipende da $\theta$. Quindi $T$ è sufficiente.

Viceversa, supponi che $T$ sia sufficiente e poni $q(x) = P_\theta(X = x \mid T = t(x))$, la stessa per tutti i $\theta$ con $P_\theta(T = t(x)) > 0$. Poni $g(s; \theta) = P_\theta(T = s)$ e $h(x) = q(x)$, con $h(x) = 0$ quando $P_\theta(T = t(x)) = 0$ per ogni $\theta$. Se $P_\theta(T = t(x)) > 0$, allora
$$ f(x; \theta) = P_\theta(X = x, \ T = t(x)) = P_\theta(T = t(x)) \, q(x) = g(t(x); \theta) \, h(x) . $$
Se $P_\theta(T = t(x)) = 0$, allora $f(x; \theta) = 0$ e $g(t(x); \theta) = 0$, quindi tutti e due i membri valgono 0.
:::

::: lean thm:pest-factorization
:::

Per le densità la dimostrazione richiede leggi condizionate rispetto a eventi di probabilità 0, e noi non la diamo. La fattorizzazione ci permette di leggere le statistiche sufficienti dalla formula della densità congiunta.

::: example ex:pest-factorization-cases
Scrivi la funzione di massa o di densità congiunta di un campione come prodotto, e raccogli i fattori che contengono $\theta$.

1. Bernoulli: $\prod_i p^{x_i} (1 - p)^{1 - x_i} = p^s (1 - p)^{n - s}$ con $s = \sum_i x_i$. Quindi $T = \sum_i X_i$ è sufficiente, con $h = 1$.
2. Normale con tutti e due i parametri incogniti:
$$ \prod_i \frac{1}{\sqrt{2\pi}\sigma} e^{-(x_i - \mu)^2/(2\sigma^2)} = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\sum_i x_i^2 - 2\mu \sum_i x_i + n\mu^2}{2\sigma^2} \Big) . $$
Questo dipende dai dati solo attraverso $(\sum_i x_i, \sum_i x_i^2)$, che è sufficiente. La coppia $(\bar X_n, S_n^2)$ è una funzione biunivoca di questa, quindi è sufficiente anch'essa.
3. Uniforme su $(0, \theta)$: $\prod_i \theta^{-1} 1\{0 < x_i < \theta\} = \theta^{-n} \, 1\{\max_i x_i < \theta\} \cdot 1\{\min_i x_i > 0\}$. I primi due fattori dipendono da $x$ solo attraverso il massimo, quindi $M_n$ è sufficiente. L'[[indicator-variable|indicatrice]] dell'evento $\{\max_i x_i < \theta\}$ porta l'informazione che $\theta$ deve superare ogni osservazione.
4. Esponenziale: $\prod_i \lambda e^{-\lambda x_i} = \lambda^n e^{-\lambda \sum_i x_i}$ per $x_i > 0$, quindi $\sum_i X_i$ è sufficiente.
:::

Il terzo caso spiega il risultato della @prop:pest-uniform-max. Lo stimatore $2\bar X_n$ usa la somma, che non è sufficiente nel modello uniforme, e ne paga il prezzo con un errore maggiore. Lo stimatore costruito dal massimo usa la statistica sufficiente.

::: check chk:pest-sufficiency
1. Siano $X_1, X_2$ di Bernoulli con parametro $p$. Dimostra che $X_1$ da sola non è sufficiente: trova $P_p(X = (1, 0) \mid X_1 = 1)$.
2. Usa il teorema di fattorizzazione per trovare una statistica sufficiente per il modello geometrico $P_p(X = k) = (1 - p)^{k-1}p$.
3. Per un campione normale con $\mu$ noto, trova una statistica sufficiente per $\sigma^2$ con una sola componente.
:::
