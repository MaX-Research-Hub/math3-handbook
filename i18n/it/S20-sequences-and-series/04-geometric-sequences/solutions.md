---
title: Soluzioni
source: content/S20-sequences-and-series/04-geometric-sequences/solutions.md
source_hash: "b5262fb4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gsq-same-factor
1. (a) Geometrica, $r = 5$. (b) Non geometrica: i rapporti $4$ e $\frac94$ sono diversi. (c) Geometrica: $\frac{a_{n+1}}{a_n} = \frac{1}{-4}$, quindi $r = -\frac14$.
2. $48, -24, 12, -6, 3$.
3. No. La regola $a_n = n^2 - n + 2$ dà anch'essa i primi termini $2, 4, 8$, e il termine successivo è 14.
4. $a_n^2 = a_n \cdot a_n$ ha ragione $3 \cdot 3 = 9$. Il quoziente tra la successione costante 1 (ragione 1) e $a_n$ ha ragione $\frac13$.
:::

::: answer chk:gsq-nth-term
1. $r = 2$, quindi $a_6 = \frac14 \cdot 2^5 = 8$.
2. $r^2 = \frac{10}{40} = \frac14$, quindi $r = \frac12$ oppure $r = -\frac12$. Quindi $a_1 = \frac{40}{r^3}$ vale $320$ oppure $-320$.
3. Servirebbe $r^2 = \frac{-20}{5} = -4$, e nessun numero reale ha un quadrato negativo.
4. $a_n = 1.1^{n-1} > 100$ quando $n - 1 > \frac{2}{\log 1.1} \approx 48.3$, quindi il primo termine è $a_{50} \approx 106.7$.
:::

::: answer chk:gsq-ratio-sign
1. $a_1 = -6 < 0$ e $r = 2 > 1$, quindi la successione decresce: $-6, -12, -24, \dots$.
2. I termini di $a_n$ cambiano segno a ogni passo e il loro valore assoluto supera ogni livello. I termini di $b_n$ cambiano segno a ogni passo e il loro valore assoluto si avvicina a 0 quanto si vuole.
3. $n > \frac{\log 0.01}{\log 0.95} \approx 89.8$, quindi da $n = 90$ in poi.
4. $r = \frac34$ e $a_{100} = 4 \cdot 0.75^{99} \approx 1.7 \cdot 10^{-12}$, che è molto minore di 0.0001.
:::

::: answer chk:gsq-middle
1. $x = \sqrt{3 \cdot 27} = 9$.
2. No: $x^2 = -100$ non ha soluzione. Sì: $x^2 = 100$ dà $-5, 10, -20$ con $r = -2$ e $-5, -10, -20$ con $r = 2$.
3. $2 + 9 = 4 + 7 = 1 + 10$, quindi entrambi i prodotti valgono 50, per la @prop:gsq-pairs.
4. $r^3 = \frac{40}{5} = 8$, quindi $r = 2$, e i numeri sono 10 e 20.
:::

::: answer chk:gsq-uses
1. Da A0 ad A3 ci sono tre dimezzamenti, quindi la sua area è $\frac18 \text{ m}^2$. I suoi lati sono $2^{-7/4} \approx 0.297$ m e $2^{-5/4} \approx 0.420$ m, cioè 297 per 420 mm.
2. $2^{k/12} = 2^{1/3}$ dà $k = 4$ semitoni.
3. $50\,000 \cdot 1.02^n$. È una progressione geometrica di ragione 1.02.
4. Lan ha $1000 + 50 \cdot 40 = 3000$, e Minh ha $1000 \cdot 1.05^{40} \approx 7039.99$.
:::

## Esercizi

::: solution exr:gsq-which
(a) Geometrica, $r = 3$. (b) Non geometrica: i rapporti $\frac12$ e $\frac23$ sono diversi. (c) Geometrica, $r = -\frac12$. (d) Non geometrica: i rapporti $8$ e $\frac{27}{8}$ sono diversi. (e) $3^{2n} = 9^n$, geometrica con $r = 9$.
:::

::: solution exr:gsq-terms
(a) $3, 6, 12, 24, 48$ e $a_{10} = 3 \cdot 2^9 = 1536$. (b) $1000, -100, 10, -1, 0.1$ e $a_{10} = 1000 \cdot (-0.1)^9 = -0.000001$.
:::

::: solution exr:gsq-from-two
$r^3 = \frac{162}{6} = 27$, quindi $r = 3$, $a_1 = \frac63 = 2$ e $a_7 = 2 \cdot 3^6 = 1458$.
:::

::: solution exr:gsq-is-term
$a_n = 8 \cdot \left(\frac12\right)^{n-1} = 2^{4-n}$. Poiché $\frac{1}{1024} = 2^{-10}$, si ha $4 - n = -10$, quindi è il 14º termine. Il numero $\frac34$ non è una potenza di 2, quindi non è un termine.
:::

