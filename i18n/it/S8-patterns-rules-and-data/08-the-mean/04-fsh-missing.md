---
title: Trova il numero che manca
source: content/S8-patterns-rules-and-data/08-the-mean/04-fsh-missing.md
source_hash: "138ccd8c"
translator: agent
reviewed_by: ""
---

Kim ha fatto quattro verifiche questo trimestre. I suoi punteggi nelle prime tre verifiche sono stati 6, 8 e 5, e ha perso il foglio della quarta. La maestra le dice: «La tua media è 7». Che punteggio ha avuto Kim nella verifica 4? La @fig:fsh-missing mostra il problema.

::: figure fig:fsh-missing {fig=s8-fsh-missing width=0.62}
I punteggi di Kim sono 6, 8 e 5, e una torre tratteggiata per il punteggio perso. La media dei quattro punteggi è 7.
:::

Usa la regola della @prop:fsh-mean al contrario. La somma è la media moltiplicata per quanti sono i punteggi: $7 \times 4 = 28$. I tre punteggi che conosce danno $6 + 8 + 5 = 19$. Quindi il punteggio perso è $28 - 19 = 9$. Controlla: $6 + 8 + 5 + 9 = 28$ e $28 \div 4 = 7$.

Puoi scriverlo come un'equazione con una casella, come nel Capitolo 7: $(6 + 8 + 5 + \square) \div 4 = 7$. Le parentesi ti dicono di sommare prima. Annulla «$\div 4$»: $19 + \square = 28$. Poi $\square = 9$.

::: example ex:fsh-next (Quanto serve la prossima volta?)
La media di Ben dopo 4 partite è di 3 gol, quindi ha fatto $4 \times 3 = 12$ gol. Vuole una media di 4 gol dopo 5 partite. Servono $5 \times 4 = 20$ gol in tutto. Quindi deve fare $20 - 12 = 8$ gol nella partita 5.
:::

::: example ex:fsh-add-one (Aggiungere un numero all'elenco)
La media di 5, 7 e 9 è 7. Aggiungi il numero 7 all'elenco. La somma ora è 28, e ci sono 4 numeri, quindi la media è ancora 7. Un nuovo numero uguale alla media non la cambia. Un nuovo numero più grande alza la media, e uno più piccolo la abbassa.
:::

::: pitfall pit:fsh-guess-missing (Pensare che il numero che manca sia la media)
Ben pensa che il punteggio perso di Kim debba essere 7, perché la media è 7. Controlla: $6 + 8 + 5 + 7 = 26$ e $26 \div 4 = 6.5$, non 7. Il numero che manca deve compensare gli altri. Trova prima la somma.
:::

::: check chk:fsh-missing
1. La media di tre numeri è 10. Due sono 8 e 13. Qual è il terzo?
2. La media di cinque punteggi è 6. Quattro sono 5, 7, 4 e 8. Qual è il quinto?
3. La media di Sam dopo 3 verifiche è 7. Che punteggio deve avere nella verifica 4 per portare la media a 8?
:::
