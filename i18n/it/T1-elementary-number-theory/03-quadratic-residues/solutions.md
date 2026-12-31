---
title: Soluzioni
source: content/T1-elementary-number-theory/03-quadratic-residues/solutions.md
source_hash: "5aec61c1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:qres-squares
1. Modulo 11: 1, 3, 4, 5, 9. Modulo 19: 1, 4, 5, 6, 7, 9, 11, 16, 17.
2. I residui sono le potenze pari di 3, quindi 9 e 13 sono residui, mentre 3 e 10 sono non residui.
3. $10 = 2 \cdot 5$ è il prodotto di un residuo per un non residuo, quindi è un non residuo. $25 = 5^2$ è un residuo.
:::

::: answer chk:qres-euler
1. $2^3 = 8 \equiv 1$, $3^3 = 27 \equiv -1$ e $6^3 = 216 \equiv -1$ modulo 7. Quindi $\left(\frac{6}{7}\right) = -1 = 1 \cdot (-1)$.
2. $\left(\frac{10}{13}\right) = (-1)(-1) = 1$. Infatti $6^2 = 36 \equiv 10$.
3. $\left(\frac{50}{13}\right) = \left(\frac{2}{13}\right)\left(\frac{5}{13}\right)^2 = -1$. $\left(\frac{-36}{17}\right) = \left(\frac{-1}{17}\right) = (-1)^8 = 1$.
:::

::: answer chk:qres-minus-one-two
1. $-1$ è un quadrato modulo 37 e 73, i primi $\equiv 1 \pmod 4$. 2 è un quadrato modulo 73 e 79, i primi $\equiv \pm 1 \pmod 8$.
2. I valori sono 3, 6, 9, 1, 4. Due di essi, 6 e 9, superano $11/2$, quindi $\mu = 2$ e $\left(\frac{3}{11}\right) = 1$. Infatti $5^2 = 25 \equiv 3$.
3. $8! = 40320 \equiv 13 \pmod{17}$, e $13^2 = 169 \equiv -1$.
:::

::: answer chk:qres-roots
1. $23 \equiv 3 \pmod 4$, quindi $x = 3^{6} = 729 \equiv 16$. Infatti $16^2 = 256 \equiv 3$. L'altra radice è 7.
2. $16 = 2^4 \cdot 1$, quindi $s = 4$ e $q = 1$. Al massimo $s - 1 = 3$ passaggi.
3. Se $z$ è un residuo, allora $c = z^q$ soddisfa $c^{2^{s-1}} = z^{(p-1)/2} \equiv 1$, quindi l'ordine di $c$ è minore di $2^s$. Le sue potenze non possono cancellare un errore $t$ di ordine $2^{s-1}$.
:::

::: answer chk:qres-mod-n
1. $D = 9 - 4 = 5 \equiv 4^2$, quindi ci sono due soluzioni: $2x + 3 \equiv \pm 4$ dà $x \equiv 6$ e $x \equiv 2$.
2. 17 e 25, che sono $\equiv 1 \pmod 8$. 21 non lo è.
3. $120 = 8 \cdot 3 \cdot 5$, quindi ci sono $4 \cdot 2 \cdot 2 = 16$ soluzioni.
:::

::: answer chk:qres-sums
1. I termini per $x = 0, \dots, 6$ sono $1, 1, -1, -1, -1, -1, 1$, con somma $-1$.
2. $11 \equiv 3 \pmod 4$, quindi ci sono $11 + 1 = 12$ soluzioni.
3. $n_{23} = 5$, poiché 2, 3 e 4 sono residui, e $5 < \sqrt{23} + 1 \approx 5.8$. $n_{41} = 3$, ben al di sotto di $\sqrt{41} + 1 \approx 7.4$.
:::

## Esercizi

::: solution exr:qres-list
Modulo 11: 1, 3, 4, 5, 9. Modulo 19: 1, 4, 5, 6, 7, 9, 11, 16, 17. Modulo 23: 1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18. Gli elenchi hanno 5, 9 e 11 elementi. Il numero $-1$ è $10$, $18$ e $22$, e nessuno di essi compare nel rispettivo elenco, poiché tutti e tre i primi sono $\equiv 3 \pmod 4$.
:::

::: solution exr:qres-euler-compute
$3^8 \equiv -1 \pmod{17}$, $5^9 \equiv 1 \pmod{19}$, $6^{11} \equiv 1 \pmod{23}$ e $(-2)^6 = 64 \equiv -1 \pmod{13}$. Quindi i simboli sono $-1$, $1$, $1$ e $-1$.
:::

::: solution exr:qres-solve-11
$x = 5^3 = 125 \equiv 4$, e $4^2 = 16 \equiv 5$. Le radici sono 4 e 7. Poiché $7^5 \equiv -1 \pmod{11}$, 7 è un non residuo.
:::

