---
title: Prova e vedrai
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/04-chc-try.md
source_hash: "6de5d06f"
translator: agent
reviewed_by: ""
---

La probabilità del 6 è 1 su 6. Allora il 6 esce una volta ogni 6 lanci? Sam lancia un dado 60 volte e tiene il conto. La @fig:chc-tally mostra i suoi risultati.

::: figure fig:chc-tally {fig=s8-chc-tally width=0.7}
I 60 lanci di dado di Sam. Ogni numero è uscito tra 8 e 12 volte. Una probabilità di 1 su 6 fa pensare a $60 \div 6 = 10$ volte, la linea tratteggiata.
:::

Una probabilità di 1 su 6 fa pensare che ogni numero esca circa $60 \div 6 = 10$ volte. Nessun numero è uscito esattamente 10 volte, tranne il 3 e il 6. Ma tutti i numeri sono vicini a 10. Ecco che cosa vuol dire probabilità: i risultati vanno vicino al numero che la probabilità fa aspettare, ma non sono uguali ogni volta. Più prove fai, più i risultati, visti come parte di tutte le prove, si avvicinano.

::: example ex:chc-coin (Dieci lanci di una moneta)
Mai lancia una moneta 10 volte e ottiene 7 teste. La moneta è truccata? Non si può dire: con soli 10 lanci, 7 teste non sono una cosa rara. La lancia altre 100 volte e ottiene 52 teste. Ora la parte delle teste è vicina a $\frac{1}{2}$, e la moneta sembra a posto.
:::

::: pitfall pit:chc-due (Un risultato non è mai «in ritardo»)
Tom lancia una moneta e ottiene 5 teste di fila. Dice: «Adesso tocca a croce.» Ma la moneta non ha memoria. La probabilità della croce al lancio successivo è ancora 1 su 2.
:::

::: check chk:chc-try
1. Lanci un dado 120 volte. Quante volte ti aspetti che esca un 4?
2. Lanci una moneta 50 volte. Ben dice che devi ottenere esattamente 25 teste. Ha ragione?
3. Uno spinner con 4 parti uguali ha 1 parte blu. Kim lo fa girare 40 volte. Quante volte ti aspetti che esca il blu?
:::
