---
title: Soluzioni
source: content/T1-elementary-number-theory/06-sums-of-squares/solutions.md
source_hash: "2c51a0b7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sqs-two-primes
1. $29 = 5^2 + 2^2$, $37 = 6^2 + 1^2$ e $41 = 5^2 + 4^2$.
2. $x = 1$ e $y = 4$ funzionano, poiché $4 \cdot 1 = 4$. Allora $1^2 + 4^2 = 17$.
3. Il lemma di Thue vale ancora, ma nessun $a$ soddisfa $a^2 \equiv -1 \pmod p$, quindi nulla impone $p \mid x^2 + y^2$.
:::

::: answer chk:sqs-two-all
1. Con $13 = 3^2 + 2^2$ e $17 = 4^2 + 1^2$, l'identità dà $(12 - 2)^2 + (3 + 8)^2 = 10^2 + 11^2$ e $(12 + 2)^2 + (3 - 8)^2 = 14^2 + 5^2$.
2. $90 = 2 \cdot 3^2 \cdot 5 = 9^2 + 3^2$ lo è. $91 = 7 \cdot 13$ e $92 = 2^2 \cdot 23$ non lo sono, poiché 7 e 23 compaiono alla prima potenza.
3. $50 = 2 \cdot 5^2$, quindi $r_2(50) = 4 \cdot 3 = 12$. Le coppie sono $(7, 1)$, con 8 forme ordinate e con segni, e $(5, 5)$, con 4.
:::

::: answer chk:sqs-gaussian
1. $N(3 + 4i) = 25$, e $3 + 4i = (2 + i)^2$, dove $2 + i$ ha norma prima 5.
2. $2 = -i (1 + i)^2$ e $13 = (3 + 2i)(3 - 2i)$ non sono primi gaussiani. 3 e 7 lo sono, poiché sono $\equiv 3 \pmod 4$.
3. $(7 + 5i)/(2 + i) = (19 + 3i)/5 = 3.8 + 0.6i$, quindi $\kappa = 4 + i$, e $\rho = 7 + 5i - (4 + i)(2 + i) = -i$, di norma $1 \leq 5/2$.
:::

::: answer chk:sqs-four
1. $15 = 3^2 + 2^2 + 1^2 + 1^2$, $23 = 3^2 + 3^2 + 2^2 + 1^2$ e $30 = 5^2 + 2^2 + 1^2 + 0^2$.
2. $x = 1$, $y = 3$ danno $1 + 9 + 1 = 11$.
3. $r_4(3) = 8(1 + 3) = 32$. Le quadruple sono $(\pm 1, \pm 1, \pm 1, 0)$ con lo 0 in una delle quattro posizioni, e $4 \cdot 8 = 32$.
:::

## Esercizi

::: solution exr:sqs-write
$97 = 9^2 + 4^2$, $221 = 14^2 + 5^2 = 11^2 + 10^2$ e $1000 = 30^2 + 10^2 = 26^2 + 18^2$. Per quattro quadrati, $31 = 5^2 + 2^2 + 1^2 + 1^2$ e $60 = 7^2 + 3^2 + 1^2 + 1^2$.
:::

::: solution exr:sqs-criterion
$98 = 2 \cdot 7^2 = 7^2 + 7^2$ lo è. $99 = 3^2 \cdot 11$ non lo è, poiché $11 \equiv 3$ compare una volta. $125 = 5^3 = 11^2 + 2^2 = 10^2 + 5^2$ lo è. $147 = 3 \cdot 7^2$ e $1001 = 7 \cdot 11 \cdot 13$ non lo sono.
:::

::: solution exr:sqs-factor
$2 = -i (1 + i)^2$, $5 = (2 + i)(2 - i)$, $13 = (3 + 2i)(3 - 2i)$, e $65 = (2 + i)(2 - i)(3 + 2i)(3 - 2i)$. Un elemento di norma 65 prende un fattore di norma 5 e uno di norma 13. A meno di elementi invertibili e coniugio, $(2 + i)(3 + 2i) = 4 + 7i$ e $(2 + i)(3 - 2i) = 8 - i$. Quindi $65 = 7^2 + 4^2 = 8^2 + 1^2$, e non esiste altro modo.
:::

::: solution exr:sqs-r2-325
$325 = 5^2 \cdot 13$, quindi $r_2(325) = 4 \cdot 3 \cdot 2 = 24$. Le rappresentazioni sono $18^2 + 1^2$, $17^2 + 6^2$ e $15^2 + 10^2$. Ognuna ha $x > y > 0$, quindi dà 8 coppie ordinate e con segni, e $3 \cdot 8 = 24$.
:::

