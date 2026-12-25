---
title: Schieramenti sulla carta a quadretti
source: content/S3-multiplying-and-dividing/02-arrays/04-squared-paper.md
source_hash: "051bedc0"
translator: agent
reviewed_by: ""
---

Su carta a quadretti puoi disegnare uno schieramento di quadratini. Colora 2 righe di 5 quadratini, come nella @fig:arr-grid (a). I quadratini sono attaccati, quindi lo schieramento è un rettangolo. Ha 2 righe di 5 quadratini, quindi ha $2 \times 5 = 10$ quadratini.

::: figure fig:arr-grid {fig=s3-arr-grid width=1}
Schieramenti di quadratini: (a) 2 righe di 5; (b) 4 righe di 3; (c) una tavoletta di cioccolato con 3 righe di 6 pezzi.
:::

Anche una tavoletta di cioccolato è uno schieramento di quadratini. La tavoletta nella @fig:arr-grid (c) ha 3 righe di 6 pezzi. Conta di sei in sei: 6, 12, 18. Ci sono 18 pezzi.

::: proposition prop:arr-rectangle (Un rettangolo di quadratini)
Un rettangolo di quadratini con 4 righe di 3 quadratini ha $4 \times 3$ quadratini. Conta i quadratini lungo un lato per trovare il numero di righe, e lungo il lato in alto per trovare quanti ce ne sono in ogni riga.
:::

::: proof (Perché funziona)
Nel rettangolo, i quadratini sono in righe della stessa lunghezza, quindi è uno schieramento. I quadratini lungo un lato mostrano un quadratino per ogni riga, quindi contarli dà il numero di righe. I quadratini lungo il lato in alto formano una riga intera.
:::

::: example ex:arr-tiles (Piastrelle del pavimento)
Un pavimento ha tessere quadrate in 5 righe di 4. Conta di quattro in quattro, 5 passi: 4, 8, 12, 16, 20. Quindi ci sono $5 \times 4 = 20$ tessere. Non serve contare ogni piastrella.
:::

::: pitfall pit:arr-side-lines (Conta i quadratini, non le linee)
Per trovare le righe, Ben conta le linee sul lato del rettangolo e trova 5 linee per 4 righe. C'è sempre una linea in più dei quadratini, perché c'è una linea prima del primo e una dopo ogni quadratino. Conta i quadratini.
:::

::: check chk:arr-grid
1. Un rettangolo di quadratini ha 3 righe di 3. Quanti quadratini ci sono?
2. Disegna uno schieramento di quadratini con 2 righe di 7. Scrivi la sua moltiplicazione.
3. Una tavoletta di cioccolato ha 4 righe di 5 pezzi. Ben mangia una riga. Quanti pezzi restano?
:::
