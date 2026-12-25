---
title: Vincere ragionando all'indietro
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/05-pzr-backwards.md
source_hash: "597fb991"
translator: agent
reviewed_by: ""
---

Due giocatori contano da 1 fino a 21. Giocano a turno, e a ogni turno un giocatore dice i prossimi 1, 2 o 3 numeri. Chi dice 21 vince. Per esempio, Kim dice «1, 2», Ben dice «3», Kim dice «4, 5, 6» e così via.

C'è un modo per vincere sempre? Parti dalla fine. Vuoi dire 21. Allora prima devi dire 17. Qualunque cosa dica Ben dopo 17, si ferma a 18, 19 o 20, e tu puoi contare fino a 21. Allo stesso modo, prima di 17 devi dire 13, e prima ancora 9, 5 e 1, come nella @fig:pzr-track.

::: figure fig:pzr-track {fig=s8-pzr-track width=0.95}
I numeri da 1 a 21. I numeri vincenti 1, 5, 9, 13, 17 e 21 distano 4 l'uno dall'altro.
:::

::: proposition prop:pzr-four (I numeri vincenti)
Nel gioco del 21 con 1, 2 o 3 numeri per turno, i numeri vincenti sono 1, 5, 9, 13, 17 e 21. Sono i numeri $4 \times n + 1$. Il primo giocatore dice 1 e vince.
:::

::: proof
In due turni, uno di Ben e uno tuo, si possono sempre dire 4 numeri. Se Ben dice 1 numero, tu ne dici 3. Se ne dice 2, tu ne dici 2. Se ne dice 3, tu ne dici 1. Quindi da un numero vincente puoi sempre arrivare al prossimo, 4 più avanti, e così fino a 21.
:::

::: example ex:pzr-twenty (Il gioco del 20)
Cambia il traguardo: ora è 20. Ragiona all'indietro a passi di 4: 20, 16, 12, 8 e 4. Il primo giocatore non può dire 4, perché con 1, 2 o 3 numeri si ferma a 1, 2 o 3. Quindi il secondo giocatore dice 4 e vince.
:::

::: pitfall pit:pzr-late (Aspettare la fine)
Ben gioca a caso e cerca di vincere solo vicino al 21. Ma quando Kim dice 17, Ben ha già perso. Prepara il gioco partendo dalla fine, non dall'inizio.
:::

::: check chk:pzr-backwards
1. Kim dice 13. Ben dice «14, 15». Che cosa dice Kim?
2. Nel gioco del 21 con 1 o 2 numeri per turno, quali sono i numeri vincenti?
3. Nel gioco del 30 con 1, 2 o 3 numeri per turno, devi giocare per primo o per secondo? Che cosa dici?
:::

## Gioco: Di' 21

Per 2 giocatori. Contate a turno partendo da 1, con 1, 2 o 3 numeri per turno. Chi dice 21 vince.

Gioca qualche partita con un amico che non conosce la regola. Poi cambia il gioco: conta fino a 30, oppure di' da 1 a 4 numeri per turno. Trova i nuovi numeri vincenti ragionando all'indietro prima di giocare.
