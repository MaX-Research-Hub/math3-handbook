---
title: Costruire uno schieramento
source: content/S3-multiplying-and-dividing/02-arrays/03-make-an-array.md
source_hash: "af79780e"
translator: agent
reviewed_by: ""
---

Kim ha 12 gettoni. Riesce a metterli in uno schieramento? La @fig:arr-build mostra tre modi: 2 righe di 6, 3 righe di 4 e 1 riga di 12. Ciascuno usa tutti i 12 gettoni.

::: figure fig:arr-build {fig=s3-arr-build width=1}
Schieramenti di 12 gettoni: (a) 2 righe di 6; (b) 3 righe di 4; (c) 1 riga di 12.
:::

Per fare uno schieramento, metti i gettoni in righe della stessa lunghezza. Se l'ultima riga è piena, hai uno schieramento. Se l'ultima riga non è piena, prova con righe più corte o più lunghe.

::: proposition prop:arr-make (Quando le righe vengono giuste)
Puoi mettere 12 gettoni in righe di 4, perché 3 righe di 4 fanno 12. Non puoi metterli in righe di 5: due righe di 5 usano 10 gettoni, e gli ultimi 2 non riempiono una riga.
:::

::: proof (Perché funziona)
In uno schieramento, ogni riga è piena. Riempi le righe una alla volta. Se i gettoni finiscono alla fine di una riga, ogni riga è piena e hai uno schieramento. Se finiscono a metà di una riga, quella riga non è piena.
:::

::: example ex:arr-seven (Sette gettoni)
Lan prova a fare uno schieramento di 7 gettoni. Righe di 2: 2, 4, 6 e ne avanza 1. Righe di 3: 3, 6 e ne avanza 1. Righe di 4, 5 o 6: una riga piena, e gli altri non riempiono una riga. Solo 1 riga di 7 funziona. Con alcuni numeri, come 7, viene solo una riga lunga.
:::

::: pitfall pit:arr-last-row (Un'ultima riga corta)
Ben mette 10 gettoni in righe di 3: 3, 3, 3 e 1. Dice: «4 righe di 3». Ma l'ultima riga ha solo 1 gettone, quindi non è uno schieramento. Per quattro righe piene di 3 servirebbero 12 gettoni.
:::

## Gioco: Costruttori di schieramenti

Un gioco per due giocatori. Vi servono un dado, carta a quadretti e due matite. Ogni giocatore lancia il dado due volte. Il primo lancio è il numero di righe, il secondo lancio è il numero in ogni riga. Disegnate i vostri schieramenti sulla carta e scrivete le moltiplicazioni. Chi ha più quadratini vince il turno. La @fig:arr-game mostra un turno: Lan ottiene 3 e 4, e Ben ottiene 2 e 5.

::: figure fig:arr-game {fig=s3-arr-game width=1}
Un turno di Costruttori di schieramenti: (a) i lanci di Lan, 3 e 4, danno $3 \times 4 = 12$ quadratini; (b) i lanci di Ben, 2 e 5, danno $2 \times 5 = 10$ quadratini. Lan vince il turno.
:::

::: check chk:arr-make
1. Riesci a fare uno schieramento di 10 gettoni con 2 righe? Con 3 righe?
2. Trova due schieramenti di 8 gettoni.
3. Lan ha 6 gettoni. Scrivi tutti gli schieramenti che può fare.
:::
