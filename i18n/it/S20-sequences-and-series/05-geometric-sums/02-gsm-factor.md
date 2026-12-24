---
title: "Una regola di scomposizione e ragioni negative"
source: content/S20-sequences-and-series/05-geometric-sums/02-gsm-factor.md
source_hash: "32684b49"
translator: agent
reviewed_by: ""
---

Letta al contrario, la formula del @thm:gsm-sum diventa una regola per scomporre in fattori. La regola mostra che alcuni numeri grandi non sono primi, senza una lunga ricerca di un divisore. La formula vale anche per le somme in cui i segni cambiano da termine a termine.

## Scomporre $x^n - 1$

::: proposition prop:gsm-factor (I fattori di $x^n - 1$)
Per ogni numero $x$ e ogni numero intero $n \ge 1$,
$$ x^n - 1 = (x - 1)\left(x^{n-1} + x^{n-2} + \dots + x + 1\right). $$
:::

::: proof
Moltiplichiamo il secondo membro. Il fattore $x$ trasforma la parentesi in $x^n + x^{n-1} + \dots + x$, e il fattore $-1$ dà $-x^{n-1} - \dots - x - 1$. I termini $x^{n-1}, \dots, x$ compaiono una volta con $+$ e una volta con $-$, quindi si annullano. Resta $x^n - 1$.
:::

Per $n = 2$ si ha $x^2 - 1 = (x - 1)(x + 1)$, la [[difference-of-squares|differenza di quadrati]] di S15. Per $n = 3$ è $x^3 - 1 = (x - 1)(x^2 + x + 1)$. La dimostrazione è di nuovo quella del @thm:gsm-sum, ma qui non si divide, quindi vale anche per $x = 1$.

::: proposition prop:gsm-difference (I fattori di $x^n - y^n$)
Per tutti i numeri $x$ e $y$ e ogni numero intero $n \ge 1$,
$$ x^n - y^n = (x - y)\left(x^{n-1} + x^{n-2}y + \dots + xy^{n-2} + y^{n-1}\right). $$
In ogni termine della parentesi gli due esponenti hanno somma $n - 1$.
:::

::: proof
Se $y = 0$, entrambi i membri sono $x^n$. Se $y \ne 0$, poniamo $t = \frac{x}{y}$ nella @prop:gsm-factor:
$$ t^n - 1 = (t - 1)\left(t^{n-1} + \dots + t + 1\right). $$
Moltiplichiamo entrambi i membri per $y^n = y \cdot y^{n-1}$. Il primo membro diventa $x^n - y^n$. A destra, $y(t - 1) = x - y$, e $y^{n-1}t^k = x^k y^{n-1-k}$ per ogni termine della parentesi.
:::

Quindi $x - y$ divide $x^n - y^n$ ogni volta che $x$ e $y$ sono numeri interi. Per esempio, $7 - 3 = 4$ divide $7^n - 3^n$ per ogni $n$: $7^2 - 3^2 = 40$ e $7^3 - 3^3 = 316 = 4 \cdot 79$.

## Numeri che non sono primi

I numeri $2^n - 1$ sono $1, 3, 7, 15, 31, 63, 127, \dots$, le somme $1 + 2 + \dots + 2^{n-1}$ della @prop:dbl-sum. Alcuni sono primi, altri no. La regola di scomposizione mostra dove cercare.

::: proposition prop:gsm-not-prime (Quando $2^n - 1$ non è primo)
Sia $n = km$ con numeri interi $k \ge 2$ e $m \ge 2$. Allora $2^k - 1$ divide $2^n - 1$, e $2^n - 1$ non è un [[prime-number|numero primo]].
:::

::: proof
Poniamo $x = 2^k$ nella @prop:gsm-factor con $m$ al posto di $n$:
$$ 2^n - 1 = \left(2^k\right)^m - 1 = \left(2^k - 1\right)\left(2^{k(m-1)} + \dots + 2^k + 1\right). $$
Poiché $k \ge 2$, il primo fattore è maggiore o uguale a 3. Poiché $m \ge 2$, il secondo fattore è maggiore o uguale a $2^k + 1$, quindi anche questo è maggiore di 1. Quindi $2^n - 1$ è un prodotto di due numeri interi maggiori di 1.
:::

Per esempio, $2^6 - 1 = 63$, e sia $2^2 - 1 = 3$ sia $2^3 - 1 = 7$ dividono 63. Il viceversa non vale: 11 è primo, ma $2^{11} - 1 = 2047 = 23 \cdot 89$. Quindi la proposizione mostra che alcuni numeri non sono primi, ma non mostra mai che un numero è primo.

## Ragioni negative

Il @thm:gsm-sum vale per ogni ragione $r \ne 1$, anche negativa. Allora i segni dei termini cambiano da termine a termine.

::: example ex:gsm-negative (Segni che cambiano)
(a) Calcola $1 - 3 + 9 - 27 + 81$. Qui $a = 1$, $r = -3$ e $n = 5$:
$$ S_5 = \frac{1 - (-3)^5}{1 - (-3)} = \frac{1 + 243}{4} = 61. $$
(b) Calcola $1 - \frac12 + \frac14 - \frac18 + \dots$ con $n$ termini. Qui $r = -\frac12$, quindi
$$ S_n = \frac{1 - \left(-\frac12\right)^n}{1 + \frac12} = \frac23\left(1 - \left(-\frac12\right)^n\right). $$
:::

In (b) le somme sono $1, 0.5, 0.75, 0.625, 0.6875, \dots$. Saltano da una parte all'altra di $\frac23$, e ogni salto è la metà del salto precedente. Quindi si avvicinano a $\frac23$ dai due lati.

## Una parte di una successione

A volte una somma inizia a metà di una progressione geometrica. Allora $a$ è il primo termine della parte, e si contano i termini della parte.

::: example ex:gsm-part (Da $2^{10}$ a $2^{19}$)
La somma $2^{10} + 2^{11} + \dots + 2^{19}$ ha $19 - 10 + 1 = 10$ termini, il primo termine $2^{10}$ e la ragione 2. Quindi è $2^{10}\left(2^{10} - 1\right) = 1024 \cdot 1023 = 1\,047\,552$.
:::

::: check chk:gsm-factor
1. Scomponi $x^4 - 1$ con la @prop:gsm-factor, poi continua a scomporre.
2. Senza calcolatrice, trova un divisore di $2^{15} - 1$ diverso da 1 e da sé stesso.
3. Calcola $2 - 6 + 18 - 54 + 162 - 486$.
4. Calcola $3^5 + 3^6 + \dots + 3^{12}$.
:::
