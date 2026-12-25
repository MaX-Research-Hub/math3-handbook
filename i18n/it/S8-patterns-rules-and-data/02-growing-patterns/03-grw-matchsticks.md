---
title: Una regolarità, due modi di vederla
source: content/S8-patterns-rules-and-data/02-growing-patterns/03-grw-matchsticks.md
source_hash: "2d720942"
translator: agent
reviewed_by: ""
---

Ben fa quadrati in fila con gli stecchini, come nella @fig:grw-sticks. Per un quadrato servono 4 stecchini. Due quadrati affiancati condividono uno stecchino, quindi servono 7 stecchini, non 8.

::: figure fig:grw-sticks {fig=s8-grw-sticks width=1}
File di 1, 2, 3 e 4 quadrati fatti con stecchini. Servono 4, 7, 10 e 13 stecchini.
:::

I numeri sono 4, 7, 10, 13. L'elenco sale di 3: per ogni nuovo quadrato servono uno stecchino sopra, uno sotto e uno di lato. Lan e Ben vedono la fila di 4 quadrati in due modi, come nella @fig:grw-two-ways.

::: figure fig:grw-two-ways {fig=s8-grw-two-ways width=1}
Due modi per contare i 13 stecchini di 4 quadrati. (a) Lan vede un primo quadrato, e poi 3 stecchini per ciascuno degli altri 3 quadrati. (b) Ben vede uno stecchino a sinistra, e poi 3 stecchini per ciascuno dei 4 quadrati.
:::

::: example ex:grw-lan-way (Il modo di Lan)
Lan vede il primo quadrato di 4 stecchini. Ciascuno degli altri quadrati aggiunge 3 stecchini. Una fila di 4 quadrati ha 3 quadrati in più dopo il primo, quindi servono $4 + 3 \times 3 = 13$ stecchini. Per una fila di 10 quadrati servono $4 + 3 \times 9 = 31$ stecchini.
:::

::: example ex:grw-ben-way (Il modo di Ben)
Ben vede uno stecchino a sinistra. Poi ogni quadrato aggiunge uno stecchino sopra, uno sotto e uno a destra: 3 stecchini. Per una fila di 4 quadrati servono $1 + 3 \times 4 = 13$ stecchini. Per una fila di 10 quadrati servono $1 + 3 \times 10 = 31$ stecchini.
:::

I due modi danno lo stesso numero, come devono: contano gli stessi stecchini. Quando due modi sono d'accordo, puoi fidarti del risultato. Il modo di Ben è più facile da usare, perché il numero dei quadrati entra subito nella moltiplicazione.

::: proposition prop:grw-sticks (Quadrati in fila)
Per una fila di $n$ quadrati di stecchini servono $1 + 3 \times n$ stecchini.
:::

::: proof (Perché funziona)
Conta come fa Ben. C'è uno stecchino a sinistra. Ciascuno degli $n$ quadrati aggiunge 3 stecchini: uno sopra, uno sotto e uno a destra. Sono $3 \times n$ stecchini, e con lo stecchino a sinistra, $1 + 3 \times n$.
:::

::: example ex:grw-kim-way (Un terzo modo)
Kim dice: «Ogni quadrato ha 4 stecchini, quindi 4 quadrati hanno $4 \times 4 = 16$ stecchini. Ma i 3 stecchini tra i quadrati sono contati due volte.» Quindi per la fila servono $16 - 3 = 13$ stecchini. Anche questo modo dà 13.
:::

::: pitfall pit:grw-four-each (Quattro stecchini per ogni quadrato)
«Per un quadrato servono 4 stecchini, quindi per 10 quadrati servono 40 stecchini.» Così si conta due volte ogni stecchino condiviso. Una fila di 10 quadrati ha 9 stecchini condivisi, quindi servono $40 - 9 = 31$ stecchini.
:::

::: check chk:grw-matchsticks
1. Quanti stecchini servono per una fila di 6 quadrati? Trova la risposta in due modi.
2. Ben ha 40 stecchini. Quanti quadrati in fila può fare? Avanza qualche stecchino?
3. In una fila di triangoli di stecchini ogni triangolo è capovolto rispetto al vicino. Servono 3, 5, 7, 9 stecchini per 1, 2, 3, 4 triangoli. Quanti stecchini servono per 10 triangoli?
:::
