---
title: Il passo 10 senza disegnare
source: content/S8-patterns-rules-and-data/02-growing-patterns/05-grw-tenth-step.md
source_hash: "c62549a5"
translator: agent
reviewed_by: ""
---

Non serve disegnare il passo 10 per conoscerlo. Una tabella aiuta. La @fig:grw-table mostra la tabella dei quadrati di stecchini di Ben.

::: figure fig:grw-table {fig=s8-grw-table width=1}
La tabella dei quadrati di stecchini. Ogni passo ha 3 stecchini in più del precedente. Il passo 10 ha $1 + 3 \times 10 = 31$ stecchini.
:::

Ci sono due modi per completare la colonna del passo 10. Puoi continuare ad aggiungere 3: 16, 19, 22, 25, 28, 31. Oppure puoi usare il modo in cui vedi la regolarità: uno stecchino, e 3 stecchini per ciascuno dei 10 quadrati. Il secondo modo è più veloce quando il passo è lontano, per esempio il passo 50: $1 + 3 \times 50 = 151$.

::: example ex:grw-table-cross (Una tabella per le croci)
Lan fa una tabella per le sue croci. I passi 1, 2, 3, 4, 5 hanno 5, 9, 13, 17, 21 tessere. Per il passo 10 usa la tessera centrale e 4 bracci: $1 + 4 \times 10 = 41$. Per il passo 50: $1 + 4 \times 50 = 201$.
:::

Ben ha un'idea diversa per il passo 10. «Il passo 5 ha 16 stecchini. Il passo 10 è il doppio del passo 5, quindi ha $2 \times 16 = 32$ stecchini.» La tabella dice 31. La @fig:grw-double mostra da dove arriva lo stecchino in più.

::: figure fig:grw-double {fig=s8-grw-double width=1}
Due file di 5 quadrati hanno $16 + 16 = 32$ stecchini. Se le metti una accanto all'altra, lo stecchino a destra della prima fila è anche lo stecchino a sinistra della seconda fila. Quindi una fila di 10 quadrati ha 31 stecchini.
:::

::: pitfall pit:grw-double (Il passo 10 non è il doppio del passo 5)
In quasi tutte le regolarità che crescono, il passo 10 non è il doppio del passo 5. Quando raddoppi i 5 quadrati, raddoppi anche lo stecchino a sinistra. Ma una fila di 10 quadrati ha un solo stecchino a sinistra. Usa il modo in cui vedi la regolarità, non il raddoppio.
:::

::: example ex:grw-double-squares (Raddoppiare i quadrati)
Il 5º numero quadrato è 25. Il 10º numero quadrato è $10 \times 10 = 100$, non $2 \times 25 = 50$. Un quadrato di 10 righe ha il doppio delle righe di un quadrato di 5 righe, e anche ogni riga è lunga il doppio.
:::

## Gioco: Costruisci e indovina

Si gioca in due. Servono tessere quadrate o gettoni. Un giocatore è il costruttore, l'altro è l'indovino.

1. Il costruttore pensa una regolarità che cresce, e costruisce in segreto i passi 1, 2 e 3.
2. Il costruttore mostra i tre passi. Nella @fig:grw-game Kim costruisce una L di tessere.
3. L'indovino dice come vede la regolarità, e quante tessere ha il passo 10.
4. Il costruttore costruisce il passo 10, e i due giocatori contano le tessere. Una risposta giusta vale 1 punto. Se l'indovino dice anche come vede la regolarità, guadagna 1 punto in più.
5. Cambiate i ruoli, e giocate di nuovo.

::: figure fig:grw-game {fig=s8-grw-game width=1}
Un turno di «Costruisci e indovina». Kim costruisce i passi 1, 2 e 3 di una L di tessere. Quante tessere ha il passo 10?
:::

::: check chk:grw-tenth-step
1. Nel gioco della @fig:grw-game, quante tessere ha il passo 10? Come lo vedi?
2. Completa gli spazi vuoti di questa tabella degli angoli di Kim: i passi 1, 2, 3, 10, 30 hanno 3, 5, $\square$, $\square$, $\square$ punti.
3. Ben dice: «Il passo 3 delle croci ha 13 tessere, quindi il passo 6 ne ha 26.» Ha ragione? Spiega.
:::
