---
title: Le stime di Chebyshev
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/04-cheb-bounds.md
source_hash: "ee3d4990"
translator: agent
reviewed_by: ""
---

La stima dall'alto per $\pi(x)$ richiede una stima dall'alto per $\theta(x)$, il logaritmo del prodotto dei primi fino a $x$. Per un intero $n \geq 1$, questo prodotto è il **primoriale** $n\# = \prod_{p \leq n} p$. Quindi $10\# = 210$ e $\theta(n) = \log n\#$.

::: proposition prop:cheb-primorial (Stima di Erdős per il primoriale)
Per ogni $n \geq 1$, $n\# < 4^n$. Equivalentemente, $\theta(x) < x \log 4$ per ogni reale $x \geq 1$.
:::

::: proof
Per induzione su $n$. Per $n = 1$ e $n = 2$, $1 < 4$ e $2 < 16$. Sia $n \geq 3$. Se $n$ è pari, $n$ non è primo e $n\# = (n - 1)\# < 4^{n - 1} < 4^n$. Se $n = 2m + 1$ è dispari, ogni primo $p$ con $m + 1 < p \leq 2m + 1$ divide $(2m + 1)!$ ma non $m!\,(m + 1)!$. Quindi il prodotto di questi primi divide
$$
M = \binom{2m + 1}{m} = \frac{(2m + 1)!}{m!\,(m + 1)!} .
$$
I due termini uguali $\binom{2m + 1}{m}$ e $\binom{2m + 1}{m + 1}$ della riga $2m + 1$ hanno somma al più $2^{2m + 1}$, quindi $M \leq 4^m$. Per induzione, $(m + 1)\# < 4^{m + 1}$. Quindi $n\# \leq (m + 1)\#\, M < 4^{m + 1} 4^m = 4^n$. Per $x$ reale, applica questo risultato con $n = \lfloor x \rfloor$.
:::

La @fig:cheb-primorial confronta $\theta(n)$ con la stima dall'alto. La stima dall'alto è troppo grande di un fattore circa $\log 4 = 1.386$. Il valore massimo di $\theta(n)/n$ per $n \leq 1000$ è $0.970$, in corrispondenza di $n = 887$.

::: figure fig:cheb-primorial {fig=t1-cheb-primorial width=0.85}
La funzione $\theta(n)$ per $n \leq 1000$ (a gradini), la retta $y = n$ (tratteggiata) e la retta $y = n \log 4$ della @prop:cheb-primorial.
:::

## Le due stime

Ora si ottengono tutte e due le disuguaglianze, enunciate per gli interi. Le costanti non sono le migliori possibili e l'osservazione seguente ne dà delle migliori.

::: theorem thm:cheb-bounds (Stime di Chebyshev)
Per ogni intero $n \geq 2$,
$$
\frac{\log 2}{2} \cdot \frac{n}{\log n} \leq \pi(n) < 4 \cdot \frac{n}{\log n} .
$$
:::

::: proof
Stima dal basso. Sia $N = \binom{2m}{m}$ con $m \geq 1$. Per la @prop:cheb-central-primes (1), $N$ è un prodotto di $\pi(2m)$ potenze di primi, ognuna al più $2m$. Quindi $N \leq (2m)^{\pi(2m)}$. Con la @prop:cheb-central-bounds,
$$
\pi(2m) \geq \frac{\log N}{\log 2m} \geq \frac{2m \log 2 - \log 2m}{\log 2m} \geq \frac{m \log 2}{\log 2m} ,
$$
dove l'ultimo passaggio usa $2^m \geq 2m$. Questo è l'enunciato per $n = 2m$ pari. Per $n = 2m + 1$ dispari, si ha $\pi(n) \geq \pi(2m)$ e $\log 2m < \log n$, quindi basta che $(2m \log 2 - \log 2m) \geq (m + 1/2) \log 2$. Questo equivale a $2^m/(2m) \geq \sqrt 2$, vera per $m \geq 4$. I dispari $n \leq 7$ hanno $\pi(3) = 2$, $\pi(5) = 3$ e $\pi(7) = 4$, tutti sopra la stima.

Stima dall'alto. Al più $\sqrt n$ primi sono al più $\sqrt n$. Ogni primo $p$ con $\sqrt n < p \leq n$ soddisfa $\log p > \frac12 \log n$, quindi ce ne sono meno di $2\theta(n)/\log n$. Con la @prop:cheb-primorial,
$$
\pi(n) < \sqrt n + \frac{2 \theta(n)}{\log n} < \sqrt n + 2 \log 4 \cdot \frac{n}{\log n} .
$$
Poiché $\log y \leq y/e$ per $y > 0$, ponendo $y = \sqrt n$ ottieni $\log n \leq (2/e) \sqrt n$, cioè $\sqrt n \leq (2/e)\, n/\log n$. Quindi $\pi(n) < (2 \log 4 + 2/e)\, n/\log n$, e $2 \log 4 + 2/e = 3.508\ldots < 4$.
:::

La costante inferiore $\frac12 \log 2 = 0.3466$ è raggiunta per $n = 2$. Queste sono le disuguaglianze di Chebyshev nella loro forma più semplice. Mostrano che $\pi(n)$ ha ordine $n/\log n$: il rapporto $\pi(n) \log n / n$ resta compreso tra due costanti positive.

::: remark rem:cheb-chebyshev-constants
Chebyshev usò $\frac{(30n)!\, n!}{(15n)!\, (10n)!\, (6n)!}$ al posto di $\binom{2n}{n}$ e dimostrò che $0.92129\, x < \psi(x) < 1.10555\, x$ per ogni $x$ sufficientemente grande [@chebyshev1852]. In una memoria precedente mostrò che se $\pi(x) \log x / x$ tende a un limite, tale limite è 1.
:::

## Il teorema dei numeri primi

La tabella della @sec:cheb-counting suggerisce che il rapporto ha un limite.

::: remark rem:cheb-pnt
Il **teorema dei numeri primi** afferma che
$$
\lim_{x \to \infty} \frac{\pi(x)}{x / \log x} = 1 .
$$
Forme equivalenti sono $\theta(x)/x \to 1$ e $\psi(x)/x \to 1$ (@exr:cheb-theta-pi). Un'altra è $\pi(x)/\operatorname{li}(x) \to 1$, dove $\operatorname{li}(x) = \int_2^x dt/\log t$ è l'integrale logaritmico, che somma la densità di Gauss $1/\log t$. Hadamard e de la Vallée Poussin lo dimostrarono in modo indipendente nel 1896, usando la funzione zeta di Riemann come funzione di una variabile complessa [@hadamard1896; @vallee1896]. Selberg ed Erdős trovarono dimostrazioni elementari nel 1949. T3 dimostra il teorema.
:::

Come detto nel Capitolo 5, l'enunciato $M(x)/x \to 0$ per la funzione di Mertens è anch'esso equivalente al teorema dei numeri primi. Il teorema non dice niente sull'intervallo dopo un dato primo. La @sec:cheb-bertrand stima quell'intervallo con il coefficiente binomiale centrale.

::: check chk:cheb-bounds
1. Verifica il @thm:cheb-bounds per $n = 100$ e $n = 1000$.
2. Dimostra direttamente che $\binom{2m + 1}{m} \leq 4^m$ per $m = 1, 2, 3$.
3. Perché la stima dall'alto del @thm:cheb-bounds implica che i primi hanno densità 0, cioè $\pi(n)/n \to 0$?
:::
