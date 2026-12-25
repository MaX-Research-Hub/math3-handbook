---
title: Quanto dura?
source: content/S2-adding-and-subtracting/11-what-time/04-how-long.md
source_hash: "9394f743"
translator: agent
reviewed_by: ""
---

Ben inizia i compiti alle 3:40 e finisce alle 4:15. Quanto tempo ci mette? Non puoi sottrarre 340 da 415, perché un'ora ha 60 minuti, non 100. Conta in avanti su una linea del tempo, come nella @fig:time-elapsed.

::: figure fig:time-elapsed {fig=s2-time-elapsed width=0.8}
Dalle 3:40 alle 4:15: 20 minuti fino alle 4:00, poi altri 15 minuti. Quindi sono 35 minuti.
:::

Dalle 3:40 fino all'ora piena successiva, le 4:00, ci sono 20 minuti, perché $40 + 20 = 60$. Dalle 4:00 alle 4:15 ci sono 15 minuti. Quindi i compiti durano $20 + 15 = 35$ minuti. Si conta in avanti come per il resto nel Capitolo 10, ma al posto della decina successiva c'è l'ora piena successiva.

::: proposition prop:time-count-up (Contare in avanti fino all'ora piena)
Per trovare quanto tempo passa da un orario a un orario successivo, conta in avanti dal primo orario fino all'ora piena successiva, poi continua fino al secondo orario. Somma i salti. Il salto fino all'ora piena è 60 meno i minuti del primo orario.
:::

::: proof (Perché funziona)
Il tempo dall'inizio alla fine è la somma delle sue parti: la parte fino all'ora piena e la parte dopo. All'ora piena i minuti ripartono da 00. Quindi la prima parte sono i minuti che mancano per arrivare a 60, e la seconda parte sono i minuti del secondo orario, più un'ora intera per ogni altra ora che passa in mezzo.
:::

::: example ex:time-later (A che ora sarà?)
Una torta va in forno alle 2:50 e cuoce per 25 minuti. Quando è pronta? Dalle 2:50 alle 3:00 sono 10 minuti. Poi restano altri 15 minuti, perché $10 + 15 = 25$. Quindi la torta è pronta alle 3:15, le 3 e un quarto.
:::

::: pitfall pit:time-not-100 (Un'ora non è di 100 minuti)
Lan trova il tempo dalle 3:40 alle 4:15 con una sottrazione in colonna: $415 - 340 = 75$. Ottiene 75 minuti. È sbagliato: sono 35 minuti. In colonna è come se un'ora avesse 100 minuti. Conta invece in avanti fino all'ora piena.
:::

## Gioco: Più tardi

Un gioco per due giocatori. Vi servono un orologio con le lancette che si possono muovere e alcune carte. Su ogni carta scrivete un tempo da aggiungere, per esempio «10 minuti dopo», «30 minuti dopo» o «1 ora dopo». Un giocatore mette l'orologio su un orario, per esempio 2:45. L'altro giocatore prende una carta e dice a che ora sarà. Poi muove le lancette per controllare. Nella @fig:time-game, l'orologio segna le 2:45 e la carta dice 30 minuti dopo. Dalle 2:45 alle 3:00 sono 15 minuti, e con altri 15 si arriva alle 3:15. Chi dà la risposta giusta vince la carta.

::: figure fig:time-game {fig=s2-time-game width=1}
Il gioco Più tardi. L'orologio segna le 2:45. La carta dice 30 minuti dopo. Che ora segna l'orologio?
:::

::: check chk:time-how-long
1. Un film inizia alle 5:30 e finisce alle 7:00. Quanto dura il film?
2. Una passeggiata inizia alle 10:45 e dura 30 minuti. A che ora finisce?
3. Quanto tempo passa dalle 8:50 alle 9:10?
:::
