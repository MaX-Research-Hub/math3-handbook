---
title: Soluzioni
source: content/S10-integers-and-rational-numbers/07-prime-factorization/solutions.md
source_hash: "08635e7d"
translator: agent
reviewed_by: ""
---

::: answer chk:prm-primes-again
1. I primi con $p \times p \le 143$ sono 2, 3, 5, 7 e 11, perché $13 \times 13 = 169$. Inoltre $143 = 11 \times 13$, quindi 143 non è primo.
2. Sì. Prova con 2, 3, 5, 7 e 11, perché $11 \times 11 = 121$ e $13 \times 13 = 169$. Nessuno di questi divide 127.
3. Il prossimo primo dopo 7 è 11, e $11 \times 11 = 121$ è maggiore di 100. Quindi, per la @prop:prm-test, non serve provare i primi da 11 in poi.
4. 51, 55 e 57. (51 $= 3 \times 17$, 55 $= 5 \times 11$, 57 $= 3 \times 19$.)
:::

::: answer chk:prm-factor-trees
1. Per esempio, $72 = 8 \times 9$, $8 = 2 \times 4$, $4 = 2 \times 2$, $9 = 3 \times 3$. Quindi $72 = 2^3 \times 3^2$.
2. $210 = 2 \times 3 \times 5 \times 7$ e $243 = 3^5$.
3. $8 \times 25 = 200$.
4. Il 9 all'estremità non è primo. Scomponilo: $9 = 3 \times 3$. Quindi $90 = 2 \times 3^2 \times 5$.
:::

::: answer chk:prm-only-one-way
1. Per esempio, $180 = 10 \times 18 = (2 \times 5) \times (2 \times 3 \times 3)$ e $180 = 4 \times 45 = (2 \times 2) \times (3 \times 3 \times 5)$. Entrambi danno $2^2 \times 3^2 \times 5$.
2. No. Il secondo numero contiene il fattore primo 7, l'altro no. Per il @thm:prm-fundamental, due numeri uguali hanno gli stessi primi.
3. 14 $= 2 \times 7$ lo divide, perché 2 e 7 sono nella scomposizione. 21 $= 3 \times 7$ non lo divide, perché 3 non c'è.
4. 16 non è un primo del mondo, perché $16 = 4 \times 4$. Nemmeno 28, perché $28 = 4 \times 7$.
:::

::: answer chk:prm-using-the-factorization
1. 1, 2, 4, 7, 14 e 28.
2. $(4 + 1) \times (3 + 1) = 20$.
3. Sì, gli esponenti 6 e 2 sono pari. È il quadrato di $2^3 \times 5 = 40$, e $40 \times 40 = 1600$.
4. Gli esponenti di 2 e 5 sono dispari. Moltiplica per $2 \times 5 = 10$, per ottenere $2^2 \times 3^2 \times 5^2 = 900 = 30 \times 30$.
:::

::: solution exr:prm-test-list
57 $= 3 \times 19$, 87 $= 3 \times 29$ e 119 $= 7 \times 17$ sono composti. 59, 89 e 131 sono primi: nessun primo fino a 7 divide 59 o 89, e nessun primo fino a 11 divide 131.
:::

::: solution exr:prm-which-primes
1. 2, 3, 5 e 7, perché $7 \times 7 = 49$ e $11 \times 11 = 121$.
2. 2, 3, 5, 7 e 11, perché $11 \times 11 = 121$ e $13 \times 13 = 169$.
3. 2, 3, 5, 7, 11, 13, 17 e 19, perché $19 \times 19 = 361$ e $23 \times 23 = 529$.
:::

::: solution exr:prm-trees
1. $48 = 6 \times 8 = (2 \times 3) \times (2 \times 2 \times 2) = 2^4 \times 3$.
2. $75 = 3 \times 25 = 3 \times 5^2$.
3. $98 = 2 \times 49 = 2 \times 7^2$.
:::

