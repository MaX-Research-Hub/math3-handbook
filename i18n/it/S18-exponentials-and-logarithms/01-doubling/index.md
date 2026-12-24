---
title: "Il riso sulla scacchiera: raddoppiare"
source: content/S18-exponentials-and-logarithms/01-doubling/index.md
source_hash: "3fb7a75d"
translator: agent
reviewed_by: ""
---

Una vecchia storia racconta dell'inventore degli scacchi. Il re amava il gioco e offrì una ricompensa. L'inventore chiese del riso: un chicco sulla prima casella della scacchiera, due chicchi sulla seconda, quattro sulla terza, e su ogni casella il doppio di quanto c'era sulla casella precedente. Il re rise di una richiesta così modesta. Quanto riso c'è sulla scacchiera?

::: figure fig:dbl-opening {fig=s18-dbl-opening width=1}
Il riso sulla scacchiera. (a) Il numero di chicchi sulle prime 16 caselle e sull'ultima casella con $2^{63}$ chicchi. Il colore di una casella è tanto più scuro quante più cifre ha il suo numero di chicchi. (b) I chicchi sulle prime dieci caselle come barre. Ogni barra è alta il doppio della barra precedente.
:::

La prima riga della scacchiera contiene $1 + 2 + 4 + \dots + 128 = 255$ chicchi, meno di una tazza. La seconda riga inizia con 256 chicchi e finisce con 32 768. L'ultima casella da sola contiene più riso di quanto ne produce tutto il mondo in due secoli. All'inizio il raddoppio sembra lento, poi la crescita supera ogni immaginazione. In questo capitolo contiamo il riso esattamente e studiamo quantità che crescono o diminuiscono dello stesso fattore a ogni passo.

::: note {for=teachers}
La @sec:dbl-chessboard conta il riso e dimostra $1 + 2 + \dots + 2^{n-1} = 2^n - 1$ raddoppiando la somma. La @sec:dbl-growth-factor definisce il fattore di crescita e il valore iniziale, e dimostra che rapporti uguali danno la forma $a \cdot b^n$. La @sec:dbl-halving fa lo stesso per il decadimento, e mostra che una quantità che si dimezza scende sotto qualsiasi livello ma non raggiunge mai 0. La @sec:dbl-linear confronta l'addizione con la moltiplicazione e dimostra la disuguaglianza di Bernoulli. La @sec:dbl-back-in-time porta indietro l'orologio con gli esponenti negativi, e finisce con una domanda a cui risponde il Capitolo 2. Tutti gli esponenti in questo capitolo sono numeri interi.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare il valore di una quantità che raddoppia, e la somma $1 + 2 + 4 + \dots + 2^{n-1}$;
2. riconoscere crescita e decadimento esponenziale in una tabella, dai rapporti uguali, e scrivere la regola $a \cdot b^n$;
3. trasformare un aumento o una diminuzione percentuale in un fattore di crescita o in un fattore di decadimento;
4. dimostrare che una quantità che cresce per un fattore fisso $b > 1$ supera qualsiasi quantità che cresce per una quantità fissa;
5. usare esponenti negativi per il passato, e cambiare la lunghezza di un passo.

## Che cosa ti serve

Da S15, Capitolo 1, servono le potenze con esponente intero e le loro proprietà (@thm:exp-laws-integers), e la notazione scientifica. Da S9, Capitoli 7 e 8, servono il moltiplicatore di una variazione percentuale e l'interesse composto. Da S14 servono le funzioni lineari e i loro grafici.
