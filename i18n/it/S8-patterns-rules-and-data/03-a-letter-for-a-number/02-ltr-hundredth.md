---
title: Il passo numero 100
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/02-ltr-hundredth.md
source_hash: "c4e18cef"
translator: agent
reviewed_by: ""
---

Ora Kim può rispondere alla maestra. La fila ha 100 quadrati, quindi il numero del passo è 100. Kim mette 100 al posto di $n$, come nella @fig:ltr-swap.

::: figure fig:ltr-swap {fig=s8-ltr-swap width=1}
Per usare la regola, togli la lettera $n$ e metti al suo posto il numero del passo.
:::

$$3 \times n + 1 \quad\text{con } n = 100: \quad 3 \times 100 + 1 = 300 + 1 = 301.$$

La classe deve comprare 301 stecchini. Mettere un numero al posto di una lettera e fare i conti si dice calcolare la regola per quel numero.

::: example ex:ltr-step-fifty (Il passo 50 delle croci)
La regola delle croci è $4 \times n + 1$. Con $n = 50$: $4 \times 50 + 1 = 200 + 1 = 201$ tessere.
:::

::: example ex:ltr-table (Una tabella da una regola)
La regola $5 \times n + 2$ dà un elenco. Con $n = 1$: $5 + 2 = 7$. Con $n = 2$: $10 + 2 = 12$. Con $n = 3$: $15 + 2 = 17$. L'elenco è 7, 12, 17 e sale di 5 alla volta.
:::

Una regola con una lettera ha più di un'operazione, quindi l'ordine è importante. La @fig:ltr-order mostra l'ordine per $3 \times n + 1$: prima moltiplichi il numero del passo per 3, poi aggiungi 1. È l'ordine che hai imparato in S4: prima moltiplicazioni e divisioni, poi addizioni e sottrazioni.

::: figure fig:ltr-order {fig=s8-ltr-order width=1}
L'ordine della regola $3 \times n + 1$. Il numero del passo entra, viene moltiplicato per 3 e poi si aggiunge 1.
:::

::: pitfall pit:ltr-order (Sommare prima)
Ben calcola $3 \times n + 1$ con $n = 100$ come $3 \times 101 = 303$. Ha sommato prima. Bisogna moltiplicare prima: $3 \times 100 = 300$, poi $300 + 1 = 301$. Controlla con un passo piccolo che puoi contare: con $n = 1$, la regola deve dare 4 stecchini, non 6.
:::

::: example ex:ltr-two-sizes (Due regole, un passo)
Al passo 100, gli angoli di Kim hanno $2 \times 100 + 1 = 201$ punti, e le croci di Lan hanno $4 \times 100 + 1 = 401$ tessere. Le croci crescono più in fretta, perché hanno 4 bracci e gli angoli ne hanno 2.
:::

::: check chk:ltr-hundredth
1. Calcola $6 \times n + 3$ con $n = 10$ e con $n = 100$.
2. Calcola $2 \times n + 5$ con $n = 1$, 2, 3 e 4. Di quanto sale l'elenco?
3. Lan calcola $4 \times n + 1$ con $n = 20$ e ottiene 84. Che cosa ha sbagliato? Qual è il risultato giusto?
:::
