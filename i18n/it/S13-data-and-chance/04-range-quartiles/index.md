---
title: "Quanto sono dispersi? Campo di variazione e quartili"
source: content/S13-data-and-chance/04-range-quartiles/index.md
source_hash: "e863fbbd"
translator: agent
reviewed_by: ""
---

Due linee di autobus si fermano vicino alla scuola di Minh. Per 9 giorni Minh annota di quanti minuti è in ritardo ogni autobus. La linea A è in ritardo di 5, 5, 6, 6, 6, 6, 6, 7 e 7 minuti. La linea B è in ritardo di 1, 2, 4, 5, 6, 8, 8, 10 e 10 minuti. Entrambe le linee hanno ritardo medio 6 minuti e mediana 6 minuti. Ma la @fig:spr-opening mostra che non sono affatto uguali.

::: figure fig:spr-opening {fig=s13-spr-opening width=1}
I ritardi di due linee di autobus in 9 giorni. Entrambe hanno una media di 6 minuti. I ritardi della linea A sono vicini tra loro, mentre quelli della linea B sono sparsi da 1 a 10 minuti.
:::

Con la linea A, Minh sa quando uscire di casa: l'autobus arriva in ritardo da 5 a 7 minuti. Con la linea B non può organizzarsi. L'autobus può arrivare con 1 minuto di ritardo oppure con 10 minuti di ritardo. Un indice di posizione centrale non vede questa differenza. Ci serve un secondo numero: un indice di dispersione. In questo capitolo impariamo tre di questi: il campo di variazione, lo scarto interquartile e lo scarto medio assoluto.

::: note {for=teachers}
Il capitolo misura quanto sono dispersi i dati. La prima sezione definisce il campo di variazione e dimostra che aggiungere un numero a ogni valore non lo cambia. La seconda sezione definisce il quartile inferiore e il quartile superiore come le mediane della metà inferiore e della metà superiore. Quando il numero di valori è dispari, la mediana viene esclusa da entrambe le metà. La sezione dimostra che i cinque numeri sono in ordine. Le calcolatrici e altri libri usano regole leggermente diverse per i quartili, e il capitolo lo segnala. La terza sezione definisce lo scarto interquartile e dimostra che, con almeno 6 valori, un valore massimo più grande non lo cambia. La quarta sezione definisce lo scarto medio assoluto. Gli errori più comuni sono indicare il campo di variazione come due numeri e prendere come quartili i punti che dividono il campo di variazione in quattro parti uguali. Altri errori sono contare la mediana nelle due metà di una lista con un numero dispari di valori e usare le differenze con segno dalla media, che hanno somma 0.
:::

## Obiettivi

Dopo questo capitolo saprai:

- trovare il campo di variazione dei dati e spiegare perché un valore può cambiarlo;
- trovare il quartile inferiore e il quartile superiore, sia per un numero dispari sia per un numero pari di valori;
- trovare lo scarto interquartile e spiegare perché i valori anomali non lo cambiano;
- calcolare lo scarto medio assoluto di dati piccoli;
- confrontare la dispersione di due gruppi con un indice adatto.

## Prima di cominciare

Ti serve la media da S8, e dal Capitolo 3 la [[data-median|mediana]], l'[[measure-of-centre|indice di posizione centrale]] e l'[[outlier|valore anomalo]]. Dal Capitolo 2 ti serve il [[dot-plot|diagramma a punti]].
