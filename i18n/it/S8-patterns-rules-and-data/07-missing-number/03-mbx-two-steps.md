---
title: Annullare due passi
source: content/S8-patterns-rules-and-data/07-missing-number/03-mbx-two-steps.md
source_hash: "37f15b9d"
translator: agent
reviewed_by: ""
---

Kim scrive $3 \times \square + 4 = 19$. Per ottenere il lato sinistro si parte dalla casella, si moltiplica per 3 e poi si aggiunge 4. Nel Capitolo 4 hai fatto funzionare una macchina al contrario (@sec:iro-backwards). Ecco un altro modo di vederlo. Ogni passo avvolge la casella in un foglio di carta, come nella @fig:mbx-wrap. Il passo «$\times 3$» è stato messo per primo, quindi è dentro. Il passo «$+ 4$» è stato messo per ultimo, quindi è fuori. Per scartare la casella, togli prima il foglio di fuori.

::: figure fig:mbx-wrap {fig=s8-mbx-wrap width=1}
A sinistra: la casella è avvolta in «$\times 3$», poi in «$+ 4$», e il pacco intero è 19. A destra: scarti il pacco cominciando da fuori. Annulla «$+ 4$»: $19 - 4 = 15$. Annulla «$\times 3$»: $15 \div 3 = 5$.
:::

Annulla «$+ 4$»: $19 - 4 = 15$, quindi $3 \times \square = 15$. Annulla «$\times 3$»: $15 \div 3 = 5$. La casella è 5. Controlla: $3 \times 5 + 4 = 15 + 4 = 19$. Ogni passo mantiene la bilancia in equilibrio (@prop:mbx-level): prima togli 4 da entrambi i lati, poi dividi entrambi i lati per 3.

::: proposition prop:mbx-one-answer (Va bene un numero solo)
Nell'equazione $a \times \square + b = c$, con $a$ diverso da 0, nella casella va bene un numero solo.
:::

::: proof (Perché funziona)
Metti un numero più grande nella casella. Allora $a \times \square$ è più grande, e anche $a \times \square + b$ lo è. Quindi due numeri diversi nella casella danno due risultati diversi, e solo uno può essere $c$. Quando hai trovato un numero che va bene, non ce ne sono altri da cercare.
:::

::: example ex:mbx-add-back (L'ultimo passo è una sottrazione)
$\square \times 4 - 6 = 30$. L'ultimo passo è stato «$- 6$», quindi annullalo per primo: $30 + 6 = 36$. Poi annulla «$\times 4$»: $36 \div 4 = 9$. Controlla: $9 \times 4 - 6 = 36 - 6 = 30$.
:::

::: example ex:mbx-halve (Il primo passo è una divisione)
$\square \div 2 + 7 = 15$. Annulla «$+ 7$»: $15 - 7 = 8$. Annulla «$\div 2$»: $8 \times 2 = 16$. Controlla: $16 \div 2 + 7 = 8 + 7 = 15$.
:::

::: example ex:mbx-tiles (Con una lettera)
Una regolarità di tessere ha la regola $4n + 2$. Quale passo ha 50 tessere? Risolvi $4n + 2 = 50$. Annulla «$+ 2$»: $50 - 2 = 48$. Annulla «$\times 4$»: $48 \div 4 = 12$. Il passo 12 ha 50 tessere. Controlla: $4 \times 12 + 2 = 50$.
:::

::: pitfall pit:mbx-same-step (Annullare con lo stesso passo)
Per $\square - 8 = 12$, Ben toglie di nuovo 8 e ottiene 4. Controlla: $4 - 8$ non è 12, quindi 4 è sbagliato. Annulla «togli 8» con il passo opposto, «aggiungi 8»: $12 + 8 = 20$. Controlla: $20 - 8 = 12$.
:::

::: check chk:mbx-two-steps
1. Trova la casella. (a) $5 \times \square + 3 = 38$ (b) $\square \times 6 - 4 = 32$ (c) $\square \div 3 + 2 = 9$
2. Quale passo della regolarità $5n + 1$ ha 76 tessere?
3. Ben dice che nella casella di $3 \times \square + 4 = 19$ vanno bene sia 5 sia 6. Può avere ragione? Spiega.
:::
