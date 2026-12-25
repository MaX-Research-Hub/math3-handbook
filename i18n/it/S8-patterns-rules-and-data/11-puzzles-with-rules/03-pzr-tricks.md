---
title: Perché funziona il trucco?
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/03-pzr-tricks.md
source_hash: "247423c6"
translator: agent
reviewed_by: ""
---

Kim mostra un trucco a Ben. «Pensa a un numero. Aggiungi 5. Raddoppia. Togli 4. Fai la metà. Togli il numero che avevi pensato all'inizio.» Poi dice: «Il risultato è 3.» Ha ragione, e ha ragione con qualsiasi numero.

Prova con 7: $7 + 5 = 12$, poi 24, poi 20, poi 10, e $10 - 7 = 3$. Prova con 50: ottieni comunque 3. Ma pochi tentativi non dimostrano che funziona per ogni numero. Una lettera può dimostrarlo.

Metti il numero segreto in una casella e chiamalo $n$ (@sec:ltr-number). Segui la casella e i gettoni nella @fig:pzr-trick.

::: figure fig:pzr-trick {fig=s8-pzr-trick width=0.95}
I passi del trucco. Una casella contiene il numero segreto $n$ e ogni gettone è un'unità. Accanto, il numero 7 fa gli stessi passi.
:::

- Dopo «Aggiungi 5», hai la casella e 5 unità: $n + 5$.
- «Raddoppia» raddoppia tutto: 2 caselle e 10 unità, $2 \times n + 10$.
- «Togli 4» lascia 2 caselle e 6 unità.
- «Fai la metà» dà 1 casella e 3 unità: $n + 3$.
- «Togli il tuo numero» toglie la casella. Restano solo le 3 unità.

La casella può contenere qualsiasi numero, quindi il risultato è 3 per ogni numero.

::: example ex:pzr-own (Un trucco che ti ridà il tuo numero)
Pensa a un numero. Moltiplicalo per 3. Aggiungi 6. Dividi per 3. Togli 2. Con una lettera: $n$, poi $3 \times n$, poi $3 \times n + 6$, poi $n + 2$, e infine $n$. Ritrovi il numero che avevi pensato.
:::

::: pitfall pit:pzr-few-tries (Pochi tentativi non dimostrano una regola)
Ben prova un trucco con 1, 2 e 3, e funziona ogni volta. Dice: «Funziona sempre.» Ma un trucco può funzionare con numeri piccoli e non funzionare con altri. Scrivi i passi con una lettera: così vedi che funziona per ogni numero.
:::

::: check chk:pzr-tricks
1. Fai il trucco di Kim con 12. Che risultato ottieni?
2. Pensa a un numero. Aggiungi 3. Raddoppia. Togli 6. Fai la metà. Che risultato ottieni? Spiega con una lettera.
3. Cambia un passo del trucco di Kim in modo che il risultato sia sempre 4.
:::
