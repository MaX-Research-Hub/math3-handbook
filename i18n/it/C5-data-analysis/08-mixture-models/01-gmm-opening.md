---
title: Due tipi di eruzione
source: content/C5-data-analysis/08-mixture-models/01-gmm-opening.md
source_hash: "50e45e4b"
translator: agent
reviewed_by: ""
---

Scrivi $x_1, \dots, x_{299}$ per le attese della @fig:gmm-opening, in minuti. La loro media è 72.31 e la loro deviazione standard è 13.87, con divisore $n$. Un singolo modello normale $\mathcal{N}(\mu, \sigma^2)$ colloca il suo picco nella media, dove l'istogramma ha una valle. La sua log-verosimiglianza al massimo è $-1210.49$.

## Un modello con una categoria nascosta

Ogni eruzione $i$ ha un tipo $z_i \in \{1, 2\}$ e i tipi di eruzioni diverse sono indipendenti con $P(z_i = j) = \pi_j$. Dato il tipo $j$, l'attesa $x_i$ è normale con media $\mu_j$ e varianza $\sigma_j^2$. Per la legge delle probabilità totali, l'attesa ha quindi densità
$$ f(x) = \pi_1 \, f(x; \mu_1, \sigma_1^2) + \pi_2 \, f(x; \mu_2, \sigma_2^2) , $$ {#eq:gmm-two}
dove $f(x; \mu, \sigma^2)$ è la densità normale. Il modello ha cinque parametri: un peso, poiché $\pi_2 = 1 - \pi_1$, due medie e due varianze.

L'adattamento a massima verosimiglianza dell'@eq:gmm-two sui 299 tempi di attesa è
$$ \pi_1 = 0.3076 , \quad \mu_1 = 54.20 , \quad \sigma_1 = 4.95 , \qquad \pi_2 = 0.6924 , \quad \mu_2 = 80.36 , \quad \sigma_2 = 7.51 . $$
La sua log-verosimiglianza è $-1157.54$, superiore di $52.95$ a quella della normale singola, al costo di tre parametri in più.

Il tipo è una proprietà del modello, e i dati non lo mostrano mai. Azzalini e Bowman hanno studiato come le soste e le durate di eruzioni successive dipendano l'una dall'altra [@azzalini1990], e i due tipi sono una sintesi approssimata di quella dipendenza.

## Due problemi facili e uno difficile

Con le classi note, il problema si riduce a due campioni normali e le stime di P2 si applicano a ciascuno.

Con parametri noti, la formula di Bayes dà la probabilità che l'eruzione $i$ sia di tipo 1, noto il suo tempo di attesa:
$$ P(z_i = 1 \mid x_i) = \frac{\pi_1 \, f(x_i; \mu_1, \sigma_1^2)}{\pi_1 \, f(x_i; \mu_1, \sigma_1^2) + \pi_2 \, f(x_i; \mu_2, \sigma_2^2)} . $$
Per i parametri stimati e un'attesa di 65 minuti, questa probabilità vale 0.336.

Il problema reale non ha né i tipi né i parametri. L'algoritmo EM alterna tra i due problemi facili, e la @sec:gmm-em dimostra che ogni ciclo aumenta la verosimiglianza.

::: check chk:gmm-opening
1. Nel modello dell'@eq:gmm-two con i valori adattati, quale frazione delle eruzioni ha un'attesa del tipo lungo?
2. Perché una singola curva normale approssima male le attese, pur avendo la media e la varianza giuste?
3. Un'attesa di 54 minuti si trova nella media del tipo breve. La probabilità che provenga dal tipo breve è uguale a 1? Perché sì o perché no?
:::