::: solution exr:sqs-gcd
La prima divisione dà $5 + 12i = (3 + i)(3 + 4i) - 3i$. La seconda dà $3 + 4i = (-1 + i)(-3i) + i$, e poi $-3i = -3 \cdot i$ con resto 0. Quindi il massimo comune divisore è $i$, un elemento invertibile, e i due numeri sono coprimi. Questo è coerente con le fattorizzazioni: $3 + 2i$ e $2 + i$ hanno le diverse norme 13 e 5, quindi non sono associati, e i due numeri non hanno un primo gaussiano in comune.
:::

::: solution exr:sqs-rational
Scrivi $n = (a/c)^2 + (b/c)^2$ con interi $a, b$ e $c \geq 1$. Allora $n c^2 = a^2 + b^2$. Per il @thm:sqs-two-squares, ogni primo $q \equiv 3 \pmod 4$ compare in $a^2 + b^2$ con esponente pari. Compare con esponente pari anche in $c^2$, quindi anche in $n$. Per lo stesso teorema, $n$ è una somma di due quadrati di interi.
:::

::: solution exr:sqs-hypotenuse
Scrivi $p = x^2 + y^2$. Allora $p^2 = (x^2 - y^2)^2 + (2xy)^2$, e tutti e due i termini sono non nulli, poiché $p$ è dispari e primo, quindi $x \neq \pm y$ e $xy \neq 0$. Per $13 = 3^2 + 2^2$ il triangolo è $5, 12, 13$. Per $29 = 5^2 + 2^2$ è $21, 20, 29$. Per 7, un triangolo darebbe $49 = a^2 + b^2$ con $a, b > 0$. Per il @lem:sqs-divides-both, $7 \mid a$ e $7 \mid b$, quindi uno di essi è 0. Quindi non esiste nessuno.
:::

::: solution exr:sqs-uniqueness
Per $p = 2$ l'enunciato è chiaro, quindi sia $p$ dispari. Prima dimostrazione: $a + bi$ e $c + di$ hanno norma prima $p$, quindi sono primi gaussiani. Da $(a + bi)(a - bi) = (c + di)(c - di)$ e dalla fattorizzazione unica, $c + di$ è $a + bi$ oppure $a - bi$ per un elemento invertibile. Moltiplicare per $\pm 1$ e $\pm i$ cambia solo i segni e scambia le due parti, quindi $\{c^2, d^2\} = \{a^2, b^2\}$.

Seconda dimostrazione: modulo $p$ si ha $b^2 \equiv -a^2$ e $d^2 \equiv -c^2$, quindi $(ac + bd)(ac - bd) = a^2 c^2 - b^2 d^2 \equiv a^2 c^2 - a^2 c^2 = 0$. Per l'identità della @prop:sqs-brahmagupta, $p^2 = (ac + bd)^2 + (ad - bc)^2 = (ac - bd)^2 + (ad + bc)^2$. Supponi $p \mid ac + bd$. Poiché $|ac + bd| \leq p$, o $ac + bd = \pm p$ e $ad = bc$, oppure $ac + bd = 0$. I vettori $(a, b)$ e $(c, d)$ hanno la stessa lunghezza, quindi nel primo caso $(c, d) = \pm (a, b)$, e nel secondo $(c, d) = \pm (-b, a)$. Il caso $p \mid ac - bd$ è identico con $d$ sostituito da $-d$. Quindi $p$ ha le 8 rappresentazioni $(\pm a, \pm b)$ e $(\pm b, \pm a)$, e nessuna altra; sono distinte poiché $a \neq \pm b$ e $ab \neq 0$.
:::

::: solution exr:sqs-x2-2y2
Se $p = x^2 + 2y^2$ è dispari, allora $x$ è dispari e $x^2 \equiv 1 \pmod 8$, mentre $2y^2$ è $0$ oppure $2$ modulo 8. Quindi $p \equiv 1$ oppure $3 \pmod 8$. Viceversa, per questi $p$ le leggi supplementari danno $\left(\frac{-2}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{2}{p}\right) = 1$. Scegli $a$ con $a^2 \equiv -2$, e applica il lemma di Thue: $ax \equiv y$ con $0 < |x|, |y| < \sqrt p$. Allora $y^2 + 2x^2 \equiv (a^2 + 2) x^2 \equiv 0 \pmod p$ e $0 < y^2 + 2x^2 < 3p$. Se è uguale a $p$, abbiamo finito. Se è uguale a $2p$, allora $y$ è pari, $y = 2y'$, e $p = x^2 + 2y'^2$.
:::

