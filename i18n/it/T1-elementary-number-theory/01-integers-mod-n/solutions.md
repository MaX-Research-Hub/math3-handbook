---
title: Soluzioni
source: content/T1-elementary-number-theory/01-integers-mod-n/solutions.md
source_hash: "0d16fe61"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:zn-residues
1. Sì. I resti modulo 7 sono $1, 3, 5, 0, 2, 4, 6$, ogni classe una volta.
2. I divisori dello zero sono 3, 5, 6, 9, 10 e 12, le classi che condividono un fattore con 15. Da $6b \equiv 0$ ottieni $5 \mid 2b$, quindi $5 \mid b$, e $b = 5$ oppure $b = 10$.
3. Sì per $5r + 2$, per la @prop:zn-shift-scale, poiché $\gcd(5, 12) = 1$. No per $4r + 2$: i suoi valori sono solo 2, 6 e 10 modulo 12.
:::

::: answer chk:zn-units
1. Gli elementi invertibili modulo 18 sono 1, 5, 7, 11, 13 e 17. Le coppie sono $5 \cdot 11 = 55 \equiv 1$ e $7 \cdot 13 = 91 \equiv 1$. Gli elementi invertibili 1 e 17 sono inversi di se stessi.
2. La corda da 13 arriva a 17, e $13 \cdot 17 = 221 = 11 \cdot 20 + 1$.
3. Ogni elemento invertibile modulo 24 soddisfa $a^2 \equiv 1$; per 11, $121 = 5 \cdot 24 + 1$. Quindi $11^{1001} = (11^2)^{500} \cdot 11 \equiv 11 \pmod{24}$.
:::

::: answer chk:zn-linear
1. $d = \gcd(15, 35) = 5$ divide 25, quindi ci sono cinque soluzioni. Dividendo per 5: $3x \equiv 5 \pmod 7$, e $3^{-1} \equiv 5$, quindi $x \equiv 25 \equiv 4 \pmod 7$. Le soluzioni sono 4, 11, 18, 25 e 32.
2. Esattamente quando $\gcd(8, 12) = 4$ divide $b$, quindi per $b \equiv 0$, 4 o 8 modulo 12.
3. Sommando ottieni $2x \equiv 4$, quindi $x \equiv 2$, e poi $y \equiv 1$.
:::

::: answer chk:zn-crt
1. $\rho(7) = (1, 2)$. Per $(2, 3)$ si richiede $x \equiv 2 \pmod 3$ e $x \equiv 3 \pmod 5$, quindi $x = 8$, come nella riga 2 e colonna 3 della @fig:zn-crt-units.
2. Poiché $105 = 3 \cdot 5 \cdot 7$ e ci sono due radici modulo ogni primo, ci sono $2^3 = 8$ radici.
3. $g = \gcd(9, 12) = 3$ divide $5 - 2$. Poni $x = 2 + 9t$; allora $9t \equiv 3 \pmod{12}$, quindi $3t \equiv 1 \pmod 4$ e $t \equiv 3$. Quindi $x \equiv 29 \pmod{36}$.
:::

::: answer chk:zn-lagrange
1. Modulo 7, $x(x + 1) \equiv 0$ ha le due radici 0 e 6. Modulo 6, $x(x + 1)$ è sempre pari, ed è multiplo di 3 quando $x \equiv 0$ o $2 \pmod 3$. Quindi ci sono quattro radici: 0, 2, 3 e 5.
2. $16! \equiv -1 \equiv 16 \pmod{17}$ per il teorema di Wilson. Poiché $16 \equiv -1$, $15! \equiv (-1)/(-1) = 1$.
3. $x^3 - x = (x - 1) x (x + 1)$ è un prodotto di tre interi consecutivi, quindi multiplo di 2 e di 3. Il teorema di Lagrange richiede un modulo primo, e 6 non è primo.
:::

::: answer chk:zn-hensel
1. $f(2) = 5$, quindi $c = 1$, e $f'(2) = 4 \equiv -1$. Quindi $t \equiv 1$, e la radice è 7: $7^2 + 1 = 50$.
2. Modulo 4 le radici sono $\pm 1$, e modulo 9 anch'esse $\pm 1$. Le quattro coppie danno 1, 17, 19 e 35 modulo 36.
3. La derivata $2x$ è 0 in $x = 0$, quindi la radice non è semplice. Infatti $x^2 \equiv 0 \pmod{p^2}$ ha le $p$ radici $0, p, \dots, (p - 1)p$.
:::

