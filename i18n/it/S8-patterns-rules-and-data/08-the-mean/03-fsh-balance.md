---
title: Sopra e sotto la media
source: content/S8-patterns-rules-and-data/08-the-mean/03-fsh-balance.md
source_hash: "c0a16851"
translator: agent
reviewed_by: ""
---

Guarda di nuovo le torri di 7, 3, 6 e 4, con la media 5 nella @fig:fsh-gaps. La torre di Kim sta 2 sopra la media, quella di Mai sta 1 sopra. Insieme fanno 3 cubetti sopra la media. La torre di Ben sta 2 sotto la media, quella di Sam sta 1 sotto. Insieme mancano 3 cubetti sotto la media. Quello che c'è sopra è uguale a quello che manca sotto.

::: figure fig:fsh-gaps {fig=s8-fsh-gaps width=0.66}
Le torri 7, 3, 6 e 4 e la loro media 5. Sopra la linea: $2 + 1 = 3$ cubetti. Sotto la linea, tratteggiati: $2 + 1 = 3$ posti vuoti.
:::

::: proposition prop:fsh-balance (Sopra è uguale a sotto)
Per qualsiasi elenco di numeri, se sommi di quanto i numeri stanno sopra la media, ottieni lo stesso risultato che se sommi di quanto gli altri stanno sotto.
:::

::: proof (Perché funziona)
Quando pareggi le torri, i cubetti sopra la linea sono quelli che si spostano, e i posti vuoti sotto la linea sono quelli dove vanno. Ogni cubetto che si sposta riempie un posto vuoto, e alla fine non ci sono cubetti sopra la linea e non ci sono posti vuoti sotto. Quindi ci sono tanti cubetti sopra la linea quanti sono i posti vuoti sotto.
:::

Ecco perché la media è un punto di equilibrio. Metti un peso sul 3, sul 4, sul 6 e sul 7 di un righello, come nella @fig:fsh-seesaw. Il righello sta in equilibrio su un cuneo messo sotto il 5, la media. I pesi sul 6 e sul 7 stanno a 1 e a 2 di distanza a destra del 5, e i pesi sul 4 e sul 3 stanno a 1 e a 2 di distanza a sinistra.

::: figure fig:fsh-seesaw {fig=s8-fsh-seesaw width=1}
Quattro pesi uguali stanno sul 3, sul 4, sul 6 e sul 7 di un righello. Il righello sta in equilibrio su un cuneo messo sotto la loro media, 5.
:::

La regola ti dice anche che la media non è mai più grande del numero più grande e mai più piccola del numero più piccolo. Se tutti i numeri fossero sotto la media, sopra non ci sarebbe niente per fare equilibrio.

::: example ex:fsh-estimate (Prima stima la media)
I numeri 48, 52, 47 e 53 sono tutti vicini a 50. Controlla 50 con la regola: 48 sta 2 sotto, 52 sta 2 sopra, 47 sta 3 sotto e 53 sta 3 sopra. Sopra e sotto fanno 5 tutti e due, quindi la media è 50. Controlla: $48 + 52 + 47 + 53 = 200$ e $200 \div 4 = 50$.
:::

::: pitfall pit:fsh-middle (La media non è a metà tra il più piccolo e il più grande)
Per 1, 2, 3 e 10, Ben dice che la media è a metà tra 1 e 10, quindi è 5.5. Ma la somma è 16, e $16 \div 4 = 4$. Tutti i numeri contano, non solo il più piccolo e il più grande.
:::

::: check chk:fsh-balance
1. La media di 4, 9, 5 e 6 è 6. Controlla la regola «sopra è uguale a sotto».
2. Tre pesi uguali stanno sul 2, sul 5 e sull'8 di un righello. Dove va messo il cuneo per avere l'equilibrio?
3. La media di 3, 5 e 6 può essere 7? Spiega senza sommare.
:::
