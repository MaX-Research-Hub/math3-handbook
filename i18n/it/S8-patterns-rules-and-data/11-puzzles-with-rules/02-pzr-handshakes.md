---
title: Quante strette di mano?
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/02-pzr-handshakes.md
source_hash: "c04086bc"
translator: agent
reviewed_by: ""
---

Cinque amici si incontrano. Ognuno stringe una volta la mano a ciascuno degli altri. Quante strette di mano ci sono?

Prova prima con numeri piccoli. Disegna ogni persona come un punto, e ogni stretta di mano come una linea tra due punti, come nella @fig:pzr-hands. Poi metti i risultati in una tabella.

::: figure fig:pzr-hands {fig=s8-pzr-hands width=0.9}
Una linea per ogni stretta di mano. 2 persone si danno 1 stretta di mano, 3 persone 3, 4 persone 6 e 5 persone 10.
:::

| Persone | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- |
| Strette di mano | 1 | 3 | 6 | 10 | 15 |

Le strette di mano sono i numeri triangolari della @sec:grw-square-triangle. Chi arriva stringe la mano a tutte le persone che ci sono già. Quindi la sesta persona aggiunge 5 strette di mano, e $10 + 5 = 15$. Per un gruppo grande, una regola con una lettera è più veloce.

::: proposition prop:pzr-hands (La regola delle strette di mano)
Quando $n$ persone si stringono tutte la mano, una volta sola a coppia, ci sono $n \times (n - 1) \div 2$ strette di mano.
:::

::: proof
Ognuna delle $n$ persone stringe $n - 1$ mani. In tutto fa $n \times (n - 1)$ strette di mano. Ma ogni stretta di mano è fatta da due persone, quindi l'abbiamo contata due volte. Perciò dividiamo per 2.
:::

::: example ex:pzr-class (Una classe di 30)
In una classe di 30 bambini, ci sono $30 \times 29 \div 2 = 435$ strette di mano. Verifica la regola con 5 persone: $5 \times 4 \div 2 = 10$, come nella @fig:pzr-hands.
:::

::: pitfall pit:pzr-twice (Ogni stretta di mano contata due volte)
Ben dice: «5 persone stringono 4 mani ciascuna, quindi ci sono 20 strette di mano». Ma quando Kim stringe la mano a Lan, è una sola stretta di mano, e Ben l'ha contata una volta per Kim e ancora una volta per Lan. La metà di 20 è 10.
:::

::: check chk:pzr-handshakes
1. Quante strette di mano si danno 10 persone?
2. In un campionato di calcio con 8 squadre, ogni squadra gioca una volta contro ogni altra. Quante partite ci sono?
3. In un gruppo ci sono state 21 strette di mano. Quante persone c'erano?
:::
