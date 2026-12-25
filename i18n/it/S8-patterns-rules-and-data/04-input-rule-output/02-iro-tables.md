---
title: Tabelle delle entrate e delle uscite
source: content/S8-patterns-rules-and-data/04-input-rule-output/02-iro-tables.md
source_hash: "6b16f31a"
translator: agent
reviewed_by: ""
---

Quando metti molti numeri in una macchina, una tabella ti aiuta a tenere il conto. Una tabella con le entrate in una riga e le loro uscite nella riga sotto è una **tabella delle entrate e delle uscite**. La @fig:iro-table mostra la macchina «$\times 3$, poi $+ 1$» con la sua tabella.

::: figure fig:iro-table {fig=s8-iro-table width=1}
La macchina «$\times 3$, poi $+ 1$» e la sua tabella delle entrate e delle uscite. Ogni entrata nella riga superiore ha la sua uscita sotto.
:::

Le uscite 4, 7, 10, 13, 16 sono gli stecchini delle file di quadrati del Capitolo 2. L'entrata è il numero del passo, e l'uscita è il numero di stecchini. Quindi la tabella di una regolarità che cresce è la tabella di una macchina.

::: example ex:iro-fill (Completa una tabella)
La macchina «$\times 5$» ha questa tabella:

| entrata | 1 | 2 | 3 | 4 | 9 |
|---|---|---|---|---|---|
| uscita | 5 | 10 | 15 | 20 | 45 |

Le entrate non devono arrivare in ordine e non devono aumentare di 1 alla volta. Per l'entrata 9, l'uscita è $9 \times 5 = 45$.
:::

::: example ex:iro-shop (Una tabella in un negozio)
Le matite costano 2 l'una. La macchina è «$\times 2$»: l'entrata è il numero di matite, e l'uscita è il prezzo. L'entrata 3 dà l'uscita 6, e l'entrata 8 dà l'uscita 16.
:::

::: pitfall pit:iro-rows (Mescolare le righe)
Ben mette 4 nella macchina «$\times 3$, poi $+ 1$» e scrive 13 nella riga superiore. La riga superiore è per le entrate. L'uscita 13 va nella riga inferiore, sotto l'entrata 4.
:::

::: check chk:iro-tables
1. Completa la tabella della macchina «$\times 2$, poi $+ 5$» per le entrate 1, 2, 3, 4 e 10.
2. Una tabella ha le entrate 1, 2, 3 e le uscite 10, 20, 30. Quale regola funziona?
3. I biglietti dell'autobus costano 3 l'uno. Fai una tabella da 1 a 5 biglietti.
:::
