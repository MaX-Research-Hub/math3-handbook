---
title: Congruenze quadratiche modulo n
source: content/T1-elementary-number-theory/03-quadratic-residues/05-qres-mod-n.md
source_hash: "aa8f4058"
translator: agent
reviewed_by: ""
---

Questa sezione risolve $a x^2 + b x + c \equiv 0$ modulo $n$ qualsiasi. Il teorema cinese dei resti riduce il problema alle potenze di primi, come nella @prop:zn-root-count, e il completamento del quadrato lo riduce a $x^2 \equiv d$.

## Completamento del quadrato

Sia $p$ un primo dispari e $p \nmid a$. Moltiplica la congruenza per l'elemento invertibile $4a$:
$$
4a(a x^2 + b x + c) = (2 a x + b)^2 - (b^2 - 4ac).
$$
Quindi $a x^2 + b x + c \equiv 0 \pmod p$ esattamente quando $y = 2ax + b$ soddisfa $y^2 \equiv D$, con discriminante $D = b^2 - 4ac$. Ogni $y$ dà un $x$, poiché $2a$ è invertibile. Quindi il numero di soluzioni è $1 + \left(\frac{D}{p}\right)$, come per le equazioni di secondo grado reali, dove conta il segno di $D$.

Per esempio, $x^2 + x + 1 \equiv 0 \pmod 7$ ha $D = -3 \equiv 4 = 2^2$. Allora $2x + 1 \equiv \pm 2$, quindi $x \equiv 4$ oppure $x \equiv 2$, e infatti $4^2 + 4 + 1 = 21$ e $2^2 + 2 + 1 = 7$. La congruenza $3x^2 + 5x + 1 \equiv 0 \pmod 7$ ha $D = 13 \equiv -1$, un non residuo modulo 7, quindi non ha soluzioni.

La formula richiede $p$ dispari, poiché si divide per 2. Modulo 2, verifica $x = 0$ e $x = 1$.

## Potenze di primi dispari

Sia $p$ un primo dispari e $p \nmid d$. Una radice di $x^2 \equiv d \pmod p$ si solleva a $p^k$ per il lemma di Hensel (@thm:zn-hensel), poiché la derivata $2x$ non è $\equiv 0$ modulo $p$. Quindi $x^2 \equiv d \pmod{p^k}$ ha esattamente due soluzioni se $\left(\frac{d}{p}\right) = 1$ e nessuna se $\left(\frac{d}{p}\right) = -1$.

Per esempio, $x^2 \equiv -1 \pmod{25}$. Modulo 5, $x \equiv 2$. Poni $x = 2 + 5t$: allora $x^2 = 4 + 20t + 25t^2 \equiv -1 \pmod{25}$ significa $5 + 20t \equiv 0$, cioè $1 + 4t \equiv 0 \pmod 5$, e $t \equiv 1$. Quindi $x = 7$, e $49 \equiv -1 \pmod{25}$. L'altra radice è $-7 \equiv 18$.

## Potenze di 2

Modulo le potenze di 2, il lemma di Hensel non si applica, poiché la derivata $2x$ è pari. La risposta dipende dalla classe di $d$ modulo 8.

::: proposition prop:qres-mod-2k (Quadrati dispari modulo potenze di 2)
Sia $d$ dispari e $k \geq 1$.

1. Per $k = 1$, $x^2 \equiv d \pmod 2$ ha sempre l'unica soluzione $x \equiv 1$.
2. Per $k = 2$, ha due soluzioni se $d \equiv 1 \pmod 4$ e nessuna altrimenti.
3. Per $k \geq 3$, ha quattro soluzioni se $d \equiv 1 \pmod 8$ e nessuna altrimenti.
:::

::: proof
Le parti 1 e 2 si verificano a mano: modulo 4 i quadrati dispari sono $1^2 \equiv 3^2 \equiv 1$. Per la parte 3, sia $x$ dispari. Allora $x^2 - 1 = (x - 1)(x + 1)$ è il prodotto di due numeri pari consecutivi, uno dei quali divisibile per 4, quindi $8 \mid x^2 - 1$. Quindi una soluzione richiede $d \equiv 1 \pmod 8$.

