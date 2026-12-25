---
title: Il centinaio più vicino
source: content/S2-adding-and-subtracting/07-check-and-estimate/03-nearest-hundred.md
source_hash: "226cf1c8"
translator: agent
reviewed_by: ""
---

Una scuola ha 368 alunni. La dirigente dice che la scuola ha «circa 400 alunni». Ha arrotondato al centinaio più vicino. Guarda la @fig:est-round-hundred. 368 sta tra 300 e 400. Da 368 a 400 ci sono 32 passi. Da 368 indietro fino a 300 ce ne sono 68. Quindi 400 è il centinaio più vicino.

::: figure fig:est-round-hundred {fig=s2-est-round-hundred width=0.8}
I numeri da 300 a 400. 324 è più vicino a 300, e 368 è più vicino a 400. La linea tratteggiata indica 350, a metà.
:::

324 dista 24 passi da 300 e 76 passi da 400, quindi si arrotonda a 300. A metà c'è 350, che si arrotonda per eccesso a 400, con la stessa regola delle decine.

::: proposition prop:est-round-hundred (Arrotondare al centinaio più vicino)
Per arrotondare un numero al centinaio più vicino, guarda la sua cifra delle decine. Se è 0, 1, 2, 3 o 4, arrotonda per difetto: tieni le centinaia e metti 0 al posto delle decine e delle unità. Se è 5, 6, 7, 8 o 9, arrotonda per eccesso: aggiungi un centinaio e metti 0 al posto delle decine e delle unità.
:::

::: proof (Perché funziona)
La cifra delle decine ti dice se il numero viene prima della metà o no. Se la cifra delle decine è 4 o meno, il numero è minore del centinaio prima più 50, quindi è più vicino al centinaio prima. Se la cifra delle decine è 5 o più, il numero è almeno il centinaio prima più 50. Allora è più vicino al centinaio dopo, oppure sta proprio a metà, e la regola dice di arrotondare per eccesso.
:::

::: example ex:est-round-hundreds (Arrotondare ancora alcuni numeri)
Arrotonda al centinaio più vicino. 512 ha 1 decina, quindi si arrotonda per difetto a 500. 279 ha 7 decine, quindi si arrotonda per eccesso a 300. 951 ha 5 decine, quindi si arrotonda per eccesso a 1000. 48 ha 4 decine e nessun centinaio, quindi si arrotonda per difetto a 0.
:::

::: pitfall pit:est-round-twice (Arrotonda una volta sola, dal numero stesso)
Kim arrotonda 349 al centinaio più vicino. Prima lo arrotonda alla decina più vicina: 350. Poi arrotonda 350 al centinaio più vicino: 400. Ma 349 dista 49 passi da 300 e 51 passi da 400. È più vicino a 300. Arrotondare due volte l'ha spostato troppo lontano. Per arrotondare al centinaio più vicino, guarda la cifra delle decine del numero stesso: 349 ha 4 decine, quindi si arrotonda a 300.
:::

::: check chk:est-round-hundred
1. Arrotonda al centinaio più vicino: 230, 470, 650, 819.
2. Arrotonda 449 al centinaio più vicino. Poi arrotondalo alla decina più vicina.
3. Un numero, arrotondato al centinaio più vicino, diventa 600. Qual è il numero più piccolo che può essere? Qual è il più grande?
:::