::: solution exr:prm-ladder
1. $252 \div 2 = 126$, $126 \div 2 = 63$, $63 \div 3 = 21$, $21 \div 3 = 7$. Quindi $252 = 2^2 \times 3^2 \times 7$.
2. $990 \div 2 = 495$, $495 \div 3 = 165$, $165 \div 3 = 55$, $55 \div 5 = 11$. Quindi $990 = 2 \times 3^2 \times 5 \times 11$.
:::

::: solution exr:prm-back
1. 60.
2. 54.
3. 315.
4. 400.
:::

::: solution exr:prm-powers
1. $2^2 \times 3^3 \times 5$.
2. $5^3 \times 7^2$.
:::

::: solution exr:prm-sieve
I multipli di 2, 3, 5, 7, 11 e 13. Il prossimo primo è 17, e $17 \times 17 = 289$ è maggiore di 200. Un numero composto fino a 200 ha un divisore primo $p$ con $p \times p \le 200$, per la dimostrazione della @prop:prm-test, quindi è già stato cancellato.
:::

::: solution exr:prm-two-trees
$120 = 10 \times 12 = (2 \times 5) \times (2 \times 2 \times 3)$ e $120 = 2 \times 60 = 2 \times (2 \times 30) = 2 \times 2 \times (2 \times 15) = 2 \times 2 \times 2 \times 3 \times 5$. Entrambi gli alberi finiscono con 2, 2, 2, 3 e 5, quindi $120 = 2^3 \times 3 \times 5$.
:::

::: solution exr:prm-divides
$8 = 2^3$, $25 = 5^2$, $12 = 2^2 \times 3$ e $50 = 2 \times 5^2$ dividono $n$. $9 = 3^2$ non lo divide, perché $n$ ha un solo 3. $16 = 2^4$ non lo divide, perché $n$ ha solo tre 2.
:::

::: solution exr:prm-count
1. $5 + 1 = 6$.
2. $3 \times 3 = 9$.
3. $2 \times 2 \times 2 \times 2 = 16$.
4. $100 = 2^2 \times 5^2$, quindi $3 \times 3 = 9$.
:::

::: solution exr:prm-squares
1. È un quadrato: $m = 2^2 \times 3 = 12$.
2. Non è un quadrato: gli esponenti sono dispari.
3. $196 = 2^2 \times 7^2$ è un quadrato: $m = 2 \times 7 = 14$.
4. $252 = 2^2 \times 3^2 \times 7$ non è un quadrato: l'esponente di 7 è 1.
:::

::: solution exr:prm-make-square
1. $12 = 2^2 \times 3$: moltiplica per 3, per ottenere $36$.
2. $45 = 3^2 \times 5$: moltiplica per 5, per ottenere $225$.
3. $360 = 2^3 \times 3^2 \times 5$: moltiplica per $2 \times 5 = 10$, per ottenere $3600 = 60 \times 60$.
:::

::: solution exr:prm-chairs
$96 = 2^5 \times 3$ ha $6 \times 2 = 12$ divisori. Escludi 1 riga e 96 righe, che non rispettano le condizioni. Quindi i numeri possibili di righe sono 10: 2, 3, 4, 6, 8, 12, 16, 24, 32 e 48.
:::

::: solution exr:prm-world
1. $22 = 3 \times 7 + 1$ e $55 = 3 \times 18 + 1$.
2. I numeri del mondo maggiori di 1 e minori di 55 sono 4, 7, 10, 13, 16, 19, 22, 25, 28, 31, 34, 37, 40, 43, 46, 49 e 52. Nessuna coppia di questi numeri ha come prodotto 4, 10, 22 o 55. Per esempio, gli unici divisori di 55 maggiori di 1 sono 5, 11 e 55, e 5 e 11 non sono nel mondo.
3. $220 = 10 \times 22 = 4 \times 55$, e 220 è nel mondo, perché $220 = 3 \times 73 + 1$.
:::

