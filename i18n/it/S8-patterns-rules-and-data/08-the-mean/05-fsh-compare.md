---
title: Confrontare con la media
source: content/S8-patterns-rules-and-data/08-the-mean/05-fsh-compare.md
source_hash: "0f77fd73"
translator: agent
reviewed_by: ""
---

Kim e Ben fanno il salto in lungo. Kim salta 3 volte: 105, 115 e 110 cm. Ben salta 4 volte: 100, 110, 95 e 115 cm. Chi salta meglio? Il totale di Ben, 420 cm, è più di quello di Kim, 330 cm, ma lui ha fatto più salti. Per un confronto giusto, guardiamo le medie, come nella @fig:fsh-jumps.

::: figure fig:fsh-jumps {fig=s8-fsh-jumps width=1}
I 3 salti di Kim e i 4 salti di Ben, in cm. Ogni punto è un salto, e la tacca indica la media. La media di Kim è 110 cm, e quella di Ben è 105 cm.
:::

La media di Kim è $330 \div 3 = 110$ cm. La media di Ben è $420 \div 4 = 105$ cm. In media Kim salta 5 cm più lontano. La media ti permette di confrontare gruppi di grandezza diversa, perché dice quanto tocca a ciascuno.

::: example ex:fsh-classes (Due classi)
La classe A ha 25 bambini, e quest'anno hanno letto 150 libri. La classe B ha 30 bambini, e hanno letto 165 libri. La classe B ha letto più libri, ma per ogni bambino la classe A ha letto $150 \div 25 = 6$ libri, e la classe B ha letto $165 \div 30 = 5.5$ libri.
:::

La media non racconta sempre bene i dati. La @fig:fsh-pocket mostra la paghetta di cinque bambini in una settimana.

::: figure fig:fsh-pocket {fig=s8-fsh-pocket width=0.7}
La paghetta di cinque bambini in una settimana: 2, 2, 3, 3 e 40. La media è 10, ma quattro bambini su cinque ricevono meno di 4.
:::

::: pitfall pit:fsh-one-large (Un numero grande tira su la media)
La somma della paghetta è 50, quindi la media è $50 \div 5 = 10$. Un bambino nuovo che sente «la media è 10» potrebbe pensare che quasi tutti ricevano circa 10. In realtà quattro su cinque ricevono 2 o 3. Un numero grande tira su la media. Prima di usare una media, guarda i numeri.
:::

In S13 (Dati e probabilità) incontrerai altri modi per descrivere il centro di un elenco, che un numero grande non tira su così tanto.

## Gioco: Costruisci la media

Da 2 a 4 giocatori, con un dado e carte numerate da 1 a 10 (quattro di ogni numero).

1. Tira il dado. Il numero che esce è l'obiettivo.
2. Distribuisci 5 carte a ogni giocatore.
3. Ogni giocatore sceglie 3 delle sue carte e calcola la media, come nella @fig:fsh-game.
4. Il giocatore la cui media è più vicina all'obiettivo guadagna un punto. Se due giocatori sono a pari merito, guadagnano un punto tutti e due. Chi arriva a 5 punti vince.

::: figure fig:fsh-game {fig=s8-fsh-game width=1}
Un turno di «Costruisci la media». Il dado mostra 6. Dalla mano 2, 9, 5, 10 e 4, le carte 9, 5 e 4 hanno media $(9 + 5 + 4) \div 3 = 6$, che è l'obiettivo.
:::

Un consiglio: usa «sopra è uguale a sotto» (@prop:fsh-balance) per scegliere le carte in fretta. Per l'obiettivo 6, le carte 9, 5 e 4 stanno 3 sopra, 1 sotto e 2 sotto.

::: check chk:fsh-compare
1. Mai fa 12, 15 e 18 punti in 3 partite. Sam fa 14, 16, 10 e 20 in 4 partite. Chi ha la media più alta?
2. Le età di cinque persone a una festa sono 8, 9, 9, 10 e 64. Calcola l'età media. Descrive bene la festa?
3. In «Costruisci la media», l'obiettivo è 4 e la tua mano è 1, 8, 3, 6 e 10. Quali 3 carte hanno media 4?
:::
