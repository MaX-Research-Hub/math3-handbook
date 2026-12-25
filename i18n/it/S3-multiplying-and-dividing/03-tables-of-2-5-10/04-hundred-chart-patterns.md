---
title: Regolarità nella tabella del cento
source: content/S3-multiplying-and-dividing/03-tables-of-2-5-10/04-hundred-chart-patterns.md
source_hash: "80494f74"
translator: agent
reviewed_by: ""
---

Colora i prodotti di una tabellina nella tabella del cento, e vedi una regolarità. La @fig:tab-chart mostra le tre tabelline. In (a), contando di due in due, si colora un quadratino sì e uno no. In (b), contando di cinque in cinque, si colorano due colonne, sotto il 5 e sotto il 10. In (c), contando di dieci in dieci, si colora l'ultima colonna a destra.

::: figure fig:tab-chart {fig=s3-tab-chart width=1}
Le tabelline nella tabella del cento, da 1 a 100: (a) contando di due in due; (b) contando di cinque in cinque; (c) contando di dieci in dieci.
:::

::: proposition prop:tab-last-digits (L'ultima cifra dice tutto)
I prodotti della tabellina del 10 finiscono per 0. Quelli della tabellina del 5 finiscono per 0 o per 5. Quelli della tabellina del 2 finiscono per 0, 2, 4, 6 oppure 8.
:::

::: proof (Perché funziona)
Ogni riga della tabella del cento ha 10 quadratini. Quindi un passo di 10 scende dritto alla riga sotto, e la cifra delle unità resta 0. Un passo di 5 percorre metà riga, così la cifra delle unità fa 5, 0, 5, 0. Un passo di 2 salta un quadratino, così la cifra delle unità fa 2, 4, 6, 8, 0 e poi ricomincia.
:::

::: example ex:tab-is-it-five (Nella tabellina del 5?)
45 è nella tabellina del 5? Finisce per 5, quindi sì: conta di cinque in cinque fino a 45 e fai 9 passi, quindi $9 \times 5 = 45$. 52 è nella tabellina del 5? Finisce per 2, quindi no.
:::

::: pitfall pit:tab-first-digit (Guarda l'ultima cifra)
Ben dice: «27 inizia con 2, quindi è nella tabellina del 2». Ma la prima cifra non dice nulla. Guarda l'ultima cifra: 27 finisce per 7, quindi contando di due in due lo salti: 24, 26, 28.
:::

## Gioco: Tombola delle tabelline

Un gioco per due o più giocatori. Ogni giocatore disegna una cartella con 3 righe di 3 caselle e ci scrive 9 numeri diversi delle tabelline del 2, del 5 e del 10. A turno, lanciate due dadi. Il primo dado indica il numero di passi. Il secondo dado sceglie la tabellina: 1 o 2 vuol dire 2, 3 o 4 vuol dire 5, e 5 o 6 vuol dire 10. Dite il prodotto. Chi lo ha sulla cartella lo segna. Vince chi completa per primo una riga. La @fig:tab-game mostra una cartella e un lancio.

::: figure fig:tab-game {fig=s3-tab-game width=1}
Tombola delle tabelline: (a) il lancio 3 e 5 significa $3 \times 10 = 30$; (b) la cartella di Lan, con il 30 segnato.
:::

::: check chk:tab-patterns
1. Quali di questi numeri sono nella tabellina del 10: 40, 45, 100?
2. Quali di questi numeri sono nella tabellina del 5: 15, 22, 35?
3. 18 è nella tabellina del 2? Conta di due in due per vedere quanti passi fai.
:::
