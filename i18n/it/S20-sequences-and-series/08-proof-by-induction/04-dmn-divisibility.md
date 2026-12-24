---
title: "Divisibilità e disuguaglianze"
source: content/S20-sequences-and-series/08-proof-by-induction/04-dmn-divisibility.md
source_hash: "16c5c56e"
translator: agent
reviewed_by: ""
---

L'induzione non serve solo per le somme. Qualsiasi enunciato su tutti i numeri interi può diventare una fila di domino, purché ogni enunciato porti al successivo. Questa sezione dimostra fatti sulla divisibilità e sulle disuguaglianze tra potenze.

## Divisibilità

Per il passo, scrivi l'espressione per $n + 1$ come l'espressione per $n$ più una parte che è [[divisible|divisibile]] per lo stesso numero.

::: proposition prop:dmn-three (Un multiplo di 3)
Per ogni numero intero $n \ge 1$, il numero $n^3 + 2n$ è divisibile per 3.
:::

::: proof
Passo base. Per $n = 1$, $n^3 + 2n = 3$, che è divisibile per 3.

Passo induttivo. Supponiamo che $n^3 + 2n$ sia divisibile per 3 per un certo $n \ge 1$. Dobbiamo dimostrare che $(n + 1)^3 + 2(n + 1)$ è divisibile per 3. Sviluppa:
$$ (n + 1)^3 + 2(n + 1) = n^3 + 3n^2 + 3n + 1 + 2n + 2 = (n^3 + 2n) + 3(n^2 + n + 1). $$
La prima parte è divisibile per 3 per l'ipotesi induttiva, e la seconda parte è 3 volte un numero intero. Quindi la somma è divisibile per 3.

Per induzione, l'enunciato è vero per ogni $n \ge 1$.
:::

::: proposition prop:dmn-five (Potenze di 5)
Per ogni numero intero $n \ge 1$, il numero $5^n - 1$ è divisibile per 4.
:::

::: proof
Passo base. $5^1 - 1 = 4$.

Passo induttivo. Supponiamo che $5^n - 1$ sia divisibile per 4 per un certo $n \ge 1$. Allora
$$ 5^{n + 1} - 1 = 5 \cdot 5^n - 5 + 4 = 5(5^n - 1) + 4. $$
Entrambe le parti sono divisibili per 4, quindi $5^{n + 1} - 1$ è divisibile per 4. Per induzione, l'enunciato è vero per ogni $n \ge 1$.
:::

Una seconda dimostrazione usa la [[geometric-sum|serie geometrica]]: $5^n - 1 = (5 - 1)(5^{n - 1} + \dots + 5 + 1)$, e il primo fattore è 4.

## Una fila che inizia più tardi

Alcuni enunciati sono falsi per piccoli $n$ e veri da un certo punto in poi. Allora la fila inizia da un domino più avanti.

::: theorem thm:dmn-from-m (Induzione da un valore iniziale)
Sia $m$ un numero intero, e sia $P(n)$ un enunciato per ogni numero intero $n \ge m$. Se $P(m)$ è vero, e per ogni $n \ge m$ l'enunciato $P(n)$ implica $P(n + 1)$, allora $P(n)$ è vero per ogni $n \ge m$.
:::

::: proof
Sia $Q(k)$ l'enunciato $P(m + k - 1)$ per $k \ge 1$. Allora $Q(1)$ è $P(m)$, che è vero. Se $Q(k)$ è vero, allora $P(m + k - 1)$ è vero, quindi $P(m + k)$ è vero, e questo è $Q(k + 1)$. Per il @thm:dmn-principle, $Q(k)$ è vero per ogni $k \ge 1$, quindi $P(n)$ è vero per ogni $n \ge m$.
:::

Il valore iniziale può essere 0. La disuguaglianza di Bernoulli in S18, $(1 + r)^n \ge 1 + nr$ per $r \ge -1$, è stata dimostrata con questo metodo a partire da $n = 0$ (@prop:dbl-bernoulli). Rileggi quella dimostrazione: ha un passo base, un'ipotesi induttiva e un passo induttivo.

