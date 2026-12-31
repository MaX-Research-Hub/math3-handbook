---
title: Soluzioni
source: content/T1-elementary-number-theory/12-olympiad-methods/solutions.md
source_hash: "59377dd3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:oly-orders
1. Le potenze di 3 modulo 7 sono $3, 2, 6, 4, 5, 1$, quindi l'ordine è 6 e $7 \mid 3^n - 1$ esattamente quando $6 \mid n$.
2. $2^7 - 1 = 127$ è primo e $127 = 18 \cdot 7 + 1$. In generale un primo $p \mid 2^7 - 1$ dà a $2$ l'ordine 7, quindi $7 \mid p - 1$.
3. Se $p \mid 3^{16} + 1$, allora $3^{16} \equiv -1$ e $3^{32} \equiv 1$, quindi 3 ha ordine 32 e $32 \mid p - 1$. Infatti $3^{16} + 1 = 2 \cdot 21523361$ con $21523361 \equiv 1 \pmod{32}$.
:::

::: answer chk:oly-lte
1. $v_7(8^{49} - 1) = v_7(7) + v_7(49) = 3$ e $v_5(6^{100} - 1) = v_5(5) + v_5(100) = 3$.
2. $v_2(5^{12} - 1) = 2 + 1 + 2 - 1 = 4$, e $244140624 = 16 \cdot 15258789$ con il secondo fattore dispari.
3. $6^3 - 3^3 = 189 = 3^3 \cdot 7$, quindi $v_3 = 3$, ma la formula darebbe $v_3(3) + v_3(3) = 2$. La dimostrazione richiede $p \nmid b$ perché i termini $a^{n-1-i} b^i \equiv b^{n-1}$ siano invertibili.
:::

