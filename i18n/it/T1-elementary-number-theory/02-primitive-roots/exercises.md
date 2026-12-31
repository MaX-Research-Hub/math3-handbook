---
title: Esercizi
source: content/T1-elementary-number-theory/02-primitive-roots/exercises.md
source_hash: "47ccd296"
translator: agent
reviewed_by: ""
---

::: exercise exr:ord-by-hand {level=1}
Trova gli ordini di 2, 3 e 5 modulo 17, e gli ordini di 3 e 7 modulo 20. Usa la @prop:ord-divides per calcolare solo le potenze il cui esponente divide $\varphi(n)$.
:::

::: exercise exr:ord-find-roots {level=1}
Trova tutte le radici primitive modulo 13, modulo 17 e modulo 25. Per ognuna modulo, verifica che il loro numero sia $\varphi(\varphi(n))$.
:::

::: exercise exr:ord-small-periods {level=1}
Trova i periodi decimali di $1/7$, $1/13$ e $1/17$. Scrivi gli sviluppi decimali di $2/7, 3/7, \dots, 6/7$, e spiega perché usano le stesse sei cifre nello stesso ordine ciclico.
:::

::: exercise exr:ord-index-solve {level=1}
Usa gli indici in base 2 modulo 13 della @fig:ord-index-table per risolvere $x^2 \equiv 10 \pmod{13}$ e $5^x \equiv 8 \pmod{13}$.
:::

::: exercise exr:ord-product-roots {level=2}
Sia $p > 3$ un primo. Dimostra che il prodotto di tutte le radici primitive modulo $p$ tra $1, \dots, p - 1$ è $\equiv 1 \pmod p$. Che cosa succede per $p = 3$?
:::

::: exercise exr:ord-inverse-order {level=2}
Sia $n \geq 3$ e $\gcd(a, n) = 1$. Dimostra che $\operatorname{ord}_n(n - 1) = 2$ e $\operatorname{ord}_n(a^{-1}) = \operatorname{ord}_n(a)$. Se $\operatorname{ord}_n(a)$ è dispari, quanto vale $\operatorname{ord}_n(-a)$?
:::

::: exercise exr:ord-fifth-powers {level=2}
Usa il @thm:ord-power-residue per dimostrare che $x^5 \equiv 3 \pmod{11}$ non ha soluzioni, e che $x^3 \equiv 3 \pmod{11}$ ne ha esattamente una. Trovala. Quante classi modulo 11 sono quinte potenze di elementi invertibili?
:::

::: exercise exr:ord-fermat-primes {level=2}
Sia $p = 2^{2^m} + 1$ un primo, con $m \geq 1$. Dimostra che un elemento invertibile modulo $p$ è una radice primitiva se e solo se non è un quadrato modulo $p$, e trova il numero delle radici primitive. Verifica che 3 è una radice primitiva modulo 17. (Il Capitolo 4 dimostra che 3 è una radice primitiva modulo ogni primo di questo tipo.)
:::

::: exercise exr:ord-order-crt {level=2}
Sia $\gcd(m, n) = 1$ e $\gcd(a, mn) = 1$. Dimostra che $\operatorname{ord}_{mn}(a) = \operatorname{lcm}(\operatorname{ord}_m(a), \operatorname{ord}_n(a))$. Trova $\operatorname{ord}_{91}(2)$ e $\operatorname{ord}_{143}(3)$.
:::

::: exercise exr:ord-safe-prime {level=3}
Siano $p$ e $q = 2p + 1$ primi dispari. Dimostra che ogni $a$ con $1 < a < q - 1$ ha ordine $p$ oppure $2p$ modulo $q$, e che esattamente uno tra $a$ e $-a$ è una radice primitiva modulo $q$. Verifica per $q = 23$ e $a = 5$.
:::

::: exercise exr:ord-power-sums {level=3}
Sia $p$ un primo e $k \geq 1$. Dimostra che
$$
1^k + 2^k + \dots + (p - 1)^k \equiv \begin{cases} -1 \pmod p & \text{se } (p - 1) \mid k, \\ 0 \pmod p & \text{altrimenti.} \end{cases}
$$
:::

::: exercise exr:ord-universal-exponent {level=3}
1. Dimostra che $\lambda_C(n) \mid \varphi(n)$ per ogni $n \geq 2$, e che $\lambda_C(n)$ è pari per $n \geq 3$.
2. Dimostra che $\lambda_C(n) = 2$ esattamente quando $n$ è 3, 4, 6, 8, 12 oppure 24. Quindi, per $n \geq 2$, $a^2 \equiv 1 \pmod n$ per ogni elemento invertibile $a$ esattamente quando $n \mid 24$.
:::

::: exercise exr:ord-midy {level=3}
1. Sia $\gcd(n, 10) = 1$ e $\gcd(a, n) = 1$. Dimostra che il periodo decimale di $a/n$ è $\operatorname{ord}_n(10)$. Trova i periodi di $1/49$ e $1/77$.
2. Sia $p$ un primo il cui periodo decimale $2k$ è pari. Dimostra che $10^k \equiv -1 \pmod p$. Deduci che le due metà del blocco di $1/p$ si sommano dando $10^k - 1$, come $142 + 857 = 999$ per $p = 7$.
:::

::: exercise exr:ord-hooley {level=4 source=hooley1967}
Hooley dimostrò che, sotto l'ipotesi di Riemann generalizzata, il numero di primi $p \leq x$ che hanno 2 come radice primitiva è circa $A \cdot x/\log x$, con $A = \prod_q \bigl(1 - \frac{1}{q(q - 1)}\bigr)$ esteso a tutti i primi $q$. Calcola $A$ usando i primi minori di 1000, e confronta con la proporzione del 37.6% di primi minori di $10^5$ che hanno 2 come radice primitiva. Spiega il fattore per $q$: 2 non è radice primitiva modulo $p$ per la ragione $q$ quando $q \mid p - 1$ e 2 è un residuo $q$-esimo.
:::

::: exercise exr:ord-heath-brown {level=4 source=heathbrown1986}
Heath-Brown dimostrò che al più due primi non soddisfano la congettura di Artin.

1. Deduci che almeno uno tra 2, 3 e 5 è radice primitiva modulo infiniti primi.
2. Sia $p$ un primo dispari e siano $a$, $b$ elementi invertibili modulo $p$ che non sono quadrati. Mostra con gli indici che $ab$ è un quadrato. Quindi al più due tra $a$, $b$ e $ab$ sono radici primitive modulo $p$.
:::

::: exercise exr:ord-diffie-hellman-paper {level=4 source=diffie1976}
Diffie e Hellman proposero il loro scambio nel 1976. Spiega perché un ascoltatore che sa calcolare indici modulo $p$ può trovare la chiave. Nessuno sa se un ascoltatore che riesce a calcolare $g^{ab}$ a partire da $p$, $g$, $g^a$ e $g^b$ possa anche calcolare indici. Poi esegui lo scambio con $p = 101$ e $g = 2$, con i segreti $a = 37$ e $b = 58$.
:::

::: exercise exr:ord-least-roots-compute {level=2 compute=true}
Con la funzione `PrimitiveRoot` di `modarith`, calcola la radice primitiva minima di ogni primo minore di $10^5$. Quale primo ha la più grande? Per quale frazione dei primi è 2, e come si confronta con la costante $0.3739558$ della @sec:ord-decimals? Poi calcola la frazione di primi minori di $10^5$ per cui 10 è una radice primitiva.
:::
