---
title: Ordine sulla retta
source: content/S10-integers-and-rational-numbers/01-below-zero/03-order-on-the-line.md
source_hash: "1af8305d"
translator: agent
reviewed_by: ""
---

Martedì mattina la temperatura era $-7$ °C, domenica mattina era $-2$ °C. Quale mattina era più fredda? La risposta te la dà il termometro: $-7$ °C sta più in basso sotto lo zero, quindi martedì era più freddo. Leo non è sicuro. Dice: «7 è più grande di 2, quindi $-7$ è più grande di $-2$». Chi ha ragione, e che cosa significa «più grande» per i [[negative-number|numeri negativi]]?

## A sinistra è più piccolo

Per i numeri che sono 0 o più, sai già che un numero è più piccolo di un altro quando si trova alla sua sinistra sulla retta dei numeri. Teniamo questa regola per tutti i numeri. Tra due numeri sulla retta, quello a sinistra è più piccolo di quello a destra, e quello a destra è più grande. Scriviamo $a < b$ per «$a$ è più piccolo di $b$» e $b > a$ per «$b$ è più grande di $a$». I due enunciati dicono la stessa cosa.

Su un termometro, «a sinistra» diventa «in basso». Una temperatura più bassa è un numero più piccolo, e una temperatura più alta è un numero più grande. La @fig:bz-order mostra $-7$ e $-2$. Il punto $-7$ è a sinistra di $-2$, quindi $-7 < -2$. Leo sbaglia: $-7$ è il numero più piccolo, e martedì era la mattina più fredda.

::: figure fig:bz-order {fig=s10-bz-order width=1}
I numeri $-7$ e $-2$ sulla retta. Il punto $-7$ è a sinistra, quindi $-7 < -2$. I numeri diventano più piccoli man mano che vai a sinistra, e più grandi man mano che vai a destra.
:::

Da questa regola seguono tre fatti che si usano tutti i giorni.