::: solution exr:gsq-mean
(a) $\sqrt{2 \cdot 50} = 10$, e $2, 10, 50$ ha rapporto 5 in entrambi i passi. (b) $r^3 = \frac{192}{3} = 64$, quindi $r = 4$, e i numeri sono 12 e 48.
:::

::: solution exr:gsq-paper
Da A1 ad A5 ci sono 4 dimezzamenti, quindi un foglio A1 dà $2^4 = 16$ fogli A5. Ogni passo divide il lato lungo per $\sqrt2$, quindi il rapporto è $\left(\sqrt2\right)^4 = 4$.
:::

::: solution exr:gsq-even-gap
$r^4 = \frac{80}{5} = 16$, quindi $r = 2$ oppure $r = -2$, e $a_1 = \frac{5}{r}$. Le successioni sono $2.5, 5, 10, 20, 40, \dots$ e $-2.5, 5, -10, 20, -40, \dots$.
:::

::: solution exr:gsq-medicine
La quantità è $400 \cdot 0.85^n$ mg. Serve $0.85^n < 0.125$. Il logaritmo di 0.85 è negativo, quindi $n > \frac{\log 0.125}{\log 0.85} \approx 12.8$. Dopo 13 ore restano circa 48.4 mg. Dopo 12 ore ne restavano circa 56.9 mg.
:::

::: solution exr:gsq-ball
Dopo il 5º rimbalzo sale di $3 \cdot 0.6^5 \approx 0.233$ m. Serve $3 \cdot 0.6^k < 0.05$, quindi $k > \frac{\log(1/60)}{\log 0.6} \approx 8.02$. Dopo l'8º rimbalzo sale ancora circa 5.04 cm, e dopo il 9º circa 3.02 cm. Quindi la risposta è il 9º rimbalzo.
:::

::: solution exr:gsq-three-terms
Per la @prop:gsq-middle, $(x + 6)^2 = x(x + 18)$, quindi $x^2 + 12x + 36 = x^2 + 18x$ e $x = 6$. La successione è $6, 12, 24$ con $r = 2$.
:::

::: solution exr:gsq-arith-geo
I numeri sono $4 - d$, 4, $4 + d$. Allora $5 - d$, 6, $10 + d$ è geometrica, quindi $36 = (5 - d)(10 + d)$, cioè $d^2 + 5d - 14 = 0$, con $d = 2$ oppure $d = -7$. Le terne sono $2, 4, 6$ (che dà $3, 6, 12$) e $11, 4, -3$ (che dà $12, 6, 3$).
:::

::: solution exr:gsq-product
Sia $P$ il prodotto. Scrivi il prodotto in ordine diretto e inverso e moltiplica: $P^2 = (a_1 a_n)(a_2 a_{n-1}) \cdots (a_n a_1)$. Ciascuna parentesi vale $a_1 a_n$ per la @prop:gsq-pairs, quindi $P^2 = (a_1 a_n)^n$. I termini sono positivi, quindi $P = (a_1 a_n)^{n/2}$. Verifica: $(2 \cdot 162)^{5/2} = 18^5 = 1\,889\,568 = 2 \cdot 6 \cdot 18 \cdot 54 \cdot 162$.
:::

::: solution exr:gsq-right-triangle
Il lato più lungo $ar^2$ è l'ipotenusa, quindi $a^2 + a^2 r^2 = a^2 r^4$, e $r^4 - r^2 - 1 = 0$. Questa è un'equazione di secondo grado in $r^2$, con soluzione positiva $r^2 = \frac{1 + \sqrt5}{2}$. Quindi $r = \sqrt{\frac{1 + \sqrt5}{2}} \approx 1.272$. Il numero $\frac{1 + \sqrt5}{2}$ ritorna nel Capitolo 7.
:::

::: hint exr:gsq-whole-ratio
(a) Parti da $2^4 = 16$. (b) Scrivi $r = \frac{p}{q}$ ridotta ai minimi termini, con $q \ge 2$. Allora $a_n = \frac{a_1 p^{n-1}}{q^{n-1}}$, quindi $q^{n-1}$ divide $a_1$ per ogni $n$.
:::

::: hint exr:gsq-primes
Se $p, q, s$ sono tre numeri primi come questi, in progressione geometrica, allora $q^2 = ps$. Il numero primo $q$ divide $ps$, quindi divide $p$ oppure $s$.
:::

::: hint exr:gsq-two-three-five
Se $2 = a_k$, $3 = a_l$ e $5 = a_m$, allora $\frac32 = r^{l-k}$ e $\frac52 = r^{m-k}$. Eleva a potenze opportune per ottenere un'equazione $\left(\frac32\right)^{u} = \left(\frac52\right)^{v}$ con interi $u, v \ne 0$, poi confronta i fattori 3 e 5.
:::