Ora supponi $d \equiv 1 \pmod 8$. Dimostriamo per induzione su $k \geq 3$ che esiste una soluzione. Per $k = 3$, prendi $x = 1$. Sia $x^2 = d + 2^k m$ con $x$ dispari. Se $m$ è pari, $x$ è una soluzione modulo $2^{k+1}$. Se $m$ è dispari, poni $y = x + 2^{k-1}$:
$$
y^2 = x^2 + 2^k x + 2^{2k-2} \equiv d + 2^k (m + x) \pmod{2^{k+1}},
$$
poiché $2k - 2 \geq k + 1$. Qui $m + x$ è pari, quindi $y^2 \equiv d \pmod{2^{k+1}}$.

Per contare le soluzioni, osserva che i $d \equiv 1 \pmod 8$ sono $2^{k-3}$ tra i $2^{k-1}$ elementi invertibili modulo $2^k$, e ognuno è un quadrato. Se $y^2 \equiv d$, le soluzioni di $x^2 \equiv d$ sono gli $x = y u$ con $u^2 \equiv 1$. Quindi tutti i quadrati hanno lo stesso numero di radici, e questo numero è $2^{k-1}/2^{k-3} = 4$.
:::

Le quattro radici quadrate di 1 modulo $2^k$, con $k \geq 3$, sono $\pm 1$ e $\pm 1 + 2^{k-1}$. Questo è coerente con la @prop:ord-two-power: gli elementi invertibili sono $\pm 5^j$, e i quadrati sono i numeri $5^{2j}$. La @fig:qres-mod-2k mostra il caso $2^5 = 32$.

::: figure fig:qres-mod-2k {fig=t1-qres-mod-2k width=0.95}
I quadrati dei numeri dispari modulo 32. Tutte e sedici le frecce terminano in 1, 9, 17 o 25, le classi $\equiv 1 \pmod 8$, e ognuna di queste riceve quattro frecce.
:::

## Qualsiasi modulo

Il teorema cinese dei resti combina le potenze di primi.

::: proposition prop:qres-mod-n-count (Radici quadrate modulo n)
Sia $n = 2^e p_1^{e_1} \cdots p_r^{e_r}$ con $p_1, \dots, p_r$ primi dispari distinti e $e_i \geq 1$, e sia $d$ invertibile modulo $n$. Il numero di soluzioni di $x^2 \equiv d \pmod n$ è
$$
N_2 \cdot \prod_{i=1}^{r} \Bigl( 1 + \left(\frac{d}{p_i}\right) \Bigr),
$$
dove $N_2 = 1$ per $e \leq 1$, $N_2 = 2$ oppure $0$ per $e = 2$, e $N_2 = 4$ oppure $0$ per $e \geq 3$, come nella @prop:qres-mod-2k.
:::

::: proof
Per la @prop:zn-root-count, il numero di soluzioni modulo $n$ è il prodotto dei numeri modulo $2^e$ e modulo ogni $p_i^{e_i}$. Modulo $p_i^{e_i}$ è $1 + \left(\frac{d}{p_i}\right)$, come mostrato sopra con il lemma di Hensel.
:::

Quindi $x^2 \equiv d \pmod n$ è risolvibile esattamente quando $d$ è un residuo modulo ogni primo dispari di $n$ e ha la classe giusta modulo 4 o 8. Allora il numero di radici è una potenza di 2. Per $n = 77$ e $d = 15$: $15 \equiv 1 \pmod 7$ e $15 \equiv 4 \pmod{11}$ sono residui, quindi ci sono quattro radici. Soddisfano $x \equiv \pm 1 \pmod 7$ e $x \equiv \pm 2 \pmod{11}$, il che dà $x = 13, 20, 57, 64$. Infatti $13^2 = 169 = 2 \cdot 77 + 15$.

Modulo $n = pq$ con due primi grandi, un programma che conosce $p$ e $q$ trova le quattro radici con l'algoritmo di Tonelli-Shanks e il teorema cinese dei resti. Senza i fattori, non si conosce un metodo veloce. Infatti due radici $x$ e $y$ con $y \not\equiv \pm x$ danno il fattore $\gcd(x - y, n)$, poiché $n \mid (x - y)(x + y)$. Per $n = 77$, $\gcd(57 - 13, 77) = 11$. Quindi calcolare radici quadrate modulo $n$ è difficile quanto fattorizzare $n$. Il crittosistema di Rabin si basa su questo, e il Capitolo 11 lo usa.

::: check chk:qres-mod-n
1. Quante soluzioni ha $x^2 + 3x + 1 \equiv 0 \pmod{11}$?
2. Quali tra 17, 21, 25 sono quadrati modulo 32?
3. Quante soluzioni ha $x^2 \equiv 1 \pmod{120}$?
:::
