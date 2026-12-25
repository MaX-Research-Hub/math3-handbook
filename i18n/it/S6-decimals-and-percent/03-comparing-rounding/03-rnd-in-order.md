---
title: I numeri decimali in ordine
source: content/S6-decimals-and-percent/03-comparing-rounding/03-rnd-in-order.md
source_hash: "72591571"
translator: agent
reviewed_by: ""
---

Su una linea dei numeri, i numeri diventano più grandi da sinistra a destra. Quindi la linea dei numeri mette in ordine i numeri decimali.

## L'ordine sulla linea

Guarda la @fig:rnd-order-line. La linea va da 2 a 2.5, con una tacca per ogni centesimo. Le tre zucche sono sulla linea: quella di Kim a 2.08, quella di Ben a 2.25 e quella di Lan a 2.3. Il punto di Kim è il primo da sinistra, quindi la sua zucca è la più leggera. Scriviamo l'ordine con il segno $<$:
$$2.08 < 2.25 < 2.3.$$

::: figure fig:rnd-order-line {fig=s6-rnd-order-line width=1}
Una linea dei numeri da 2 a 2.5, con una tacca per ogni centesimo. I punti sono a 2.08 (Kim), 2.25 (Ben) e 2.3 (Lan), in questo ordine da sinistra a destra.
:::

Per mettere in ordine più numeri non serve disegnare una linea. Scrivi tutti i numeri con lo stesso numero di cifre decimali. Allora tutti contano le stesse parti, e puoi mettere in ordine quanti ne contano.

::: example ex:rnd-order-five (Cinque numeri decimali in ordine)
Metti in ordine 0.5; 0.45; 0.405; 0.054 e 0.54, dal più piccolo. I decimali più lunghi hanno tre cifre decimali, quindi scrivi ogni numero con tre cifre decimali: 0.500; 0.450; 0.405; 0.054 e 0.540. Questi sono 500, 450, 405, 54 e 540 millesimi. In ordine sono 54, 405, 450, 500 e 540. Quindi
$$0.054 < 0.405 < 0.45 < 0.5 < 0.54.$$
:::

## Un decimale tra due decimali

Non c'è nessun numero naturale tra 2 e 3. C'è un decimale tra 0.3 e 0.4? Guarda la linea in alto della @fig:rnd-between. Il pezzo da 0.3 a 0.4 è diviso in centesimi: 0.31; 0.32 e così via fino a 0.39 sono tutti tra 0.3 e 0.4. Il centro è 0.35.

::: figure fig:rnd-between {fig=s6-rnd-between width=1}
Due linee dei numeri. La linea in alto va da 0.3 a 0.4 ed è divisa in centesimi, con un punto a 0.35. La linea in basso ingrandisce il pezzo da 0.35 a 0.36 e lo divide in millesimi, con un punto a 0.355.
:::

Ora prendi 0.35 e 0.36. Sulla linea in alto sono uno accanto all'altro. Ma la linea in basso ingrandisce il pezzo da 0.35 a 0.36 e lo divide in millesimi. Tra 0.35 e 0.36 ci sono 0.351; 0.352 e così via fino a 0.359. Il centro è 0.355.

::: proposition prop:rnd-always-between (Sempre un decimale in mezzo)
Tra due decimali diversi c'è sempre un altro decimale.
:::

::: proof (Perché funziona)
Scrivi i due decimali con lo stesso numero di cifre decimali. Poi aggiungi uno zero in fondo a tutti e due. Per 0.35 e 0.36 ottieni 0.350 e 0.360. Ora i due numeri contano le stesse parti, e i due numeri di parti, 350 e 360, distano almeno 10, perché finiscono tutti e due con 0. Quindi tra loro c'è un numero naturale, come 355. Il decimale 0.355, che conta 355 millesimi, è tra i due decimali. Puoi farlo di nuovo con 0.35 e 0.355, e ancora con la nuova coppia. Non arrivi mai alla fine.
:::

::: example ex:rnd-between (Trova decimali in mezzo)
Trova un decimale tra 1.9 e 2. Scrivi $1.9 = 1.90$ e $2 = 2.00$. Sono 190 e 200 centesimi, quindi 1.95 è tra loro. Trova tre decimali tra 0.7 e 0.71. Scrivi 0.700 e 0.710. Allora 0.701; 0.705 e 0.709 sono tra loro.
:::

::: pitfall pit:rnd-neighbours (I decimali non hanno un numero successivo)
Ben dice che 0.35 e 0.36 sono uno accanto all'altro, quindi non c'è niente in mezzo. Per i numeri naturali, 35 e 36 sono uno accanto all'altro: 36 è il numero successivo di 35. Ma un decimale non ha un numero successivo. Tra 0.35 e 0.36 c'è 0.355, e tra 0.35 e 0.355 c'è 0.352, e così via.
:::

## Gioco: Chi ha il più grande vince

Un gioco per due o più giocatori. Prepara 20 carte con le cifre, due carte per ciascuna delle cifre da 0 a 9. Ogni giocatore disegna una scheda su carta: una casella per le unità, una virgola e due caselle per i decimi e i centesimi. La @fig:rnd-game-cards mostra le schede dopo un turno.

::: figure fig:rnd-game-cards {fig=s6-rnd-game-cards width=0.8}
Un turno del gioco. Le carte 6, 2 e 9 sono state girate. Lan ha scritto 6.92 sulla sua scheda, e Ben ha scritto 2.69.
:::

1. Mescola le carte e mettile coperte in un mucchio.
2. Un giocatore gira la carta in cima. Ogni giocatore scrive questa cifra in una casella vuota della propria scheda. Una cifra resta dove l'hai scritta.
3. Gira altre due carte nello stesso modo, finché ogni scheda è piena.
4. Confronta i numeri sulle schede. Il giocatore con il numero più grande prende 1 punto. Ogni giocatore deve dire perché il suo numero è più grande o più piccolo.
5. Giocate 5 turni. Vince chi ha più punti.

Nella @fig:rnd-game-cards, Ben ha scritto il 6 nella sua casella dei decimi. Poi è arrivato il 2, e l'ha messo nella casella delle unità. Lan ha messo il 6 nella sua casella delle unità. Il numero di Lan è più grande: $6.92 > 2.69$. Dove deve andare una cifra grande? Giocate di nuovo: questa volta vince il numero più piccolo.

::: check chk:rnd-order
1. Metti in ordine, dal più piccolo: 4.2; 4.02; 4.12; 4.21.
2. Scrivi un decimale tra 6.4 e 6.5, e un decimale tra 0.09 e 0.1.
3. Nel gioco, le carte sono 3, 8 e 1. Quale scheda dà il numero più grande? Quale scheda dà il numero più piccolo?
:::
