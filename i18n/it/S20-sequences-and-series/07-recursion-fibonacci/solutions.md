---
title: Soluzioni
source: content/S20-sequences-and-series/07-recursion-fibonacci/solutions.md
source_hash: "2bb8e715"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rcs-rules
1. 2, 4, 10, 28, 82.
2. $a_1 = 7$ e $a_{n+1} = a_n + 4$. La formula esplicita è $a_n = 4n + 3$.
3. Sia $b_n = 3^{n-1} + 1$. Allora $b_1 = 1 + 1 = 2 = a_1$. Inoltre $3b_n - 2 = 3^n + 3 - 2 = 3^n + 1 = b_{n+1}$, quindi $(b_n)$ segue la stessa regola. Per la @prop:rcs-same-start, $a_n = b_n$ per ogni $n$.
4. $p = \frac{6}{1 - 0.5} = 12$. Per la @prop:rcs-linear, $a_n = 12 + 8 \cdot 0.5^{n-1}$.
:::

::: answer chk:rcs-rabbits
1. $F_{21} = 4181 + 6765 = 10\,946$ e $F_{22} = 6765 + 10\,946 = 17\,711$.
2. 2, 5, 7, 12, 19, 31.
3. Le coppie giovani nel mese 10 sono le coppie adulte del mese 9, quindi ce ne sono $A_9 = F_8 = 21$.
4. $F_0 = 0$ e $F_{-1} = 1$. Da $F_0 = F_{-1} + F_{-2}$ si ottiene $F_{-2} = -1$, e da $F_{-1} = F_{-2} + F_{-3}$ si ottiene $F_{-3} = 2$.
:::

::: answer chk:rcs-counting
1. $c_6 = F_7 = 13$.
2. Tre quadrati; un quadrato e poi un domino; un domino e poi un quadrato.
3. $F_{11} = F_7 F_5 + F_6 F_4 = 13 \cdot 5 + 8 \cdot 3 = 65 + 24 = 89$.
4. Due passi di 2 producono 4 scalini, quindi restano 3 passi di 1. La salita ha 5 passi, e si scelgono i 2 posti dei passi lunghi tra i 5. Ci sono 10 modi.
:::

::: answer chk:rcs-patterns
1. $F_{17} - 1 = 1597 - 1 = 1596$.
2. $F_7 F_8 = 13 \cdot 21 = 273$.
3. 3 non divide 100, quindi $F_{100}$ è dispari.
4. $F_{11} F_9 - F_{10}^2 = 89 \cdot 34 - 55^2 = 3026 - 3025 = 1 = (-1)^{10}$.
:::

::: answer chk:rcs-golden
1. $\frac{233}{144} \approx 1.6181$. È maggiore di $\phi \approx 1.6180$: i rapporti $F_{n+1} / F_n$ con $n$ pari sono maggiori di $\phi$.
2. $\left(\frac{1 + \sqrt5}{2}\right)^2 = \frac{1 + 2\sqrt5 + 5}{4} = \frac{6 + 2\sqrt5}{4} = \frac{3 + \sqrt5}{2} = 1 + \frac{1 + \sqrt5}{2}$.
3. $\phi^3 = \phi \cdot \phi^2 = \phi^2 + \phi = 2\phi + 1$, e $\phi^4 = 2\phi^2 + \phi = 3\phi + 2$.
4. $\phi^{20} / \sqrt5 \approx 6765.00003$, quindi $F_{20} = 6765$.
:::

## Esercizi

::: solution exr:rcs-first-terms
(a) 3, 5, 9, 17, 33. (b) 1, 3, 7, 13, 21. (c) $1, \frac12, \frac23, \frac35, \frac58$. Le frazioni in (c) sono $\frac{F_n}{F_{n+1}}$, gli inversi dei rapporti della @sec:rcs-golden.
:::

::: solution exr:rcs-to-rule
(a) $a_1 = 5$, $a_{n+1} = a_n + 3$, e $a_n = 3n + 2$. (b) $a_1 = 3$, $a_{n+1} = 2a_n$, e $a_n = 3 \cdot 2^{n-1}$. (c) $a_1 = 1$, $a_{n+1} = a_n + 2n + 1$, e $a_n = n^2$, poiché $(n + 1)^2 = n^2 + 2n + 1$.
:::

::: solution exr:rcs-fib-table
Da $F_{21}$ a $F_{25}$ si hanno 10 946, 17 711, 28 657, 46 368 e 75 025. La somma è $F_{22} - 1 = 17\,710$.
:::

::: solution exr:rcs-backwards
$F_0 = 0$, $F_{-1} = 1$, $F_{-2} = -1$, $F_{-3} = 2$, $F_{-4} = -3$, $F_{-5} = 5$, $F_{-6} = -8$. Quindi $F_{-n} = F_n$ per $n$ dispari e $F_{-n} = -F_n$ per $n$ pari: $F_{-n} = (-1)^{n+1} F_n$.
:::

::: solution exr:rcs-stairs-five
Il primo passo è 1 in cinque modi: 1+1+1+1+1, 1+1+1+2, 1+1+2+1, 1+2+1+1, 1+2+2. Il primo passo è 2 in tre modi: 2+1+1+1, 2+1+2, 2+2+1. In totale $5 + 3 = 8 = F_6$.
:::

::: solution exr:rcs-pond-limit
Il punto fisso è $p = \frac{50}{1 - 0.9} = 500$. Per la @prop:rcs-linear, $a_n = 500 - 400 \cdot 0.9^{n-1}$, e $a_{10} = 500 - 400 \cdot 0.9^9 \approx 345.0$ litri.
:::

