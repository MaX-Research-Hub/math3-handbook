---
title: Righe per quadratini di una riga
source: content/S3-multiplying-and-dividing/09-counting-squares/03-rows-times-squares.md
source_hash: "339a46bb"
translator: agent
reviewed_by: ""
---

Per trovare l'area di un rettangolo grande non serve contare ogni quadratino. I quadratini in un rettangolo stanno in righe, e le righe hanno tutte la stessa lunghezza. Quindi il rettangolo è uno schieramento, come hai visto nella @sec:squared-paper. Il rettangolo nella @fig:csq-rows ha 3 righe di 5 quadratini, quindi la sua area è $3 \times 5 = 15$ quadratini.

::: figure fig:csq-rows {fig=s3-csq-rows width=0.7}
Un rettangolo con 3 righe di 5 quadratini: la sua area è 15 quadratini.
:::

::: proposition prop:csq-rows (L'area di un rettangolo)
L'area di un rettangolo di quadratini è il numero di righe per il numero di quadratini in ogni riga.
:::

::: proof (Perché funziona)
Il rettangolo è uno schieramento di quadratini, quindi è fatto di gruppi uguali: un gruppo per ogni riga. Il numero di quadratini è il numero di righe per il numero in ogni riga (@prop:arr-rectangle). L'area è quel numero di quadratini.
:::

::: example ex:csq-turn (Gira il rettangolo)
Gira su un fianco il rettangolo della @fig:csq-rows. Ora ha 5 righe di 3 quadratini. L'area è $5 \times 3 = 15$ quadratini, la stessa di prima. La regola dello scambio ti dice che $3 \times 5 = 5 \times 3$.
:::

::: pitfall pit:csq-edge (Conta tutti i quadratini, non solo il bordo)
Ben conta i quadratini lungo il bordo del rettangolo: 5 in alto, 5 in basso e 1 a ogni estremità della riga del mezzo. Ottiene 12. Ma l'area conta ogni quadratino, anche quelli in mezzo. Il rettangolo ha 3 righe di 5, quindi 15 quadratini.
:::

::: check chk:csq-rows
1. Trova l'area di un rettangolo con 4 righe di 6 quadratini.
2. Un rettangolo ha 7 righe di 3 quadratini. Trova la sua area in due modi.
3. Un rettangolo ha un'area di 20 quadratini e 4 righe. Quanti quadratini ci sono in ogni riga?
:::
