---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/06-number-e/solutions.md
source_hash: "cbd2f25b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:enum-more-often
1. $a_3 = \frac{64}{27} \approx 2.370$.
2. Il fattore trimestrale è $1.01$, quindi l'importo è $5000 \cdot 1.01^4 \approx 5203.02$.
3. $\left(\frac34\right)^2 = 0.5625$ e $1 + 2 \cdot \left(-\frac14\right) = 0.5$. Quindi $0.5625 > 0.5$.
4. Maggiore: la @prop:enum-rise con $n = 100$ dà $a_{99} < a_{100}$.
:::

::: answer chk:enum-limit
1. $b_4 = \frac{3125}{1024} \approx 3.052$. Quindi $e < 3.052$.
2. $2.594 < e < 2.853$, un intervallo di ampiezza $0.259$.
3. $a_{1000} \approx 2.7169$, e $e > a_{1000} > 2.7$.
4. $\frac3n \le 0.0001$ per $n \ge 30\,000$. Quindi $n = 30\,000$ va bene.
:::

::: answer chk:enum-continuous
1. $2000 e^{0.12} \approx 2254.99$.
2. Il fattore annuale è $e^{0.1} \approx 1.105\,17$, quindi il tasso è circa il 10.517%.
3. $\frac{0.5}{n} = \frac{1}{2n} = \frac1m$ e $n = \frac{m}{2}$, quindi l'importo è $a_m^{0.5}$.
4. Mensile: $1.005^{12} \approx 1.061\,68$. Continua: $e^{0.059} \approx 1.060\,78$. L'offerta al 6% dà di più.
:::

::: answer chk:enum-natural-exp
1. $2^{0.5} < e^{0.5} < 3^{0.5}$, poiché $2 < e < 3$ e $0.5 > 0$. L'ordine si inverte per $x = -1$: $3^{-1} < e^{-1} < 2^{-1}$.
2. $1.2 < e^{0.2} < \frac{1}{0.8} = 1.25$. Una calcolatrice dà $1.2214$.
3. $\frac{e - 1}{1} \approx 1.718$, maggiore di 1.
4. $y = 1 + x$. Per $x = 1$ la retta ha altezza 2, e $e > 2$.
:::

::: answer chk:enum-series
1. $5! = 120$, $6! = 720$ e $\frac{8!}{6!} = 7 \cdot 8 = 56$.
2. $a_4 = 1 + 1 + \frac12 \cdot \frac34 + \frac16 \cdot \frac34 \cdot \frac24 + \frac{1}{24} \cdot \frac34 \cdot \frac24 \cdot \frac14 = 2 + \frac38 + \frac{1}{16} + \frac{1}{256} = \frac{625}{256}$.
3. $s_5 = \frac{163}{60} \approx 2.716\,67$. Con $\frac{1}{5! \cdot 5} = \frac{1}{600}$, si ottiene $2.716\,66 < e \le \frac{1631}{600} \approx 2.718\,33$.
4. Per $k \ge 2$ il termine è $\frac{1}{k!}$ moltiplicato per fattori $1 - \frac{i}{n}$, e ciascuno di questi fattori è minore di 1.
:::

## Esercizi

::: solution exr:enum-table
$a_5 \approx 2.488$, $b_5 \approx 2.986$, $a_6 \approx 2.522$ e $b_6 \approx 2.942$. Quindi $2.522 < e < 2.942$, e l'intervallo per $n = 6$ è quello più breve.
:::

::: solution exr:enum-daily
$\left(1 + \frac{1}{365}\right)^{365} \approx 2.714\,57$, circa $0.0037$ in meno di $e$.
:::

::: solution exr:enum-three-banks
Trimestrale: $2500 \cdot 1.02^{12} \approx 3170.60$. Mensile: $2500 \left(1 + \frac{0.08}{12}\right)^{36} \approx 3175.59$. Continua: $2500 e^{0.24} \approx 3178.12$.
:::

::: solution exr:enum-powers
$2^{1.5} \approx 2.828 < e^{1.5} \approx 4.482 < 3^{1.5} \approx 5.196$, ma $3^{-2} \approx 0.111 < e^{-2} \approx 0.135 < 2^{-2} = 0.25$. Per $0 < a < c$, la @prop:rexp-base-order dà $a^x < c^x$ quando $x > 0$, e l'ordine inverso quando $x < 0$.
:::

