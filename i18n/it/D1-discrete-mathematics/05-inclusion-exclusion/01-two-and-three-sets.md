---
title: Due e tre insiemi
source: content/D1-discrete-mathematics/05-inclusion-exclusion/01-two-and-three-sets.md
source_hash: "59042c1e"
translator: agent
reviewed_by: ""
---

La regola della somma del Capitolo 1 conta un'unione di insiemi disgiunti: $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert$ quando $A \cap B = \varnothing$. Quando gli insiemi si sovrappongono, la somma $\lvert A \rvert + \lvert B \rvert$ conta due volte ogni elemento di $A \cap B$, una volta in $A$ e una volta in $B$. Questa sezione corregge la somma per due insiemi e poi per tre.

## Due insiemi

::: proposition prop:ie-two-sets (Due insiemi)
Siano $A$ e $B$ due insiemi finiti. Allora
$$ \lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert . $$ {#eq:ie-two}
:::

::: proof
L'unione $A \cup B$ è l'unione disgiunta di $A$ e $B \setminus A$, quindi $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \setminus A \rvert$ per il @thm:sum-rule. L'insieme $B$ è l'unione disgiunta di $B \setminus A$ e $A \cap B$, quindi $\lvert B \rvert = \lvert B \setminus A \rvert + \lvert A \cap B \rvert$. Sostituisci $\lvert B \setminus A \rvert$ dalla seconda equazione nella prima.
:::

::: lean prop:ie-two-sets
:::

Spesso il problema chiede gli elementi esterni a entrambi gli insiemi. Sia $U$ un insieme finito che contiene $A$ e $B$; lo chiamiamo universo. Gli elementi di $U$ che non appartengono né ad $A$ né a $B$ formano il complementare di $A \cup B$ in $U$, quindi il loro numero è
$$ \lvert U \rvert - \lvert A \rvert - \lvert B \rvert + \lvert A \cap B \rvert . $$ {#eq:ie-two-none}
Nella @fig:ie-venn-two questo dà $30 - 18 - 15 + 8 = 5$.

::: example ex:ie-two-or-three (Divisibili per 2 o per 3)
Quanti sono i numeri $1, 2, \dots, 100$ divisibili per 2 o per 3? Per un intero positivo $d$, i multipli di $d$ in $[N]$ sono $d, 2d, \dots, qd$ con $qd \le N < (q + 1) d$, quindi ce ne sono $\lfloor N / d \rfloor$, dove $\lfloor x \rfloor$ è il più grande intero non superiore a $x$. Sia $A$ l'insieme dei multipli di 2 in $[100]$ e $B$ l'insieme dei multipli di 3. Un numero appartiene ad $A \cap B$ quando sia 2 sia 3 lo dividono, cioè quando 6 lo divide. Quindi
$$ \lvert A \cup B \rvert = \lfloor 100/2 \rfloor + \lfloor 100/3 \rfloor - \lfloor 100/6 \rfloor = 50 + 33 - 16 = 67 , $$
e $100 - 67 = 33$ numeri non sono divisibili per nessuno dei due.
:::

## Tre insiemi

Per tre insiemi $A$, $B$, $C$ la somma $\lvert A \rvert + \lvert B \rvert + \lvert C \rvert$ conta due volte un elemento che appartiene esattamente a due insiemi e tre volte un elemento che appartiene a tutti e tre. Sottrarre le tre intersezioni a due a due sistema il primo caso, ma toglie tre volte il secondo, che va quindi riaggiunto una volta.

::: proposition prop:ie-three-sets (Tre insiemi)
Siano $A$, $B$ e $C$ tre insiemi finiti. Allora
$$ \lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert . $$ {#eq:ie-three}
:::

::: proof
Applica l'@eq:ie-two ai due insiemi $A \cup B$ e $C$:
$$ \lvert A \cup B \cup C \rvert = \lvert A \cup B \rvert + \lvert C \rvert - \lvert (A \cup B) \cap C \rvert . $$
Il primo termine è $\lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ per l'@eq:ie-two. L'intersezione $(A \cup B) \cap C$ è l'unione di $A \cap C$ e $B \cap C$, e l'intersezione di questi due è $A \cap B \cap C$. Quindi l'@eq:ie-two dà $\lvert (A \cup B) \cap C \rvert = \lvert A \cap C \rvert + \lvert B \cap C \rvert - \lvert A \cap B \cap C \rvert$. Combina i due risultati.
:::

::: lean prop:ie-three-sets
:::

Una seconda dimostrazione guarda le regioni del diagramma, come nella @fig:ie-venn-three. Ogni elemento di $A \cup B \cup C$ appartiene esattamente a una delle sette regioni, e il secondo membro dell'@eq:ie-three conta gli elementi di ogni regione esattamente una volta.

::: figure fig:ie-venn-three {fig=d1-venn-three width=0.7}
Le sette regioni di tre insiemi e quante volte il secondo membro dell'@eq:ie-three conta un elemento di ciascuna. Un elemento in un solo insieme è contato una volta; in due insiemi, due volte dai singoli insiemi e una volta dalle coppie; in tutti e tre, tre volte, poi tre sottrazioni, poi un'addizione.
:::

::: example ex:ie-none-of-three (Nessuno di 2, 3, 5)
Quanti sono i numeri $1, \dots, 100$ divisibili per nessuno tra 2, 3 e 5? Siano $A$, $B$, $C$ i multipli di 2, 3 e 5 in $[100]$. Un numero divisibile per due di questi primi è divisibile per il loro prodotto, quindi le intersezioni a due a due sono i multipli di 6, 10 e 15, e l'intersezione tripla è l'insieme dei multipli di 30. Per l'@eq:ie-three,
$$ \lvert A \cup B \cup C \rvert = (50 + 33 + 20) - (16 + 10 + 6) + 3 = 74 , $$
e $100 - 74 = 26$ numeri non sono divisibili per nessuno dei tre.
:::

::: pitfall pit:ie-intersections (Calcola le intersezioni con attenzione)
I multipli comuni di 4 e di 6 sono i multipli di 12, il [[least-common-multiple|minimo comune multiplo]], non i multipli di $4 \cdot 6 = 24$. Per esempio 12 è multiplo sia di 4 sia di 6. Il prodotto funziona per 2, 3 e 5 nell'@ex:ie-none-of-three perché non hanno fattori comuni. In generale, scrivi che cosa deve soddisfare un elemento dell'intersezione e conta direttamente quell'insieme.
:::

::: check chk:ie-two-three
1. In un gruppo di 40 persone, 25 amano il tè, 20 amano il caffè e 10 amano entrambi. Quante non amano nessuno dei due?
2. Quanti sono i numeri $1, \dots, 60$ divisibili per 4 o per 6?
3. Tre insiemi hanno $\lvert A \rvert = \lvert B \rvert = \lvert C \rvert = 10$, ogni intersezione a due a due ha 4 elementi, e $\lvert A \cap B \cap C \rvert = 2$. Trova $\lvert A \cup B \cup C \rvert$.
:::