::: solution exr:rcs-lucas
1, 3, 4, 7, 11, 18, 29, 47, 76, 123. Per esempio $L_5 = 11 = F_4 + F_6 = 3 + 8$, e $L_6 = 18 = F_5 + F_7 = 5 + 13$.
:::

::: solution exr:rcs-odd-sum
Le somme sono 1, 3, 8, 21, quindi la congettura è $F_{2n}$. Con $F_0 = 0$, la regola dà $F_{2k} = F_{2k-1} + F_{2k-2}$, quindi $F_{2k-1} = F_{2k} - F_{2k-2}$. Sia $b_k = F_{2k-2}$. Allora $F_{2k-1} = b_{k+1} - b_k$, e per il @thm:sig-telescope la somma è $b_{n+1} - b_1 = F_{2n} - F_0 = F_{2n}$.
:::

::: solution exr:rcs-even-sum
La somma di tutti gli $F_k$ da $k = 1$ a $2n$ è $F_{2n+2} - 1$ per la @prop:rcs-sum. I termini dispari danno $F_{2n}$ per l'@exr:rcs-odd-sum. Quindi i termini pari danno $F_{2n+2} - 1 - F_{2n} = F_{2n+1} - 1$.
:::

::: solution exr:rcs-three
I resti sono 1, 1, 2, 0, 2, 2, 1, 0, e poi di nuovo 1, 1, 2, 0, 2, 2, 1, 0. Il resto di $F_{n+2}$ dipende solo dai resti di $F_{n+1}$ e $F_n$. La coppia per $n = 9$ è $(1, 1)$, come per $n = 1$, quindi i resti si ripetono con periodo 8 per la @prop:rcs-same-start, come nella @prop:rcs-parity. In un periodo, gli 0 si trovano alle posizioni 4 e 8. Quindi 3 divide $F_n$ se e solo se 4 divide $n$.
:::

::: solution exr:rcs-strings
I conteggi sono 2, 3, 5, 8. Una buona stringa di lunghezza $n + 2$ inizia con 0 o con 10. Dopo uno 0, può seguire qualsiasi buona stringa di lunghezza $n + 1$. Dopo 10, può seguire qualsiasi buona stringa di lunghezza $n$. Quindi $s_{n+2} = s_{n+1} + s_n$, con $s_1 = 2 = F_3$ e $s_2 = 3 = F_4$. Per la @prop:rcs-two-start, $s_n = F_{n+2}$.
:::

::: solution exr:rcs-three-steps
$t_1 = 1$, $t_2 = 2$ e $t_3 = 4$ (1+1+1, 1+2, 2+1, 3). Il primo passo è 1, 2 o 3, quindi $t_{n+3} = t_{n+2} + t_{n+1} + t_n$. Allora $t_4 = 7$, $t_5 = 13$, $t_6 = 24$ e $t_7 = 44$.
:::

::: solution exr:rcs-dose
Dopo un giorno, resta il 75% di $a_n$, e poi arriva la dose successiva. Quindi $a_{n+1} = 0.75a_n + 100$. Il punto fisso è $\frac{100}{0.25} = 400$, e $a_n = 400 - 300 \cdot 0.75^{n-1}$. Serve $300 \cdot 0.75^{n-1} < 10$, cioè $0.75^{n-1} < \frac{1}{30}$. Questo vale per la prima volta con $n - 1 = 12$: $a_{12} \approx 387.3$ e $a_{13} \approx 390.5$. Quindi servono 13 dosi.
:::

::: solution exr:rcs-golden-power
$\phi^3 = 2\phi + 1$, $\phi^4 = 3\phi + 2$ e $\phi^5 = 5\phi + 3$. Se $\phi^n = F_n\phi + F_{n-1}$, allora
$$ \phi^{n+1} = F_n\phi^2 + F_{n-1}\phi = F_n(\phi + 1) + F_{n-1}\phi = (F_n + F_{n-1})\phi + F_n = F_{n+1}\phi + F_n. $$
Quindi $\phi^{10} = 55\phi + 34 \approx 122.992$.
:::

::: solution exr:rcs-puzzle-two
Il quadrato ha area 169 e il rettangolo ha area $8 \cdot 21 = 168$. L'identità di Cassini con $n = 7$ dà $F_8 F_6 - F_7^2 = 168 - 169 = -1$. Ora il rettangolo è più piccolo del quadrato, quindi i pezzi si sovrappongono lungo la diagonale, su una striscia sottile di area 1.
:::

::: hint exr:rcs-gap
Calcola $d_{n+1} = F_{n+1} + F_n - \phi F_{n+1} = (1 - \phi)F_{n+1} + F_n$. Poi $1 - \phi = \psi$ e $1 = -\phi\psi$. Per l'ultimo passo, osserva che $d_1 = 1 - \phi = \psi$ e usa la @prop:rcs-same-start.
:::

::: hint exr:rcs-gcd
Un numero che divide $F_{n+1}$ e $F_n$ divide anche la loro differenza $F_{n-1}$. Scendi passo per passo fino a $F_2 = F_1 = 1$. Puoi anche usare l'identità di Cassini.
:::

::: hint exr:rcs-pell
Guarda la prima tessera: un quadrato rosso, un quadrato blu o un domino. Si ottiene $p_3 = 12$, $p_4 = 29$, $p_5 = 70$ e $p_6 = 169$. Come nella @sec:rcs-golden, il limite $x$ soddisfa $x = 2 + \frac1x$.
:::
