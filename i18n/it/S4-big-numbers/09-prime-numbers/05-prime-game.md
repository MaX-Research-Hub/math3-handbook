---
title: "Gioco: Acchiappa il primo"
source: content/S4-big-numbers/09-prime-numbers/05-prime-game.md
source_hash: "30f01a08"
translator: agent
reviewed_by: ""
---

È difficile riconoscere i numeri primi in mezzo agli altri. Questo gioco allena l'occhio. Vi servono due dadi, un tabellone come nella @fig:prime-game e gettoni di due colori.

::: figure fig:prime-game {fig=s4-prime-game width=0.8}
Il tabellone di «Acchiappa il primo»: i numeri che si possono formare con due dadi, da 11 a 66. I due dadi mostrano 3 e 1, quindi il giocatore può formare 13 o 31.
:::

## Come si gioca

Giocatori: 2. Ogni giocatore ha i gettoni di un colore.

1. Al tuo turno, lancia i due dadi. Forma un numero di due cifre: un dado dà la cifra delle decine e l'altro la cifra delle unità. Con 3 e 1 puoi formare 13 o 31.
2. Se riesci a formare un numero primo non ancora coperto, di' perché è primo. Poi mettici sopra un gettone.
3. Se nessuno dei due numeri è primo, o se i numeri primi che puoi formare sono già coperti, perdi il turno.
4. L'altro giocatore controlla la spiegazione. Se il numero non è primo, riprendi il gettone.
5. Quando tutti i numeri primi sul tabellone sono coperti, vince il giocatore con più gettoni.

## Parliamo del gioco

Nella @fig:prime-game i dadi mostrano 3 e 1. Sia 13 che 31 sono primi, quindi il giocatore può scegliere. Quali numeri del tabellone non possono mai essere primi, qualunque sia il lancio? Guarda le colonne dei numeri che finiscono con 2, 4 e 6: sono pari. La colonna di quelli che finiscono con 5 contiene multipli di 5. Quindi i numeri primi possono stare solo nelle colonne di quelli che finiscono con 1 e con 3. Sul tabellone ci sono otto numeri primi: 11, 13, 23, 31, 41, 43, 53 e 61.

::: example ex:prime-game-roll (Un lancio con 2 e 5)
Un giocatore lancia e fa 2 e 5. Può mettere un gettone sul tabellone?

*Risposta.* Può formare 25 o 52. 25 finisce per 5, e $25 = 5 \times 5$. 52 è pari, quindi $52 = 2 \times 26$. Nessuno dei due è primo, quindi perde il turno.
:::

::: pitfall pit:prime-game-33 (Due cifre uguali)
Kim fa 3 e 3 e mette un gettone su 33. Ma $33 = 3 \times 11$. Un numero con due cifre uguali, come 22, 33 o 55, è un multiplo di 11, quindi non è mai primo su questo tabellone. Solo 11 è primo.
:::

::: check chk:prime-game
1. Un giocatore fa 1 e 4. Quali numeri può formare? Quale di questi è primo?
2. Quali lanci non danno nessun numero primo? Fai due esempi.
:::
