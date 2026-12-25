---
title: Le calcolatrici e l'ordine delle operazioni
source: content/S4-big-numbers/07-which-comes-first/05-ord-calculators.md
source_hash: "e49919c6"
translator: agent
reviewed_by: ""
---

Non tutte le calcolatrici rispettano l'ordine delle operazioni. In questa sezione impari a mettere alla prova una calcolatrice, e poi c'è un gioco.

## Due calcolatrici

Lan e Kim hanno ciascuna una calcolatrice. Tutte e due premono gli stessi tasti: 5, $+$, 3, $\times$, 4 e $=$. La calcolatrice di Lan mostra 32. La calcolatrice di Kim mostra 17.

La calcolatrice di Lan è una calcolatrice semplice. Fa ogni operazione appena premi il segno successivo. Quando Lan preme $\times$, calcola $5 + 3 = 8$. Quando preme $=$, calcola $8 \times 4 = 32$. Quindi va sempre da sinistra a destra, come ha fatto Lan all'inizio del capitolo.

La calcolatrice di Kim aspetta. Tiene $5 +$ in memoria, calcola prima $3 \times 4 = 12$, e poi aggiunge 5. Quindi segue l'ordine delle operazioni. Molte calcolatrici sui telefoni e sui computer seguono l'ordine. Alcune calcolatrici piccole non lo fanno.

::: example ex:ord-test (Prova la tua calcolatrice)
Come puoi scoprire se una calcolatrice segue l'ordine delle operazioni?

*Risposta.* Premi 2, $+$, 3, $\times$, 4 e $=$. L'ordine delle operazioni dà $2 + 12 = 14$. Andando da sinistra a destra, la calcolatrice fa $5 \times 4 = 20$. Quindi se mostra 14, segue l'ordine. Se mostra 20, va da sinistra a destra.
:::

## Usare bene una calcolatrice semplice

Puoi comunque usare una calcolatrice semplice per $5 + 3 \times 4$. Premi i tasti nell'ordine dei passaggi, non nell'ordine dell'espressione. Fai prima il prodotto: premi 3, $\times$, 4, $+$, 5 e $=$. La calcolatrice calcola $12 + 5 = 17$. Questo funziona perché puoi aggiungere 5 prima o dopo il prodotto. La somma è la stessa.

Per $50 - 3 \times 8$, calcola prima $3 \times 8 = 24$, e scrivilo. Poi premi 50, $-$, 24 e $=$.

::: pitfall pit:ord-trust (Controlla lo schermo)
Ben digita $7 + 6 \times 5$ su una calcolatrice semplice e ottiene 65. Scrive 65 come risposta. Ma il valore è $7 + 30 = 37$. Una calcolatrice fa quello che le dici con i tasti, e nient'altro. Prima di usarne una, stima la risposta: $6 \times 5$ fa 30, e 7 in più è meno di 40. Quindi 65 è troppo grande, e capisci che qualcosa non va.
:::

## Gioco: Tre dadi

Giocatori: 2. Vi servono tre dadi, una matita e un foglio per ogni giocatore, e un tabellone con i numeri da 1 a 30 in 5 righe di 6. Ogni giocatore ha i gettoni di un colore. La @fig:s4-ord-game mostra il tabellone nel mezzo di una partita.

::: figure fig:s4-ord-game {fig=s4-ord-game width=1}
Il gioco Tre dadi. (a) I dadi mostrano 2, 3 e 5. (b) Il tabellone. I cerchi colorati sono i numeri di un giocatore, e gli anelli spessi quelli dell'altro. I quadrati colorati sono numeri che si possono formare con 2, 3 e 5.
:::

1. Al tuo turno, lancia i tre dadi.
2. Scrivi un'espressione con i tre numeri. Usa ogni numero una volta sola. Metti un segno $+$, $-$ o $\times$ tra due numeri. Puoi usare lo stesso segno due volte, e puoi usare le parentesi.
3. Calcola il suo valore. Se è sul tabellone ed è libero, mettici sopra un tuo gettone.
4. L'altro giocatore controlla il valore con l'ordine delle operazioni. Se è sbagliato, riprendi il tuo gettone.
5. Vince chi per primo mette in fila 4 gettoni, in orizzontale, in verticale o in diagonale.

Per esempio, i dadi nella @fig:s4-ord-game mostrano 2, 3 e 5. Puoi formare $(2 + 3) \times 5 = 25$, $2 + 3 \times 5 = 17$, $2 \times 3 + 5 = 11$, $2 \times (3 + 5) = 16$, $3 \times 5 - 2 = 13$ oppure $2 \times 5 - 3 = 7$. Scegli il numero che ti aiuta di più, o uno che blocca la fila dell'altro.

::: check chk:ord-calculators
1. Su una calcolatrice semplice premi i tasti 4, $+$, 6, $\times$, 2 e $=$. Che cosa mostra? Qual è il valore di $4 + 6 \times 2$?
2. In che ordine puoi premere i tasti di una calcolatrice semplice per trovare $9 + 4 \times 7$?
3. I dadi mostrano 1, 4 e 6. Scrivi un'espressione con valore 25 e una con valore 10.
:::
