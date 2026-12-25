---
title: In orizzontale, poi in verticale
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/01-pog-across-up.md
source_hash: "626356cc"
translator: agent
reviewed_by: ""
---

La mappa di Kim ha due linee dei numeri. Una va in orizzontale lungo la parte inferiore della griglia, e l'altra va in verticale lungo il lato sinistro. Si incontrano nell'angolo, dove tutte e due segnano 0. Questo angolo è l'**origine** della griglia. Sulla mappa di Kim, il cancello si trova nell'origine.

Per indicare un punto dove due linee della griglia si incrociano, parti dall'origine. Conta di quanto vai in orizzontale e poi di quanto vai in verticale. La @fig:pog-across mostra un punto che sta a 3 in orizzontale e a 2 in verticale. Si scrive $(3, 2)$: i due numeri tra parentesi, con una virgola in mezzo.

::: figure fig:pog-across {fig=s8-pog-across width=0.8}
Il punto $(3, 2)$. Dall'origine, vai di 3 in orizzontale e poi di 2 in verticale.
:::

I due numeri di un punto sono le sue **coordinate**. La prima coordinata ti dice di quanto andare in orizzontale. La seconda coordinata ti dice di quanto andare in verticale. Il tesoro sulla mappa di Kim si trova nel punto $(4, 3)$.

Per ricordare l'ordine, pensa a un edificio: «lungo il corridoio, poi su per le scale».

::: example ex:pog-plot (Segna un punto)
Per segnare il punto $(5, 1)$, metti il dito sull'origine. Spostalo di 5 in orizzontale, lungo la linea in basso. Poi spostalo di 1 in verticale. Disegna un punto lì e scrivi $(5, 1)$ accanto.
:::

::: example ex:pog-read (Leggi un punto)
Per leggere le coordinate di un punto, dal punto scendi dritto fino alla linea in basso e leggi il numero: è la prima coordinata. Poi dal punto va' dritto in orizzontale fino alla linea a sinistra e leggi il numero: è la seconda coordinata.
:::

::: pitfall pit:pog-count-from-one (Conta da 0)
Ben conta le linee dall'origine come «1, 2, 3» e segna $(3, 2)$ un quadretto troppo indietro. L'origine è 0, non 1. Conta i quadretti che percorri, oppure leggi i numeri sulle linee.
:::

::: check chk:pog-across-up
1. Sulla mappa della @fig:pog-opening, dov'è lo stagno? Dov'è la panchina?
2. Segna i punti $(2, 5)$ e $(6, 3)$ sulla carta quadrettata.
3. Un punto sta a 7 in orizzontale e a 0 in verticale. Scrivi le sue coordinate.
:::
