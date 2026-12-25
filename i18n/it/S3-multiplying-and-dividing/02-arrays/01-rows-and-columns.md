---
title: Righe e colonne
source: content/S3-multiplying-and-dividing/02-arrays/01-rows-and-columns.md
source_hash: "c4f5396b"
translator: agent
reviewed_by: ""
---

Guarda i francobolli nella @fig:arr-rows (a). Quelli messi in fila in orizzontale formano le righe. Quelli messi in fila in verticale formano le colonne. Ogni riga ha lo stesso numero di francobolli. Le cose disposte in righe e colonne così sono uno **schieramento**.

::: figure fig:arr-rows {fig=s3-arr-rows width=1}
(a) Uno schieramento di francobolli: 3 righe, con 4 francobolli in ogni riga. (b) Bottoni in righe che non hanno la stessa lunghezza: questo non è uno schieramento.
:::

I francobolli formano 3 righe di 4. Ogni riga è un gruppo di 4, quindi lo schieramento è 3 gruppi di 4: $3 \times 4$. Conta di quattro in quattro, un passo per ogni riga: 4, 8, 12. Ci sono 12 francobolli.

::: proposition prop:arr-rows (Uno schieramento è fatto di gruppi uguali)
Uno schieramento con 3 righe e 4 in ogni riga ha $3 \times 4$ elementi. Ogni riga è un gruppo. Il numero di righe è il numero di gruppi, e il numero in una riga è la grandezza di ogni gruppo.
:::

::: proof (Perché funziona)
In uno schieramento, ogni riga ha lo stesso numero di elementi. Quindi le righe sono gruppi uguali. C'è un gruppo per ogni riga. Hai imparato nella @sec:times-sign che 3 gruppi di 4 sono $3 \times 4$.
:::

I bottoni nella @fig:arr-rows (b) sono in righe, ma le righe non hanno la stessa lunghezza. Non sono uno schieramento. Per contarli, somma le righe: $4 + 2 + 3 = 9$.

::: example ex:arr-window (Una finestra)
Una finestra ha piccoli vetri in 2 righe, con 3 vetri in ogni riga. È uno schieramento di 2 righe di 3. Quindi ci sono $2 \times 3 = 6$ vetri. Conta di tre in tre: 3, 6.
:::

::: pitfall pit:arr-rows-not-things (Le righe non sono gli elementi)
Ben vede 3 righe di 4 francobolli. Dice: «3 e 4, quindi ci sono 7 francobolli». Ma 3 è il numero di righe e 4 è il numero in ogni riga. Nessuno dei due è il numero dei francobolli. Conta i francobolli a passi di 4: 4, 8, 12.
:::

::: check chk:arr-rows
1. Uno schieramento ha 2 righe, con 5 punti in ogni riga. Scrivi una moltiplicazione. Quanti punti ci sono?
2. Righe di 3, 3 e 2 gettoni: è uno schieramento?
3. Disegna uno schieramento di 4 righe di 2 punti. Quanti punti ci sono?
:::
