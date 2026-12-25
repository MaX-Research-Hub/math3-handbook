---
title: Soluzioni
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/solutions.md
source_hash: "28a70ba6"
translator: agent
reviewed_by: ""
---

::: answer chk:gcl-common-divisors
1. I divisori comuni di 24 e 36 sono 1, 2, 3, 4, 6 e 12. Quindi $\gcd(24, 36) = 12$.
2. 14 e 25 sono primi tra loro: il loro unico divisore comune è 1. 14 e 21 non lo sono, perché 7 divide entrambi.
3. $\tfrac{24}{36} = \tfrac{2}{3}$, dividendo per 12. $\tfrac{45}{60} = \tfrac{3}{4}$, dividendo per 15.
4. $\gcd(20, 30) = 10$, quindi la piastrella più grande ha lato 10.
:::

::: answer chk:gcl-common-multiples
1. 24, 48 e 72. Quindi $\operatorname{lcm}(6, 8) = 24$.
2. $\operatorname{lcm}(9, 12) = 36$ e $\operatorname{lcm}(7, 9) = 63$.
3. $\operatorname{lcm}(8, 12) = 24$, quindi $\tfrac{3}{8} + \tfrac{5}{12} = \tfrac{9}{24} + \tfrac{10}{24} = \tfrac{19}{24}$.
4. $\operatorname{lcm}(10, 15) = 30$, quindi dopo 30 secondi.
:::

::: answer chk:gcl-with-prime-factors
1. Il MCD è $2 \times 3^2 = 18$. Il mcm è $2^3 \times 3^3 \times 5 = 1080$.
2. $90 = 2 \times 3^2 \times 5$ e $84 = 2^2 \times 3 \times 7$. Quindi $\gcd(90, 84) = 2 \times 3 = 6$ e $\operatorname{lcm}(90, 84) = 2^2 \times 3^2 \times 5 \times 7 = 1260$.
3. $\operatorname{lcm}(a, b) = 960 \div 4 = 240$.
4. Un divisore comune deve dividere entrambi i numeri, quindi non può usare un primo più volte di quante compare in ciascuno dei due. L'esponente minore è il più grande che entrambi permettono.
:::

::: answer chk:gcl-euclids-method
1. $\gcd(45, 27) = \gcd(18, 27) = \gcd(18, 9) = \gcd(9, 9) = 9$.
2. $252 = 1 \times 198 + 54$, $198 = 3 \times 54 + 36$, $54 = 1 \times 36 + 18$, $36 = 2 \times 18 + 0$. Quindi $\gcd(252, 198) = 18$.
3. $323 = 1 \times 221 + 102$, $221 = 2 \times 102 + 17$, $102 = 6 \times 17 + 0$. Il MCD è 17, quindi non sono primi tra loro.
4. Per la @prop:gcl-subtract, le coppie $a, b$ e $a - b, b$ hanno esattamente gli stessi divisori comuni. Quindi i loro massimi comuni divisori sono uguali.
:::

::: solution exr:gcl-lists
1. 1, 2, 4 e 8. Il MCD è 8.
2. 1 e 5. Il MCD è 5.
3. Solo 1. Il MCD è 1.
:::

::: solution exr:gcl-coprime
1. Primi tra loro.
2. Non sono primi tra loro: 3 divide entrambi.
3. Non sono primi tra loro: $51 = 3 \times 17$.
4. Primi tra loro: $25 = 5^2$ e $36 = 2^2 \times 3^2$ non hanno un primo comune.
:::

::: solution exr:gcl-simplify
1. $\tfrac{3}{4}$, dividendo per 6.
2. $\tfrac{5}{7}$, dividendo per 7.
3. $\tfrac{2}{3}$, dividendo per 24.
:::

::: solution exr:gcl-multiples
1. 15.
2. 18.
3. 30.
4. 16.
:::

::: solution exr:gcl-add
1. $\operatorname{lcm}(6, 8) = 24$: $\tfrac{4}{24} + \tfrac{9}{24} = \tfrac{13}{24}$.
2. $\operatorname{lcm}(6, 10) = 30$: $\tfrac{25}{30} - \tfrac{9}{30} = \tfrac{16}{30} = \tfrac{8}{15}$.
:::

::: solution exr:gcl-primes
$\gcd(a, b) = 2^2 \times 3 \times 5 = 60$ e $\operatorname{lcm}(a, b) = 2^3 \times 3^3 \times 5^2 = 5400$. Verifica: $a = 600$, $b = 540$, e $60 \times 5400 = 324{,}000 = 600 \times 540$.
:::

::: solution exr:gcl-subtract
$\gcd(56, 21) = \gcd(35, 21) = \gcd(14, 21) = \gcd(14, 7) = \gcd(7, 7) = 7$.
:::

::: solution exr:gcl-tiles
$360 = 2^3 \times 3^2 \times 5$ e $504 = 2^3 \times 3^2 \times 7$, quindi $\gcd(360, 504) = 2^3 \times 3^2 = 72$. La piastrella più grande ha lato 72 cm. Ci sono $5 \times 7 = 35$ piastrelle, perché $360 \div 72 = 5$ e $504 \div 72 = 7$.
:::

::: solution exr:gcl-bags
Il numero di sacchetti deve dividere 48 e 60. Il numero più grande con questa proprietà è $\gcd(48, 60) = 12$. Ogni sacchetto contiene $48 \div 12 = 4$ matite e $60 \div 12 = 5$ gomme.
:::

::: solution exr:gcl-gears
I segni si toccano di nuovo quando il numero di denti passati è un multiplo di 12 e di 18. Il più piccolo è $\operatorname{lcm}(12, 18) = 36$ denti. Quindi l'ingranaggio piccolo fa $36 \div 12 = 3$ giri, e quello grande ne fa $36 \div 18 = 2$.
:::

