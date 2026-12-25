---
title: Che cosa c'è in un certo posto?
source: content/S8-patterns-rules-and-data/01-what-comes-next/02-nxt-far-ahead.md
source_hash: "25eff9c1"
translator: agent
reviewed_by: ""
---

Kim vuole sapere di che colore è la perlina 40. Non vuole infilare prima 40 perline. Ben numera le perline, come nella @fig:nxt-groups. Le perline bianche sono le perline 3, 6, 9, 12, e così via. Sono i numeri della tabellina del 3, perché ogni nucleo finisce con una perlina bianca.

::: figure fig:nxt-groups {fig=s8-nxt-groups width=1}
Le prime 20 perline, numerate e divise in nuclei di 3. La perlina 20 è la seconda perlina di un nucleo, quindi è viola.
:::

Quindi la perlina 39 è bianca, perché $13 \times 3 = 39$. La perlina 40 viene dopo, come prima perlina di un nuovo nucleo. È viola.

Puoi dirlo anche con una divisione. $40 \div 3 = 13$ resto 1. Ci sono 13 nuclei interi e 1 perlina in più. Quella perlina è la prima perlina di un nucleo, quindi è viola.

::: proposition prop:nxt-far (Il posto nel nucleo)
Una regolarità che si ripete ha un nucleo di $k$ elementi. Per trovare l'elemento numero $m$, dividi $m$ per $k$. Se il resto è $r$, l'elemento $m$ è uguale all'elemento $r$ del nucleo. Se il resto è 0, l'elemento $m$ è l'ultimo elemento del nucleo.
:::

::: proof (Perché funziona)
Dividi la regolarità in nuclei, come nella @fig:nxt-groups. Ogni nucleo ha $k$ elementi. La divisione dice quanti nuclei interi vengono prima dell'elemento $m$, e il resto dice a che posto sta l'elemento $m$ nel nucleo successivo. Quando il resto è 0, l'elemento $m$ chiude un nucleo intero.
:::

::: example ex:nxt-bead-20 (La perlina 20)
$20 \div 3 = 6$ resto 2. Quindi la perlina 20 è la seconda perlina di un nucleo: viola. Controlla nella @fig:nxt-groups.
:::

::: example ex:nxt-white-beads (Quante perline bianche?)
La collana di 40 perline ha 13 nuclei interi e 1 perlina in più. Ogni nucleo ha 1 perlina bianca, e la perlina in più è viola. Quindi Kim ha bisogno di 13 perline bianche e $40 - 13 = 27$ perline viola.
:::

I giorni della settimana funzionano allo stesso modo, con un nucleo di 7 giorni. La @fig:nxt-week mostra i giorni di due settimane su una striscia.

::: figure fig:nxt-week {fig=s8-nxt-week width=1}
Oggi è lunedì. I giorni dopo oggi sono numerati 1, 2, 3, e così via. 7 giorni dopo un lunedì è di nuovo lunedì.
:::

::: example ex:nxt-days (Tra 30 giorni)
Oggi è lunedì. Che giorno sarà tra 30 giorni? $30 \div 7 = 4$ resto 2. Dopo 4 settimane intere è di nuovo lunedì. Poi ancora 2 giorni: martedì, mercoledì. Quindi tra 30 giorni sarà mercoledì.
:::

::: pitfall pit:nxt-remainder-zero (Un resto di 0)
Lan trova la perlina 39: $39 \div 3 = 13$ resto 0. Dice: «Resto 0, quindi non c'è nessuna perlina.» Ma la perlina 39 c'è. È l'ultima perlina del 13º nucleo, quindi è bianca.
:::

## Gioco: Che cosa c'è al posto 50?

Un gioco per due giocatori. Ogni giocatore ha 12 tessere o gettoni di due o tre colori, e un libro per nasconderli. Il giocatore A fa una regolarità che si ripete dietro il libro e mostra solo i primi 6 elementi. Il giocatore B dice il nucleo e il colore dell'elemento 50, con una divisione. Poi il giocatore A allunga la regolarità per controllare, oppure conta con i nuclei. Una risposta giusta vale un punto. Poi cambiate i ruoli. Vince chi arriva per primo a 5 punti. La @fig:nxt-game mostra un turno.

::: figure fig:nxt-game {fig=s8-nxt-game width=1}
Un turno del gioco. Il giocatore A mostra 6 tessere, e il resto della regolarità è dietro un libro. Il nucleo ha 3 tessere, quindi la tessera 50 è uguale alla tessera 2 del nucleo.
:::

::: check chk:nxt-far
1. Di che colore è la perlina 25 della collana di Kim? E la perlina 33?
2. Una regolarità ha il nucleo rosso, blu, verde, giallo. Di che colore è l'elemento 18?
3. Oggi è venerdì. Che giorno sarà tra 15 giorni?
:::