::: solution exr:sqs-sqrt-minus-5
La norma è moltiplicativa, come per $\mathbb{Z}[i]$. Le norme sono $N(2) = 4$, $N(3) = 9$ e $N(1 \pm \sqrt{-5}) = 6$. Un divisore che non è $\pm 1$ e non è $\pm$ il numero stesso avrebbe norma 2 o 3. Ma $a^2 + 5b^2 = 2$ oppure $3$ non ha soluzione, poiché deve essere $b = 0$ e 2, 3 non sono quadrati. Il numero 2 non è $\pm (1 \pm \sqrt{-5})$, quindi le due fattorizzazioni di 6 sono diverse. La divisione con resto non funziona: per $\alpha = 1 + \sqrt{-5}$ e $\beta = 2$, i quattro candidati più vicini $\kappa = 0, 1, \sqrt{-5}, 1 + \sqrt{-5}$ danno tutti un resto di norma 6, maggiore di $N(2) = 4$. Il rettangolo di lato 1 e $\sqrt 5$ è troppo lungo per il passaggio di arrotondamento.
:::

::: solution exr:sqs-descent
Dimostra di più: per ogni $k \geq 1$, una soluzione di $x^2 + y^2 + z^2 = 2^k xyz$ ha $x, y, z$ tutti pari. Il secondo membro è pari, quindi tra $x, y, z$ i dispari sono in numero pari. Se due sono dispari, il primo membro è $2 \pmod 4$, mentre il secondo membro è divisibile per $2^{k+1} \geq 4$, poiché il terzo numero è pari. Quindi tutti e tre sono pari, e $(x/2, y/2, z/2)$ risolve l'equazione con $2^{k+1}$. Per induzione, $2^m$ divide $x, y, z$ per ogni $m$, quindi $x = y = z = 0$.
:::

::: solution exr:sqs-zagier
Scrivi $s' = \iota(s) = (x', y', z')$. Nel primo caso, $x' = x + 2z > 2z = 2y'$, quindi $s'$ è nel terzo caso. Nel terzo caso, $x' = x - 2y < x - 2y + z = y' - z'$, quindi $s'$ è nel primo caso. Nel secondo caso, $x' = 2y - x < 2y = 2y'$ e $y' - z' = 2y - x - z < x'$, quindi $s'$ è nel secondo caso. Ora applica le formule due volte. Dal primo caso, $\iota(s') = (x' - 2y', x' - y' + z', y') = (x, y, z)$. Dal terzo, $\iota(s') = (x' + 2z', z', y' - x' - z') = (x, y, z)$. Dal secondo, $\iota(s') = (2y - (2y - x), y, (2y - x) - y + (x - y + z)) = (x, y, z)$.

Per $p = 29$, $S = \{(1, 1, 7), (1, 7, 1), (3, 1, 5), (3, 5, 1), (5, 1, 1)\}$. Lo scambio fissa $(5, 1, 1)$, e $29 = 5^2 + 2^2$.
:::

::: solution exr:sqs-liouville
Poiché $(a + b)^4 + (a - b)^4 = 2a^4 + 12 a^2 b^2 + 2b^4$, il secondo membro è $6 \sum a_i^4 + 12 \sum_{i < j} a_i^2 a_j^2$, perché ogni $a_i$ compare in tre coppie. Questo è $6 (\sum a_i^2)^2$. Quindi se $m$ è una somma di quattro quadrati, allora $6m^2$ è una somma di 12 quarte potenze. Ora scrivi $n = 6N + r$ con $0 \leq r \leq 5$ e $N = m_1^2 + m_2^2 + m_3^2 + m_4^2$ per il @thm:sqs-four-squares. Ogni $m_i$ è a sua volta una somma di quattro quadrati, quindi $6N = \sum 6 m_i^2$ è una somma di 48 quarte potenze, e $r$ è una somma di $r$ copie di $1^4$. In totale al massimo 53.
:::

::: solution exr:sqs-count
Tutti e due i metodi trovano 216 341 somme di due quadrati fino a $10^6$. Il criterio richiede il più piccolo fattore primo di ogni $n$, da un crivello, e poi gli esponenti dei primi $\equiv 3 \pmod 4$. Il test `TestCount` del pacchetto `squares` esegue il primo conteggio. Poiché $10^6 / \sqrt{\log 10^6} \approx 269{,}040$, il rapporto è circa $0.80$. Quindi le somme di due quadrati crescono un po' più lentamente di $x$, per un fattore circa $1/\sqrt{\log x}$.
:::
