---
title: Moltiplicazione in colonna
source: content/S4-big-numbers/05-long-multiplication/03-lmul-columns.md
source_hash: "f29224a7"
translator: agent
reviewed_by: ""
---

Una griglia mostra perché un prodotto funziona. Ma con i numeri grandi occupa molto spazio. La moltiplicazione in colonna scrive gli stessi prodotti parziali in forma breve, in colonna, come ha cercato di fare Ben.

## Due righe

Taglia solo il secondo numero. Per $46 \times 25$, taglia 25 in 20 e 5, e non tagliare 46. Allora la griglia ha due righe, come nella @fig:s4-lmul-46x25 (a). La riga in basso è 5 righe di 46, cioè $46 \times 5 = 230$. La riga in alto è 20 righe di 46, cioè $46 \times 20 = 920$. Queste sono le due righe che hai sommato alla fine della sezione precedente.

::: figure fig:s4-lmul-46x25 {fig=s4-lmul-46x25 width=0.85}
$46 \times 25$ in due righe. (a) La griglia tagliata una volta sola: 20 righe di 46 danno 920, e 5 righe di 46 danno 230. (b) La moltiplicazione in colonna. La prima riga è $46 \times 5 = 230$. La seconda riga è $46 \times 20 = 920$, e il suo 0 occupa il posto delle unità.
:::

**La moltiplicazione in colonna** è un modo per moltiplicare con carta e penna. Scrivi una riga per ogni cifra del secondo numero, poi somma le righe. Guarda la @fig:s4-lmul-46x25 (b). Ecco i passaggi.

1. *Moltiplica per le unità.* $46 \times 5 = 230$. Scrivi 230 nella prima riga, con i riporti come nella prima sezione.
2. *Scrivi lo 0.* Il 2 di 25 vale 2 decine. Un numero per le decine dà decine, quindi non ha unità. Scrivi 0 nella colonna delle unità della seconda riga.
3. *Moltiplica per le decine.* $46 \times 2 = 92$. Scrivi 92 a sinistra dello 0. La seconda riga è 920, cioè $46 \times 20$.
4. *Somma le righe.* $230 + 920 = 1150$.

Quindi $46 \times 25 = 1150$, e ogni riga della moltiplicazione in colonna è una riga della griglia.

::: proposition prop:lmul-rows (Le righe di una moltiplicazione in colonna)
In una moltiplicazione in colonna per un numero con due cifre, la prima riga è il primo numero per la cifra delle unità. La seconda riga è il primo numero per la cifra delle decine, scritta come decine: finisce con 0. Il prodotto è la somma delle due righe.
:::

::: proof (Perché funziona)
Il secondo numero è formato dalle sue decine e dalle sue unità, come $25 = 20 + 5$. Quindi la griglia si taglia in due righe, come nella @fig:s4-lmul-46x25 (a), e il prodotto è la somma delle due righe. La seconda riga è $46 \times 20$. Nel Capitolo 4 hai visto che $46 \times 20$ è $46 \times 2$ decine, cioè 92 decine. E 92 decine sono 920: ogni cifra di 92 si sposta di un posto verso sinistra, e uno 0 riempie il posto delle unità.
:::

::: example ex:lmul-24x15 (24 per 15 in colonna)
Calcola $24 \times 15$. Moltiplica per le unità: $24 \times 5 = 120$. Scrivi lo 0 nelle unità della seconda riga. Moltiplica per le decine: $24 \times 1 = 24$, quindi la seconda riga è 240. Somma: $120 + 240 = 360$. Questa è la risposta del rettangolo nella @fig:s4-lmul-rect.
:::

::: example ex:lmul-37x46 (Riporti in tutte e due le righe)
Calcola $37 \times 46$. Prima riga: $37 \times 6$. Unità: $7 \times 6 = 42$, scrivi 2, riporto 4. Decine: $3 \times 6 = 18$, e $18 + 4 = 22$. La prima riga è 222. Seconda riga: scrivi 0. Poi $37 \times 4$: unità $7 \times 4 = 28$, scrivi 8, riporto 2; decine $3 \times 4 = 12$, e $12 + 2 = 14$. La seconda riga è 1480. Somma: $222 + 1480 = 1702$. Cancella i riporti della prima riga prima di iniziare la seconda, così non li sommi per sbaglio.
:::

## L'errore di Ben

Ora guarda il lavoro di Ben all'inizio del capitolo. Ha scritto 230 nella prima riga e 92 nella seconda, come nella @fig:s4-lmul-ben-error (a).

::: figure fig:s4-lmul-ben-error {fig=s4-lmul-ben-error width=0.85}
L'errore di Ben. (a) La sua seconda riga è 92, quindi la sua somma è 322. (b) Il pavimento di 46 per 25 piastrelle. 92 piastrelle riempiono solo le 2 righe scure. La seconda riga del calcolo deve contare 20 righe di 46, cioè 920.
:::

::: pitfall pit:lmul-missing-zero (La seconda riga è in decine)
Ben ha scritto $46 \times 2 = 92$ nella seconda riga. Ma il 2 di 25 vale 2 decine, quindi la seconda riga deve essere $46 \times 20 = 920$. Nella @fig:s4-lmul-ben-error (b), 92 piastrelle riempiono solo 2 righe del pavimento, ma la seconda riga deve contare 20 righe. Con 920, la somma è $230 + 920 = 1150$. Prima di scrivere una seconda riga, chiediti: «Quanto vale questa cifra?». Poi comincia dallo 0.
:::

::: check chk:lmul-columns
1. Calcola $34 \times 23$ con la moltiplicazione in colonna. Di' che cosa rappresenta ogni riga.
2. Calcola $58 \times 46$ con la moltiplicazione in colonna.
3. Kim calcola $63 \times 32$. Le sue righe sono 126 e 189, e la sua somma è 315. Trova il suo errore e trova la risposta giusta.
:::
