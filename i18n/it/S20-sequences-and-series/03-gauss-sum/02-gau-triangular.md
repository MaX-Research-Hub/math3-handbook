---
title: "Scale e numeri triangolari"
source: content/S20-sequences-and-series/03-gauss-sum/02-gau-triangular.md
source_hash: "28bc0494"
translator: agent
reviewed_by: ""
---

In S8 hai costruito scale di punti con 1, 2, 3, ... punti nelle file. I numeri dei punti sono i [[triangle-number|numeri triangolari]] 1, 3, 6, 10, 15, e così via. Indichiamo con $T_n$ il numero triangolare con $n$ file, quindi $T_n = 1 + 2 + \dots + n$. Per la @prop:gau-first-n,
$$ T_n = \frac{n(n + 1)}{2}. $$
In questa sezione vediamo la stessa formula con dei disegni e scopriamo altre proprietà dei numeri triangolari.

## Due scale formano un rettangolo

La @fig:gau-staircase (a) costruisce una scala di $T_6$ quadrati, con 1 quadrato nella prima colonna e 6 nell'ultima. Una copia della scala, ruotata di metà giro, si incastra sopra. Insieme riempiono un rettangolo di 6 colonne e 7 righe, quindi $2T_6 = 6 \cdot 7 = 42$ e $T_6 = 21$. Questo è il disegno delle due righe della @fig:gau-rows: ogni colonna del rettangolo contiene un numero $k$ e il suo compagno $7 - k$.

::: figure fig:gau-staircase {fig=s20-gau-staircase width=1}
(a) La scala di $T_6 = 21$ quadrati, scura, e una copia ruotata, chiara, riempiono un rettangolo di $6 \cdot 7 = 42$ quadrati. (b) Le scale di $T_6$, scura, e $T_5$, chiara, riempiono un quadrato di $6 \cdot 6 = 36$ quadrati.
:::

## Due vicini formano un quadrato

Nella @fig:gau-staircase (b) la copia è di un gradino più in basso. La scala di $T_5$ si incastra sopra la scala di $T_6$, e insieme riempiono un quadrato di 6 per 6. Quindi due numeri triangolari vicini hanno per somma un [[square-number|numero quadrato]].

::: proposition prop:gau-neighbours (Due numeri triangolari vicini)
Per ogni numero intero $n \ge 1$, $T_{n - 1} + T_n = n^2$. Qui $T_0 = 0$.
:::

::: proof
Dalla formula per $T_n$,
$$ T_{n - 1} + T_n = \frac{(n - 1)n}{2} + \frac{n(n + 1)}{2} = \frac{n\left((n - 1) + (n + 1)\right)}{2} = \frac{n \cdot 2n}{2} = n^2. $$
Per $n = 1$ la formula dà $T_0 = \frac{0 \cdot 1}{2} = 0$, quindi l'enunciato è $0 + 1 = 1$, che è vero.
:::

Per esempio, $T_9 + T_{10} = 45 + 55 = 100 = 10^2$. La differenza tra due vicini è ancora più semplice: $T_n - T_{n - 1} = n$, poiché $T_n$ ha una fila in più rispetto a $T_{n - 1}$, e quella fila ha $n$ quadrati.

## Otto scale e un quadrato

Ecco un fatto più sorprendente. Prendiamo un numero triangolare, moltiplichiamolo per 8 e aggiungiamo 1. Da $T_1, T_2, T_3, T_4 = 1, 3, 6, 10$ si ottengono 9, 25, 49, 81. Questi sono i quadrati di 3, 5, 7 e 9.

::: proposition prop:gau-eight (Otto volte un numero triangolare)
Per ogni numero intero $n \ge 1$, $8T_n + 1 = (2n + 1)^2$.
:::

::: proof
$8T_n + 1 = 8 \cdot \frac{n(n + 1)}{2} + 1 = 4n^2 + 4n + 1 = (2n + 1)^2$, per il [[square-of-sum|quadrato di un binomio]] di S15.
:::

La @fig:gau-pinwheel mostra lo stesso fatto. Quattro rettangoli di $n$ per $n + 1$ quadrati sono disposti attorno a un quadratino piccolo al centro, e insieme riempiono un quadrato di lato $2n + 1$. Ogni rettangolo è formato da due scale, come nella @fig:gau-staircase (a). Quindi il quadrato grande contiene 8 scale e 1 quadrato in più.

::: figure fig:gau-pinwheel {fig=s20-gau-pinwheel width=0.6}
Otto scale di $T_3 = 6$ quadrati, in quattro coppie, sono disposte attorno a un quadrato al centro. Insieme riempiono un quadrato di $7 \cdot 7 = 49 = 8 \cdot 6 + 1$ quadrati.
:::

Questo fatto dà un criterio. Un numero intero $m \ge 1$ è un numero triangolare esattamente quando $8m + 1$ è il quadrato di un numero intero. Se $8m + 1 = k^2$, allora $k$ è dispari e $m = T_n$ con $n = \frac{k - 1}{2}$.

::: example ex:gau-test (È un numero triangolare?)
210 è un numero triangolare? $8 \cdot 210 + 1 = 1681 = 41^2$. Quindi sì: $210 = T_{20}$, poiché $\frac{41 - 1}{2} = 20$. Verifica: $\frac{20 \cdot 21}{2} = 210$.

500 è un numero triangolare? $8 \cdot 500 + 1 = 4001$. Ma $63^2 = 3969$ e $64^2 = 4096$, quindi 4001 è compreso tra due quadrati vicini e non è un quadrato. Quindi 500 non è un numero triangolare. Si trova tra $T_{31} = 496$ e $T_{32} = 528$.
:::

::: check chk:gau-triangular
1. Calcola $T_{12}$ e $T_{13}$, e verifica che $T_{12} + T_{13} = 13^2$.
2. Spiega con la @fig:gau-staircase (a) perché $T_n$ è la metà di $n(n + 1)$.
3. 300 è un numero triangolare? E 400?
4. A quale numero triangolare corrisponde $8 \cdot 36 + 1 = 289$?
:::