::: proposition prop:bz-order-rules (Tre regole dell'ordine)
1. Ogni numero negativo è più piccolo di 0, e 0 è più piccolo di ogni numero positivo.
2. Ogni numero negativo è più piccolo di ogni numero positivo.
3. Tra due numeri negativi, quello più lontano da 0 è il più piccolo.
:::

::: proof
I numeri negativi stanno a sinistra di 0 e i numeri positivi stanno a destra di 0. Quindi un numero negativo è a sinistra di 0, e 0 è a sinistra di un numero positivo. Questo dà la regola 1. Un numero negativo è a sinistra di 0, e 0 è a sinistra di un numero positivo, quindi il numero negativo è a sinistra del numero positivo. Questo dà la regola 2. Per la regola 3, prendiamo due numeri negativi. Entrambi stanno a sinistra di 0. Quello più lontano da 0 sta più a sinistra, quindi è il più piccolo.
:::

È sulla regola 3 che Leo ha sbagliato. Le cifre di $-7$ ti dicono la sua distanza da 0, cioè 7 unità. Dalla parte negativa, una distanza maggiore da 0 significa un numero più piccolo. Quindi l'ordine dei numeri negativi è l'opposto dell'ordine delle loro cifre: $3 < 7$, ma $-7 < -3$.

Le regole valgono anche per le frazioni e i numeri decimali. La @fig:bz-halves mostra cinque numeri su una retta. Leggendo da sinistra a destra si ottiene
$$-5 < -1.5 < -\frac{1}{2} < 0 < 2.$$

::: figure fig:bz-halves {fig=s10-bz-halves width=1}
I numeri $-5$, $-1.5$, $-\tfrac{1}{2}$, $0$ e $2$ su una retta, da sinistra a destra. Quindi $-5 < -1.5 < -\tfrac{1}{2} < 0 < 2$.
:::

::: example ex:bz-compare (Confrontare due numeri)
1. $-3 < 1$, per la regola 2: un numero negativo è più piccolo di un numero positivo.
2. $0 > -12$, per la regola 1.
3. $-9 < -4$, per la regola 3: $-9$ dista 9 unità da 0 e $-4$ dista solo 4 unità da 0.
4. $-0.8 > -1.2$, per la regola 3: $-0.8$ dista meno di un'unità da 0, e $-1.2$ dista più di un'unità da 0.
:::

::: example ex:bz-compare-non (Un controesempio)
«$-6 > -6.5$» è falso, perché 6 è più piccolo di 6.5? No, l'enunciato è vero. Il numero $-6.5$ è più lontano da 0, quindi sta più a sinistra, e $-6.5 < -6$. Confrontare le cifre dà la risposta sbagliata per i numeri negativi.
:::

## Mettere i numeri in ordine

La @fig:bz-week mostra la temperatura alle 7 del mattino per ogni giorno di una settimana. Le barre sopra la retta sono temperature sopra lo zero, e le barre sotto la retta sono temperature sotto lo zero. Quale giorno è stato il più freddo, e quale il più caldo?

::: figure fig:bz-week {fig=s10-bz-week width=0.9}
La temperatura alle 7 del mattino per ogni giorno di una settimana, in gradi Celsius: $-3$, $-7$, $2$, $0$, $-1$, $4$ e $-5$, da lunedì a domenica. Le barre dei giorni sotto zero scendono verso il basso dalla retta dello 0.
:::

::: example ex:bz-order-list (Mettere in ordine le temperature di una settimana)
Metti in ordine $-3$, $-7$, $2$, $0$, $-1$, $4$, $-5$ dal più piccolo al più grande.

Passo 1. Dividi la lista in tre gruppi. I numeri negativi sono $-3$, $-7$, $-1$, $-5$. Il numero 0 forma un gruppo da solo. I numeri positivi sono $2$ e $4$.

Passo 2. Ordina i numeri negativi. Quello più lontano da 0 viene per primo: $-7 < -5 < -3 < -1$.

Passo 3. Ordina i numeri positivi come prima: $2 < 4$.

Passo 4. Scrivi i gruppi nell'ordine negativo, 0, positivo:
$$-7 < -5 < -3 < -1 < 0 < 2 < 4.$$
La mattina più fredda è stata martedì, con $-7$ °C. La mattina più calda è stata sabato, con $4$ °C.
:::

L'ordine ti dice anche quali numeri interi stanno tra due numeri. La @fig:bz-between mostra i numeri interi tra $-3$ e $4$. Sono $-2, -1, 0, 1, 2, 3$, quindi sono 6. I numeri $-3$ e $4$ stessi non stanno tra $-3$ e $4$. Per contarli senza un disegno, conta i numeri interi negativi in mezzo, poi 0, poi i numeri interi positivi in mezzo: $2 + 1 + 3 = 6$.

::: figure fig:bz-between {fig=s10-bz-between width=1}
I numeri interi tra $-3$ e $4$: i sei punti $-2$, $-1$, $0$, $1$, $2$ e $3$. Gli anelli a $-3$ e $4$ sono gli estremi, che non stanno in mezzo.
:::

::: pitfall pit:bz-digits (Non confrontare le cifre)
«$-7 > -2$ perché $7 > 2$» è l'errore più comune con i numeri negativi. Confronta le distanze da 0, non i numeri. Chiedi invece: quale numero sta più a sinistra sulla retta? Quale temperatura è più fredda? La temperatura più fredda è il numero più piccolo.
:::

::: check chk:bz-order-on-the-line
1. Scrivi $<$ o $>$ tra i numeri: $-8$ e $3$; $-8$ e $-3$; $0$ e $-0.5$; $-\tfrac{1}{4}$ e $-\tfrac{3}{4}$.
2. Metti in ordine dal più piccolo al più grande: $5$, $-6$, $-1.5$, $0$, $-10$, $2.5$.
3. Scrivi tutti i numeri interi tra $-5$ e $2$. Quanti sono?
4. Il punto più basso di un paese è a $-28$ m, e il punto più basso di un altro paese è a $-105$ m. Quale punto è più basso?
:::
