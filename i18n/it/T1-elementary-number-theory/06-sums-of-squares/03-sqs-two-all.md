---
title: Tutte le somme di due quadrati
source: content/T1-elementary-number-theory/06-sums-of-squares/03-sqs-two-all.md
source_hash: "a73ea9b7"
translator: agent
reviewed_by: ""
---

Dai numeri primi si passa a tutti gli $n$. Il primo strumento è un'identità che moltiplica somme di due quadrati.

::: proposition prop:sqs-brahmagupta (Prodotto di somme di due quadrati)
Per tutti i numeri $a, b, c, d$,
$$
(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2 .
$$
Quindi un prodotto di due somme di due quadrati è ancora una somma di due quadrati.
:::

::: proof
Tutti e due i membri sono uguali a $a^2 c^2 + a^2 d^2 + b^2 c^2 + b^2 d^2$, poiché i termini misti $-2abcd$ e $+2abcd$ si annullano nel secondo membro.
:::

Questa è l'**identità di Brahmagupta-Fibonacci**. Diofanto la usò nella sua Arithmetica, e Brahmagupta diede una forma generale per $x^2 - N y^2$ nel 628 [@weil1984]. Con $c, d$ scambiati si ottiene un secondo modo, $(ac + bd)^2 + (ad - bc)^2$. Per esempio $5 \cdot 13 = (2^2 + 1^2)(3^2 + 2^2)$ dà $65 = 4^2 + 7^2 = 8^2 + 1^2$.

## Il criterio

Un primo $q \equiv 3 \pmod 4$ può dividere una somma di due quadrati solo in modo speciale.

::: lemma lem:sqs-divides-both (I primi 3 modulo 4 dividono tutti e due i termini)
Sia $q \equiv 3 \pmod 4$ un primo. Se $q \mid x^2 + y^2$, allora $q \mid x$ e $q \mid y$.
:::

::: proof
Supponi $q \nmid y$ e sia $y'$ un inverso di $y$ modulo $q$. Allora $(x y')^2 \equiv -1 \pmod q$, quindi $-1$ è un quadrato modulo $q$. Questo è falso per $q \equiv 3 \pmod 4$ (@sec:qres-minus-one-two). Quindi $q \mid y$, e allora $q \mid x^2$, quindi $q \mid x$.
:::

::: theorem thm:sqs-two-squares (Somme di due quadrati)
Un intero positivo $n$ è una somma di due quadrati se e solo se ogni primo $q \equiv 3 \pmod 4$ compare in $n$ con esponente pari.
:::

::: proof
Supponi che la condizione sia soddisfatta. Allora $n = m^2 k$, dove $k$ è un prodotto di potenze del primo 2 e di primi $p \equiv 1 \pmod 4$, dove $k = 1$ è ammesso. Ognuno di questi primi è una somma di due quadrati (@thm:sqs-two-squares-prime), quindi $k$ lo è per la @prop:sqs-brahmagupta, diciamo $k = x^2 + y^2$. Allora $n = (mx)^2 + (my)^2$.

Viceversa, usa l'induzione forte su $n$. Sia $n = x^2 + y^2$. Se nessun primo $q \equiv 3 \pmod 4$ divide $n$, non c'è niente da dimostrare. Altrimenti sia $q \equiv 3 \pmod 4$ un primo che divide $n$. Per il @lem:sqs-divides-both, $q \mid x$ e $q \mid y$. Quindi $q^2 \mid n$, e $n / q^2 = (x/q)^2 + (y/q)^2$ è una somma di due quadrati più piccola. Per induzione, ogni primo $q' \equiv 3 \pmod 4$ compare in $n/q^2$ con esponente pari. Quindi compare in $n$ con esponente pari.
:::

Per esempio, $245 = 5 \cdot 7^2 = 7^2 (2^2 + 1^2) = 14^2 + 7^2$, mentre $21 = 3 \cdot 7$ e $63 = 3^2 \cdot 7$ non sono somme di due quadrati.

## Contare le rappresentazioni

Sia $r_2(n)$ il numero di coppie $(x, y)$ di interi con $x^2 + y^2 = n$. I segni e l'ordine contano, come nella @fig:sqs-opening. Sia $\chi(d)$ uguale a $0$ per $d$ pari, $1$ per $d \equiv 1 \pmod 4$ e $-1$ per $d \equiv 3 \pmod 4$. Allora $\chi$ è completamente moltiplicativa.

::: proposition prop:sqs-r2 (Il numero di rappresentazioni)
Per ogni $n \geq 1$,
$$
r_2(n) = 4 \sum_{d \mid n} \chi(d) .
$$
Se $n = 2^c \prod p_j^{e_j} \prod q_k^{f_k}$ con $p_j \equiv 1$ e $q_k \equiv 3 \pmod 4$, questo numero vale $4 \prod (e_j + 1)$ quando tutti gli $f_k$ sono pari, e $0$ altrimenti.
:::

La somma $\sum_{d \mid n} \chi(d)$ è moltiplicativa per il @thm:arf-multiplicative-sum. In una potenza $p^e$ con $p \equiv 1$ vale $e + 1$, in $2^c$ vale $1$, e in $q^f$ con $q \equiv 3$ vale $1 - 1 + 1 - \dots$, che è $1$ per $f$ pari e $0$ per $f$ dispari. Quindi le due formule coincidono. La dimostrazione che contano davvero i punti è nella @sec:sqs-gaussian. Per esempio, i divisori di 65 sono $1, 5, 13, 65$, tutti $\equiv 1 \pmod 4$, quindi $r_2(65) = 16$. La @fig:sqs-r2 mostra $r_2(n)$ per $n \leq 100$.

::: figure fig:sqs-r2 {fig=t1-sqs-r2 width=0.95}
Il numero $r_2(n)$ di punti sulla circonferenza $x^2 + y^2 = n$ per $n \leq 100$. È 0 per 57 di questi $n$. I valori massimi, 16, si hanno in $65 = 5 \cdot 13$ e $85 = 5 \cdot 17$ (arancione).
:::

In media $r_2(n)$ è $\pi$: la somma $\sum_{n \leq x} r_2(n)$ conta i punti di $\mathbb{Z}^2$ in un disco di area $\pi x$, e a ogni punto corrisponde un suo quadrato di lato 1 vicino al disco.

::: check chk:sqs-two-all
1. Scrivi $221 = 13 \cdot 17$ come somma di due quadrati in due modi con la @prop:sqs-brahmagupta.
2. Quali tra 90, 91 e 92 sono somme di due quadrati?
3. Calcola $r_2(50)$ con la @prop:sqs-r2 ed elenca le coppie $x \geq y \geq 0$.
:::
