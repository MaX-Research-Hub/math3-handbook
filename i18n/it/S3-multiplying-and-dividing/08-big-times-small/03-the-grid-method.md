---
title: Il metodo della griglia
source: content/S3-multiplying-and-dividing/08-big-times-small/03-the-grid-method.md
source_hash: "8aec5b4d"
translator: agent
reviewed_by: ""
---

Non devi disegnare tutti i blocchi. Una griglia mostra le parti in modo breve. Per $4 \times 23$, disegna un rettangolo alto 4 righe e dividilo in una parte larga per 20 e una parte stretta per 3, come nella @fig:bts-grid. Scrivi il prodotto di ogni parte dentro la griglia, poi somma.

::: figure fig:bts-grid {fig=s3-bts-grid width=0.75}
La griglia per $4 \times 23$: $4 \times 20 = 80$ e $4 \times 3 = 12$, quindi $4 \times 23 = 92$.
:::

::: proposition prop:bts-grid (La griglia somma le parti)
Nella griglia, ogni parte è il numero piccolo moltiplicato per una parte del numero grande. Il prodotto è la somma delle parti. Per $4 \times 23$, le parti sono 80 e 12, e $80 + 12 = 92$.
:::

::: proof (Perché funziona)
La griglia è un disegno veloce di 4 righe di 23. Ogni riga è 20 e 3. La parte larga contiene i 4 gruppi di 20, e la parte stretta i 4 gruppi di 3. Insieme contengono tutte le 4 righe.
:::

::: example ex:bts-stamps (Fogli di francobolli)
Un foglio ha 25 francobolli. Quanti francobolli ci sono su 6 fogli? Griglia: $6 \times 20 = 120$ e $6 \times 5 = 30$. Quindi $6 \times 25 = 120 + 30 = 150$.
:::

::: pitfall pit:bts-two-is-twenty (Il 2 in 23 vale 2 decine)
Kim scrive $4 \times 2 = 8$ nella parte larga e ottiene $8 + 12 = 20$. Ma il 2 in 23 vale 2 decine, cioè 20. La parte larga è $4 \times 20 = 80$.
:::

::: check chk:bts-grid
1. Disegna una griglia per $3 \times 24$ e trova il prodotto.
2. Disegna una griglia per $5 \times 16$ e trova il prodotto.
3. Kim trova $4 \times 31 = 34$. Disegna la griglia e scopri il suo errore.
:::
