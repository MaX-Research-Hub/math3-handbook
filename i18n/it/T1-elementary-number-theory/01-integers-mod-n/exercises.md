---
title: Esercizi
source: content/T1-elementary-number-theory/01-integers-mod-n/exercises.md
source_hash: "5727dbd2"
translator: agent
reviewed_by: ""
---

::: exercise exr:zn-inverses {level=1}
Trova l'inverso, oppure dimostra che non esiste: $7$ modulo 31, $11$ modulo 26, $9$ modulo 40 e $12$ modulo 30.
:::

::: exercise exr:zn-solve-linear {level=1}
1. Risolvi $5x \equiv 3 \pmod{17}$, $12x \equiv 18 \pmod{30}$ e $14x \equiv 9 \pmod{21}$.
2. Dimostra che $ab \equiv ac \pmod n$ vale se e solo se $b \equiv c \pmod{n/\gcd(a, n)}$.
:::

::: exercise exr:zn-small-tables {level=1}
Scrivi le tavole moltiplicative di $\mathbb{Z}/5\mathbb{Z}$ e $\mathbb{Z}/6\mathbb{Z}$. Segna gli elementi invertibili e i divisori dello zero, e trova l'inverso di ogni elemento invertibile.
:::

::: exercise exr:zn-residue-systems {level=1}
Quali di questi insiemi sono sistemi completi di residui modulo 7? Dai una ragione per ognuno.

1. $\{0, 8, 16, 24, 32, 40, 48\}$.
2. $\{1^2, 2^2, 3^2, 4^2, 5^2, 6^2, 7^2\}$.
3. $\{-3, -2, -1, 0, 1, 2, 3\}$.
:::

::: exercise exr:zn-crt-noncoprime {level=2}
Risolvi ogni sistema, oppure dimostra che non ha soluzioni.

1. $x \equiv 5 \pmod{12}$, $x \equiv 11 \pmod{18}$.
2. $x \equiv 3 \pmod{10}$, $x \equiv 8 \pmod{15}$.
3. $x \equiv 1 \pmod 6$, $x \equiv 2 \pmod 4$.
:::

::: exercise exr:zn-square-roots-of-one {level=2}
Sia $N(n)$ il numero di radici di $x^2 \equiv 1 \pmod n$.

1. Dimostra che $N(p^k) = 2$ per un primo dispari $p$ e $k \geq 1$.
2. Dimostra che $N(2) = 1$, $N(4) = 2$ e $N(2^k) = 4$ per $k \geq 3$.
3. Dai una formula per $N(n)$ e verificala con la @fig:zn-root-counts.
:::

::: exercise exr:zn-wilson-13 {level=2}
Senza computer, trova $10! \bmod 11$, $12! \bmod 13$ e $11! \bmod 13$. Usa le coppie della @fig:zn-wilson-pairs per gli ultimi due.
:::

::: exercise exr:zn-half-factorial {level=2}
Sia $p$ un primo dispari e $h = (p - 1)/2$. Accoppia $k$ con $p - k$ in $(p - 1)!$ per mostrare che $(h!)^2 \equiv (-1)^{(p+1)/2} \pmod p$. Deduci che $x^2 \equiv -1 \pmod p$ ha una radice quando $p \equiv 1 \pmod 4$, e trova una per $p = 13$.
:::

::: exercise exr:zn-many-roots {level=2}
1. Dimostra che $x^2 \equiv x \pmod 6$ ha quattro radici, benché il grado sia 2.
2. Trova un polinomio di grado 2 che ha una radice in ogni classe modulo 4. Perché questo non contraddice il @thm:zn-lagrange?
:::

::: exercise exr:zn-idempotents {level=2}
Una classe $e$ è idempotente se $e^2 = e$. Trova tutti gli idempotenti modulo 10, 12 e 30. Dimostra con la @prop:zn-root-count che ce ne sono $2^r$ quando $n$ ha $r$ fattori primi distinti.
:::

::: exercise exr:zn-power-chain {level=2}
1. Conta gli elevamenti al quadrato e le moltiplicazioni dell'@alg:zn-power-mod per $e = 23$ e $e = 1000$.
2. Calcola $x^{23}$ con sei prodotti con una catena di esponenti.
3. Calcola $3^{2002} \bmod 100$ a mano, prima con il teorema di Eulero e poi con l'elevamento al quadrato ripetuto.
:::

::: exercise exr:zn-hensel-singular {level=3}
Trova tutte le radici di $x^3 \equiv 1$ modulo 3, 9 e 27. Spiega con la derivata perché la radice modulo 3 non si solleva in esattamente una radice modulo 9, come invece darebbe il @thm:zn-hensel per una radice semplice.
:::

::: exercise exr:zn-wolstenholme {level=3}
Sia $p \geq 5$ un primo. Dimostra che il numeratore di
$$ 1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{p - 1} $$
è divisibile per $p^2$. Questo è il teorema di Wolstenholme.
:::

::: exercise exr:zn-product-of-units {level=3}
Sia $n \geq 3$. Dimostra che il prodotto di tutti gli elementi invertibili modulo $n$ è congruente al prodotto delle radici di $x^2 \equiv 1 \pmod n$. Calcola i due prodotti per $n = 15$ e $n = 18$.
:::

::: exercise exr:zn-gauss-product {level=4 source=gauss1801}
Gauss dimostrò nelle *Disquisitiones* che il prodotto di tutti gli elementi invertibili modulo $n \geq 3$ è $-1$ se $n$ è 4, $p^k$ o $2p^k$ per un primo dispari $p$, e $+1$ altrimenti. Dimostralo con l'@exr:zn-product-of-units e l'@exr:zn-square-roots-of-one.
:::

::: exercise exr:zn-wilson-history {level=4 source=weil1984}
Edward Waring pubblicò il teorema di Wilson nel 1770 senza una dimostrazione, e Lagrange la diede nel 1771. La dimostrazione di Lagrange confrontava i coefficienti di $(x + 1)(x + 2) \cdots (x + p - 1)$ con quelli di $x^{p-1} - 1$. Dimostra che le somme simmetriche elementari $e_j$ di $1, 2, \dots, p - 1$ soddisfano $e_j \equiv 0 \pmod p$ per $1 \leq j \leq p - 2$, e deduci il teorema di Wilson da $e_{p-1} = (p - 1)!$.
:::

::: exercise exr:zn-roots-compute {level=2 compute=true}
Scrivi un programma che conti le radici di $x^2 \equiv a \pmod n$ per ogni $n \leq 200$ e ogni $a$. Usa la @prop:zn-root-count per calcolare ogni conteggio a partire dai conteggi modulo potenze di primi, e confronta con un conteggio diretto. Per quali $n$ l'equazione $x^2 \equiv 1$ ha più radici? Quale coppia $(n, a)$ dà più radici?
:::