::: answer chk:zn-computing
1. $1000 = (1111101000)_2$ ha 10 cifre, 6 delle quali 1, quindi 9 elevamenti al quadrato e 5 moltiplicazioni.
2. I resti sono $26, 11, 4, 3, 1, 0$ e i coefficienti $0, 1, -2, 5, -7, 26$. Quindi $11^{-1} \equiv -7 \equiv 19 \pmod{26}$; verifica: $11 \cdot 19 = 209 = 8 \cdot 26 + 1$.
3. Si parte con $x = 1$, $M = 4$. Allora $v \equiv (2 - 1) \cdot 4^{-1} \equiv 4 \pmod 5$, quindi $x = 17$, $M = 20$. Poi $v \equiv (3 - 17) \cdot 20^{-1} \equiv 4 \cdot 5 \equiv 2 \pmod 9$, quindi $x = 17 + 40 = 57$, modulo 180.
:::

## Esercizi

::: solution exr:zn-inverses
$7^{-1} \equiv 9 \pmod{31}$, poiché $63 = 2 \cdot 31 + 1$. $11^{-1} \equiv 19 \pmod{26}$, come nel @chk:zn-computing. $9^{-1} \equiv 9 \pmod{40}$, poiché $81 = 2 \cdot 40 + 1$. E 12 non ha inverso modulo 30, poiché $\gcd(12, 30) = 6$.
:::

::: solution exr:zn-solve-linear
1. $5^{-1} \equiv 7 \pmod{17}$, quindi $x \equiv 21 \equiv 4$. Per $12x \equiv 18 \pmod{30}$, $d = 6$ e $2x \equiv 3 \pmod 5$, quindi $x \equiv 4 \pmod 5$: le soluzioni sono 4, 9, 14, 19, 24 e 29 (@pit:zn-divide-modulus). Per $14x \equiv 9 \pmod{21}$, $d = 7$ non divide 9, quindi non esiste soluzione.
2. Sia $d = \gcd(a, n)$. Allora $n \mid a(b - c)$ se e solo se $\frac{n}{d} \mid \frac{a}{d}(b - c)$. Poiché $\gcd(a/d, n/d) = 1$, questo vale se e solo se $\frac{n}{d} \mid b - c$ (@lem:div-coprime-divides).
:::

::: solution exr:zn-small-tables
Omettiamo la riga e la colonna dello 0, che contengono solo 0. Modulo 5 le righe di 1, 2, 3, 4 sono $1, 2, 3, 4$; $2, 4, 1, 3$; $3, 1, 4, 2$; $4, 3, 2, 1$. Tutte e quattro le classi sono invertibili, con $2 \cdot 3 = 1$ e 1 e 4 inversi di se stessi. Modulo 6 le righe da 1 a 5 sono $1, 2, 3, 4, 5$; $2, 4, 0, 2, 4$; $3, 0, 3, 0, 3$; $4, 2, 0, 4, 2$; $5, 4, 3, 2, 1$. Gli elementi invertibili sono 1 e 5, ognuno inverso di se stesso, e 2, 3 e 4 sono divisori dello zero.
:::

::: solution exr:zn-residue-systems
1. Sì: $8k \equiv k \pmod 7$, quindi i resti sono $0, 1, \dots, 6$.
2. No: i resti sono $1, 4, 2, 2, 4, 1, 0$, e mancano 3, 5 e 6.
3. Sì: sette numeri le cui differenze sono al più 6 in valore assoluto, quindi due qualsiasi non sono congruenti.
:::

::: solution exr:zn-crt-noncoprime
1. $\gcd(12, 18) = 6$ divide $11 - 5$. Poni $x = 5 + 12t$; allora $12t \equiv 6 \pmod{18}$, quindi $2t \equiv 1 \pmod 3$ e $t \equiv 2$. Quindi $x \equiv 29 \pmod{36}$.
2. $\gcd(10, 15) = 5$ divide $8 - 3$. Poni $x = 3 + 10t$; allora $10t \equiv 5 \pmod{15}$, quindi $t \equiv 2 \pmod 3$. Quindi $x \equiv 23 \pmod{30}$.
3. $\gcd(6, 4) = 2$ non divide $2 - 1$: $x$ dovrebbe essere sia dispari sia pari. Nessuna soluzione.
:::

