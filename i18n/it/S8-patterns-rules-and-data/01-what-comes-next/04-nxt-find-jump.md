---
title: Trova il salto e i numeri che mancano
source: content/S8-patterns-rules-and-data/01-what-comes-next/04-nxt-find-jump.md
source_hash: "db245fa3"
translator: agent
reviewed_by: ""
---

Ben trova un elenco su una pagina strappata: 12, 19, 26, 33. Qual è la regola? Guarda le differenze tra i numeri vicini, come nella @fig:nxt-gaps. Da 12 a 19 c'è 7. Da 19 a 26 c'è 7 e da 26 a 33 c'è ancora 7. Tutte le differenze sono uguali, quindi l'elenco sale a salti di 7. La regola del passo è «parti da 12 e aggiungi 7 ogni volta».

::: figure fig:nxt-gaps {fig=s8-nxt-gaps width=1}
Due elenchi con le differenze tra i numeri vicini scritte sotto. (a) Le differenze di 12, 19, 26, 33 sono tutte 7. (b) Le differenze di 1, 3, 6, 10, 15 sono 2, 3, 4 e 5, quindi crescono.
:::

::: proposition prop:nxt-gaps (Differenze uguali)
Un elenco segue una regola del passo quando tutte le differenze tra i numeri vicini sono uguali. Il salto è uguale a quella differenza.
:::

::: proof (Perché funziona)
Una regola del passo aggiunge lo stesso numero per ottenere ogni nuovo numero. Quindi ogni differenza è quel numero. E quando tutte le differenze sono lo stesso numero, ogni nuovo numero è quello precedente più quella differenza.
:::

Per controllare un elenco, guarda ogni differenza, non solo la prima. L'elenco nella @fig:nxt-gaps (b) comincia con una differenza di 2, ma la differenza successiva è 3. Le sue differenze crescono, quindi non ha una regola del passo. Ha comunque una regola: aggiungi 2, poi 3, poi 4, poi 5. Ritroverai questi numeri nel Capitolo 2.

A volte in un elenco manca un numero. Allora usa il salto per completare lo spazio vuoto.

::: example ex:nxt-missing-one (Un numero che manca)
Completa lo spazio vuoto: 6, 10, $\square$, 18, 22. Le differenze che vedi sono 4, quindi il salto è 4. Il numero che manca è $10 + 4 = 14$. Controlla: $14 + 4 = 18$.
:::

::: example ex:nxt-missing-two (Due salti per uno spazio vuoto)
Completa gli spazi vuoti: 15, $\square$, 29, $\square$, 43. Da 15 a 29 ci sono due salti. $29 - 15 = 14$, e $14 \div 2 = 7$. Quindi il salto è 7. I numeri che mancano sono $15 + 7 = 22$ e $29 + 7 = 36$. Controlla: $36 + 7 = 43$.
:::

::: pitfall pit:nxt-one-gap (Due salti non sono uno)
Kim completa 15, $\square$, 29 con $15 + 14 = 29$. Dice che il salto è 14. Ma da 15 a 29 ci sono due salti: uno fino alla casella e uno dalla casella. Conta i salti prima di dividere la differenza.
:::

::: check chk:nxt-find-jump
1. Trova il salto e i due numeri successivi: 9, 17, 25, 33.
2. Completa gli spazi vuoti: 40, 34, $\square$, 22, $\square$.
3. Completa gli spazi vuoti: 8, $\square$, $\square$, 32. (Suggerimento: quanti salti ci sono da 8 a 32?)
:::
