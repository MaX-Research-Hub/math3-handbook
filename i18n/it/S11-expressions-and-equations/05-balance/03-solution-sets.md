---
title: Insiemi delle soluzioni
source: content/S11-expressions-and-equations/05-balance/03-solution-sets.md
source_hash: "f2319597"
translator: agent
reviewed_by: ""
---

Quali numeri risolvono $x^2 = 9$? Il numero $3$ la risolve, perché $3 \cdot 3 = 9$. Se ti fermi lì, perdi una soluzione. La @fig:bal-square-table elenca i quadrati dei numeri interi da $-4$ a $4$. Il valore $9$ compare due volte: per $x = 3$ e per $x = -3$, perché $(-3) \cdot (-3) = 9$.

::: figure fig:bal-square-table {fig=s11-bal-square-table width=0.75}
I quadrati di $-4$ a $4$. Le due colonne incorniciate sono i numeri il cui quadrato è $9$: $-3$ e $3$.
:::

Un'equazione può avere una soluzione, due, più di due, oppure nessuna. Risolvere un'equazione significa trovare tutte le soluzioni, quindi serve un nome per l'insieme completo.

## L'insieme di tutte le soluzioni

::: definition def:bal-solution-set (Insieme delle soluzioni)
L'**insieme delle soluzioni** di un'equazione è l'insieme di tutte le sue soluzioni. Scriviamo un insieme con le parentesi graffe attorno all'elenco dei suoi elementi.
:::

::: lean def:bal-solution-set
:::

L'insieme delle soluzioni di $2x + 1 = 7$ è $\{3\}$, un insieme con un solo elemento. L'insieme delle soluzioni di $x^2 = 9$ è $\{-3, 3\}$. L'ordine degli elementi tra le graffe non conta, quindi $\{3, -3\}$ è lo stesso insieme.

Un insieme può anche non avere elementi. Lo chiamiamo insieme vuoto e lo scriviamo come $\{\ \}$, una coppia di graffe senza nulla dentro. La @fig:bal-sets mostra quattro insiemi delle soluzioni su quattro rette dei numeri.

::: figure fig:bal-sets {fig=s11-bal-sets width=0.9}
Gli insiemi delle soluzioni di quattro equazioni. I punti segnano le soluzioni. La retta di $x + 1 = x$ non ha punti. La retta di $x + x = 2x$ è segnata per intero, perché ogni numero è una soluzione.
:::

::: example ex:bal-four-sets (Quattro tipi di insieme delle soluzioni)
Passo 1. $x + 2 = 5$. Il numero $3$ è una soluzione, e per qualsiasi altro numero il primo membro non è $5$. L'insieme delle soluzioni è $\{3\}$.

Passo 2. $x^2 = 9$. Le soluzioni sono $3$ e $-3$. L'insieme delle soluzioni è $\{-3, 3\}$.

Passo 3. $x + 1 = x$. Nessun numero è una soluzione. L'insieme delle soluzioni è $\{\ \}$.

Passo 4. $x + x = 2x$. Ogni numero è una soluzione. L'insieme delle soluzioni è l'insieme di tutti i numeri.
:::

L'ultima equazione dice che $x + x$ e $2x$ sono [[equivalent-expressions|espressioni equivalenti]]. Un'equazione i cui due membri sono espressioni equivalenti è vera per ogni numero. Incontrerai di nuovo queste equazioni nel Capitolo 12.

## Dimostrazioni per gli insiemi speciali

Una tabella verifica alcuni numeri. Per essere sicuri che un insieme contenga tutte le soluzioni e nient'altro, abbiamo bisogno di un ragionamento che valga per ogni numero.

::: proposition prop:bal-no-solution (Nessun numero risolve $x + 1 = x$)
L'equazione $x + 1 = x$ ha insieme delle soluzioni $\{\ \}$.
:::

::: proof
Prendiamo un numero qualsiasi $x$. Il primo membro, $x + 1$, è $1$ in più del secondo membro, $x$. Due numeri che differiscono di $1$ non sono uguali. Quindi la frase è falsa per ogni numero, e nessun numero è una soluzione.
:::

::: lean prop:bal-no-solution
:::

La @fig:bal-never mostra i due membri per alcuni numeri. La riga del primo membro è sempre di $1$ più grande della riga del secondo membro. Su una bilancia, il piatto sinistro ha sempre un'unità in più, quindi scende sempre.

::: figure fig:bal-never {fig=s11-bal-never width=0.75}
I due membri di $x + 1 = x$. In ogni colonna il primo membro è $1$ in più del secondo, quindi i due membri non coincidono in nessuna colonna.
:::

::: proposition prop:bal-two-solutions (Le soluzioni di $x^2 = 9$)
L'equazione $x^2 = 9$ ha insieme delle soluzioni $\{-3, 3\}$.
:::

::: proof
Prima di tutto, $3^2 = 9$ e $(-3)^2 = 9$, quindi entrambi i numeri sono soluzioni. Ora dimostriamo che non ci sono altre soluzioni. Prendiamo un numero $x$ maggiore o uguale a $0$. Se $x$ è maggiore di $3$, allora $x \cdot x$ è maggiore di $3 \cdot 3 = 9$. Se $x$ è minore di $3$, allora $x \cdot x$ è minore di $9$. Quindi $3$ è l'unica soluzione maggiore o uguale a $0$. Un numero negativo $x$ ha lo stesso quadrato del numero positivo $-x$. Quindi, se $x$ è una soluzione negativa, $-x$ è una soluzione positiva, che deve essere $3$. Allora $x = -3$.
:::

::: lean prop:bal-two-solutions
:::

::: pitfall pit:bal-one-is-enough (Trova tutte le soluzioni)
Quando trovi una soluzione, il lavoro non è sempre finito. L'equazione $x^2 = 9$ ha due soluzioni, e $3$ è solo una di esse. Prima di fermarti, chiediti: c'è un altro numero che rende vera la frase? Per $x^2 = 9$, prova il numero negativo.
:::

::: pitfall pit:bal-zero-is-not-empty (Nessuna soluzione non è la soluzione $0$)
L'equazione $x + 1 = x$ non ha soluzioni. Il suo insieme delle soluzioni è $\{\ \}$, senza nulla dentro. L'insieme $\{0\}$ è diverso: dice che $0$ è una soluzione. Ma $0 + 1 = 1 \ne 0$, quindi $0$ non è una soluzione. Scrivi $\{\ \}$ oppure di' «nessuna soluzione». Non scrivere $x = 0$.
:::

::: check chk:bal-sets
1. Scrivi l'insieme delle soluzioni di $x + 4 = 4$.
2. Scrivi l'insieme delle soluzioni di $x^2 = 16$.
3. Scrivi l'insieme delle soluzioni di $x - 2 = x$.
4. $\{0\}$ e $\{\ \}$ sono lo stesso insieme? Spiega.
:::
