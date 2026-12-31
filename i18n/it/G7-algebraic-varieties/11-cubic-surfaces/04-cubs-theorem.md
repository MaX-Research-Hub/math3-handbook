---
title: Il teorema
source: content/G7-algebraic-varieties/11-cubic-surfaces/04-cubs-theorem.md
source_hash: "79774697"
translator: agent
reviewed_by: ""
---

## Tre e tre volte otto

Il numero $27$ è un conto breve. Basta guardare un piano (@fig:cubs-count).

::: theorem thm:cubs-27 (Le 27 rette) {lean="none: Mathlib has no lines on smooth cubic surfaces with their count; the Lean files only check the configuration of the 27 lines"}
Ogni superficie cubica liscia in $\mathbb{P}^3$ su un campo algebricamente chiuso contiene esattamente $27$ rette. Questo vale in ogni caratteristica.
:::

::: proof
Sia $S$ una superficie cubica liscia. Per il @thm:grsm-lines-surfaces contiene una retta. Per il @thm:cubs-five-planes questa retta sta in un piano tritangente $H$. Siano $l_1, l_2, l_3$ le tre rette in $S \cap H$.

Sia $m$ un'altra retta di $S$. Per la parte 2 della @prop:cubs-plane-sections, $m \not\subset H$. Quindi $m$ incontra $H$ in un punto $p$. Questo punto appartiene a $S \cap H$, quindi sta su una delle rette $l_1, l_2, l_3$. Non sta su due di queste. Altrimenti le due e $m$ sarebbero tre rette di $S$ per $p$. Per la @prop:cubs-three-lines stanno in un piano, e questo piano è $H$. Ma $m \not\subset H$.

Quindi ogni retta di $S$ fuori da $H$ incontra esattamente una tra $l_1$, $l_2$, $l_3$. Per il @thm:cubs-five-planes la retta $l_i$ ne incontra esattamente dieci altre. Due di queste stanno in $H$, e le altre $8$ no. Il numero totale delle rette è quindi
$$ 3 + 8 + 8 + 8 = 27 . $$ {#eq:cubs-count}
:::

::: figure fig:cubs-count {fig=g7-cubs-count width=0.72}
Il conto del @thm:cubs-27. Il triangolo è un piano tritangente con le sue tre rette. Ogni altra retta della superficie incontra esattamente un lato, e ogni lato ne incontra otto.
:::

La dimostrazione non ha trovato le equazioni delle rette, ma dà un modo per calcolarle. A partire da una retta, gli zeri di una forma di grado $5$ ne danno altre dieci, e tre passi di questo tipo le danno tutte. Queste rette sono le **ventisette rette di una superficie cubica**.

La superficie deve essere liscia. La superficie $xyz = w^3$ ha tre rette (@ex:grsm-three-lines), e la superficie di Cayley nella @sec:cubs-real ne ha nove. Un cono su una curva cubica ne contiene infinite. Il campo deve essere algebricamente chiuso: su $\mathbb{R}$ la superficie di Fermat ha tre rette.

::: corollary cor:cubs-skew (Rette sghembe) {lean="none: the Lean files state the configuration of the 27 lines, but its identification with the lines of a smooth cubic surface needs the 27 lines theorem, which is not there"}
Sia $l$ una retta su una superficie cubica liscia $S$. Esattamente $16$ rette di $S$ non incontrano $l$. In particolare $S$ contiene due rette sghembe.
:::

::: proof
Ci sono $27$ rette. Una è $l$, e dieci altre incontrano $l$. Quindi $27 - 1 - 10 = 16$ non la incontrano.
:::

::: example ex:cubs-fermat-ten (Conteggio sulla superficie di Fermat)
La retta $x + y = z + w = 0$ incontra la retta $x + \omega y = z + \omega'w = 0$ esattamente quando $\omega = 1$ oppure $\omega' = 1$. Questo dà $4$ rette con lo stesso accoppiamento. Considera ora la retta $x + \omega z = y + \omega'w = 0$. Un punto comune $[s : -s : t : -t]$ soddisfa $s = -\omega t$ e $s = -\omega't$. Quindi le rette si incontrano esattamente quando $\omega = \omega'$, e questo dà $3$ rette. Il terzo accoppiamento dà $3$ rette nello stesso modo. La somma è $4 + 3 + 3 = 10$, come dice il teorema.
:::

::: check chk:cubs-theorem
1. Dove la dimostrazione usa che $S$ è liscia?
2. Sia $k = \mathbb{C}$ e sia $F$ a coefficienti reali. Dimostra che il numero delle rette reali di $S$ è dispari.
3. Quante delle $27$ rette non incontrano nessuna di due rette date $l_1$ e $l_2$ che si incontrano tra loro?
:::