::: solution exr:gcl-lights
$6 = 2 \times 3$, $8 = 2^3$ e $10 = 2 \times 5$. Il minimo comune multiplo prende gli esponenti maggiori: $2^3 \times 3 \times 5 = 120$. Quindi dopo 120 secondi.
:::

::: solution exr:gcl-product
Per la @prop:gcl-product, $36 \times b = 6 \times 180 = 1080$, quindi $b = 1080 \div 36 = 30$. Verifica: $36 = 2^2 \times 3^2$ e $30 = 2 \times 3 \times 5$, quindi il MCD è $2 \times 3 = 6$ e il mcm è $2^2 \times 3^2 \times 5 = 180$.
:::

::: solution exr:gcl-euclid
1. $1001 = 6 \times 165 + 11$ e $165 = 15 \times 11 + 0$. Quindi il MCD è 11.
2. $299 = 1 \times 247 + 52$, $247 = 4 \times 52 + 39$, $52 = 1 \times 39 + 13$, $39 = 3 \times 13 + 0$. Quindi il MCD è 13.
:::

::: solution exr:gcl-hard-fraction
$391 = 1 \times 323 + 68$, $323 = 4 \times 68 + 51$, $68 = 1 \times 51 + 17$, $51 = 3 \times 17 + 0$. Quindi $\gcd(323, 391) = 17$. Allora $323 \div 17 = 19$ e $391 \div 17 = 23$, quindi la frazione è $\tfrac{19}{23}$.
:::

::: solution exr:gcl-true-false
1. Vero. Un divisore di un numero non è mai più grande del numero stesso.
2. Falso. $\operatorname{lcm}(4, 6) = 12$, ma $4 \times 6 = 24$.
3. Vero. 2 divide entrambi, quindi il loro MCD è almeno 2.
4. Falso. I due primi 5 e 5 sono uguali, e $\gcd(5, 5) = 5$. Due primi diversi sono sempre primi tra loro.
:::

::: solution exr:gcl-consecutive
Per la @prop:gcl-subtract, $\gcd(n + 1, n) = \gcd(1, n) = 1$. Quindi $n$ e $n + 1$ sono primi tra loro. Per esempio, $\gcd(21, 20) = \gcd(1, 20) = 1$. Per numeri primi tra loro il MCD è 1, quindi per la @prop:gcl-product, $\operatorname{lcm}(20, 21) = 20 \times 21 = 420$.
:::

::: solution exr:gcl-errors
1. Il MCD usa gli esponenti minori: $\gcd(12, 18) = 2 \times 3 = 6$. Il numero 36 è il mcm.
2. 40 è un multiplo comune, ma non il più piccolo: $\operatorname{lcm}(4, 10) = 20$.
3. Il MCD è l'ultimo resto diverso da 0: $\gcd(30, 12) = 6$.
:::

::: hint exr:gcl-golden
Taglia il quadrato più grande che ci sta dentro, e guarda il rettangolo che resta. Scrivi i lati di ogni nuovo rettangolo.
:::

::: solution exr:gcl-golden
1. Da 13 per 8, taglia un quadrato di lato 8. Il resto è 5 per 8. Poi i quadrati hanno lati 5, 3, 2, 1 e 1. L'elenco è 8, 5, 3, 2, 1, 1.
2. Ogni taglio sostituisce la coppia di lati $a, b$ con $a - b, b$, e per la @prop:gcl-subtract il MCD non cambia. Il metodo si ferma quando il resto è un quadrato, di lato $s$. Allora il MCD dei suoi due lati è $\gcd(s, s) = s$. Quindi $s$ è il MCD dei primi due lati.
3. I lati sono 13, 8, 5, 3, 2, 1 e 1. Sono l'elenco 1, 1, 2, 3, 5, 8, 13 del riquadro nelle note, letto al contrario. Ogni lato è la somma dei due successivi.
:::

::: hint exr:gcl-three
Guarda il primo 2 nei tre numeri. I suoi esponenti sono 1, 2 e 1. Quale esponente entra nel MCD, e quale nel mcm?
:::

::: solution exr:gcl-three
No. Per 2, 4 e 6, $\gcd(2, 4, 6) = 2$ e $\operatorname{lcm}(2, 4, 6) = 12$. Il loro prodotto è 24, ma $2 \times 4 \times 6 = 48$. Con gli esponenti: il MCD prende il più piccolo dei tre esponenti di ogni primo, e il mcm il più grande. L'esponente intermedio si perde. Per 2, gli esponenti sono 1, 2 e 1: il MCD prende 1 e il mcm prende 2, che insieme fanno 3, ma il prodotto ha $1 + 2 + 1 = 4$. La regola della @prop:gcl-product funziona per due numeri, perché il più piccolo più il più grande di due esponenti dà la loro somma.
:::

::: hint exr:gcl-big-lcm
Usa la @prop:gcl-product: $\operatorname{lcm}(a, b) = (a \times b) \div \gcd(a, b)$. Trova il MCD con l'algoritmo di Euclide.
:::

::: solution exr:gcl-big-lcm
Con l'algoritmo di Euclide, $\gcd(391, 493) = 17$, come nell'@ex:gcl-method-euclid. Per la @prop:gcl-product, $\operatorname{lcm}(391, 493) = (391 \times 493) \div 17$. Dividi prima per tenere i numeri piccoli: $391 \div 17 = 23$, quindi il mcm è $23 \times 493 = 11{,}339$. Verifica: $11{,}339 = 391 \times 29$, e $493 = 17 \times 29$.
:::
