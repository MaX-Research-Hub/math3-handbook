---
title: La decina più vicina
source: content/S2-adding-and-subtracting/07-check-and-estimate/02-nearest-ten.md
source_hash: "6858ca6d"
translator: agent
reviewed_by: ""
---

Lan ha 47 biglie. Un'amica le chiede quante ne ha, e Lan risponde «circa 50». Perché 50 e non 40? Guarda la linea dei numeri nella @fig:est-round-ten. 47 sta tra 40 e 50. Da 47 a 50 ci sono 3 passi. Da 47 a 40 ce ne sono 7. Quindi 50 è la decina più vicina.

::: figure fig:est-round-ten {fig=s2-est-round-ten width=0.8}
I numeri da 40 a 50. 43 è più vicino a 40, e 47 è più vicino a 50. La linea tratteggiata indica 45, a metà.
:::

Quando sostituisci un numero con la decina più vicina, **arrotondi** il numero alla decina più vicina. Quindi 47 si arrotonda a 50. E 43 si arrotonda a 40, perché 43 dista 3 passi da 40 e 7 passi da 50.

E 45? Sta a metà: 5 passi da 40 e 5 passi da 50. Le due decine sono vicine uguali. Allora ci si è messi d'accordo su una regola: un numero a metà si arrotonda per eccesso. 45 si arrotonda a 50.

::: proposition prop:est-round-ten (Arrotondare alla decina più vicina)
Per arrotondare un numero alla decina più vicina, guarda la sua cifra delle unità. Se è 0, 1, 2, 3 o 4, arrotonda per difetto: tieni le decine e metti 0 al posto delle unità. Se è 5, 6, 7, 8 o 9, arrotonda per eccesso: aggiungi una decina e metti 0 al posto delle unità.
:::

::: proof (Perché funziona)
Supponi che la cifra delle unità sia $d$. Allora la decina prima dista $d$ passi, e la decina dopo dista $10 - d$ passi. Quando $d$ è 0, 1, 2, 3 o 4, $d$ è minore di $10 - d$, quindi è più vicina la decina prima. Quando $d$ è 6, 7, 8 o 9, è più vicina la decina dopo. Quando $d$ è 5, tutte e due distano 5 passi, e la regola dice di arrotondare per eccesso.
:::

::: example ex:est-round-tens (Arrotondare alcuni numeri)
Arrotonda alla decina più vicina. 62 ha 2 unità, quindi si arrotonda per difetto a 60. 85 ha 5 unità, quindi si arrotonda per eccesso a 90. 96 ha 6 unità, quindi si arrotonda per eccesso a 100: nove decine più una decina fanno dieci decine. 368 si arrotonda per eccesso a 370, e 203 si arrotonda per difetto a 200. Un numero che finisce per 0, come 70, è già una decina, quindi resta 70.
:::

::: pitfall pit:est-tens-digit-only (Guarda le unità, non solo le decine)
Ben arrotonda 38 a 30, perché «38 ha 3 decine». Ma 38 dista 2 passi da 40 e 8 passi da 30. La decina più vicina è 40. Arrotondare non vuol dire tagliare via le unità. Guarda la cifra delle unità per scegliere tra la decina prima e la decina dopo.
:::

::: check chk:est-round-ten
1. Arrotonda alla decina più vicina: 23, 58, 71, 95.
2. Quali numeri da 30 a 40 si arrotondano a 40?
3. Arrotonda 245 e 504 alla decina più vicina.
:::
