---
title: Una casella per un numero
source: content/S8-patterns-rules-and-data/07-missing-number/01-mbx-box.md
source_hash: "a5739eb4"
translator: agent
reviewed_by: ""
---

La frase di Ben $\square + 7 = 15$ ha il segno di uguale, quindi dice che due cose sono lo stesso numero. Una frase così è un'equazione. La casella sta per un numero che non conosci ancora: l'incognita. Per risolvere l'equazione, trovi il numero che rende vera la frase.

Conosci le caselle a un passo dalla Sezione 1, Sezione 2 e Sezione 3. Pensa alle parti e al tutto (@sec:find-a-part). In $\square + 7 = 15$, il tutto è 15 e una parte è 7. Quindi la casella è l'altra parte: $15 - 7 = 8$. La @fig:mbx-box mostra una barra per ognuno dei quattro tipi di casella con un passo.

::: figure fig:mbx-box {fig=s8-mbx-box width=1}
Una barra per ogni tipo di casella. (a) La casella e 7 formano 15. (b) Togli 4 dalla casella e restano 9: la casella è il tutto. (c) 4 caselle uguali formano 28. (d) La casella divisa in 3 parti uguali dà 6 in ogni parte.
:::

::: proposition prop:mbx-one-step (Annulla un passo)
Per trovare la casella, fai il passo opposto dall'altro lato:

- se $\square + a = b$, allora $\square = b - a$;
- se $\square - a = b$, allora $\square = b + a$;
- se $a \times \square = b$, allora $\square = b \div a$;
- se $\square \div a = b$, allora $\square = b \times a$.
:::

::: proof (Perché funziona)
Guarda le barre. In (a), 15 è il tutto e la casella è una parte, quindi togli l'altra parte. In (b), la casella è il tutto e le sue parti sono 9 e 4, quindi sommale. In (c), 28 è diviso in 4 parti uguali e la casella è una parte, quindi dividi per 4. In (d), la casella è divisa in 3 parti uguali di 6, quindi la casella è 3 volte 6.
:::

La casella può essere anche una lettera (@sec:ltr-number). L'equazione $n + 7 = 15$ dice la stessa cosa di $\square + 7 = 15$, e $n = 8$. Una lettera è comoda quando le incognite sono più di una, o quando l'incognita sta in una regola.

::: example ex:mbx-four (Quattro caselle)
(a) $\square + 26 = 40$, quindi $\square = 40 - 26 = 14$. (b) $\square - 15 = 27$, quindi $\square = 27 + 15 = 42$. (c) $6 \times \square = 54$, quindi $\square = 54 \div 6 = 9$. (d) $\square \div 5 = 7$, quindi $\square = 7 \times 5 = 35$. Per controllare, metti il numero nella casella: $14 + 26 = 40$, $42 - 15 = 27$, $6 \times 9 = 54$ e $35 \div 5 = 7$.
:::

::: pitfall pit:mbx-answer-sign (Il segno di uguale non significa «la risposta è»)
Per $8 + 4 = \square + 5$, Ben scrive 12 nella casella. Ma il segno di uguale dice che i due lati sono lo stesso numero. Il lato sinistro è 12, quindi $\square + 5$ deve essere 12, e la casella è 7. Le due barre della @fig:mbx-equal sono lunghe uguali.
:::

::: figure fig:mbx-equal {fig=s8-mbx-equal width=0.58}
Le barre di $8 + 4$ e di $\square + 5$ sono lunghe 12 tutte e due. Quindi la casella è 7.
:::

::: check chk:mbx-box
1. Trova la casella. (a) $\square + 18 = 50$ (b) $\square - 9 = 23$ (c) $7 \times \square = 63$ (d) $\square \div 4 = 12$
2. Trova la casella: $6 + 9 = \square + 10$.
3. Trova $n$: $n - 25 = 75$.
:::
