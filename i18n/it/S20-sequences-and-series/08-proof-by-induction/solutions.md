---
title: Soluzioni
source: content/S20-sequences-and-series/08-proof-by-induction/solutions.md
source_hash: "5c54eafe"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dmn-patterns
1. $p(10) = 151$ e $p(11) = 173$. Entrambi sono primi.
2. $p(41) = 41^2 + 41 + 41 = 41(41 + 2) = 41 \cdot 43$.
3. $3, 5, 17, 257$.
4. Per $n = 11$, $11^2 - 11 + 11 = 121 = 11^2$, che non è primo.
:::

::: answer chk:dmn-principle
1. $P(1)$ è vero, e $P(n)$ implica $P(n + 1)$ per ogni $n \ge 1$.
2. $P(1)$: $2 = 1 \cdot 2$. $P(n)$: $2 + 4 + \dots + 2n = n(n + 1)$. $P(n + 1)$: $2 + 4 + \dots + 2n + 2(n + 1) = (n + 1)(n + 2)$.
3. Il passo base è $2 = 2$. Nel passo induttivo, il primo membro di $P(n + 1)$ è $n(n + 1) + 2(n + 1) = (n + 1)(n + 2)$ per l'ipotesi induttiva.
4. I domino da 1 a 500 cadono. Il domino 501 e quelli successivi restano in piedi.
:::

::: answer chk:dmn-sums
1. Passo base: $2 = 2^2 - 2$. Passo: $2 + \dots + 2^n + 2^{n + 1} = 2^{n + 1} - 2 + 2^{n + 1} = 2^{n + 2} - 2$.
2. $(n + 1)(n + 2)$.
3. $\frac12 + \frac16 + \frac1{12} = \frac34$, e $\frac{3}{3 + 1} = \frac34$.
4. $M_1, \dots, M_5 = 1, 3, 7, 15, 31$, e $2^5 - 1 = 31$.
:::

::: answer chk:dmn-divisibility
1. Passo base: $3 - 1 = 2$. Passo: $3^{n + 1} - 1 = 3(3^n - 1) + 2$, somma di due numeri pari.
2. $(n + 1)^3 - (n + 1) = (n^3 - n) + 3n(n + 1)$. La seconda parte è divisibile per 3, e anche per 6, poiché $n(n + 1)$ è pari.
3. È vero per $n = 1, 4, 5, 6$ e falso per $n = 2, 3$ ($9 = 9$ e $27 < 28$). Una dimostrazione partirebbe da $m = 4$.
4. $m = 7$: $1 \cdot 2 \cdots 6 = 720 < 729 = 3^6$, ma $1 \cdot 2 \cdots 7 = 5040 > 2187 = 3^7$.
:::

::: answer chk:dmn-pitfalls
1. Se $n = n + 1$, somma 1 a entrambi i membri: $n + 1 = n + 2$, che è $P(n + 1)$. Ma $P(1)$ dice $1 = 2$, quindi non c'è passo base.
2. Per $n \ge 2$, quando il gruppo di $n + 1 \ge 3$ cavalli ha un cavallo in mezzo.
3. $84 = 4 \cdot 21$, $4 = 2 \cdot 2$, $21 = 3 \cdot 7$, quindi $84 = 2 \cdot 2 \cdot 3 \cdot 7$.
4. $F_{10} F_8 - F_9^2 = 55 \cdot 21 - 34^2 = 1155 - 1156 = -1$, e $(-1)^9 = -1$.
:::

## Esercizi

::: solution exr:dmn-write
(a) $P(1)$: $1 = 1 \cdot 1$. $P(n + 1)$: $1 + 5 + \dots + (4n - 3) + (4n + 1) = (n + 1)(2n + 1)$. (b) $P(1)$: 6 è divisibile per 6. $P(n + 1)$: $7^{n + 1} - 1$ è divisibile per 6. (c) $P(1)$: $3 \ge 3$. $P(n + 1)$: $3^{n + 1} \ge 2n + 3$.
:::

::: solution exr:dmn-three-step
Passo base: $1 = \frac{1 \cdot 2}{2}$. Passo: $\frac{n(3n - 1)}{2} + (3n + 1) = \frac{3n^2 + 5n + 2}{2} = \frac{(n + 1)(3n + 2)}{2}$, che è la formula per $n + 1$.
:::

::: solution exr:dmn-product
$2 \cdot \frac32 \cdot \frac43 = 4$. Congettura: il prodotto di $n$ fattori è $n + 1$. Passo base: $1 + 1 = 2$. Passo: $(n + 1)\left(1 + \frac1{n + 1}\right) = (n + 1) + 1 = n + 2$.
:::