::: solution exr:enum-factorials
$7! = 5040$ e $s_7 \approx 2.718\,254$. Con $\frac{1}{5040 \cdot 7} \approx 0.000\,028$, si ottiene $2.718\,253 < e < 2.718\,283$.
:::

::: solution exr:enum-present
$5000 e^{-0.18} \approx 4176.35$.
:::

::: solution exr:enum-offers
7%; $e^{0.068} - 1 \approx 7.037$ %; $\left(1 + \frac{0.069}{12}\right)^{12} - 1 \approx 7.122$ %. L'offerta mensile è la migliore.
:::

::: solution exr:enum-chord-bounds
$1.5 < e^{0.5} < 2$, $1.25 < e^{0.25} < 1.334$ e $1.1 < e^{0.1} < 1.112$. Una calcolatrice dà $1.6487$, $1.2840$ e $1.1052$.
:::

::: solution exr:enum-any-rate
Il quoziente è $\frac{(n + r)(n - 1)}{n(n - 1 + r)}$, e il numeratore è $r$ in meno del denominatore. Sia $x = -\frac{r}{n(n-1+r)}$. Allora $-1 < x < 0$, e la disuguaglianza stretta di Bernoulli dà $(1 + x)^n > 1 + nx = \frac{n - 1}{n - 1 + r}$. Quindi
$$\frac{c_n}{c_{n-1}} = \left(1 + \frac{r}{n-1}\right)(1 + x)^n > \frac{n - 1 + r}{n - 1} \cdot \frac{n - 1}{n - 1 + r} = 1.$$
:::

::: solution exr:enum-ratio-one
(a) La base è maggiore di 1, e $r \le k$; usa la @prop:rexp-order-real. (b) Bernoulli dà $\left(1 - \frac{1}{m+1}\right)^k \ge 1 - \frac{k}{m+1} > 0$. Passa ai reciproci. (c) La stima è $1 + \frac{k}{m + 1 - k}$, che si avvicina a 1. Per $r = 0.05$, prendi $k = 1$: la stima $1 + \frac1m$ è minore di $1.0001$ per $m > 10\,000$.
:::

::: solution exr:enum-left-chords
Passa ai reciproci in $1 + h < e^h < \frac{1}{1-h}$: $1 - h < e^{-h} < \frac{1}{1+h}$. Quindi $1 - e^{-h}$ è compreso tra $1 - \frac{1}{1+h} = \frac{h}{1+h}$ e $h$. Dividi per $h$.
:::

::: solution exr:enum-minus
(a) $0.25$, $0.3487$ e $0.3660$. (b) $1 - \frac1n = \frac{n-1}{n} = \frac{1}{1 + \frac{1}{n-1}}$, e la potenza $n$ dà $\frac{1}{b_{n-1}}$. I numeri $b_{n-1}$ decrescono verso $e$, quindi i loro reciproci crescono verso $\frac1e$.
:::

::: solution exr:enum-e-squared
(a) $\left(1 + \frac1m\right)^{2m} = a_m^2$, e $0 < a_m < e$ dà $a_m^2 < e^2$. (b) $7.3743$ e $7.388\,995$; $e^2 \approx 7.389\,056$. La serie è molto più vicina.
:::

::: solution exr:enum-doubling-time
$e^{0.65} \approx 1.916 < 2 < e^{0.7} \approx 2.014$, quindi $e^{0.05t} = 2$ per un $t$ tra 13 e 14. Al $p$ %, il tempo $t = \frac{70}{p}$ dà il fattore $e^{0.7} \approx 2$.
:::

::: hint exr:enum-not-fraction
I numeri $q! \, e = p \cdot (q-1)!$ e $q! \, s_q$ sono numeri interi. La loro differenza è maggiore di 0 e minore o uguale a $\frac1q < 1$.
:::

::: hint exr:enum-factorial-bounds
(a) Nel prodotto, i fattori $\frac{(k+1)^k}{k^k}$ si semplificano a catena. (b) Ciascun $a_k$ è minore di $e$ e ciascun $b_k$ è maggiore di $e$, quindi i prodotti stanno sui due lati di $e^{n-1}$.
:::

::: hint exr:enum-pi
$e^{\pi/e - 1} > \frac{\pi}{e}$. Eleva entrambi i membri alla potenza $e$.
:::
