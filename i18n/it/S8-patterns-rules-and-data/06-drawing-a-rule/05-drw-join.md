---
title: Unire i punti o no?
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/05-drw-join.md
source_hash: "625d10f7"
translator: agent
reviewed_by: ""
---

I punti degli stecchini stanno su una linea retta. Ma Kim non li unisce. Con gli stecchini non si possono fare 2.5 quadrati, quindi non c'è un punto tra $(2, 7)$ e $(3, 10)$. La regola ha senso solo per un numero intero di quadrati.

Il taxi è diverso. Una corsa può essere lunga 2.5 km, e ha il suo prezzo. Quindi ogni punto della linea tra i punti ha un significato. Per il taxi, Lan unisce i punti con una linea.

::: example ex:drw-candle (Una candela si consuma)
Una candela è alta 20 cm. Ogni ora che brucia si accorcia di 2 cm. Dopo $h$ ore è alta $20 - 2h$ cm. Ogni gradino va di 1 in avanti e di 2 in basso, quindi la linea scende verso destra. La candela brucia senza fermarsi, e dopo 1.5 ore è alta 17 cm. Quindi i punti si uniscono, come nella @fig:drw-join (b).
:::

::: figure fig:drw-join {fig=s8-drw-join width=1}
(a) Gli stecchini di file di quadrati: i punti restano separati, perché mezzo quadrato non esiste. (b) Una candela alta 20 cm che brucia 2 cm ogni ora: i punti si uniscono, perché la candela ha un'altezza a ogni istante.
:::

Chiedi: «Ha senso un numero tra due entrate?» Se sì, unisci i punti. Se hanno senso solo numeri interi, come il numero di persone, di biglietti o di quadrati, lascia i punti separati.

::: pitfall pit:drw-join-all (Unire sempre)
Ben unisce i punti del prezzo dei biglietti dell'autobus: 1 biglietto costa 3, 2 biglietti costano 6. La sua linea dice che 1.5 biglietti costano 4.5. Nessuno vende mezzo biglietto. Lascia i punti separati.
:::

## Gioco: Indovina la mia linea

Ti servono carta quadrettata, un righello, una matita e due giocatori.

1. Ogni giocatore disegna una griglia da 0 a 10 in orizzontale e da 0 a 20 in verticale, con passo di 2 in verticale.
2. Il primo giocatore disegna una linea retta che parte da un numero intero sull'asse verticale e sale di un numero intero per ogni passo di 1 in avanti. Non dice la regola. La @fig:drw-game mostra una linea di questo tipo.
3. Il secondo giocatore deve dire la regola della linea, nella forma «$\times d$, poi $+ c$». Può chiedere un punto: «Qual è l'uscita per 4?»
4. Verifica la regola su due punti della linea. Se funziona, vince il turno. Poi cambiate i ruoli.

::: figure fig:drw-game {fig=s8-drw-game width=0.8}
Un turno di «Indovina la mia linea». La linea incontra la linea dei numeri verticale nel 3, e chi indovina ha chiesto l'uscita per 4, che è 15. Qual è la regola?
:::

::: check chk:drw-join
1. Unire o non unire? (a) Il costo di 1, 2 o 3 biglietti del cinema. (b) L'acqua in una vasca che si riempie a 10 litri al minuto. (c) Il numero di zampe di 1, 2 o 3 cani.
2. Dopo quante ore la candela dell'@ex:drw-candle è alta 12 cm? Quando finisce?
3. Nel turno della @fig:drw-game, qual è la regola?
:::