::: solution exr:qres-gauss-count
Per $a = 3$ i valori $3, 6, 9, 12, 2, 5$ ne hanno due maggiori di $6.5$, quindi $\mu = 2$ e $\left(\frac{3}{13}\right) = 1$. Per $a = 7$ i valori $7, 1, 8, 2, 9, 3$ ne hanno tre maggiori di $6.5$, quindi $\mu = 3$ e $\left(\frac{7}{13}\right) = -1$.
:::

::: solution exr:qres-three-table
I primi sono 11, 13, 23, 37 e 47, tutti $\equiv \pm 1 \pmod{12}$. I primi 5, 7, 17, 19, 29, 31, 41 e 43 sono $\equiv \pm 5 \pmod{12}$ e danno $-1$.
:::

::: solution exr:qres-8k7
$P = p_1 \cdots p_r$ è dispari, quindi $P^2 \equiv 1$ e $N \equiv 7 \pmod 8$. Se $q \mid N$, allora $q$ è dispari e $P^2 \equiv 2 \pmod q$, quindi per il @thm:qres-supplements si ha $q \equiv \pm 1 \pmod 8$. Se tutti i fattori primi soddisfacessero $q \equiv 1 \pmod 8$, allora sarebbe $N \equiv 1$, il che è falso. Un primo $q \equiv 7$ che divide $N$ non è un $p_i$, altrimenti $q \mid 2$. Comincia con $p_1 = 7$ e ripeti.
:::

::: solution exr:qres-product
Sia $g$ una radice primitiva. I residui sono $g^{2j}$ per $0 \leq j < (p - 1)/2$, con prodotto $g^{m}$, $m = (p - 1)(p - 3)/4$. Poiché $g^{(p-1)/2} \equiv -1$, questo è $(-1)^{(p-3)/2} = (-1)^{(p+1)/2}$. Per il teorema di Wilson il prodotto dei non residui è $-1/(-1)^{(p+1)/2} = (-1)^{(p-1)/2}$. Per $p = 7$: $1 \cdot 2 \cdot 4 \equiv 1$ e $3 \cdot 5 \cdot 6 \equiv -1$. Per $p = 13$: $1 \cdot 3 \cdot 4 \cdot 9 \cdot 10 \cdot 12 \equiv -1$ e $2 \cdot 5 \cdot 6 \cdot 7 \cdot 8 \cdot 11 \equiv 1$.
:::

::: solution exr:qres-lift-7
Modulo 7: $x \equiv \pm 3$. Ponendo $x = 3 + 7t$: $9 + 42t \equiv 2 \pmod{49}$ dà $1 + 6t \equiv 0 \pmod 7$, quindi $t = 1$ e $x = 10$. Ponendo $x = 10 + 49u$: $100 + 980u \equiv 2 \pmod{343}$ dà $2 + 20u \equiv 0 \pmod 7$, quindi $u = 2$ e $x = 108$. Le radici sono $\pm 10$ modulo 49 e $108$, $235$ modulo 343.
:::

::: solution exr:qres-quadratic-congruence
$D = 9 - 32 = -23 \equiv 3 \equiv 4^2 \pmod{13}$. Allora $4x + 3 \equiv \pm 4$, quindi $x \equiv 1/4 \equiv 10$ oppure $x \equiv -7/4 \equiv 8$. Per $x^2 \equiv 49 \pmod{120}$: $49 \equiv 1 \pmod 8$ dà 4 radici, e 49 è un residuo modulo 3 e modulo 5, quindi ci sono $4 \cdot 2 \cdot 2 = 16$ soluzioni.
:::

::: solution exr:qres-three-by-gauss
Per $1 \leq k \leq (p - 1)/2$ si ha $3k < 3p/2$. Se $3k > p$, il resto $3k - p$ è inferiore a $p/2$. Quindi $\mu$ conta i $k$ con $p/2 < 3k < p$, cioè $p/6 < k < p/3$, e ce ne sono $\lfloor p/3 \rfloor - \lfloor p/6 \rfloor$. Con $p = 12m + r$, $\mu \equiv \lfloor r/3 \rfloor - \lfloor r/6 \rfloor \pmod 2$. Questo vale 0, 1, 1, 2 per $r = 1, 5, 7, 11$.
:::

::: solution exr:qres-minus-three
1. Se $x$ ha ordine 3, allora $x^3 - 1 = (x - 1)(x^2 + x + 1) \equiv 0$ e $x \not\equiv 1$, quindi $(2x + 1)^2 \equiv -3$. Se $y^2 \equiv -3$, ponendo $x = (y - 1)/2$ si ha $x^2 + x + 1 \equiv 0$, e $x \not\equiv 1$ poiché $p \neq 3$.
2. Un elemento invertibile di ordine 3 esiste esattamente quando $3 \mid p - 1$ (@prop:ord-count-of-order-d), cioè quando $p \equiv 1 \pmod 6$.
3. Sia $p_i \equiv 1 \pmod 6$. $N$ è dispari e non divisibile per 3, e ogni primo $q \mid N$ soddisfa $\left(\frac{-3}{q}\right) = 1$, quindi $q \equiv 1 \pmod 6$. Nessun $p_i$ divide $N$.
:::