::: solution exr:zn-square-roots-of-one
1. Le radici soddisfano $p^k \mid (x - 1)(x + 1)$. I due fattori differiscono di 2, quindi il primo dispari $p$ divide al più uno di essi, e $p^k$ divide quello. Quindi $x \equiv 1$ oppure $x \equiv -1$, due classi distinte.
2. Modulo 2 la radice è 1, e modulo 4 le radici sono 1 e 3. Sia $k \geq 3$. Una radice $x$ è dispari, quindi $x - 1$ e $x + 1$ sono pari, e uno di essi è $2$ volte un dispari. Quindi $2^k$ divide il prodotto esattamente quando $2^{k-1}$ divide l'altro fattore, cioè quando $x \equiv \pm 1 \pmod{2^{k-1}}$. Questo dà le quattro classi $1$, $-1$, $1 + 2^{k-1}$ e $-1 + 2^{k-1}$ modulo $2^k$.
3. Per la @prop:zn-root-count, $N(n) = 2^r c$, dove $r$ è il numero dei primi dispari che dividono $n$. Il fattore $c$ vale 1, 1, 2 o 4 quando l'esponente di 2 in $n$ è 0, 1, 2 o almeno 3. Per esempio $N(60) = 2^2 \cdot 2 = 8$, come nella @fig:zn-root-counts.
:::

::: solution exr:zn-wilson-13
$10! \equiv -1 \equiv 10 \pmod{11}$ per il teorema di Wilson. Modulo 13, le coppie della @fig:zn-wilson-pairs hanno prodotto 1, quindi $12! \equiv 1 \cdot 12 \equiv 12 \equiv -1$. Allora $11! \cdot 12 \equiv -1$, e $12 \equiv -1$, quindi $11! \equiv 1 \pmod{13}$.
:::

::: solution exr:zn-half-factorial
In $(p - 1)! = \prod_{k=1}^{h} k (p - k)$, ogni $p - k \equiv -k$. Quindi $-1 \equiv (p - 1)! \equiv (-1)^h (h!)^2$, e $(h!)^2 \equiv (-1)^{h+1} = (-1)^{(p+1)/2}$. Per $p \equiv 1 \pmod 4$, $(p + 1)/2$ è dispari, quindi $x = h!$ soddisfa $x^2 \equiv -1$. Per $p = 13$, $6! = 720 \equiv 5$, e infatti $25 = 26 - 1$.
:::

::: solution exr:zn-many-roots
1. Le radici sono 0, 1, 3 e 4: $3^2 = 9 \equiv 3$ e $4^2 = 16 \equiv 4$. Modulo 6, $x(x - 1) \equiv 0$ può valere con tutti e due i fattori non nulli, poiché 6 ha divisori dello zero.
2. $2x^2 + 2x = 2x(x + 1)$ è multiplo di 4 per ogni $x$, poiché $x(x + 1)$ è pari. Il suo grado modulo 4 è 2. Il teorema di Lagrange richiede un modulo primo, e 4 non è primo.
:::

::: solution exr:zn-idempotents
Modulo 10: 0, 1, 5, 6. Modulo 12: 0, 1, 4, 9. Modulo 30: 0, 1, 6, 10, 15, 16, 21, 25. Modulo una potenza di un primo $p^k$, $p^k \mid e(e - 1)$ e $p$ divide al più uno dei fattori coprimi $e$ ed $e - 1$, quindi $e \equiv 0$ o $1$. Queste sono due radici di $x^2 - x$ modulo ognuna delle $r$ potenze di primi, quindi $2^r$ radici modulo $n$ per la @prop:zn-root-count.
:::

::: solution exr:zn-power-chain
1. $23 = (10111)_2$: 4 elevamenti al quadrato e 3 moltiplicazioni, 7 prodotti. $1000 = (1111101000)_2$: 9 elevamenti al quadrato e 5 moltiplicazioni.
2. $x^2$, $x^3 = x^2 x$, $x^5 = x^3 x^2$, $x^{10}$, $x^{20}$ e $x^{23} = x^{20} x^3$.
3. $\varphi(100) = 40$ e $2002 = 40 \cdot 50 + 2$, quindi $3^{2002} \equiv 3^2 = 9$. L'elevamento al quadrato ripetuto su $2002 = (11111010010)_2$ richiede 10 elevamenti al quadrato e 6 moltiplicazioni e dà di nuovo 9.
:::

