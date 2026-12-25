---
title: Le somme di due dadi
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/05-chc-two-dice.md
source_hash: "101c05ef"
translator: agent
reviewed_by: ""
---

Lancia due dadi e somma i numeri. La somma può essere un numero qualsiasi da 2 a 12. Tutte le somme sono ugualmente probabili? Ben pensa di sì: «Ci sono 11 somme, quindi ognuna ha probabilità 1 su 11.»

Per scoprirlo, conta i modi in cui possono cadere i due dadi. Il primo dado ha 6 modi, e per ciascuno il secondo dado ha 6 modi. Quindi ci sono $6 \times 6 = 36$ modi, e sono tutti ugualmente probabili. La @fig:chc-table mostra tutti e 36 i modi con le loro somme.

::: figure fig:chc-table {fig=s8-chc-table width=0.55}
I 36 modi in cui possono cadere due dadi, con le loro somme. I 6 modi per ottenere 7 sono colorati.
:::

La somma 7 si ottiene in 6 modi: $1 + 6$, $2 + 5$, $3 + 4$, $4 + 3$, $5 + 2$ e $6 + 1$. Quindi la sua probabilità è 6 su 36, cioè $\frac{1}{6}$. La somma 2 si ottiene in un solo modo, $1 + 1$, quindi la sua probabilità è 1 su 36. Anche la somma 12 si ottiene in un solo modo.

| Somma | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Modi | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

::: pitfall pit:chc-eleven (Le undici somme non sono ugualmente probabili)
Ben ha contato le somme, non i modi in cui cadono i dadi. Le 11 somme non sono ugualmente probabili, quindi non si possono contare per trovare una probabilità. Conta i 36 modi dei due dadi. Nota che $3 + 4$ e $4 + 3$ sono due modi diversi: il primo dado può segnare 3 oppure 4.
:::

::: check chk:chc-two-dice
1. In quanti modi due dadi possono dare la somma 9? Qual è la sua probabilità?
2. Con due dadi, che cosa è più probabile: una somma di 4 o una somma di 10?
3. Qual è la probabilità che i due dadi segnino lo stesso numero?
:::

## Gioco: La corsa delle somme

Per 2-4 giocatori, con due dadi, 11 gettoni e un tabellone con 11 corsie per le somme da 2 a 12, ognuna di 5 passi, come nella @fig:chc-race.

1. I giocatori si dividono i cavalli dal 2 al 12, in modo da averne tutti lo stesso numero. Metti da parte gli altri cavalli.
2. A turno lanciate i due dadi. Il cavallo della somma avanza di un passo, di chiunque sia.
3. Il primo cavallo che taglia il traguardo fa vincere il suo proprietario.

::: figure fig:chc-race {fig=s8-chc-race width=0.66}
La corsa delle somme dopo alcuni lanci. Il cavallo 7 è in testa, e i cavalli 2 e 12 non si sono ancora mossi.
:::

Gioca qualche corsa. Quali cavalli vincono più spesso? Prima della prossima corsa, scegli i tuoi cavalli usando la tabella dei modi.
