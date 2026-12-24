---
title: Soluzioni
source: content/S20-sequences-and-series/02-arithmetic-sequences/solutions.md
source_hash: "46429271"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ari-same-step
1. (a) Aritmetica, $d = 4$. (b) Non aritmetica: le differenze sono $-2, 2, -2, \dots$. (c) Aritmetica, $d = 0.3$.
2. $4, 1, -2, -5, -8$.
3. No. Tre termini non determinano una successione. Per esempio, il termine successivo di $a_n = 5n + (n - 1)(n - 2)(n - 3)$ è $20 + 6 = 26$.
4. La successione costante 5 ha $d = 0$, e $-2a_n$ ha $d = -6$. Quindi $5 - 2a_n$ ha ragione $-6$.
:::

::: answer chk:ari-nth-term
1. $a_{25} = -6 + 24 \cdot 5 = 114$.
2. $d = \frac{30 - 10}{7 - 3} = 5$, $a_1 = 10 - 2 \cdot 5 = 0$, e $a_{20} = 19 \cdot 5 = 95$.
3. $a_n = 7n - 5$. Da $7n - 5 = 200$ si ottiene $n = \frac{205}{7}$, che non è un numero intero, quindi 200 non è un termine. Da $7n - 5 = 205$ si ottiene $n = 30$, quindi 205 è il 30º termine.
4. $\frac{1 - 100}{-3} + 1 = 33 + 1 = 34$ termini.
:::

::: answer chk:ari-graphs
1. $a_n = 4n + 3$. La pendenza è 4.
2. Sì, per il @thm:ari-linear, con $d = -0.5$. Decresce.
3. $a_n = 4n + 1 > 1000$ quando $n > 249.75$. Quindi i termini da $a_{250} = 1001$ in poi.
4. No. Le differenze $a_2 - a_1 = 3$ e $a_3 - a_2 = 5$ non sono uguali.
:::

::: answer chk:ari-middle
1. $x = \frac{7 + 21}{2} = 14$.
2. Sì: $\frac12 = \frac{1}{2}\left(\frac13 + \frac23\right)$, con $d = \frac16$.
3. $3 + 15 = 9 + 9 = 7 + 11$, quindi per la @prop:ari-pairs, $2a_9 = 50$ e $a_9 = 25$, e $a_7 + a_{11} = 50$.
4. $d = \frac{10 - (-2)}{4} = 3$: i numeri sono $1, 4, 7$.
:::

::: answer chk:ari-uses
1. $80 + 9 \cdot 6 = 134$ cm.
2. $5150, 5300, 5450$, con $d = 150$.
3. $23 - 2 = 21 = 3 \cdot 7$, quindi il 23º è un lunedì. $29 - 2 = 27 = 3 \cdot 7 + 6$, quindi il 29º è 6 giorni dopo un lunedì: una domenica.
4. L'elenco è $1, 7, \dots, 499$, poiché $499 = 6 \cdot 83 + 1$. Ha $\frac{499 - 1}{6} + 1 = 84$ termini.
:::

## Esercizi

::: solution exr:ari-which
(a) Aritmetica, $d = 5$. (b) Non aritmetica: le differenze sono $4, 12, 36, \dots$. (c) Aritmetica, $d = -3$. (d) Non aritmetica: $a_2 - a_1 = -\frac12$ ma $a_3 - a_2 = -\frac16$. (e) $a_{n+1} - a_n = \frac15$, quindi è aritmetica con $d = \frac15$.
:::

::: solution exr:ari-terms
(a) $-7, -3, 1, 5, 9$ e $a_{20} = -7 + 19 \cdot 4 = 69$. (b) $12, 9.5, 7, 4.5, 2$ e $a_{20} = 12 - 19 \cdot 2.5 = -35.5$.
:::

::: solution exr:ari-formula
$a_1 = 5$ e $d = 7$, quindi $a_n = 5 + 7(n - 1) = 7n - 2$ e $a_{50} = 348$.
:::

