---
title: Macchine dei numeri
source: content/S8-patterns-rules-and-data/04-input-rule-output/01-iro-machines.md
source_hash: "7e4a692c"
translator: agent
reviewed_by: ""
---

Una macchina dei numeri ha una regola scritta sopra. Tu metti dentro un numero, la macchina usa la sua regola, e un numero esce. Il numero che entra è l'entrata, e il numero che esce è l'uscita. La @fig:iro-one mostra due macchine.

::: figure fig:iro-one {fig=s8-iro-one width=1}
Due macchine dei numeri. (a) La regola è «moltiplica per 4»: entra 5 ed esce 20. (b) La regola è «aggiungi 7»: entra 5 ed esce 12.
:::

::: example ex:iro-one-step (Un passo)
La macchina «$\times 4$» trasforma 5 in 20, 9 in 36 e 0 in 0. La macchina «$+ 7$» trasforma 5 in 12, 9 in 16 e 0 in 7.
:::

Una macchina può avere due passi. L'uscita del primo passo va dritta nel secondo passo. Nella @fig:iro-two (a), il primo passo moltiplica per 2 e il secondo passo aggiunge 1. Con l'entrata 3, il primo passo dà 6 e il secondo passo dà 7.

::: figure fig:iro-two {fig=s8-iro-two width=1}
Due macchine con gli stessi due passi in ordine diverso. (a) Moltiplica per 2, poi aggiungi 1: 3 dà 7. (b) Aggiungi 1, poi moltiplica per 2: 3 dà 8.
:::

::: example ex:iro-rule-letter (Una macchina e una regola con una lettera)
La macchina «$\times 2$, poi $+ 1$» fa la stessa cosa della regola $2n + 1$ del Capitolo 3. Con l'entrata $n$, il primo passo dà $2n$, e il secondo passo dà $2n + 1$.
:::

::: pitfall pit:iro-order (L'ordine dei passi)
Nella @fig:iro-two le due macchine hanno gli stessi passi, ma in ordine diverso, e danno uscite diverse: 7 e 8. Fai sempre i passi nell'ordine della macchina, da sinistra a destra.
:::

::: example ex:iro-every-input (Un'uscita per ogni entrata)
Una macchina dà sempre la stessa uscita per la stessa entrata. Se metti 3 nella macchina della @fig:iro-two (a) oggi, e di nuovo domani, ottieni 7 entrambe le volte.
:::

::: check chk:iro-machines
1. La regola è «$\times 6$». Che cosa esce per 4, 7 e 10?
2. La regola è «$- 3$, poi $\times 5$». Che cosa esce per 10?
3. La regola è «$\times 5$, poi $- 3$». Che cosa esce per 10? È lo stesso della domanda 2?
:::
