---
title: Regole nella vita di tutti i giorni
source: content/S8-patterns-rules-and-data/04-input-rule-output/05-iro-world.md
source_hash: "ce443437"
translator: agent
reviewed_by: ""
---

Molti prezzi seguono una regola con due passi. Un taxi nella città di Lan costa 3 alla partenza e 2 per ogni chilometro. La @fig:iro-taxi mostra i prezzi.

::: figure fig:iro-taxi {fig=s8-iro-taxi width=1}
I prezzi del taxi: 3 alla partenza e 2 per ogni chilometro. L'entrata è il numero di chilometri, l'uscita è il prezzo.
:::

La regola è «$\times 2$, poi $+ 3$», oppure $2k + 3$ dove $k$ è il numero di chilometri. Una corsa di 4 km costa $2 \times 4 + 3 = 11$. Una corsa di 10 km costa 23.

::: example ex:iro-taxi-back (Quanta strada ha fatto?)
Kim ha pagato 19 per una corsa in taxi. Fai funzionare la regola al contrario: $19 - 3 = 16$, e $16 \div 2 = 8$. Ha fatto 8 km.
:::

::: example ex:iro-cook (Tempo di cottura)
Una ricetta dice: cuoci un pollo per 40 minuti per ogni chilogrammo, poi aggiungi 20 minuti. La regola è «$\times 40$, poi $+ 20$». Un pollo di 2 kg cuoce per $80 + 20 = 100$ minuti.
:::

::: pitfall pit:iro-start (Dimenticare il prezzo di partenza)
Ben dice: «1 km costa 2, quindi 5 km costano 10». Ha dimenticato i 3 della partenza. Una corsa di 5 km costa $10 + 3 = 13$.
:::

## Gioco: Indovina la mia regola

Ti servono carta e una matita, e due giocatori o due squadre.

1. Chi crea la regola scrive una regola segreta con uno o due passi, per esempio «$\times 3$, poi $- 1$», e la nasconde.
2. Chi indovina dice un'entrata. Chi crea la regola scrive l'entrata e la sua uscita in una tabella, come nella @fig:iro-game.
3. Chi indovina può chiedere altre entrate. Quando è pronto, dice una regola.
4. Per verificare, chi crea la regola dà una nuova entrata e chi indovina deve dire l'uscita. Se ha ragione, vince il turno. Meno entrate chiede, meglio è.
5. Cambiate i ruoli e giocate di nuovo.

::: figure fig:iro-game {fig=s8-iro-game width=1}
Un turno di «Indovina la mia regola». Kim ha chiesto le entrate 1, 2 e 5. Qual è la regola? Qual è l'uscita per 10?
:::

::: check chk:iro-world
1. Nel gioco della @fig:iro-game, qual è la regola? Qual è l'uscita per 10?
2. Una piscina costa 10 per l'iscrizione e 5 per ogni volta che ci vai. Scrivi la regola e trova il costo di 6 volte.
3. Una corsa in taxi di Lan è costata 27. Quanti km era lunga?
:::
