---
title: Soluzioni
source: content/S20-sequences-and-series/03-gauss-sum/solutions.md
source_hash: "a11435eb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gau-story
1. Dice solo che la classe ha dovuto sommare una serie aritmetica. Non dà i numeri né il metodo.
2. $\frac{60 \cdot 61}{2} = 1830$.
3. Come differenza: $\frac{200 \cdot 201}{2} - \frac{100 \cdot 101}{2} = 20\,100 - 5050 = 15\,050$. Con due righe: ci sono 100 numeri e ogni colonna dà $101 + 200 = 301$, quindi la somma è $\frac{100 \cdot 301}{2} = 15\,050$.
4. I numeri sono 7 e $21 - 7 = 14$.
:::

::: answer chk:gau-triangular
1. $T_{12} = 78$ e $T_{13} = 91$, e $78 + 91 = 169 = 13^2$.
2. Due scale di $T_n$ quadrati riempiono un rettangolo di $n$ colonne e $n + 1$ righe, quindi una scala è la metà di $n(n + 1)$.
3. $8 \cdot 300 + 1 = 2401 = 49^2$, quindi $300 = T_{24}$. $8 \cdot 400 + 1 = 3201$ è compreso tra $56^2 = 3136$ e $57^2 = 3249$, quindi 400 non è un numero triangolare.
4. $289 = 17^2$ e $\frac{17 - 1}{2} = 8$, quindi $36 = T_8$.
:::

::: answer chk:gau-arith-series
1. Il passo è 4 e $\frac{98 - 2}{4} = 24$, quindi ci sono 25 termini. La somma è $\frac{25 \cdot 100}{2} = 1250$.
2. $S_{20} = \frac{20(14 + 19 \cdot 4)}{2} = 10 \cdot 90 = 900$.
3. $a_1 = S_1 = 7$ e $d = 2 \cdot 2 = 4$, quindi $a_{10} = 7 + 9 \cdot 4 = 43$.
4. $\frac{497 - 12}{5} + 1 = 97 + 1 = 98$ termini.
:::

::: answer chk:gau-odd
1. $30^2 = 900$ e $30 \cdot 31 = 930$.
2. 51 è il 26° numero dispari e 99 è il 50°, quindi la somma è $50^2 - 25^2 = 2500 - 625 = 1875$.
3. In tutto $4.9 \cdot 25 = 122.5$ m, e nel quinto secondo $4.9 \cdot 9 = 44.1$ m.
4. Ha 6 quadrati in alto, 6 sul lato e 1 nell'angolo: 13 quadrati, il 7° numero dispari.
:::

::: answer chk:gau-backwards
1. $T_{31} = 496$ e $T_{32} = 528$, quindi 32 termini.
2. $S_n = \frac{n(10 + 2(n - 1))}{2} = n(n + 4) = 192$ dà $(n - 12)(n + 16) = 0$, quindi $n = 12$.
3. $n(n - 1) = 90$, quindi 10 persone.
4. $n(n - 3) = 60$ dà $n^2 - 3n - 60 = 0$, con discriminante $249$. Non è un quadrato, quindi nessun poligono ha 30 diagonali.
:::

## Esercizi

::: solution exr:gau-whole
(a) $\frac{80 \cdot 81}{2} = 3240$. (b) $\frac{250 \cdot 251}{2} = 31\,375$. (c) 40 termini, e ogni colonna dà $41 + 80 = 121$: $\frac{40 \cdot 121}{2} = 2420$.
:::

::: solution exr:gau-series
(a) $\frac{99 - 4}{5} + 1 = 20$ termini, somma $\frac{20 \cdot 103}{2} = 1030$. (b) $\frac{100 - 1}{3} + 1 = 34$ termini, somma $\frac{34 \cdot 101}{2} = 1717$. (c) $\frac{40 + 12}{4} + 1 = 14$ termini, somma $\frac{14 \cdot 28}{2} = 196$.
:::

::: solution exr:gau-step
$S_{25} = \frac{25(12 + 24 \cdot 5)}{2} = \frac{25 \cdot 132}{2} = 1650$. $S_{15} = \frac{15(-6 + 14 \cdot (-2))}{2} = \frac{15 \cdot (-34)}{2} = -255$.
:::

::: solution exr:gau-which-triangle
$8m + 1$ è 841, 1225, 1601 e 2601. I quadrati sono $29^2$, $35^2$ e $51^2$, quindi $105 = T_{14}$, $153 = T_{17}$ e $325 = T_{25}$. 1601 è compreso tra $40^2$ e $41^2$, quindi 200 non è un numero triangolare.
:::

