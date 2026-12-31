---
title: Esercizi
source: content/T1-elementary-number-theory/06-sums-of-squares/exercises.md
source_hash: "3a6b12b6"
translator: agent
reviewed_by: ""
---

::: exercise exr:sqs-write {level=1}
Scrivi 97, 221 e 1000 come somme di due quadrati, in ogni modo con $x \geq y \geq 0$. Poi scrivi 31 e 60 come somme di quattro quadrati.
:::

::: exercise exr:sqs-criterion {level=1}
Stabilisci con il @thm:sqs-two-squares quali tra 98, 99, 125, 147 e 1001 sono somme di due quadrati. Per ognuno che lo è, trova una rappresentazione.
:::

::: exercise exr:sqs-factor {level=1}
Scomponi 2, 5, 13 e 65 in primi gaussiani. Usa la fattorizzazione di 65 per trovare tutte le sue rappresentazioni come $x^2 + y^2$ con $x \geq y \geq 0$.
:::

::: exercise exr:sqs-r2-325 {level=2}
Calcola $r_2(325)$ con la @prop:sqs-r2. Poi elenca le rappresentazioni $325 = x^2 + y^2$ con $x \geq y \geq 0$ e verifica il conteggio.
:::

::: exercise exr:sqs-gcd {level=2}
Calcola un massimo comune divisore di $5 + 12i$ e $3 + 4i$ con l'@alg:sqs-gaussian-gcd. Spiega il risultato con le fattorizzazioni $5 + 12i = (3 + 2i)^2$ e $3 + 4i = (2 + i)^2$.
:::

::: exercise exr:sqs-rational {level=2}
Sia $n$ un intero positivo che è somma di due quadrati di numeri razionali. Dimostra che $n$ è somma di due quadrati di interi.
:::

::: exercise exr:sqs-hypotenuse {level=2}
Sia $p \equiv 1 \pmod 4$ primo. Dimostra che $p$ è l'ipotenusa di un triangolo rettangolo a lati interi. Trova il triangolo per $p = 13$ e $p = 29$. Il numero 7 è l'ipotenusa di un triangolo di questo tipo?
:::

::: exercise exr:sqs-uniqueness {level=3}
Sia $p$ un primo con $p = a^2 + b^2 = c^2 + d^2$. Dimostra che $\{a^2, b^2\} = \{c^2, d^2\}$, quindi $r_2(p) = 8$ per $p \equiv 1 \pmod 4$. Dai due dimostrazioni: una con il @thm:sqs-gaussian-primes, e una calcolando $(ac + bd)(ac - bd)$ modulo $p$.
:::

::: exercise exr:sqs-x2-2y2 {level=3}
Dimostra che un primo dispari $p$ ha la forma $x^2 + 2y^2$ se e solo se $p \equiv 1$ oppure $3 \pmod 8$. Usa il @thm:qres-supplements per $\left(\frac{-2}{p}\right)$ e segui la dimostrazione del @thm:sqs-two-squares-prime con il lemma di Thue.
:::

::: exercise exr:sqs-sqrt-minus-5 {level=3}
Sia $\mathbb{Z}[\sqrt{-5}]$ l'insieme dei numeri $a + b\sqrt{-5}$ con $a, b \in \mathbb{Z}$, con norma $N(a + b\sqrt{-5}) = a^2 + 5b^2$. Dimostra che $2$, $3$, $1 + \sqrt{-5}$ e $1 - \sqrt{-5}$ non hanno divisori oltre a $\pm 1$ e a $\pm$ se stessi. Deduci che $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ sono due fattorizzazioni diverse, quindi la fattorizzazione unica non vale. Quale passaggio della @prop:sqs-gaussian-division non funziona qui?
:::

::: exercise exr:sqs-descent {level=3}
Dimostra che $x^2 + y^2 + z^2 = 2xyz$ non ha soluzioni in interi diverse da $x = y = z = 0$. Considera l'equazione modulo 4 e usa la discesa come nella dimostrazione del @thm:sqs-four-squares.
:::

::: exercise exr:sqs-zagier {level=4 source=zagier1990}
Dimostra che l'applicazione di Zagier $\iota$ della @prop:sqs-zagier-involution manda il primo caso nel terzo, il terzo caso nel primo e il secondo caso in se stesso, e che $\iota(\iota(s)) = s$ per ogni $s \in S$. Poi disegna i mulini a vento di $S$ per $p = 29$ e trova il punto fisso dello scambio.
:::

::: exercise exr:sqs-liouville {level=4 source=hardy2008}
Verifica l'identità di Liouville
$$
6 (a_1^2 + a_2^2 + a_3^2 + a_4^2)^2 = \sum_{1 \leq i < j \leq 4} \bigl( (a_i + a_j)^4 + (a_i - a_j)^4 \bigr) .
$$
Deducine insieme al @thm:sqs-four-squares che ogni intero positivo è somma di al più 53 quarte potenze, quindi $g(4) \leq 53$. Scrivi $n = 6N + r$ con $0 \leq r \leq 5$.
:::

::: exercise exr:sqs-count {level=2 compute=true}
Conta i valori $n \leq 10^6$ che sono somme di due quadrati, in due modi: segnando tutti i valori $x^2 + y^2 \leq 10^6$, e con il criterio del @thm:sqs-two-squares e un crivello per il minimo fattore primo. Confronta il conteggio con $x / \sqrt{\log x}$ per $x = 10^6$.
:::
