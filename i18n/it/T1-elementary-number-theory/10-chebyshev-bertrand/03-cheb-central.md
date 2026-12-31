---
title: Il coefficiente binomiale centrale
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/03-cheb-central.md
source_hash: "e19c3037"
translator: agent
reviewed_by: ""
---

Il numero $\binom{2n}{n}$ è l'elemento centrale della riga $2n$ del triangolo di Pascal. È un buon strumento per contare i numeri primi per due motivi. La sua grandezza è vicina a $4^n$ e i suoi fattori primi sono tutti al più $2n$, ognuno con un esponente piccolo.

::: proposition prop:cheb-central-bounds (Grandezza del coefficiente centrale)
Per ogni $n \geq 1$,
$$
\frac{4^n}{2n} \leq \binom{2n}{n} < 4^n .
$$
:::

::: proof
Per la formula del binomio (@thm:binomial-theorem), i $2n + 1$ numeri $\binom{2n}{k}$ hanno somma $(1 + 1)^{2n} = 4^n$. Sono tutti positivi, quindi $\binom{2n}{n} < 4^n$. Per la stima dal basso, unisci i due termini agli estremi $\binom{2n}{0} + \binom{2n}{2n} = 2$ in un solo termine. Restano $2n$ termini con somma $4^n$, e il più grande di essi è almeno la loro media $4^n/(2n)$. Il coefficiente più grande è $\binom{2n}{n}$, poiché $\binom{2n}{k + 1}/\binom{2n}{k} = (2n - k)/(k + 1) \geq 1$ per $k < n$. È inoltre almeno 2.
:::

Quindi $\log \binom{2n}{n}$ è compreso tra $n \log 4 - \log 2n$ e $n \log 4$. Per $n = 30$ le due stime sono $1.9 \cdot 10^{16}$ e $1.2 \cdot 10^{18}$, e $\binom{60}{30} = 118264581564861424$ è compreso tra loro.

## I suoi fattori primi

Per la formula di Legendre, l'esponente di $p$ in $\binom{2n}{n} = (2n)!/(n!)^2$ è
$$
v_p \binom{2n}{n} = \sum_{k \geq 1} \left( \left\lfloor \frac{2n}{p^k} \right\rfloor - 2 \left\lfloor \frac{n}{p^k} \right\rfloor \right) .
$$
Per $y$ reale, $\lfloor 2y \rfloor - 2\lfloor y \rfloor$ vale 0 oppure 1: vale 1 quando la parte frazionaria di $y$ è almeno $1/2$. Quindi ogni termine della somma è 0 oppure 1, e vale 0 quando $p^k > 2n$.

::: proposition prop:cheb-central-primes (Numeri primi nel coefficiente centrale)
Sia $n \geq 1$, sia $p$ un numero primo e sia $N = \binom{2n}{n}$.

1. $p^{v_p(N)} \leq 2n$. In particolare, ogni fattore primo di $N$ è al più $2n$.
2. Se $p > \sqrt{2n}$, allora $v_p(N) \leq 1$.
3. Se $n < p \leq 2n$, allora $v_p(N) = 1$.
4. Se $n \geq 3$ e $2n/3 < p \leq n$, allora $p \nmid N$.
:::

::: proof
(1) Solo i $k$ con $p^k \leq 2n$ possono dare un termine 1, e questi $k$ sono al più $v$, dove $v$ è tale che $p^{v} \leq 2n < p^{v + 1}$. Quindi $v_p(N) \leq v$ e $p^{v_p(N)} \leq p^v \leq 2n$.

(2) Se $p^2 > 2n$, solo $k = 1$ può dare un termine uguale a 1.

(3) Qui $p^2 > 2n$, $\lfloor 2n/p \rfloor = 1$ e $\lfloor n/p \rfloor = 0$, quindi la somma è $1$.

(4) Qui $1 \leq n/p < 3/2$, quindi $\lfloor n/p \rfloor = 1$ e $\lfloor 2n/p \rfloor = 2$, e il termine per $k = 1$ è 0. Inoltre $p > 2n/3 \geq 2$, quindi $p \geq 3$ e $p^2 \geq 3p > 2n$. Quindi anche gli altri termini sono 0.
:::

La @fig:cheb-central mostra questi fatti per $n = 30$. I primi da 31 a 59 compaiono una volta ognuno. I primi 23 e 29 stanno in $(20, 30]$ e non compaiono. I primi fino a $\sqrt{60} < 8$ possono comparire con potenze più elevate, ma $2^4 = 16$, il più grande di questi, è comunque inferiore a 60.

::: figure fig:cheb-central {fig=t1-cheb-central width=0.9}
La scomposizione di $\binom{60}{30}$: una barra di altezza $\log p^{v_p}$ per ogni primo $p \leq 60$. Nessuna barra supera la retta tratteggiata $\log 60$. I primi in $(20, 30]$ non dividono $\binom{60}{30}$, e ogni primo in $(30, 60]$ lo divide una volta.
:::

In termini di $\theta$ e $\pi$, da questi fatti si ricavano due stime. Per il punto (3), il prodotto dei primi in $(n, 2n]$ divide $N$, quindi
$$
\theta(2n) - \theta(n) \leq \log N < n \log 4 .
$$
Per il punto (1), $N \leq (2n)^{\pi(2n)}$, quindi $\pi(2n) \log 2n \geq \log N \geq n \log 4 - \log 2n$. La @sec:cheb-bounds le trasforma nelle stime di Chebyshev.

::: check chk:cheb-central
1. Scomponi $\binom{20}{10} = 184756$ in fattori primi e verifica ogni punto della @prop:cheb-central-primes.
2. Perché $\binom{2n}{n}$ è pari per ogni $n \geq 1$?
3. Quali primi $p \leq 100$ dividono $\binom{100}{50}$ più di una volta?
:::
