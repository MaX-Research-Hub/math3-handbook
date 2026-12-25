---
title: Due regole su una griglia
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/04-drw-two-rules.md
source_hash: "2fe95d6a"
translator: agent
reviewed_by: ""
---

La città di Kim ha due società di taxi. La società A costa 5 alla partenza e 1 per ogni chilometro: $k + 5$. La società B costa 1 alla partenza e 3 per ogni chilometro: $3k + 1$. Quale conviene? Kim disegna entrambe le regole sulla stessa griglia, come nella @fig:drw-two.

::: figure fig:drw-two {fig=s8-drw-two width=0.9}
La società A, $k + 5$, e la società B, $3k + 1$, sulla stessa griglia. Le rette si incontrano in $(2, 7)$: per 2 km costano 7 tutte e due. Prima dell'incontro, B conviene; dopo, conviene A.
:::

Per una corsa breve, la retta di B è più in basso, quindi la società B conviene. La retta di B è più ripida, perché sale di 3 per ogni chilometro, mentre la retta di A sale di 1. Quindi la retta di B raggiunge quella di A e la supera. Si incontrano in $(2, 7)$: per 2 km tutte e due le società chiedono 7. Per una corsa più lunga di 2 km, conviene la società A.

| km | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| A, $k + 5$ | 5 | 6 | 7 | 8 | 9 |
| B, $3k + 1$ | 1 | 4 | 7 | 10 | 13 |

La tabella racconta la stessa storia: le due righe sono uguali a 2 km e dopo si scambiano di posto.

::: example ex:drw-cheaper (Quale conviene?)
Per 6 km, la società A costa $6 + 5 = 11$ e la società B costa $18 + 1 = 19$. A conviene di 8. Sul grafico, la distanza tra le due rette a 6 km è 8.
:::

::: pitfall pit:drw-steeper (Più ripida non significa sempre più cara)
Ben dice: «La retta di B è più ripida, quindi la società B costa sempre di più». Per 1 km, B costa 4 e A costa 6. Una retta più ripida sale più in fretta, ma può partire più in basso. Confronta le altezze delle rette per l'entrata che ti interessa.
:::

::: check chk:drw-two-rules
1. Per quali corse di un numero intero di chilometri conviene B?
2. Disegna le regole $2n$ e $n + 4$ sulla stessa griglia. Dove si incontrano le rette?
3. Una terza società, C, costa 4 per ogni chilometro e niente alla partenza. C costa mai meno di A?
:::
