---
title: Congruenze polinomiali e teorema di Lagrange
source: content/T1-elementary-number-theory/01-integers-mod-n/05-zn-lagrange.md
source_hash: "8a57a955"
translator: agent
reviewed_by: ""
---

Nei numeri reali, un polinomio di grado $d$ ha al massimo $d$ radici. Modulo un primo vale lo stesso, e questo fatto semplice ha conseguenze forti. Modulo un numero composto non vale.

::: definition def:zn-polynomial-congruence (Congruenza polinomiale)
Sia $n \geq 2$ e sia $f(x) = c_d x^d + \dots + c_1 x + c_0$ con coefficienti interi. Una **congruenza polinomiale** è una congruenza $f(x) \equiv 0 \pmod n$. Le sue radici modulo $n$ sono le classi $x$ di $\mathbb{Z}/n\mathbb{Z}$ con $f(x) = 0$. Il grado di $f$ modulo $n$ è il più grande $k$ tale che $n \nmid c_k$.
:::

Il grado modulo $n$ può essere minore del grado: $6x^2 + x + 1$ ha grado 1 modulo 3 e modulo 2. Se $f(a) \equiv 0$ e $a \equiv a'$, allora $f(a') \equiv 0$ per la @prop:pc-congruence-arithmetic, quindi le radici sono classi, e le contiamo in $\mathbb{Z}/n\mathbb{Z}$.

## Al massimo d radici modulo un primo

::: theorem thm:zn-lagrange (Teorema di Lagrange sulle congruenze polinomiali)
Sia $p$ un primo e sia $f$ con coefficienti interi e grado $d \geq 0$ modulo $p$. Allora $f(x) \equiv 0 \pmod p$ ha al massimo $d$ radici modulo $p$.
:::

::: proof
Scartiamo i termini i cui coefficienti sono multipli di $p$. Questo non cambia nessun valore di $f$ modulo $p$, quindi possiamo supporre $p \nmid c_d$. Procediamo per induzione su $d$. Per $d = 0$, $f = c_0$ con $p \nmid c_0$ non ha radici. Sia $d \geq 1$ e sia $a$ una radice; se non ce ne sono, abbiamo finito. La divisione per $x - a$ dà
$$ f(x) = (x - a) g(x) + f(a) , $$
dove $g$ ha coefficienti interi e coefficiente direttore $c_d$, quindi $g$ ha grado $d - 1$ modulo $p$. Sia $b$ una qualsiasi radice. Allora $(b - a) g(b) \equiv f(b) - f(a) \equiv 0 \pmod p$. Modulo $p$ non ci sono divisori dello zero, quindi $b \equiv a$ oppure $g(b) \equiv 0$. Per induzione $g$ ha al massimo $d - 1$ radici, e così $f$ ne ha al massimo $d$.
:::

Questo è il **teorema di Lagrange sulle congruenze polinomiali**. La dimostrazione usa un fatto su $p$: il prodotto di due classi non nulle non è 0. Questo non vale per $n$ composto, e allora non vale il teorema. Modulo 8 la congruenza $x^2 \equiv 1$ ha quattro radici, 1, 3, 5 e 7, poiché $(x - 1)(x + 1)$ è il prodotto di due numeri pari, uno dei quali multiplo di 4. La @fig:zn-squares-mod-8 confronta questo caso con $p = 7$.

::: figure fig:zn-squares-mod-8 {fig=t1-zn-squares-mod-8 width=0.9}
I quadrati $x^2$ di tutte le classi $x$. (a) Modulo 7, solo 1 e 6 hanno quadrato 1 (blu), al massimo due come vuole per il grado 2 il @thm:zn-lagrange. (b) Modulo 8, le quattro classi 1, 3, 5 e 7 hanno quadrato 1.
:::

Il teorema di Fermat dice che ognuna delle $p - 1$ classi $1, \dots, p - 1$ è una radice di $x^{p-1} - 1$. Il teorema di Lagrange dà allora la fattorizzazione di questo polinomio modulo $p$.

