---
title: Soluzioni
source: content/S20-sequences-and-series/09-squares-and-cubes/solutions.md
source_hash: "6291ba73"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sqc-squares-guess
1. $P_{11} = 385 + 121 = 506$ e $\frac{11 \cdot 12 \cdot 23}{6} = 506$.
2. $\frac{P_{12}}{T_{12}} = \frac{650}{78} = \frac{25}{3}$. Sì, e $25 = 2 \cdot 12 + 1$.
3. $\frac{50 \cdot 51 \cdot 101}{6} = 42\,925$.
4. Sì: $P_{15} = \frac{15 \cdot 16 \cdot 31}{6} = 1240$.
:::

::: answer chk:sqc-squares-proof
1. $P_{30} = \frac{30 \cdot 31 \cdot 61}{6} = 9455$.
2. $P_{30} - P_{20} = 9455 - 2870 = 6585$.
3. $B(5, 2) = 5 - (5 - 2) = 2$.
4. $3 \cdot 91 = 273$ e $13 \cdot 21 = 273$.
:::

::: answer chk:sqc-telescoping
1. $6^3 - 5^3 = 91$ e $75 + 15 + 1 = 91$.
2. Con la somma telescopica, $11^3 - 1 = 1330$. Con le regole, $3 \cdot 385 + 3 \cdot 55 + 10 = 1330$.
3. $\frac{1000}{3} < 385 < \frac{1331}{3}$, cioè $333\frac13 < 385 < 443\frac23$.
4. Per la @prop:sqc-bounds, la somma è minore di $\frac{101^3}{3} < 343\,434$. Quindi $350\,000$ è maggiore.
:::

::: answer chk:sqc-cubes
1. $T_{20}^2 = 210^2 = 44\,100$.
2. $43, 45, 47, 49, 51, 53, 55$. La loro somma è $7 \cdot 49 = 343 = 7^3$.
3. $C_{10} - C_5 = 3025 - 225 = 2800$.
4. $C_n = T_n^2$ è un quadrato per ogni $n$. $P_n$ no: $P_2 = 5$.
:::

::: answer chk:sqc-mixed
1. $\frac{10 \cdot 11 \cdot 12}{3} = 440$.
2. $\mathrm{Te}_{10} = 220$ e $\mathrm{Te}_9 = 165$. La differenza è $55 = T_{10}$.
3. $385 - 2 \cdot 55 = 275$.
4. $P_9 = 285 = 165 + 120 = \mathrm{Te}_9 + \mathrm{Te}_8$.
:::

## Esercizi

::: solution exr:sqc-compute
(a) $\frac{15 \cdot 16 \cdot 31}{6} = 1240$. (b) $T_{15}^2 = 120^2 = 14\,400$. (c) $P_{30} - P_{20} = 9455 - 2870 = 6585$.
:::

::: solution exr:sqc-oranges
(a) $P_{12} = 650$. (b) I cinque strati più bassi sono gli strati da 8 a 12, quindi contengono $P_{12} - P_7 = 650 - 140 = 510$ arance.
:::

::: solution exr:sqc-rules
(a) $P_{20} - T_{20} = 2870 - 210 = 2660$. (b) $(2k + 1)^2 = 4k^2 + 4k + 1$, quindi la somma è $4 \cdot 385 + 4 \cdot 55 + 10 = 1770$. (c) $C_6 - 6T_6 = 441 - 126 = 315$.
:::

::: solution exr:sqc-find-n
(a) $P_{11} = \frac{11 \cdot 12 \cdot 23}{6} = 506$, quindi 11 strati. (b) $T_n^2 = 2025 = 45^2$, quindi $T_n = 45$ e $n = 9$.
:::

::: solution exr:sqc-row-six
(a) La riga 6 inizia con $36 - 6 + 1 = 31$: $31 + 33 + 35 + 37 + 39 + 41 = 216 = 6^3$. (b) La riga 9 finisce con $81 + 9 - 1 = 89$, e la riga 10 contiene i numeri da 91 a 109. Quindi 99 sta nella riga 10.
:::

::: solution exr:sqc-tetra-count
(a) $T_8 = 36$. (b) $\mathrm{Te}_8 = \frac{8 \cdot 9 \cdot 10}{6} = 120$. (c) $\mathrm{Te}_{10} = \frac{10 \cdot 11 \cdot 12}{6} = 220$, quindi 10 strati.
:::

