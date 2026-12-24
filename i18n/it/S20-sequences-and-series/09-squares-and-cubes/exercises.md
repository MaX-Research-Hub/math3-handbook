---
title: Esercizi
source: content/S20-sequences-and-series/09-squares-and-cubes/exercises.md
source_hash: "28e7afd0"
translator: agent
reviewed_by: ""
---

::: exercise exr:sqc-compute {level=1}
Calcola (a) $1^2 + 2^2 + \dots + 15^2$, (b) $1^3 + 2^3 + \dots + 15^3$, (c) $21^2 + 22^2 + \dots + 30^2$.
:::

::: exercise exr:sqc-oranges {level=1}
Minh costruisce una piramide quadrata di arance con 12 strati. (a) Quante arance gli servono? (b) Quante arance ci sono nei cinque strati più bassi?
:::

::: exercise exr:sqc-rules {level=1}
Usa le regole per le somme e le formule di questo capitolo. Calcola (a) $\sum_{k=1}^{20} (k^2 - k)$, (b) $\sum_{k=1}^{10} (2k + 1)^2$, (c) $\sum_{k=1}^{6} (k^3 - 6k)$.
:::

::: exercise exr:sqc-find-n {level=1}
(a) Una piramide quadrata di palline contiene 506 palline. Quanti strati ha? (b) Per quale $n$ si ha $1^3 + 2^3 + \dots + n^3 = 2025$?
:::

::: exercise exr:sqc-row-six {level=1}
(a) Scrivi la riga 6 della @fig:sqc-nicomachus e verifica che la sua somma sia $6^3$. (b) In quale riga si trova il numero dispari 99?
:::

::: exercise exr:sqc-tetra-count {level=1}
Kenji impila lattine in una pila triangolare con 8 strati. (a) Quante lattine ci sono nello strato più basso? (b) Quante lattine ci sono nella pila? (c) Quanti strati ha una pila triangolare di 220 lattine?
:::

::: exercise exr:sqc-even-squares {level=2}
Trova una formula per $2^2 + 4^2 + 6^2 + \dots + (2n)^2$ e verificala per $n = 3$.
:::

::: exercise exr:sqc-odd-induction {level=2}
Dimostra per induzione che $1^2 + 3^2 + \dots + (2n - 1)^2 = \frac{n(2n - 1)(2n + 1)}{3}$ per ogni $n \ge 1$.
:::

::: exercise exr:sqc-rect-pile {level=2}
In una pila di scatole ogni strato è un rettangolo. Lo strato più alto è di 1 per 2 scatole, quello successivo di 2 per 3, e così via. Lo strato numero $k$ è di $k$ per $k + 1$ scatole. (a) Quante scatole ci sono in una pila di $n$ strati? (b) Quante ce ne sono in una pila che ha come strato più basso un rettangolo di 5 per 6 scatole?
:::

::: exercise exr:sqc-chessboard {level=2}
Quanti quadrati di tutte le dimensioni si trovano su una scacchiera di $n$ per $n$ caselle? Conta prima i quadrati di lato $k$. Quanti sono su una scacchiera di 8 per 8?
:::

::: exercise exr:sqc-odd-cubes {level=2}
Dimostra che $1^3 + 3^3 + 5^3 + \dots + (2n - 1)^3 = n^2(2n^2 - 1)$. Usa la somma di tutti i cubi fino a $(2n)^3$ e togli i cubi pari.
:::

::: exercise exr:sqc-reverse-product {level=2}
Dimostra che $1 \cdot n + 2 \cdot (n - 1) + 3 \cdot (n - 2) + \dots + n \cdot 1 = \mathrm{Te}_n$. Verifica per $n = 4$.
:::

::: exercise exr:sqc-cubes-fold {level=2}
Usa $(k + 1)^4 - k^4 = 4k^3 + 6k^2 + 4k + 1$ e una somma telescopica, come nella @sec:sqc-telescoping, per trovare una formula per $1^3 + 2^3 + \dots + n^3$. Confrontala con il @thm:sqc-cubes.
:::

::: exercise exr:sqc-cube-bounds {level=2}
Dimostra che $\frac{n^4}{4} < 1^3 + 2^3 + \dots + n^3 < \frac{(n + 1)^4}{4}$ per ogni $n \ge 1$.
:::

::: exercise exr:sqc-three-neighbours {level=2}
Dimostra che $1 \cdot 2 \cdot 3 + 2 \cdot 3 \cdot 4 + \dots + n(n + 1)(n + 2) = \frac{n(n + 1)(n + 2)(n + 3)}{4}$. Sviluppa prima il termine generale.
:::

::: exercise exr:sqc-fourth {level=3}
Usa $(k + 1)^5 - k^5$ e il metodo della @sec:sqc-telescoping per dimostrare che $\sum_{k=1}^{n} k^4 = \frac{n(n + 1)(2n + 1)(3n^2 + 3n - 1)}{30}$.
:::

::: exercise exr:sqc-rectangles {level=3}
Una griglia di $n$ per $n$ quadrati unitari è disegnata con $n + 1$ linee orizzontali e $n + 1$ linee verticali. Quanti rettangoli di tutte le dimensioni ci sono nella griglia? Dimostra che la risposta è $1^3 + 2^3 + \dots + n^3$.
:::

::: exercise exr:sqc-spread {level=3}
Sia $m = \frac{n + 1}{2}$ la media di $1, 2, \dots, n$. Dimostra che $\sum_{k=1}^{n} (k - m)^2 = \frac{(n - 1)n(n + 1)}{12}$.
:::

## Parliamone

1. Questo capitolo ha dato quattro modi per arrivare alla formula per $\sum k^2$: una tabella di rapporti, l'induzione, tre triangoli e una somma telescopica. Quale metodo useresti per spiegare la formula a un amico? Quale useresti per trovare $\sum k^5$?
2. Perché $P_n$ è vicino a $\frac{n^3}{3}$ quando $n$ è grande? Pensa a una piramide di palline e di una piramide solida.
3. La somma dei primi $n$ cubi è un quadrato per ogni $n$, ma la somma dei primi $n$ quadrati è un quadrato solo per $n = 1$ e $n = 24$. Ti sorprende?
