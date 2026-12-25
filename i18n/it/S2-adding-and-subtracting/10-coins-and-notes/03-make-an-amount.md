---
title: Mettere insieme una somma
source: content/S2-adding-and-subtracting/10-coins-and-notes/03-make-an-amount.md
source_hash: "f73b3220"
translator: agent
reviewed_by: ""
---

Ci sono molti modi per pagare lo stesso prezzo. La @fig:money-ways mostra tre modi per formare 25.

::: figure fig:money-ways {fig=s2-money-ways width=1}
Tre modi per formare 25: (a) 10, 10 e 5; (b) 20 e 5; (c) cinque monete da 5. Il modo (b) usa il minor numero di pezzi.
:::

Tutti e tre i modi fanno 25. Il modo (b) usa solo 2 pezzi. Un negoziante preferisce pochi pezzi, perché si contano più in fretta. Come trovi il modo con il minor numero di pezzi?

::: proposition prop:money-fewest (Il minor numero di pezzi)
Per formare una somma con il minor numero di pezzi, prendi il pezzo più grande che non la supera. Toglilo dalla somma e ripeti con quello che resta. Fermati quando non resta niente.
:::

::: proof (Perché funziona)
Un pezzo grande vale come due o più pezzi piccoli. Una moneta da 10 vale come due monete da 5, e una banconota da 20 vale come due monete da 10. Quindi ogni volta che prendi un pezzo grande al posto di pezzi piccoli, risparmi pezzi. Il pezzo più grande che ci sta ne fa risparmiare il massimo. Per le monete e le banconote di questo libro, questo modo dà sempre il minor numero di pezzi. Un adulto può verificarlo per ogni somma fino a 100.
:::

::: example ex:money-make-87 (Formare 87)
Forma 87 con il minor numero di pezzi. Il pezzo più grande che ci sta è 50, e resta $87 - 50 = 37$. Poi 20, e resta 17. Poi 10, e resta 7. Poi 5, e resta 2. Poi 2, e non resta niente. Quindi $87 = 50 + 20 + 10 + 5 + 2$: cinque pezzi.
:::

::: pitfall pit:money-too-big (Un pezzo troppo grande)
Ben vuole formare 40 con il minor numero di pezzi. Inizia con una banconota da 50. Ma 50 è più di 40: paga troppo. Prendi il pezzo più grande che non supera la somma. Per 40, è 20, e poi ancora 20: $40 = 20 + 20$.
:::

::: check chk:money-make
1. Forma 30 in due modi diversi.
2. Forma 64 con il minor numero di pezzi.
3. Lan dice: «So fare 9 con tre monete». Quali tre monete?
:::