::: solution exr:zn-hensel-singular
Modulo 3, $x^3 \equiv x$ per il teorema di Fermat, quindi l'unica radice è 1. Modulo 9, i cubi di 1, 4, 7 sono $1, 64, 343$, tutti $\equiv 1$, e le altre classi non si riducono a 1 modulo 3. Quindi le radici sono 1, 4 e 7. Modulo 27, $f(1) = 0$ è multiplo di 27, ma $f(4) = 63$ e $f(7) = 342$ non lo sono. Quindi le radici sono 1, 10 e 19, i sollevamenti di 1. La derivata $3x^2$ è $\equiv 0 \pmod 3$, quindi la radice 1 non è semplice, e le classi $a + 3^j t$ sono tutte radici oppure nessuna.
:::

::: hint exr:zn-wolstenholme
Accoppia $k$ con $p - k$: $\frac{1}{k} + \frac{1}{p-k} = \frac{p}{k(p - k)}$. Quindi la somma è $p$ volte $S = \sum_{k=1}^{(p-1)/2} \frac{1}{k(p - k)}$, e basta mostrare che $p$ divide il numeratore di $S$. Modulo $p$, $k(p - k) \equiv -k^2$, quindi $S \equiv -\frac{1}{2} \sum_{k=1}^{p-1} k^{-2}$. Mentre $k$ percorre gli elementi invertibili, anche $k^{-1}$ li percorre, e $\sum_{k=1}^{p-1} k^2 = (p - 1)p(2p - 1)/6 \equiv 0$ quando $p \geq 5$.
:::

::: solution exr:zn-product-of-units
Accoppia ogni elemento invertibile con il suo inverso. Un elemento invertibile che non è inverso di se stesso sta in una coppia con prodotto 1. Un elemento invertibile che è inverso di se stesso è una radice di $x^2 \equiv 1$, e ogni radice è invertibile. Quindi il prodotto di tutti gli elementi invertibili è il prodotto delle radici. Modulo 15 le radici sono 1, 4, 11 e 14, con prodotto $616 \equiv 1$. Modulo 18 sono 1 e 17, con prodotto $17 \equiv -1$.
:::

::: hint exr:zn-gauss-product
Per $n \geq 3$, una radice $x$ di $x^2 \equiv 1$ non è mai $\equiv -x$, quindi le radici si dispongono in coppie $\{x, -x\}$ con $x \cdot (-x) = -x^2 \equiv -1$. Quindi il prodotto è $(-1)^{N(n)/2}$. Per l'@exr:zn-square-roots-of-one, $N(n) = 2$ esattamente per $n = 4$, $p^k$ e $2p^k$, e altrimenti $N(n)$ è multiplo di 4.
:::

::: hint exr:zn-wilson-history
Sostituisci $x$ con $-x$ nella @prop:zn-fermat-factor. Per $p$ dispari, $p - 1$ è pari, quindi $(x + 1) \cdots (x + p - 1) \equiv x^{p-1} - 1$ coefficiente per coefficiente. Il coefficiente di $x^{p-1-j}$ a sinistra è $e_j$, quindi $e_j \equiv 0$ per $1 \leq j \leq p - 2$. Lagrange giunse alle stesse congruenze in altro modo, confrontando i coefficienti di $(x + 1) P(x + 1)$ e $(x + p) P(x)$ per $P(x) = (x + 1) \cdots (x + p - 1)$ [@weil1984]. Poi poni $x = 1$: $P(1) = p!$ è multiplo di $p$, quindi $1 + e_1 + \dots + e_{p-1} \equiv 0$ e $(p - 1)! = e_{p-1} \equiv -1$.
:::

::: solution exr:zn-roots-compute
Per ogni potenza di un primo $p^k \leq 200$, conta gli $x$ con $x^2 \equiv a$ per ogni $a$ mediante un ciclo su $x$. Per $n = p_1^{k_1} \cdots p_r^{k_r}$, il conteggio per $a$ è il prodotto dei conteggi per $a \bmod p_i^{k_i}$, che coincide con un ciclo diretto su tutti gli $x$ modulo $n$. La congruenza $x^2 \equiv 1$ ha il maggior numero di radici, 16, per $n = 120 = 8 \cdot 3 \cdot 5$ e $n = 168 = 8 \cdot 3 \cdot 7$. Il maggior numero di radici di un'equazione $x^2 \equiv a$ qualsiasi è 20, per $n = 200$ e $a = 25$: quattro radici di $x^2 \equiv 1 \pmod 8$ per le cinque radici $0, 5, 10, 15, 20$ di $x^2 \equiv 0 \pmod{25}$.
:::
