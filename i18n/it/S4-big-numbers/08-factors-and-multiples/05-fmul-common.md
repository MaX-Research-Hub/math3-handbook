---
title: Multipli comuni e divisori comuni
source: content/S4-big-numbers/08-factors-and-multiples/05-fmul-common.md
source_hash: "ffa30401"
translator: agent
reviewed_by: ""
---

Due numeri possono avere multipli in comune e possono avere divisori in comune. In questa sezione trovi i numeri che stanno in tutti e due gli elenchi, e giochi con i divisori.

## Multipli comuni

Lan compra tazze in pacchi da 4 e piattini in pacchi da 6. Vuole avere lo stesso numero di tazze e piattini. Qual è il numero più piccolo che può comprare?

I numeri delle tazze sono i multipli di 4: 4, 8, 12, 16, 20, 24 e così via. I numeri dei piattini sono i multipli di 6: 6, 12, 18, 24 e così via. Guarda la @fig:s4-fmul-two-lines. Con i salti di 4 e con i salti di 6 si arriva a 12 e a 24.

::: figure fig:s4-fmul-two-lines {fig=s4-fmul-two-lines width=0.9}
Salti di 4 nella riga in alto e salti di 6 nella riga in basso. In tutte e due si arriva a 12 e a 24.
:::

Un numero che sta in tutti e due gli elenchi è un **multiplo comune** di 4 e 6. I multipli comuni di 4 e 6 sono 12, 24, 36 e così via. Il primo è 12. Quindi Lan compra 12 tazze e 12 piattini: 3 pacchi di tazze e 2 pacchi di piattini.

::: example ex:fmul-six-eight (Pacchi da 6 e da 8)
I panini si vendono in pacchi da 6 e le salsicce in pacchi da 8. Ben vuole avere lo stesso numero di panini e salsicce. Trova il numero più piccolo.

*Risposta.* I multipli di 8 sono 8, 16, 24, 32 e così via. Controlla ognuno nell'elenco dei multipli di 6: 8 no, 16 no, 24 sì, perché $4 \times 6 = 24$. Quindi il multiplo comune più piccolo è 24: 4 pacchi di panini e 3 pacchi di salsicce.
:::

::: pitfall pit:fmul-product (Non sempre il prodotto)
Ben dice che il primo multiplo comune di 4 e 6 è $4 \times 6 = 24$. Il numero 24 è un multiplo comune, ma non è il primo: 12 viene prima. Il prodotto di due numeri è sempre un multiplo comune, ma può essercene uno più piccolo.
:::

## Divisori comuni

Kim ha 24 perline rosse e 36 perline blu. Vuole metterle in sacchetti tutti uguali, senza che avanzi nessuna perlina. Quanti sacchetti può fare?

Il numero dei sacchetti deve essere un divisore di 24 e un divisore di 36. La @fig:s4-fmul-venn mostra i divisori di 24 e di 36 in due cerchi. I numeri che stanno in tutti e due i cerchi sono nel mezzo.

::: figure fig:s4-fmul-venn {fig=s4-fmul-venn width=0.65}
I divisori di 24 nel cerchio a sinistra e i divisori di 36 nel cerchio a destra. I divisori comuni 1, 2, 3, 4, 6 e 12 stanno dove i cerchi si sovrappongono.
:::

Un numero che è un divisore di tutti e due i numeri è un **divisore comune**. I divisori comuni di 24 e 36 sono 1, 2, 3, 4, 6 e 12. Quindi Kim può fare 1, 2, 3, 4, 6 o 12 sacchetti. Il numero più grande è 12, il *massimo comune divisore* di 24 e 36. Con 12 sacchetti, ogni sacchetto ha $24 \div 12 = 2$ perline rosse e $36 \div 12 = 3$ perline blu.

::: example ex:fmul-twelve-eighteen (Divisori comuni di 12 e 18)
Trova i divisori comuni di 12 e 18, e il massimo comune divisore.

*Risposta.* I divisori di 12 sono 1, 2, 3, 4, 6 e 12. I divisori di 18 sono 1, 2, 3, 6, 9 e 18. I numeri che stanno in tutti e due gli elenchi sono 1, 2, 3 e 6. Quindi i divisori comuni sono 1, 2, 3 e 6, e il massimo comune divisore è 6.
:::

## Gioco: Il gioco dei divisori

Giocatori: 2. Vi servono un tabellone con i numeri da 1 a 30 in 5 righe da 6, e due matite di colori diversi.

1. Il giocatore A prende un numero libero e lo colora.
2. Il giocatore B colora tutti i divisori di quel numero che sono ancora liberi, tranne il numero stesso.
3. Non puoi prendere un numero che non ha più divisori liberi.
4. Poi B prende un numero, e A colora i suoi divisori liberi. Si continua a turno.
5. Quando nessuno può più prendere un numero, ogni giocatore somma i numeri del suo colore. Vince la somma più grande.

La @fig:s4-fmul-game mostra un tabellone dopo tre turni. A ha preso 29, e B ha ottenuto 1. Poi B ha preso 25, e A ha ottenuto 5. Poi A ha preso 27, e B ha ottenuto 3 e 9.

::: figure fig:s4-fmul-game {fig=s4-fmul-game width=0.85}
Il gioco dei divisori dopo tre turni. I numeri del giocatore A hanno cerchi colorati: 29, 5 e 27. I numeri del giocatore B hanno anelli spessi: 1, 25, 3 e 9.
:::

Parlatene. Perché 29 è un buon primo numero per A? Perché non conviene prendere 30 all'inizio?

::: check chk:fmul-common
1. Trova i primi due multipli comuni di 3 e 4.
2. Trova tutti i divisori comuni di 20 e 30.
3. Nel gioco dei divisori, all'inizio, quale numero regala di più all'altro giocatore: 29 o 30?
:::
