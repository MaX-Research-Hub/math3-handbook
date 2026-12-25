---
title: Vero o falso
source: content/S11-expressions-and-equations/05-balance/01-true-or-false.md
source_hash: "b1c02224"
translator: agent
reviewed_by: ""
---

Leggi queste tre frasi e decidi se ciascuna è vera.

- $7 + 5 = 12$. Questa è vera.
- $3 \cdot 4 = 13$. Questa è falsa, perché $3 \cdot 4$ è $12$.
- $2x + 1 = 7$. Non possiamo ancora dirlo. Dipende dal numero $x$.

La terza frase è vera per alcuni numeri e falsa per altri. La @fig:bal-true-table verifica i numeri da $0$ a $5$. Per ogni numero calcoliamo il [[value-of-expression|valore]] del primo membro, $2x + 1$, e lo confrontiamo con il secondo membro, $7$. I due membri coincidono in una sola colonna: $x = 3$.

::: figure fig:bal-true-table {fig=s11-bal-true-table width=0.75}
I due membri di $2x + 1 = 7$ da $x = 0$ a $5$. La frase è vera nella colonna colorata, $x = 3$, dove entrambi i membri valgono $7$. In tutte le altre colonne è falsa.
:::

## Equazioni e soluzioni

::: definition def:bal-equation (Equazione, incognita e soluzione)
Un'**equazione** è una frase che dice che due [[expression|espressioni]] hanno lo stesso valore. La lettera di cui vogliamo trovare il valore è l'**incognita**. Un numero è una **soluzione** dell'equazione se la frase è vera quando sostituisci il numero all'incognita.
:::

::: lean def:bal-equation
:::

Quindi $3$ è una soluzione di $2x + 1 = 7$, e $4$ non lo è. Diciamo anche che $3$ **risolve** l'equazione. Risolvere un'equazione significa trovare tutte le sue soluzioni.

Quando due numeri non sono uguali, scriviamo il segno $\ne$ e lo leggiamo «non è uguale a». Per esempio, $3 \cdot 4 \ne 13$, e per $x = 4$ i due membri di $2x + 1 = 7$ danno $9 \ne 7$.

::: example ex:bal-equations (Equazioni)
Ogni riga è un'equazione con incognita $x$.

- $x + 4 = 9$. Il numero $5$ è una soluzione, perché $5 + 4 = 9$ è vero. Il numero $4$ non lo è, perché $4 + 4 = 8 \ne 9$.
- $10 = 2x$. Il numero $5$ è una soluzione. Un'equazione può avere l'incognita nel secondo membro.
- $x^2 = 9$. Il numero $3$ è una soluzione, e anche $-3$, perché $(-3)^2 = 9$.
:::

La riga $2x + 1$ non è un'equazione. Non ha il segno «$=$», quindi non dice niente che possa essere vero o falso. È un'espressione: una ricetta per un numero. Un'equazione mette accanto due espressioni e afferma che i loro valori coincidono.

## Provare un numero

Per provare se un numero è una soluzione, calcola ogni membro separatamente e poi confronta. Non scrivere i due membri in un'unica catena.

::: example ex:bal-test (Il numero è una soluzione?)
$4$ è una soluzione di $3x - 2 = x + 6$? E $3$?

Passo 1. Sostituisci $4$ nel primo membro: $3 \cdot (4) - 2 = 10$.

Passo 2. Sostituisci $4$ nel secondo membro: $(4) + 6 = 10$.

Passo 3. Confronta: $10 = 10$, quindi $4$ è una soluzione.

Per $3$: il primo membro è $3 \cdot 3 - 2 = 7$ e il secondo membro è $3 + 6 = 9$. Poiché $7 \ne 9$, il numero $3$ non è una soluzione.
:::

## Che cosa dice il segno «=»

Il segno «$=$» tra due espressioni dice una cosa: che hanno lo stesso valore. È un'affermazione che può essere vera o falsa. Non è un ordine di calcolare e non punta da una domanda a una risposta.

La @fig:bal-equals-chain legge una catena che molti studenti scrivono per calcolare $3 + 4 + 2$. Ogni segno «$=$» confronta le espressioni che ha ai due lati. Il primo segno afferma che $3 + 4$ e $7 + 2$ sono uguali, il che è falso. Con due righe si dice quello che si voleva dire, e ogni segno è vero.

::: figure fig:bal-equals-chain {fig=s11-bal-equals-chain width=0.7}
Sotto ogni espressione c'è il suo valore, e sotto ogni segno «$=$» è indicato se i valori ai suoi lati coincidono. Nella riga singola, il primo segno è falso: $7 \ne 9$. Nelle due righe, ogni segno è vero.
:::

::: pitfall pit:bal-answer-is (Il segno «=» non significa «la risposta è»)
Se leggi «$=$» come «la risposta è», commetti tre tipi di errori. Scrivi catene come $3 + 4 = 7 + 2 = 9$, in cui un segno è falso. Pensi che $8 = 3 + 5$ sia scritto al contrario, ma è vero: entrambi i membri valgono $8$. E nella casella di $8 + 4 = \square + 5$ metti $12$, la «risposta» di $8 + 4$. Nella casella ci vuole $7$, perché allora entrambi i membri valgono $12$. Leggi ogni «$=$» come «ha lo stesso valore di» e controlla che i due membri coincidano.
:::

::: check chk:bal-true-false
1. La frase $15 - 6 = 3 \cdot 3$ è vera?
2. $2$ è una soluzione di $5x - 3 = 2x + 3$? E $1$?
3. Quale numero va nella casella: $6 + 9 = \square + 10$?
4. $x^2 + 1$ è un'equazione?
:::