::: solution exr:prm-six
Solo $6k + 1$ e $6k + 5$. I numeri $6k$, $6k + 2$ e $6k + 4$ sono pari, quindi sono 2 o composti. Il numero $6k + 3 = 3 \times (2k + 1)$ è un multiplo di 3, quindi è 3 o composto.
:::

::: solution exr:prm-errors
1. $51 = 3 \times 17$, quindi 51 è composto.
2. 9 non è primo. La scomposizione in fattori primi è $2^2 \times 3^2$.
3. Gli esponenti sono 3 e 1, quindi il numero di divisori è $(3 + 1) \times (1 + 1) = 8$.
4. Un numero primo deve essere maggiore di 1. Il numero 1 ha un solo divisore, quindi non è primo.
:::

::: solution exr:prm-odd-divisors
$360 = 2^3 \times 3^2 \times 5$. Un divisore dispari non ha il 2, quindi divide $3^2 \times 5 = 45$. I divisori dispari sono 1, 3, 5, 9, 15 e 45.
:::

::: hint exr:prm-endless
Nella parte 1, ciascuno dei primi 2, 3, 5 e 7 divide il prodotto, quindi il prodotto più 1, diviso per quel primo, dà resto 1. Nella parte 2, usa la @prop:prm-prime-divisor.
:::

::: solution exr:prm-endless
1. $2 \times 3 \times 5 \times 7 + 1 = 211$. I primi 2, 3, 5 e 7 dividono tutti 210, quindi 211 diviso per ciascuno di loro dà resto 1.
2. Moltiplica tutti i primi dell'elenco e aggiungi 1. Chiama $N$ il risultato. Come nella parte 1, nessun primo dell'elenco divide $N$. Ma $N$ è maggiore di 1, quindi ha un divisore primo, per la @prop:prm-prime-divisor. Quel primo non è nell'elenco.
3. No. Il ragionamento non dice che $N$ è primo. Dice che $N$ ha un divisore primo che non è nell'elenco. Qui i primi 59 e 509 non sono nell'elenco 2, 3, 5, 7, 11, 13.
:::

::: hint exr:prm-twelve
Scrivi 12 come prodotto di numeri maggiori di 1 in tutti i modi: 12, $6 \times 2$, $4 \times 3$ e $3 \times 2 \times 2$. Ogni modo dà una forma della scomposizione, come $p^2 \times q \times r$.
:::

::: solution exr:prm-twelve
Per la @prop:prm-count, gli esponenti aumentati di 1 devono avere prodotto 12. I modi sono 12, $6 \times 2$, $4 \times 3$ e $3 \times 2 \times 2$. Quindi il numero ha una delle forme $p^{11}$, $p^5 \times q$, $p^3 \times q^2$ o $p^2 \times q \times r$. In ogni forma il numero più piccolo si ottiene mettendo gli esponenti più grandi sui primi più piccoli: $2^{11} = 2048$, $2^5 \times 3 = 96$, $2^3 \times 3^2 = 72$ e $2^2 \times 3 \times 5 = 60$. Il più piccolo di questi è 60. Ogni numero con 12 divisori ha una di queste forme, quindi nessun numero minore di 60 ha 12 divisori.
:::

::: hint exr:prm-odd-count
Quando $(a + 1) \times (b + 1) \times \dots$ è dispari? Per le coppie: quando un divisore è compagno di sé stesso?
:::

::: solution exr:prm-odd-count
I quadrati, e solo i quadrati. Primo motivo: il numero di divisori è un prodotto dei numeri $a + 1$, uno per ogni esponente $a$. Il prodotto è dispari esattamente quando ogni fattore $a + 1$ è dispari, quindi quando ogni esponente è pari. Per la @prop:prm-square, questo significa che il numero è un quadrato. Secondo motivo: i divisori di $n$ vanno a coppie $d$ e $n \div d$. Ogni coppia ha due divisori diversi, tranne quando $d \times d = n$. Quindi il numero di divisori è dispari esattamente quando $n$ è un quadrato. Il numero 1 ha un solo divisore, ed è un quadrato.
:::