::: solution exr:qres-consecutive
Per $1 \leq a \leq p - 2$, il prodotto $\frac14\bigl(1 + \left(\frac{a}{p}\right)\bigr)\bigl(1 + \left(\frac{a+1}{p}\right)\bigr)$ vale 1 quando tutti e due sono residui e 0 altrimenti. Sviluppa e somma. $\sum_{a=1}^{p-2} \left(\frac{a}{p}\right) = -\left(\frac{-1}{p}\right)$ e $\sum_{a=1}^{p-2} \left(\frac{a+1}{p}\right) = -1$. Poiché $4a(a + 1) = (2a + 1)^2 - 1$, la @prop:qres-quadratic-sum dà $\sum_{a=0}^{p-1} \left(\frac{a(a+1)}{p}\right) = -1$, e i termini $a = 0$ e $a = p - 1$ sono 0. Il conteggio è $\bigl(p - 2 - \left(\frac{-1}{p}\right) - 1 - 1\bigr)/4$.
:::

::: solution exr:qres-five-mod-eight
$\bigl(a^{(p-1)/4}\bigr)^2 = a^{(p-1)/2} \equiv 1$, quindi $a^{(p-1)/4} \equiv \pm 1$. Se $+1$: $x^2 = a^{(p+3)/4} = a \cdot a^{(p-1)/4} \equiv a$. Se $-1$: $x^2 = 4a^2 (4a)^{(p-5)/4} = a (4a)^{(p-1)/4} = a \cdot 2^{(p-1)/2} a^{(p-1)/4} \equiv a (-1)(-1)$. Per $a = 10$, $p = 13$: $10^3 \equiv -1$, quindi $x = 20 \cdot 40 \equiv 7$, e $7^2 = 49 \equiv 10$.
:::

::: solution exr:qres-mod-n-count
Per la @prop:qres-mod-n-count con $d = 1$, il numero è $N_2 \cdot 2^r$, dove $r$ è il numero dei primi dispari di $n$. Vale 2 esattamente quando $N_2 = 1$ e $r = 1$ ($n = p^k$ oppure $2p^k$) oppure $N_2 = 2$ e $r = 0$ ($n = 4$). Questi sono i moduli maggiori di 2 che hanno una radice primitiva: un gruppo ciclico di ordine pari ha esattamente due elementi con $x^2 = 1$.
:::

::: solution exr:qres-gauss-two
1. Se $x^2 \equiv 2$, anche $(p - x)^2 \equiv 2$, e uno tra $x$ e $p - x$ è dispari. Allora $x \geq 3$, e $0 < x^2 - 2 < p^2$.
2. $x$ è dispari, quindi $pm = x^2 - 2 \equiv 7 \pmod 8$. Con $p \equiv 3$ ottieni $m \equiv 5$, e con $p \equiv 5$ ottieni $m \equiv 3$. Un prodotto di primi $\equiv \pm 1 \pmod 8$ è $\equiv \pm 1$, quindi $m$ ha un fattore primo $q \equiv \pm 3$, e $q \leq m < p$.
3. $q \mid x^2 - 2$, quindi 2 è un residuo modulo $q$, e $q$ è un primo più piccolo del tipo escluso.
:::

::: solution exr:qres-burgess
1. Un numero di questo tipo è un prodotto di primi minori di $n_p$, che sono residui, quindi è un residuo per la @prop:qres-multiplicative.
2. Ce ne sono 15343, contando 1. Sono circa l'8.4% degli 183395 residui, quindi la maggior parte dei residui ha un fattore primo maggiore di 41.
3. Ogni $n \leq x < p$ privo di fattori primi in $(x^{1/u}, x]$ è un residuo, quindi i non residui fino a $x$ sono al massimo circa $x \ln u$. La somma è almeno $x - 2x \ln u$. Poni $x = p^{1/2} (\ln p)^2$: allora $(1 - 2\ln u) x > \sqrt p \ln p$ per $p$ sufficientemente grande, il che contraddice la disuguaglianza. Quindi $n_p \leq x^{1/u}$, e un $u$ vicino a $\sqrt e$ dà un esponente arbitrariamente vicino a $1/(2\sqrt e)$.
:::

::: solution exr:qres-least-nonresidue-compute
Il valore massimo è $n_p = 43$ per $p = 366791$. I record, indicati come $n_p$ per $p$, sono 2 per 3, 3 per 7, 5 per 23, 7 per 71, 11 per 311 e 13 per 479. Continuano con 17 per 1559, 19 per 5711, 23 per 10559, 29 per 18191, 31 per 31391 e 43 per 366791. Dei 78497 primi dispari, 39276 hanno $n_p = 2$, una frazione di circa 0.5003. La media di $n_p$ è circa 3.65. Per $p = 366791$, $\sqrt p + 1 \approx 606.6$ e $2 (\ln p)^2 \approx 328$, tutti e due ben superiori a 43.
:::
