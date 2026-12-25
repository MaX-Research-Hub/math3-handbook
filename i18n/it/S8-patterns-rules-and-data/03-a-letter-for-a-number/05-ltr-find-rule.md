---
title: Trova la regola di un elenco
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/05-ltr-find-rule.md
source_hash: "2ba89ff6"
translator: agent
reviewed_by: ""
---

A volte hai solo l'elenco di una regolarità, senza figura. Riesci a trovare la regola generale? Guarda l'elenco 7, 10, 13, 16. Sale di 3 alla volta, quindi nella regola c'è $3n$: l'elenco cresce di 3 a ogni passo, come la tabellina del 3.

Ora confronta l'elenco con la tabellina del 3:

| passo $n$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $3n$ | 3 | 6 | 9 | 12 |
| elenco | 7 | 10 | 13 | 16 |

Ogni numero dell'elenco è 4 in più di $3n$. Quindi la regola generale è $3n + 4$.

La @fig:ltr-back mostra un altro modo per trovare il 4. Fai un salto indietro dal primo numero: $7 - 3 = 4$. Questo è il numero al passo 0, cioè la parte che resta fissa.

::: figure fig:ltr-back {fig=s8-ltr-back width=1}
L'elenco 7, 10, 13, 16 su una linea dei numeri, con salti di 3. Un salto indietro da 7 dà 4: il numero al passo 0.
:::

::: proposition prop:ltr-rule (La regola di un elenco a salti uguali)
Un elenco parte da $a$ e cresce di $d$ a ogni passo. Allora il numero al passo $n$ è $dn + (a - d)$.
:::

::: proof (Perché funziona)
Fai un salto indietro dal primo numero: il passo 0 ha $a - d$. Per arrivare al passo $n$ dal passo 0 fai $n$ salti di $d$, che danno $dn$. Quindi il passo $n$ ha $dn + (a - d)$.
:::

::: example ex:ltr-crosses-list (Dall'elenco delle croci)
Le croci danno 5, 9, 13, 17. Il salto è 4, e un salto indietro da 5 è 1. La regola è $4n + 1$, la stessa regola trovata dalla figura nella @sec:ltr-words.
:::

::: example ex:ltr-jump-two (Un salto di 2)
L'elenco 11, 13, 15, 17 sale di 2. Un salto indietro da 11 è 9. La regola è $2n + 9$. Controlla con $n = 3$: $6 + 9 = 15$. È giusto.
:::

::: pitfall pit:ltr-start (Il primo numero non è la parte che resta)
Per l'elenco 5, 9, 13, Ben scrive $4n + 5$. Controlla con $n = 1$: $4 + 5 = 9$, ma il passo 1 è 5. La parte che resta è il numero al passo 0, un salto indietro dal primo numero: $5 - 4 = 1$. La regola è $4n + 1$.
:::

Controlla sempre una regola con $n = 1$ e $n = 2$. Se dà i primi due numeri dell'elenco e i salti sono giusti, dà tutto l'elenco.

::: check chk:ltr-find-rule
1. Trova la regola generale di 9, 14, 19, 24. Usala per trovare il passo 100.
2. Trova la regola generale di 3, 5, 7, 9.
3. Un elenco ha la regola $6n + 2$. Il 50 è nell'elenco? Il 60?
:::
