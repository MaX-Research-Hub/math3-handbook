---
title: L'ordine conta
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/02-pog-order.md
source_hash: "13071f90"
translator: agent
reviewed_by: ""
---

Kim segna i punti $(1, 4)$ e $(4, 1)$. Entrambi usano i numeri 1 e 4, ma la @fig:pog-swap mostra che sono lontani tra loro. Il primo punto sta a 1 in orizzontale e a 4 in verticale. Il secondo punto sta a 4 in orizzontale e a 1 in verticale.

::: figure fig:pog-swap {fig=s8-pog-swap width=0.8}
I punti $(1, 4)$ e $(4, 1)$ usano gli stessi numeri in ordine diverso. Sono punti diversi.
:::

::: proposition prop:pog-one-pair (Un punto, una coppia)
Ogni punto in cui si incrociano le linee della griglia ha esattamente una coppia di coordinate. Due coppie indicano lo stesso punto esattamente quando le loro prime coordinate sono uguali e le loro seconde coordinate sono uguali.
:::

::: proof (Perché funziona)
La prima coordinata ti dice su quale linea verticale si trova il punto. La seconda coordinata ti dice su quale linea orizzontale si trova il punto. Una linea verticale e una linea orizzontale si incrociano esattamente in un punto. Quindi una coppia dà un punto. Se le prime coordinate sono diverse, i punti stanno su linee verticali diverse, quindi sono punti diversi. Lo stesso vale per le seconde coordinate.
:::

::: example ex:pog-same (Quando l'ordine non conta)
Se cambi l'ordine dei numeri di $(3, 3)$, ottieni di nuovo $(3, 3)$: lo stesso punto. Per la @prop:pog-one-pair, un cambio di ordine dà lo stesso punto solo quando i due numeri sono uguali.
:::

::: pitfall pit:pog-up-first (Partire dal verticale)
Ben segna $(2, 5)$. Va di 2 in verticale e poi di 5 in orizzontale, e finisce sul punto $(5, 2)$. Vai sempre prima in orizzontale. Il primo numero è quello dell'orizzontale.
:::

Alcuni punti stanno sulle due linee dei numeri. La @fig:pog-edges ne mostra tre. Un punto sulla linea in basso è andato di 0 in verticale, quindi la sua seconda coordinata è 0, come in $(4, 0)$. Un punto sulla linea a sinistra è andato di 0 in orizzontale, quindi la sua prima coordinata è 0, come in $(0, 3)$. L'origine è $(0, 0)$.

::: figure fig:pog-edges {fig=s8-pog-edges width=0.8}
Punti sulle due linee dei numeri: $(4, 0)$ sulla linea in basso, $(0, 3)$ sulla linea a sinistra e l'origine $(0, 0)$.
:::

::: check chk:pog-order
1. Segna $(2, 6)$ e $(6, 2)$. Di quanti quadretti sono distanti in orizzontale?
2. Il punto $(5, 0)$ sta sulla linea in basso o sulla linea a sinistra?
3. Lan dice: «$(3, 7)$ e $(7, 3)$ sono lo stesso punto, perché hanno gli stessi numeri.» Ha ragione? Spiega.
:::
