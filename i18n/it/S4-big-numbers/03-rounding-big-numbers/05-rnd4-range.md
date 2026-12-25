---
title: Quali numeri si arrotondano a questo?
source: content/S4-big-numbers/03-rounding-big-numbers/05-rnd4-range.md
source_hash: "eb23d822"
translator: agent
reviewed_by: ""
---

Il giornale dice «circa $25\,000$ persone». Quante persone possono essere venute? Molti numeri si arrotondano a $25\,000$.

## I numeri che si arrotondano a 4400

Quali numeri naturali si arrotondano a 4400 al centinaio più vicino? Guarda la @fig:s4-rnd4-range.

::: figure fig:s4-rnd4-range {fig=s4-rnd4-range width=1}
I numeri da 4350 a 4449, nella fascia, si arrotondano a 4400. 4349 si arrotonda per difetto a 4300, e 4450 si arrotonda per eccesso a 4500.
:::

Il più piccolo è il punto medio a sinistra, 4350, perché il punto medio si arrotonda per eccesso. 4349 è prima di quel punto medio, quindi si arrotonda a 4300. Il più grande è 4449. Il numero successivo, 4450, è il punto medio a destra, e si arrotonda per eccesso a 4500. Quindi i numeri che si arrotondano a 4400 sono 4350, 4351, e così via fino a 4449. Sono 100 numeri.

::: proposition prop:rnd4-range (I numeri che si arrotondano a un numero)
Arrotonda alla decina, al centinaio, al migliaio, e così via, e chiama metà di quella posizione il mezzo passo. Un numero naturale si arrotonda a un numero $R$ se è $R$ meno il mezzo passo oppure più, e minore di $R$ più il mezzo passo.
:::

Per il centinaio più vicino, il mezzo passo è 50. Quindi i numeri che si arrotondano a 4400 vanno da $4400 - 50 = 4350$ fino al numero prima di $4400 + 50 = 4450$, come nella @fig:s4-rnd4-range.

::: proof (Perché funziona)
Il punto medio a sinistra di $R$ è $R$ meno il mezzo passo, e si arrotonda per eccesso a $R$, perché il punto medio si arrotonda per eccesso. I numeri da lì fino a $R$ sono più vicini a $R$. Il punto medio a destra di $R$ è $R$ più il mezzo passo, e si arrotonda per eccesso, oltre $R$. Quindi i numeri che si arrotondano a $R$ iniziano da $R$ meno il mezzo passo, e finiscono uno prima di $R$ più il mezzo passo.
:::

::: example ex:rnd4-match (Quante persone sono venute?)
A una partita sono venute $25\,000$ persone, arrotondando al migliaio più vicino. Qual è il numero più piccolo di persone venute? Qual è il più grande?

*Risposta.* Per il migliaio più vicino, il mezzo passo è 500. Il numero più piccolo è $25\,000 - 500 = 24\,500$. Il numero più grande è uno meno di $25\,000 + 500 = 25\,500$, quindi è $25\,499$. Le $24\,873$ persone del tabellone stanno in questa fascia.
:::

## Numeri arrotondati nelle notizie

Le notizie e i libri danno spesso numeri arrotondati. La @fig:s4-rnd4-news mostra tre di questi numeri con i numeri esatti.

::: figure fig:s4-rnd4-news {fig=s4-rnd4-news width=1}
Tre numeri arrotondati e i numeri esatti: circa $25\,000$ persone per $24\,873$, circa 3 milioni di persone per $3\,040\,500$, e circa 1200 m per 1187 m.
:::

Quando leggi un numero arrotondato, chiediti: a quale posizione è arrotondato? «Circa 3 milioni» è al milione più vicino. Quindi la città ha tra $2\,500\,000$ e $3\,499\,999$ abitanti. «Circa 1200 m» è al centinaio più vicino, quindi il ponte è lungo tra 1150 m e 1249 m.

::: pitfall pit:rnd4-exact (Un numero arrotondato non è esatto)
Lan legge «circa $25\,000$ persone» e dice che sono venute $25\,000$ persone. Ma la parola «circa» ti dice che il numero è arrotondato. Secondo il tabellone, sono venute $24\,873$ persone. Un numero arrotondato ti dice tra quali numeri si trova quello esatto, non qual è.
:::

## Gioco: Arrotonda all'obiettivo

Un gioco per due giocatori. Vi servono dieci carte con le cifre da 0 a 9, e carta.

1. Scegliete insieme un obiettivo, per esempio 5000 al migliaio più vicino.
2. Mescolate le carte. Ogni giocatore prende quattro carte e con quelle forma un numero di quattro cifre, come nella @fig:s4-rnd4-game.
3. Se il tuo numero si arrotonda all'obiettivo, guadagni un punto. Se il tuo numero è anche più vicino all'obiettivo di quello dell'altro giocatore, guadagni un punto in più.
4. Rimetti le carte e giocate di nuovo. Vince chi arriva per primo a 10 punti.

::: figure fig:s4-rnd4-game {fig=s4-rnd4-game width=1}
(a) Le carte 4, 9, 5 e 1, e l'obiettivo 5000 al migliaio più vicino. (b) I numeri da 4500 a 5499 si arrotondano a 5000. Il miglior numero con le carte è 4951, a soli 49 dall'obiettivo.
:::

Con le carte nella @fig:s4-rnd4-game, 4951, 5149 e 5194 si arrotondano tutti a 5000, ma 4951 è il più vicino.

::: check chk:rnd4-range
1. Qual è il numero naturale più piccolo che si arrotonda a 7000 al migliaio più vicino? Qual è il più grande?
2. Alla decina più vicina, un numero si arrotonda a 80. Può essere 84? Può essere 85?
3. Un cartello dice che un sentiero è lungo circa 300 m, al centinaio più vicino. Può essere lungo 349 m? Può essere lungo 350 m?
:::
