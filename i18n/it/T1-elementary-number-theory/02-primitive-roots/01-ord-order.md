---
title: L'ordine di un elemento invertibile
source: content/T1-elementary-number-theory/02-primitive-roots/01-ord-order.md
source_hash: "f3ef0093"
translator: agent
reviewed_by: ""
---

Il teorema di Eulero dà un esponente che manda ogni elemento invertibile in 1. Per un singolo elemento invertibile, un esponente più piccolo spesso fa lo stesso. Modulo 11, $3^5 \equiv 1$ benché $\varphi(11) = 10$, e modulo 12 ogni elemento invertibile ha $a^2 \equiv 1$.

::: definition def:ord-order (Ordine modulo n)
Sia $n \geq 2$ e $\gcd(a, n) = 1$. L'**ordine moltiplicativo** di $a$ modulo $n$ è il più piccolo intero $k \geq 1$ tale che $a^k \equiv 1 \pmod n$. Lo scriviamo $\operatorname{ord}_n(a)$ e spesso diciamo solo l'ordine di $a$.
:::

L'ordine esiste, poiché $a^{\varphi(n)} \equiv 1$ per la @prop:euler-theorem, quindi qualche esponente $k \geq 1$ funziona. Solo gli elementi invertibili hanno un ordine: se $a^k \equiv 1$ con $k \geq 1$, allora $a \cdot a^{k-1} \equiv 1$, quindi $a$ è invertibile. Gli ordini modulo 11 sono

$$
\begin{array}{c|cccccccccc} a & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 \\ \hline \operatorname{ord}_{11}(a) & 1 & 10 & 5 & 5 & 5 & 10 & 10 & 10 & 5 & 2 \end{array}
$$

Ogni ordine qui divide 10. Non è un caso, e il risultato successivo spiega perché.

::: proposition prop:ord-divides (Esponenti che danno 1)
Sia $\gcd(a, n) = 1$ e $d = \operatorname{ord}_n(a)$. Allora $a^m \equiv 1 \pmod n$ se e solo se $d \mid m$. Più in generale, $a^i \equiv a^j$ se e solo se $i \equiv j \pmod d$. In particolare $d$ divide $\varphi(n)$.
:::

::: proof
Dividi $m$ per $d$: $m = qd + r$ con $0 \leq r < d$. Allora $a^m = (a^d)^q a^r \equiv a^r$. Se $a^m \equiv 1$, allora $a^r \equiv 1$, e $r = 0$, poiché $d$ è il più piccolo esponente positivo che dà 1. Quindi $d \mid m$. Viceversa, se $m = qd$, allora $a^m = (a^d)^q \equiv 1$. Per la seconda affermazione, sia $i \geq j$ e moltiplica $a^i \equiv a^j$ per l'inverso di $a^j$: la congruenza vale esattamente quando $a^{i-j} \equiv 1$, cioè quando $d \mid i - j$. Il teorema di Eulero e la prima affermazione danno $d \mid \varphi(n)$.
:::

Quindi le potenze $1, a, a^2, \dots, a^{d-1}$ sono $d$ elementi invertibili distinti, e dopo di loro l'elenco si ripete con periodo $d$. Su un orologio degli elementi invertibili, le potenze di $a$ formano un ciclo chiuso di lunghezza $d$, come nella @fig:ord-opening. La proposizione rende facili anche le potenze grandi. Modulo 11, $3^{1000} \equiv 1$, poiché $5 \mid 1000$.

La @fig:ord-orders-table mostra gli ordini per tutti i moduli fino a 20. In alcune righe appare un ordine uguale a $\varphi(n)$, e nelle righe di 8, 12, 15, 16 e 20 non appare. La @sec:ord-which-n spiega questo schema.

::: figure fig:ord-orders-table {fig=t1-ord-orders-table width=0.95}
Gli ordini modulo $n$ per $n = 2, \dots, 20$. La cella nella riga $n$ e nella colonna $a$ contiene $\operatorname{ord}_n(a)$, oppure un punto quando $a$ non è invertibile. Le celle blu hanno ordine $\varphi(n)$. Le righe di 8, 12, 15, 16 e 20 (arancione) non hanno celle blu.
:::

Come cambia l'ordine quando passi a una potenza di $a$? Una potenza di un elemento invertibile di ordine $d$ ha un ordine che divide $d$. Il valore esatto dipende da un massimo comune divisore.

::: proposition prop:ord-order-of-power (L'ordine di una potenza)
Sia $\gcd(a, n) = 1$, $d = \operatorname{ord}_n(a)$ e $k \geq 1$. Allora
$$
\operatorname{ord}_n(a^k) = \frac{d}{\gcd(k, d)}.
$$
In particolare $a^k$ ha ordine $d$ esattamente quando $\gcd(k, d) = 1$.
:::

::: proof
Sia $g = \gcd(k, d)$. Per la @prop:ord-divides, $(a^k)^m \equiv 1$ esattamente quando $d \mid km$. Dividi per $g$: questo vale esattamente quando $d/g$ divide $(k/g) m$. Poiché $\gcd(d/g, k/g) = 1$, questo vale esattamente quando $d/g \mid m$, per il lemma di Euclide. Quindi il più piccolo $m \geq 1$ con questa proprietà è $d/g$.
:::

Modulo 11, 2 ha ordine 10. Quindi $4 = 2^2$ ha ordine $10/2 = 5$, $10 \equiv 2^5$ ha ordine $10/5 = 2$, e $8 = 2^3$ ha ordine 10, come mostra la tabella. Tra le potenze $a, a^2, \dots, a^d$, esattamente $\varphi(d)$ hanno ancora ordine $d$, una per ogni $k \leq d$ coprimo con $d$.

Servirà anche un fatto sugli ordini e il teorema cinese dei resti. Sia $\gcd(m, n) = 1$. Allora $a^e \equiv 1 \pmod{mn}$ esattamente quando $a^e \equiv 1$ modulo $m$ e modulo $n$. Quindi per la @prop:ord-divides,
$$
\operatorname{ord}_{mn}(a) = \operatorname{lcm}\bigl(\operatorname{ord}_m(a), \operatorname{ord}_n(a)\bigr).
$$
Per esempio $\operatorname{ord}_{77}(2) = \operatorname{lcm}(3, 10) = 30$, poiché 2 ha ordine 3 modulo 7 e ordine 10 modulo 11.

::: check chk:ord-order
1. Trova $\operatorname{ord}_{13}(3)$ e $\operatorname{ord}_{13}(2)$.
2. L'ordine di 2 modulo 7 è 3. Per quali $m$ si ha $2^m \equiv 1 \pmod 7$? Trova $2^{100} \bmod 7$.
3. Se $\operatorname{ord}_n(a) = 12$, qual è l'ordine di $a^8$? Di $a^5$?
:::