::: solution exr:gau-odd-three
(a) 100 numeri dispari: $100^2 = 10\,000$. (b) $100 \cdot 101 = 10\,100$. (c) $3(1 + 2 + \dots + 33) = 3 \cdot 561 = 1683$.
:::

::: solution exr:gau-stadium
L'ultima fila ha $30 + 24 \cdot 2 = 78$ sedili. In tutto, $\frac{25(30 + 78)}{2} = 1350$ sedili.
:::

::: solution exr:gau-clock
In 12 ore suona $T_{12} = 78$ rintocchi, quindi in un giorno $2 \cdot 78 = 156$.
:::

::: solution exr:gau-two-terms
Da $a_5$ a $a_{12}$ ci sono 7 passi, quindi $7d = 28$ e $d = 4$. Poi $a_1 = 17 - 4 \cdot 4 = 1$, $a_{20} = 77$ e $S_{20} = \frac{20 \cdot 78}{2} = 780$.
:::

::: solution exr:gau-from-sums
Per la @prop:gau-quadratic con $p = 5$ e $q = -2$: $a_1 = 3$, $d = 10$ e $a_n = 10n - 7$.
:::

::: solution exr:gau-constant
$a_1 = S_1 = 3$, $a_2 = S_2 - S_1 = 4$ e $a_3 = S_3 - S_2 = 6$. Le differenze 1 e 2 sono diverse, quindi la successione non è aritmetica. La @prop:gau-quadratic richiede somme senza termine costante. Qui $a_n = 2n$ per $n \ge 2$, ma $a_1 = 3$ e non 2: la costante 1 va nel primo termine.
:::

::: solution exr:gau-pass
$S_n = \frac{n(4 + 3(n - 1))}{2} = \frac{n(3n + 1)}{2}$. Da $3n^2 + n - 2000 = 0$ la soluzione positiva è $\frac{-1 + \sqrt{24\,001}}{6} \approx 25.6$. Quindi $n = 26$: $S_{25} = 950$ e $S_{26} = 1027$.
:::

::: solution exr:gau-saving
$S_n = \frac{n(20 + 5(n - 1))}{2} = \frac{5n(n + 3)}{2}$. Da $n^2 + 3n - 400 = 0$ la soluzione positiva è $\frac{-3 + \sqrt{1609}}{2} \approx 18.6$. Quindi dopo 19 settimane: $S_{18} = 945$ e $S_{19} = 1045$.
:::

::: solution exr:gau-league
Ognuna delle $\frac{n(n - 1)}{2}$ coppie di squadre gioca due volte, quindi ci sono $n(n - 1)$ partite: 380 per 20 squadre. Da $n^2 - n - 240 = 0$ si ottiene $(n - 16)(n + 15) = 0$, quindi 16 squadre.
:::

::: solution exr:gau-largest-sum
I termini sono $a_n = 53 - 3n$. Sono positivi fino a $a_{17} = 2$, e $a_{18} = -1$. Quindi $S_{17} = \frac{17(50 + 2)}{2} = 442$ è la massima. $S_n = \frac{n(103 - 3n)}{2}$ è negativa quando $3n > 103$, quindi la prima volta per $n = 35$.
:::

::: solution exr:gau-middle
Con $n = 2m + 1$ termini, $a_1$ e $a_n$ distano $m$ passi rispettivamente sotto e sopra $a_{m + 1}$, quindi $a_1 + a_n = 2a_{m + 1}$. Per il @thm:gau-sum, $S_n = \frac{n \cdot 2a_{m + 1}}{2} = n a_{m + 1}$. Per 7 termini con termine centrale 13 la somma è $7 \cdot 13 = 91$, come nella @fig:gau-balance.
:::

::: hint exr:gau-consecutive
Con $k$ termini a partire da $a$, la somma è $\frac{k(2a + k - 1)}{2}$. Quindi $k(2a + k - 1) = 200$, e dei due fattori uno è pari e l'altro dispari. Per 64 il prodotto è 128, che non ha fattori dispari maggiori di 1.
:::

::: hint exr:gau-digits
Scrivi i numeri da 0 a 99 con due cifre, da 00 a 99. Accoppia ogni numero con quello che manca per arrivare a 99, come 27 e 72. Le cifre di ogni coppia hanno somma 18.
:::

::: hint exr:gau-nine
Dimostra che $9T_n + 1 = T_{3n + 1}$. Per la seconda domanda confronta $25T_n + 3$ con $T_{5n + 2}$.
:::
