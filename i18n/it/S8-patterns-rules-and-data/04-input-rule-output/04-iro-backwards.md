---
title: Far funzionare la macchina al contrario
source: content/S8-patterns-rules-and-data/04-input-rule-output/04-iro-backwards.md
source_hash: "2e248b6c"
translator: agent
reviewed_by: ""
---

Kim mette un numero segreto nella macchina «$\times 3$, poi $+ 1$» ed esce 31. Che cosa ha messo dentro? Per scoprirlo, fai funzionare la macchina al contrario. Ogni passo deve essere annullato, e l'ultimo passo si annulla per primo, come nella @fig:iro-back.

::: figure fig:iro-back {fig=s8-iro-back width=1}
In alto: la macchina in avanti, $10 \to 30 \to 31$. In basso: la macchina al contrario, da destra a sinistra. Annulla «$+ 1$» togliendo 1, poi annulla «$\times 3$» dividendo per 3: $31 \to 30 \to 10$.
:::

L'ultimo passo era «$+ 1$», quindi per prima cosa togli 1: $31 - 1 = 30$. Il passo prima era «$\times 3$», quindi poi dividi per 3: $30 \div 3 = 10$. Kim ha messo dentro 10. Verifica: $10 \times 3 + 1 = 31$.

::: proposition prop:iro-undo (Annullare una macchina)
Per annullare la macchina «$\times d$, poi $+ c$», togli $c$, poi dividi per $d$. In generale, annulla ogni passo, cominciando dall'ultimo.
:::

::: proof (Perché funziona)
Pensa a quando ti metti prima i calzini e poi le scarpe. Per toglierli, togli prima le scarpe e poi i calzini. Nella macchina, il «$+ c$» è stato fatto per ultimo, quindi sta sopra a tutto: togli $c$, e ottieni il numero che è uscito dal primo passo. Quel numero è $d$ volte l'entrata, quindi dividilo per $d$.
:::

::: example ex:iro-back-two (Trova l'entrata)
La macchina è «$\times 4$, poi $+ 2$», e l'uscita è 42. Togli 2: 40. Dividi per 4: 10. L'entrata era 10. Verifica: $10 \times 4 + 2 = 42$.
:::

::: example ex:iro-back-step (Quale fila?)
Gli stecchini di Ben seguono la regola $3n + 1$. Quale fila di quadrati si fa con 61 stecchini? Fai funzionare la macchina al contrario: $61 - 1 = 60$ e $60 \div 3 = 20$. La fila di 20 quadrati si fa con 61 stecchini.
:::

::: pitfall pit:iro-wrong-order (Annullare nell'ordine sbagliato)
Per l'uscita 31 di «$\times 3$, poi $+ 1$», Ben divide prima: $31 \div 3$ è 10 resto 1, e si blocca. Il «$+ 1$» era l'ultimo passo, quindi annullalo per primo.
:::

::: check chk:iro-backwards
1. La macchina è «$\times 5$, poi $+ 3$». L'uscita è 48. Qual era l'entrata?
2. La macchina è «$+ 6$, poi $\times 2$». L'uscita è 30. Qual era l'entrata?
3. L'uscita 20 può uscire dalla macchina «$\times 3$, poi $+ 1$» con un numero naturale come entrata? Spiega.
:::
