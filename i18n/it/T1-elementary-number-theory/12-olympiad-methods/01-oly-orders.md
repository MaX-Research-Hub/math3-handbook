---
title: Gli ordini come strumento
source: content/T1-elementary-number-theory/12-olympiad-methods/01-oly-orders.md
source_hash: "bc289328"
translator: agent
reviewed_by: ""
---

Molti problemi chiedono quali primi dividono $a^n - 1$ o $a^n + 1$. L'ordine risponde a questa domanda. Ricorda che se $p \nmid a$, l'ordine $d$ di $a$ modulo $p$ è il minimo $d \geq 1$ tale che $a^d \equiv 1 \pmod p$ (@def:ord-order). Per la @prop:ord-divides, $p \mid a^n - 1$ esattamente quando $d \mid n$, e per il teorema di Fermat $d \mid p - 1$.

::: proposition prop:oly-order-divides (Esponenti comuni)
Sia $p$ un primo e $a$ un intero.

1. Se $p \mid a^m - 1$ e $p \mid a^n - 1$, allora $p \mid a^{\gcd(m, n)} - 1$.
2. Se $p \mid a^n - 1$ e nessun fattore primo di $n$ è minore di $p$, allora $p \mid a - 1$.
:::

::: proof
Qui $p \nmid a$. Sia $d$ l'ordine di $a$ modulo $p$. Nella parte 1, $d$ divide $m$ e $n$, quindi divide $\gcd(m, n)$, e $a^{\gcd(m, n)} \equiv 1$. Nella parte 2, $d$ divide $n$ e $p - 1$. Ogni fattore primo di $d$ è allora minore di $p$ e divide $n$, e un primo di questo tipo non esiste. Quindi $d = 1$.
:::

La parte 2 con $p$ uguale al più piccolo fattore primo di $n$ è la forma che i problemi usano più spesso. Ecco il primo esempio.

::: proposition prop:oly-n-divides-2n (Nessun $n > 1$ divide $2^n - 1$)
Se $n \geq 1$ e $n \mid 2^n - 1$, allora $n = 1$.
:::

::: proof
Supponi $n > 1$ e sia $p$ il più piccolo fattore primo di $n$. Allora $p \mid 2^n - 1$, quindi $p$ è dispari. La parte 2 della @prop:oly-order-divides dà $p \mid 2 - 1 = 1$, il che è falso.
:::

Lo stesso ragionamento dimostra che se $n > 1$ divide $a^n - 1$, allora il più piccolo fattore primo di $n$ divide $a - 1$.

## I fattori primi di $a^n + 1$

Se $p$ è un primo dispari con $p \mid a^n + 1$, allora $p \mid a^{2n} - 1$ ma $p \nmid a^n - 1$. Quindi l'ordine $d$ divide $2n$ e non divide $n$, e questo significa che $d$ contiene tutta la potenza di 2 che c'è in $2n$. Per esempio, un primo $p \mid 2^{2^k} + 1$ ha ordine $2^{k+1}$, quindi $p \equiv 1 \pmod{2^{k+1}}$. I fattori primi di $F_5 = 2^{32} + 1$ sono quindi tutti $\equiv 1 \pmod{64}$, e il più piccolo è $641 = 64 \cdot 10 + 1$.

Il problema 3 dell'olimpiade del 1990 chiede tutti gli $n > 1$ tali che $n^2 \mid 2^n + 1$ [@imo1990]. Gli ordini danno il primo passo. Qui $n$ è dispari, poiché $2^n + 1$ è dispari. Sia $p$ il più piccolo fattore primo di $n$. L'ordine $d$ di 2 modulo $p$ divide $2n$ e $p - 1$. Ogni fattore primo di $\gcd(2n, p - 1)$ è minore di $p$ e divide $2n$, quindi è 2, e $p - 1$ è pari mentre $n$ è dispari, quindi $\gcd(2n, p - 1) = 2$. Allora $d \mid 2$, quindi $p \mid 2^2 - 1 = 3$, e $p = 3$. La sezione successiva determina la potenza di 3, e l'@exr:oly-imo1990 conclude la dimostrazione: l'unica soluzione è $n = 3$.

La @fig:oly-orders mostra gli ordini di 2 modulo i primi minori di 200. Dividono $p - 1$, quindi ogni punto sta su una retta $d = (p - 1)/j$.

::: figure fig:oly-orders {fig=t1-oly-orders width=0.8}
L'ordine di 2 modulo ogni primo dispari $p < 200$. Per 22 dei 45 primi l'ordine è $p - 1$, quindi 2 è una radice primitiva, e il punto sta sulla retta continua. Gli altri punti stanno sulle rette tratteggiate $(p - 1)/2$ e $(p - 1)/3$ o più in basso. Gli ordini 3, 5, 9 e 7 dei primi 7, 31, 73 e 127 sono piccoli, poiché questi primi dividono $2^3 - 1$, $2^5 - 1$, $2^9 - 1$ e $2^7 - 1$.
:::

::: check chk:oly-orders
1. Trova l'ordine di 3 modulo 7 e usalo per trovare tutti gli $n$ tali che $7 \mid 3^n - 1$.
2. Dimostra che ogni fattore primo $p$ di $2^7 - 1$ soddisfa $p \equiv 1 \pmod 7$.
3. Dimostra che ogni fattore primo dispari di $3^{16} + 1$ è $\equiv 1 \pmod{32}$.
:::