::: solution exr:sqc-even-squares
$\sum_{k=1}^{n} (2k)^2 = 4P_n = \frac{2n(n + 1)(2n + 1)}{3}$. Per $n = 3$: $4 + 16 + 36 = 56 = \frac{2 \cdot 3 \cdot 4 \cdot 7}{3}$.
:::

::: solution exr:sqc-odd-induction
Passo base: $1 = \frac{1 \cdot 1 \cdot 3}{3}$. Passo induttivo: per l'ipotesi induttiva la somma fino a $(2n + 1)^2$ è
$$ \frac{n(2n - 1)(2n + 1)}{3} + (2n + 1)^2 = \frac{(2n + 1)(2n^2 + 5n + 3)}{3} = \frac{(n + 1)(2n + 1)(2n + 3)}{3}, $$
che è la formula per $n + 1$.
:::

::: solution exr:sqc-rect-pile
(a) $\sum_{k=1}^{n} k(k + 1) = \frac{n(n + 1)(n + 2)}{3}$ per la @prop:sqc-neighbours. (b) $n = 5$: $\frac{5 \cdot 6 \cdot 7}{3} = 70$.
:::

::: solution exr:sqc-chessboard
Un quadrato di lato $k$ può avere l'angolo in basso a sinistra in $n - k + 1$ posizioni per ogni direzione, quindi ci sono $(n - k + 1)^2$ quadrati di questo tipo. Per $k = 1, \dots, n$ si ottengono $n^2, (n - 1)^2, \dots, 1^2$, quindi il totale è $P_n$. Una scacchiera ha $P_8 = 204$ quadrati.
:::

::: solution exr:sqc-odd-cubes
I cubi pari sono $(2k)^3 = 8k^3$. Quindi la somma è $C_{2n} - 8C_n = n^2(2n + 1)^2 - 2n^2(n + 1)^2 = n^2\left(4n^2 + 4n + 1 - 2n^2 - 4n - 2\right) = n^2(2n^2 - 1)$.
:::

::: solution exr:sqc-reverse-product
Il termine è $k(n + 1 - k) = (n + 1)k - k^2$. La somma è $(n + 1)T_n - P_n = \frac{n(n + 1)}{6}\left(3(n + 1) - (2n + 1)\right) = \frac{n(n + 1)(n + 2)}{6}$. Per $n = 4$: $4 + 6 + 6 + 4 = 20$.
:::

::: solution exr:sqc-cubes-fold
Con la somma telescopica si ottiene $(n + 1)^4 - 1 = 4C_n + 6P_n + 4T_n + n$. Quindi $4C_n = (n + 1)^4 - (n + 1) - n(n + 1)(2n + 1) - 2n(n + 1)$. Raccogliendo $n + 1$: la parentesi è $n^3 + 3n^2 + 3n - 2n^2 - n - 2n = n^3 + n^2$. Quindi $C_n = \frac{n^2(n + 1)^2}{4} = T_n^2$.
:::

::: solution exr:sqc-cube-bounds
La somma è $\frac{n^2(n + 1)^2}{4}$. Poiché $n^2 < (n + 1)^2$, la somma è compresa tra $\frac{n^2 \cdot n^2}{4}$ e $\frac{(n + 1)^2(n + 1)^2}{4}$.
:::

::: solution exr:sqc-three-neighbours
$k(k + 1)(k + 2) = k^3 + 3k^2 + 2k$, quindi la somma è $C_n + 3P_n + 2T_n = \frac{n(n + 1)}{4}\left(n(n + 1) + 2(2n + 1) + 4\right)$. La parentesi è $n^2 + 5n + 6 = (n + 2)(n + 3)$.
:::

::: hint exr:sqc-fourth
Con la somma telescopica si ottiene $(n + 1)^5 - 1 = 5\sum k^4 + 10C_n + 10P_n + 5T_n + n$. Risolvi rispetto a $\sum k^4$ e verifica il risultato per $n = 1, 2, 3$: le somme sono 1, 17, 98.
:::

::: hint exr:sqc-rectangles
Un rettangolo è determinato da due delle $n + 1$ linee verticali e due delle $n + 1$ linee orizzontali. Conta le coppie di linee verticali: con la linea sinistra in posizione $i$, ci sono $n - i$ scelte per la linea destra. Quindi ci sono $T_n$ coppie, e $T_n^2$ rettangoli.
:::

::: hint exr:sqc-spread
Sviluppa: $(k - m)^2 = k^2 - 2mk + m^2$. La somma è $P_n - (n + 1)T_n + n\,m^2$. Raccogli il fattore $\frac{n(n + 1)}{12}$.
:::