## Potenze contro quadrati

Chi è maggiore, $2^n$ o $n^2$? La @fig:dmn-race mostra i primi valori.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| $2^n$ | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
| $n^2$ | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 |

La potenza vince per $n = 1$, pareggia per $n = 2$, perde per $n = 3$, pareggia per $n = 4$, e poi vince per ogni $n$ nella tabella. La tabella non dice niente su $n = 1000$, ma l'induzione a partire da $m = 5$ sì.

::: figure fig:dmn-race {fig=s20-dmn-race width=0.55}
I valori di $2^n$ (punti) e di $n^2$ (cerchi) da $n = 1$ a $8$. Da $n = 5$ in poi, i punti stanno sopra i cerchi, e il divario aumenta.
:::

::: proposition prop:dmn-race (Le potenze di 2 battono i quadrati)
Per ogni numero intero $n \ge 5$, $2^n > n^2$.
:::

::: proof
Passo base. Per $n = 5$, $2^5 = 32 > 25 = 5^2$.

Passo induttivo. Supponiamo $2^n > n^2$ per un certo $n \ge 5$. Dobbiamo dimostrare $2^{n + 1} > (n + 1)^2$. Per l'ipotesi induttiva, $2^{n + 1} = 2 \cdot 2^n > 2n^2$. Basta dimostrare che $2n^2 \ge (n + 1)^2$, cioè $n^2 \ge 2n + 1$. Per $n \ge 5$, $n^2 = n \cdot n \ge 5n = 2n + 3n > 2n + 1$. Quindi $2^{n + 1} > 2n^2 > (n + 1)^2$.

Per il @thm:dmn-from-m, $2^n > n^2$ per ogni $n \ge 5$.
:::

Il passo vale per $n \ge 3$, ma l'enunciato è falso per $n = 3$ e $n = 4$. Un passo senza un passo base vero non dimostra niente. Il passo base va verificato nel valore iniziale, e il passo deve funzionare da lì in poi.

## Prodotti contro potenze

Sia $q_n = 1 \cdot 2 \cdot 3 \cdots n$ il prodotto dei primi $n$ numeri interi. I primi valori sono $1, 2, 6, 24, 120$. Le potenze $2^n$ sono $2, 4, 8, 16, 32$.

::: proposition prop:dmn-product (I prodotti battono le potenze di 2)
Per ogni numero intero $n \ge 4$, $1 \cdot 2 \cdots n > 2^n$.
:::

::: proof
Passo base. Per $n = 4$, $1 \cdot 2 \cdot 3 \cdot 4 = 24 > 16 = 2^4$.

Passo induttivo. Supponiamo $q_n > 2^n$ per un certo $n \ge 4$. Allora $q_{n + 1} = q_n \cdot (n + 1) > 2^n (n + 1) > 2^n \cdot 2 = 2^{n + 1}$, perché $n + 1 \ge 5 > 2$.

Per il @thm:dmn-from-m, $q_n > 2^n$ per ogni $n \ge 4$.
:::

Nel passo per $2^n$, ogni nuovo fattore è 2. Nel passo per $q_n$, ogni nuovo fattore è $n + 1$, che cresce. Ecco perché il prodotto vince.

::: check chk:dmn-divisibility
1. Dimostra per induzione che $3^n - 1$ è pari per ogni $n \ge 1$.
2. Scrivi $(n + 1)^3 - (n + 1)$ come $(n^3 - n)$ più una seconda parte. Quale numero divide la seconda parte?
3. Per quali $n$ da 1 a 6 è vero che $3^n > n^3 + 1$? Da quale valore iniziale dovrebbe partire una dimostrazione per induzione?
4. Trova il minor numero intero $m$ tale che $1 \cdot 2 \cdots m > 3^m$.
:::