::: solution exr:dmn-find-error
Linh parte da $P(n + 1)$, che deve dimostrare, e arriva a $P(n)$. Questo dimostra «$P(n + 1)$ implica $P(n)$», la direzione sbagliata. Passo corretto: $2 + \dots + 2n + 2(n + 1) = n(n + 1) + 2(n + 1) = (n + 1)(n + 2)$ per l'ipotesi induttiva.
:::

::: solution exr:dmn-neighbours
Passo base: $2 = \frac{1 \cdot 2 \cdot 3}{3}$. Passo: $\frac{n(n + 1)(n + 2)}{3} + (n + 1)(n + 2) = \frac{(n + 1)(n + 2)(n + 3)}{3}$.
:::

::: solution exr:dmn-guess-thirds
$S_1 = \frac14$, $S_2 = \frac27$, $S_3 = \frac3{10}$. Congettura: $S_n = \frac{n}{3n + 1}$. Passo: $\frac{n}{3n + 1} + \frac1{(3n + 1)(3n + 4)} = \frac{3n^2 + 4n + 1}{(3n + 1)(3n + 4)} = \frac{(3n + 1)(n + 1)}{(3n + 1)(3n + 4)} = \frac{n + 1}{3n + 4}$.
:::

::: solution exr:dmn-six
Passo base: $1 + 5 = 6$. Passo: $(n + 1)^3 + 5(n + 1) = (n^3 + 5n) + 3n(n + 1) + 6$. Poiché $n(n + 1)$ è pari, $3n(n + 1)$ è divisibile per 6, e anche le altre due parti lo sono.
:::

::: solution exr:dmn-cubes
$2^9 = 512 < 729 = 9^3$ e $2^{10} = 1024 > 1000 = 10^3$. Passo per $n \ge 10$: $2^{n + 1} > 2n^3 > \left(\frac{n + 1}{n}\right)^3 n^3 = (n + 1)^3$, poiché $\left(\frac{n + 1}{n}\right)^3 \le 1.1^3 = 1.331 < 2$.
:::

::: solution exr:dmn-recursive
$a_2 = 4$, $a_3 = 10$, $a_4 = 28$, quindi $a_n = 3^{n - 1} + 1$. Passo base: $3^0 + 1 = 2$. Passo: $a_{n + 1} = 3(3^{n - 1} + 1) - 2 = 3^n + 1$.
:::

::: solution exr:dmn-fib-bound
Passi base: $F_1 = 1 < 2$ e $F_2 = 1 < 4$. Passo: se $F_n < 2^n$ e $F_{n + 1} < 2^{n + 1}$, allora $F_{n + 2} = F_{n + 1} + F_n < 2^{n + 1} + 2^n < 2^{n + 1} + 2^{n + 1} = 2^{n + 2}$.
:::

::: solution exr:dmn-lines
Una retta forma $2 = 1 + 1$ regioni. La nuova retta $n + 1$ incontra le $n$ vecchie rette in $n$ punti distinti, che la dividono in $n + 1$ pezzi. Ogni pezzo spezza una vecchia regione in due, quindi ci sono $n + 1$ nuove regioni: $1 + \frac{n(n + 1)}{2} + (n + 1) = 1 + \frac{(n + 1)(n + 2)}{2}$.
:::

::: solution exr:dmn-coins
$8 = 3 + 5$, $9 = 3 + 3 + 3$ e $10 = 5 + 5$. Per $n + 1 \ge 11$, l'importo $n - 2$ è maggiore o uguale a 8, quindi per ipotesi si può pagare. Aggiungi una moneta da 3.
:::

::: hint exr:dmn-binary
Passo base: $1 = 2^0$. Passo: sia $2^k$ la più grande potenza di 2 tale che $2^k \le n + 1$. Se $n + 1 = 2^k$, abbiamo finito. Altrimenti $n + 1 - 2^k$ è compreso tra 1 e $n$, ed è minore di $2^k$, quindi le sue potenze di 2 sono tutte diverse da $2^k$.
:::

::: hint exr:dmn-fib-add
Per $m = 3$, $n = 4$: $F_7 = 13 = 1 \cdot 3 + 2 \cdot 5$. Passi base: $n = 1$ dà $F_{m + 1} = F_{m - 1} + F_m$, e $n = 2$ dà $F_{m + 2} = F_{m - 1} + 2F_m = F_{m + 1} + F_m$. Passo: somma gli enunciati per $n$ e $n + 1$.
:::

::: hint exr:dmn-all-equal
Prova con $n = 1$, $a = 2$ e $b = 1$. Allora $b - 1 = 0$, che non è un numero intero $\ge 1$, quindi $P(1)$ non si applica.
:::

::: hint exr:dmn-squares-bound
Da «$< 2$» il passo dà solo «$< 2 + \frac1{(n + 1)^2}$». Per l'enunciato più forte, dimostra che $2 - \frac1n + \frac1{(n + 1)^2} \le 2 - \frac1{n + 1}$, che si riduce a $n^2 + 2n \le (n + 1)^2$.
:::