::: answer chk:oly-vieta
1. $27^2 + 240^2 = 58329 = 9 \cdot 6481$ e $27 \cdot 240 + 1 = 6481$, quindi $k = 9$. I salti danno $(240, 27) \to (3, 27) \to (0, 3)$.
2. $(5, 433, 6466)$ e $(29, 433, 37666)$, poiché $3 \cdot 5 \cdot 433 - 29 = 6466$ e $3 \cdot 29 \cdot 433 - 5 = 37666$.
3. Un salto sostituisce $z$ con $z' = 3xy - z$, e $\gcd(x, z') = \gcd(x, z)$, $\gcd(y, z') = \gcd(y, z)$. Quindi i massimi comuni divisori delle tre coppie non cambiano lungo l'albero. Sono tutti 1 in $(1, 1, 1)$, e per il @thm:oly-markov-tree ogni terna è nell'albero.
:::

::: answer chk:oly-zsigmondy
1. $2^{10} - 1 = 3 \cdot 11 \cdot 31$, dove 3 divide $2^2 - 1$ e 31 divide $2^5 - 1$. Solo 11 è primitivo. $3^4 - 1 = 2^4 \cdot 5$, e 5 è primitivo.
2. Se $a$ è dispari, allora $2 \mid a - 1$. Se $a$ è pari, allora $a^n - 1$ è dispari.
3. $5^2 - 3^2 = 16$, e $2 \mid 5 - 3$. Qui $a + b = 8$ è una potenza di 2.
:::

::: answer chk:oly-moduli
1. Modulo 7 il primo membro appartiene a $\{0, \pm 1, \pm 2\}$, mai 3.
2. I quadrati modulo 8 sono 0, 1, 4, e nessuna somma di tre di questi è 7 modulo 8.
3. Se $y = 0$, allora $x = 1$. Se $y \geq 1$, allora $2^x \equiv 1 \pmod 3$, quindi $x = 2t$ e $(2^t - 1)(2^t + 1) = 3^y$. Due potenze di 3 che differiscono di 2 sono 1 e 3, quindi $t = 1$. Le soluzioni sono $(1, 0)$ e $(2, 1)$.
:::

## Esercizi

::: solution exr:oly-valuations
$v_3(10^{27} - 1) = v_3(9) + v_3(27) = 5$. Poiché $2^{42} - 1 = 8^{14} - 1$, $v_7 = v_7(7) + v_7(14) = 2$. Infine $v_2(5^{1024} - 1) = v_2(4) + v_2(6) + v_2(1024) - 1 = 2 + 1 + 10 - 1 = 12$.
:::

::: solution exr:oly-power-residues
I cubi modulo 13 sono $0, \pm 1, \pm 5$, e le quarte potenze modulo 5 sono 0 e 1. Quindi $x^4 + y^4 \in \{0, 1, 2\} \pmod 5$, mai 3.
:::

::: solution exr:oly-order-13
L'ordine di 3 modulo 13 è 3, che è dispari. Se $3^n \equiv -1$, allora $3^{2n} \equiv 1$, quindi $3 \mid 2n$, $3 \mid n$, e $3^n \equiv 1 \neq -1$. L'ordine di 2 è 12 e $2^6 = 64 \equiv -1$, quindi $13 \mid 2^n + 1$ esattamente quando $n \equiv 6 \pmod{12}$.
:::

::: solution exr:oly-markov-descend
$(13, 34, 1325) \to (1, 13, 34) \to (1, 5, 13) \to (1, 2, 5) \to (1, 1, 2) \to (1, 1, 1)$, poiché $3 \cdot 13 \cdot 34 - 1325 = 1$, $3 \cdot 1 \cdot 13 - 34 = 5$, e così via.
:::

::: solution exr:oly-2n-3n
Per $n$ dispari, $v_2(3^n - 1) = 1$, quindi funziona solo $n = 1$. Per $n$ pari, $v_2(3^n - 1) = 1 + 2 + v_2(n) - 1 = 2 + v_2(n)$. Serve $2 + v_2(n) \geq n$, e questo vale per $n = 2$ e $n = 4$ e non vale per $n \geq 6$, poiché $v_2(n) \leq \log_2 n$. Le soluzioni sono $n = 1, 2, 4$.
:::

::: solution exr:oly-n2n1
Sia $p \mid n^2 + n + 1$. Allora $p \mid n^3 - 1$. Se $p \mid n - 1$, allora $n^2 + n + 1 \equiv 3$, quindi $p = 3$. Altrimenti $n$ ha ordine 3 modulo $p$, e $3 \mid p - 1$. Dati i primi $p_1, \dots, p_k \equiv 1 \pmod 3$, poni $n = 3 p_1 \cdots p_k$. Allora $n^2 + n + 1 \equiv 1 \pmod 3$ è coprimo con 3 e con ogni $p_i$, quindi i suoi fattori primi sono primi nuovi $\equiv 1 \pmod 3$.
:::

::: solution exr:oly-n-divides-2n-plus-2
$2^6 + 2 = 66 = 6 \cdot 11$. Per 66, $2^{66} + 2$ è $0$ modulo 2, $1 + 2 \equiv 0$ modulo 3, e $2^{66} = 2^{60} \cdot 2^6 \equiv 64 \equiv -2$ modulo 11. Ora sia $n > 1$ dispari con $n \mid 2^n + 2$, quindi $2^{n-1} \equiv -1 \pmod n$. Sia $s = v_2(n - 1) \geq 1$. Per un primo $p \mid n$, l'ordine $d$ di 2 modulo $p$ divide $2(n - 1)$ ma non $n - 1$, quindi $v_2(d) = s + 1$. Poiché $d \mid p - 1$, si ha $p \equiv 1 \pmod{2^{s+1}}$. Allora il prodotto $n$ di questi primi è $\equiv 1 \pmod{2^{s+1}}$, in contraddizione con $v_2(n - 1) = s$.
:::

::: solution exr:oly-2n-plus-1
Per $n = 1$ si ha $k = 1$. Sia $n \geq 2$. Se $2n \neq 6$, allora $2^{2n} - 1$ ha un divisore primo primitivo $p$. Non divide $2^n - 1$, quindi $p \mid 2^n + 1$, e $p \equiv 1 \pmod{2n}$, quindi $p \neq 3$. Questo è impossibile. Per $n = 3$, $2^3 + 1 = 9 = 3^2$. Le soluzioni sono $(1, 1)$ e $(3, 2)$.
:::

::: solution exr:oly-fifth-powers
Gli esponenti sono 2 e 5, quindi prova con $p = 11$, dove $10 = 2 \cdot 5$. Le quinte potenze modulo 11 sono $0, \pm 1$, quindi $x^5 - 4 \in \{6, 7, 8\}$. I quadrati modulo 11 sono $0, 1, 3, 4, 5, 9$, e nessuno tra 6, 7 e 8 è in questo elenco.
:::

::: solution exr:oly-vieta-fib
Fissato $y$, $x$ è radice di $t^2 - 3yt + y^2 + 1 = 0$. L'altra radice è $x' = 3y - x = (y^2 + 1)/x$, un intero positivo. Se $x > y \geq 2$, allora $x' < y$, poiché $x' = (y^2 + 1)/x \leq (y^2 + 1)/(y + 1) < y$. Quindi ogni soluzione scende a una con $y = 1$, e allora $x \in \{1, 2\}$. I salti in salita da $(1, 1)$ danno $(2, 1), (5, 2), (13, 5), (34, 13), \dots$, le coppie $(F_{2j+1}, F_{2j-1})$. Il discriminante $9y^2 - 4(y^2 + 1) = 5y^2 - 4$ è un quadrato perché le radici sono intere.
:::

::: solution exr:oly-vieta-k4
Le coppie sono $(2, 0)$, $(8, 2)$, $(30, 8)$, $(112, 30)$, $(418, 112)$, $(1560, 418)$. Un salto manda $(x, y)$ con $x > y > 0$ in $(y, 4y - x)$, e la dimostrazione della @prop:oly-imo1988 mostra che $4y - x < y$, quindi ogni coppia scende a una con un elemento 0, che deve essere $(2, 0)$. La coppia successiva dopo $(x, y)$ è $(4x - y, x)$.
:::

::: solution exr:oly-markov-primes
I massimi comuni divisori delle coppie sono tutti 1 per la risposta al @chk:oly-vieta. Sia $p$ un fattore primo dispari di $z$. Allora $x^2 + y^2 \equiv 0 \pmod p$ e $p \nmid x$, quindi $(y x^{-1})^2 \equiv -1 \pmod p$. Quindi $-1$ è un quadrato modulo $p$, e $p \equiv 1 \pmod 4$.
:::

::: solution exr:oly-lte-two
Sia $n = 2^s m$ con $s \geq 1$ e $m$ dispari. Allora
$$
a^n - b^n = (a^m - b^m)(a^m + b^m)(a^{2m} + b^{2m}) \cdots (a^{2^{s-1} m} + b^{2^{s-1} m}) .
$$
Per il caso dispari, $v_2(a^m - b^m) = v_2(a - b)$. Poiché $a^m + b^m = (a + b)(a^{m-1} - \dots + b^{m-1})$ con $m$ termini dispari nel secondo fattore, si ha $v_2(a^m + b^m) = v_2(a + b)$. Ognuno degli ultimi $s - 1$ fattori è una somma di due quadrati dispari, quindi è congruente a $2 \pmod 4$, e aggiunge 1. Il totale è $v_2(a - b) + v_2(a + b) + s - 1$.
:::

::: solution exr:oly-imo1990
Per la @sec:oly-orders, $n$ è dispari con minimo fattore primo 3. Per il @thm:oly-lte, $v_3(2^n + 1) = 1 + v_3(n)$, e questo deve essere almeno $2 v_3(n)$, quindi $v_3(n) = 1$. Scrivi $n = 3m$ con $3 \nmid m$, e supponi $m > 1$ con minimo fattore primo $q \geq 5$. L'ordine di 2 modulo $q$ divide $2n$ e $q - 1$. I fattori primi di $\gcd(2n, q - 1)$ sono 2 e 3, ognuno alla prima potenza, quindi l'ordine divide 6, e $q \mid 2^6 - 1 = 63$. Quindi $q = 7$, ma $2^n \not\equiv -1 \pmod 7$ per l'@ex:oly-imo1964. Quindi $n = 3$, e $9 \mid 2^3 + 1$.
:::

::: solution exr:oly-imo2007
Sia $M = 4ab - 1$. Poiché $4ab \equiv 1$, $4b(4a^2 - 1) = 4a \cdot 4ab - 4b \equiv 4(a - b) \pmod M$. Poiché $\gcd(M, 4b) = 1$, da $M \mid (4a^2 - 1)^2$ segue $M \mid 16(a - b)^2$, quindi $M \mid (a - b)^2$. Supponi $(a - b)^2 = k(4ab - 1)$ con $k \geq 1$, e scegli una coppia di questo tipo con $a > b$ e $a + b$ minimo. Allora $a$ è radice di $t^2 - (2b + 4kb)t + b^2 + k = 0$. L'altra radice $a' = (b^2 + k)/a$ è un intero positivo. Poiché $k < (a - b)^2 \leq a^2 - b^2$, si ha $a' < a$. Inoltre $a' \neq b$, poiché $k > 0$. Quindi $\{a', b\}$ è una coppia più piccola, una contraddizione. Quindi $k = 0$ e $a = b$.
:::

::: solution exr:oly-pq
Le soluzioni sono $(2, 2)$, $(2, 3)$ e $(3, 2)$. Se $p = 2$ e $q$ è dispari, allora $2^q \equiv 2 \pmod q$, quindi $q \mid 4 + 2 = 6$ e $q = 3$. Se $p = q$ è dispari, allora $p^2 \mid 2^{p+1}$ è impossibile. Sia $p \neq q$ dispari. Modulo $q$, $2^p + 2 \equiv 0$, quindi $2^{p-1} \equiv -1$. Come nell'@exr:oly-n-divides-2n-plus-2, l'ordine di 2 modulo $q$ mostra che $v_2(q - 1) > v_2(p - 1)$. Allo stesso modo $v_2(p - 1) > v_2(q - 1)$, una contraddizione.
:::

::: solution exr:oly-zsigmondy-source
Scrivi $2^d - 1 = 2^d (1 - 2^{-d})$. Poiché $\sum_{d \mid n} \mu(n/d)\, d = \varphi(n)$,
$$
\Phi_n(2) = 2^{\varphi(n)} \prod_{d \mid n} (1 - 2^{-d})^{\mu(n/d)} .
$$
I fattori con $\mu(n/d) = -1$ sono maggiori di 1. Gli altri sono almeno $\prod_{d \geq 1} (1 - 2^{-d}) > 0.28$ nel loro insieme. Quindi $\Phi_n(2) > 0.28 \cdot 2^{\varphi(n)}$. Se $2^n - 1$ non ha un divisore primo primitivo, allora $\Phi_n(2) \mid P$ per la @prop:oly-zsigmondy-weak, quindi $2^{\varphi(n)} < 3.6 P$. Con $\varphi(n) \geq P - 1$ questo dà $P \leq 5$, quindi $\varphi(n) \leq 4$, e quindi $n \in \{3, 4, 5, 6, 8, 10, 12\}$. I valori $\Phi_n(2)$ sono $7, 5, 31, 3, 17, 11, 13$, e solo $\Phi_6(2) = 3$ divide $P$. L'articolo di Zsigmondy tratta tutti i $b$ [@zsigmondy1892].
:::

::: solution exr:oly-markov-source
Per $p/q$ vicino a $\sqrt 2$, $p^2 - 2q^2$ è un intero non nullo, quindi
$$
\left| \sqrt 2 - \frac pq \right| = \frac{|p^2 - 2q^2|}{q^2 (\sqrt 2 + p/q)} \geq \frac{1}{q^2 (\sqrt 2 + p/q)} .
$$
Quando $q$ è grande e la frazione è vicina, $\sqrt 2 + p/q$ è minore di $\sqrt 8 + \epsilon$. Le costanti sono $\sqrt{9 - 4/m^2}$, che crescono con $m$ e tendono a 3.
:::

::: solution exr:oly-booker-source
$x^3 + y^3 = (x + y)(x^2 - xy + y^2) = 33 - z^3$, quindi $d = x + y$ divide $33 - z^3$. Poiché $x^2 - xy + y^2 = d^2 - 3xy$, si ha $xy = (d^2 - (33 - z^3)/d)/3$. Allora $x$ e $y$ sono le radici di $t^2 - dt + xy = 0$. La ricerca prova ogni $z$ e ogni divisore $d$, e verifica se il discriminante è un quadrato.
:::

::: solution exr:oly-compute-primitive
Ce n'è esattamente uno per 34 valori di $n \leq 60$: $n = 2, 3, 4, 5, 7, 8, 9, 10, 12$ fino a $22$, e $24, 26, 27, 30, 31, 32, 33, 34, 38, 40, 42, 46, 49, 54, 56$. Non ce n'è per $n = 6$. Per $n$ dispari, $2 \equiv (2^{(n+1)/2})^2$ è un quadrato modulo $p$, quindi l'ordine $n$ divide $(p - 1)/2$, e $p \equiv 1 \pmod{2n}$. Per esempio $2^{49} - 1$ ha l'unico primo primitivo $4432676798593 = 1 + 98 \cdot 45231395904$.
:::