::: solution exr:ari-from-two
$d = \frac{39 - 14}{8 - 3} = 5$, $a_1 = 14 - 2 \cdot 5 = 4$, e $a_{20} = 4 + 19 \cdot 5 = 99$.
:::

::: solution exr:ari-is-term
$a_n = 7n - 5$. Da $7n - 5 = 100$ si ottiene $n = 15$, quindi 100 è il 15º termine. Da $7n - 5 = 300$ si ottiene $n = \frac{305}{7}$, che non è un numero intero, quindi 300 non è un termine.
:::

::: solution exr:ari-count
$\frac{405 - 13}{4} + 1 = 99$ termini, e $\frac{70 - (-20)}{3} + 1 = 31$ termini.
:::

::: solution exr:ari-lamps
I lampioni si trovano a $0, 40, 80, \dots, 1200$ m. Ci sono $\frac{1200}{40} + 1 = 31$ lampioni.
:::

::: solution exr:ari-cans
Le file contengono $5, 6, \dots, 24$ lattine, quindi ci sono $\frac{24 - 5}{1} + 1 = 20$ file.
:::

::: solution exr:ari-insert
Ci sono 6 passi, quindi $d = \frac{20 - (-4)}{6} = 4$ e i numeri sono $0, 4, 8, 12, 16$. Da 20 a $-4$ si ottiene $d = -4$ e gli stessi numeri in ordine inverso.
:::

::: solution exr:ari-squares-sum
Scriviamo i numeri come $a - d, a, a + d$. Allora $3a = 21$, quindi $a = 7$. I quadrati danno $(7 - d)^2 + 49 + (7 + d)^2 = 147 + 2d^2 = 155$, quindi $d^2 = 4$ e $d = \pm 2$. I numeri sono $5, 7, 9$.
:::

::: solution exr:ari-meet
$120 - 4n = 3 + 5n$ dà $9n = 117$ e $n = 13$: entrambi i termini valgono 68. Poi $b_n > a_n$ significa $9n > 117$, quindi $n \ge 14$.
:::

::: solution exr:ari-triangle
Scrivi gli angoli come $a - d, a, a + d$. La loro somma è $3a = 180^\circ$, quindi $a = 60^\circ$. Se $60 + d = 2(60 - d)$, allora $d = 20$ e gli angoli sono $40^\circ, 60^\circ, 80^\circ$.
:::

::: solution exr:ari-every-other
$a_{2k+1} - a_{2k-1} = (a_{2k+1} - a_{2k}) + (a_{2k} - a_{2k-1}) = 2d$ per ogni $k$, quindi i termini a posto dispari formano una progressione aritmetica con ragione $2d$. Allo stesso modo, $a_{3k+3} - a_{3k} = 3d$ per la @prop:ari-two-terms.
:::

::: solution exr:ari-product
(a) $a_n = b_n = n$ dà $1, 4, 9, \dots$, che non è aritmetica. (b) Scrivi $a_n = pn + q$ e $b_n = rn + s$. Allora $a_{n+1}b_{n+1} - a_n b_n = pr(2n + 1) + ps + qr$. Questa è la stessa per ogni $n$ esattamente quando $pr = 0$. Quindi $a_n b_n$ è aritmetica esattamente quando una delle due successioni è costante.
:::

::: solution exr:ari-plans
I costi sono $30 + 12n$ e $15n$. La prima palestra conviene quando $30 + 12n < 15n$, quindi quando $n > 10$. Con 10 visite entrambi costano 150.
:::

::: hint exr:ari-swap
Per la @prop:ari-two-terms, $d = \frac{a_n - a_m}{n - m} = \frac{m - n}{n - m} = -1$. Quindi $a_{m+n} = a_m + n \cdot d$.
:::

::: hint exr:ari-primes
Guarda il termine $a_{1 + a_1} = a_1 + a_1 d$, e scomponilo in fattori.
:::

::: hint exr:ari-right-triangle
Scrivi i lati come $a - d, a, a + d$ con $d > 0$. Il lato più lungo è l'ipotenusa. Sviluppa $(a + d)^2 = a^2 + (a - d)^2$ per ottenere $a = 4d$.
:::