::: proposition prop:zn-fermat-factor (Fattorizzazione di $x^{p-1} - 1$)
Sia $p$ un primo. Ogni coefficiente del polinomio
$$ h(x) = x^{p-1} - 1 - (x - 1)(x - 2) \cdots (x - (p - 1)) $$
è un multiplo di $p$.
:::

::: proof
I termini $x^{p-1}$ si cancellano, quindi $h$ ha grado al più $p - 2$. Ogni $k$ con $1 \leq k \leq p - 1$ è una radice di $h$ modulo $p$, poiché $k^{p-1} \equiv 1$ (@thm:fermat-little) e il prodotto ha il fattore $k - k = 0$. Se un coefficiente di $h$ non fosse multiplo di $p$, allora $h$ avrebbe grado al più $p - 2$ modulo $p$ e $p - 1$ radici, contro il @thm:zn-lagrange.
:::

## Teorema di Wilson

Confronta i termini noti nella @prop:zn-fermat-factor: $-1 \equiv (-1)^{p-1} (p - 1)! \pmod p$. Per $p$ dispari, $(-1)^{p-1} = 1$, e per $p = 2$ tutti e due i membri sono dispari. Questo dà il **teorema di Wilson**, e vale anche il viceversa.

::: theorem thm:zn-wilson (Teorema di Wilson)
Un intero $n \geq 2$ è primo se e solo se $(n - 1)! \equiv -1 \pmod n$.
:::

::: proof
Per un primo $n$ il teorema segue dalla @prop:zn-fermat-factor, come sopra. Ecco una seconda dimostrazione, che la @fig:zn-wilson-pairs mostra per $p = 13$. Accoppia ogni elemento invertibile modulo $p$ con il suo inverso. Un elemento invertibile è l'inverso di se stesso quando $a^2 \equiv 1$, cioè quando $p \mid (a - 1)(a + 1)$, quindi solo per $a \equiv 1$ e $a \equiv -1$. Gli altri elementi invertibili si dispongono in coppie di prodotto 1. Quindi il prodotto di tutti gli elementi invertibili $1, \dots, p - 1$ è $1 \cdot (-1) = -1$.

Per il viceversa, sia $n$ composto, $n = ab$ con $1 < a < n$. Allora $a \leq n - 1$, quindi $a$ divide $(n - 1)!$. Se fosse $(n - 1)! \equiv -1 \pmod n$, allora $a$ dividerebbe anche $(n - 1)! + 1$, e quindi $a \mid 1$. Questo è falso, quindi $(n - 1)! \not\equiv -1$.
:::

::: figure fig:zn-wilson-pairs {fig=t1-zn-wilson-pairs width=0.45}
Gli elementi invertibili modulo 13 su un quadrante, ogni coppia di inversi unita da una corda: $2 \cdot 7$, $3 \cdot 9$, $4 \cdot 10$, $5 \cdot 8$ e $6 \cdot 11$ danno $1$ modulo 13. Solo 1 e 12 (cerchi arancioni) sono inversi di se stessi. Quindi $12! \equiv 1 \cdot 12 \equiv -1 \pmod{13}$.
:::

Il teorema di Wilson è un test di primalità, ma lento. Calcolare $(n - 1)!$ modulo $n$ richiede $n - 2$ moltiplicazioni, molte più di quante ne servono con la divisione per tentativi. Il Capitolo 11 dà test che richiedono circa mille moltiplicazioni per ogni prova su un intero di cento cifre.

::: example ex:zn-wilson-composite (Il viceversa per $n = 9$)
$8! = 40320 = 4480 \cdot 9$, quindi $8! \equiv 0 \pmod 9$, non $-1$. Infatti $(n - 1)! \equiv 0 \pmod n$ per ogni $n$ composto diverso da 4, e $3! = 6 \equiv 2 \pmod 4$.
:::

::: check chk:zn-lagrange
1. Quante radici ha $x^2 + x \equiv 0$ modulo 7, e modulo 6?
2. Calcola $16! \bmod 17$ e $15! \bmod 17$.
3. Perché $x^3 \equiv x \pmod 6$ vale per tutte e sei le classi, benché il grado sia 3?
:::
