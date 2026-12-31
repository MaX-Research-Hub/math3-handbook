---
title: "Reticoli nei gruppi di Lie: primi esempi e criterio di compattezza di Mahler"
source: content/G12-lie-groups/12-lattices/index.md
source_hash: "e6a46544"
translator: agent
reviewed_by: ""
---

Disegna una regione di area $A$ nel piano. Poi scegli un reticolo a caso fra tutti i reticoli le cui celle hanno area $1$, e conta i suoi punti non nulli nella regione (@fig:mahl-opening). La media di questo numero è proprio $A$, per ogni regione. Come puoi scegliere un reticolo a caso, e perché esiste una legge uniforme?

::: figure fig:mahl-opening {fig=g12-mahl-opening width=1.0}
Tre reticoli casuali con celle di area $1$, e una regione di area $5$. I punti grandi sono i punti non nulli del reticolo nella regione. La loro media su tutti i reticoli è $5$.
:::

I reticoli con celle di volume $1$ in $\mathbb{R}^n$ sono i punti dello spazio $X_n = SL(n, \mathbb{R})/SL(n, \mathbb{Z})$. Una legge uniforme su $X_n$ è una misura invariante di massa totale $1$. Esiste perché il gruppo discreto $SL(n, \mathbb{Z})$ è grande in $SL(n, \mathbb{R})$: è un reticolo in questo gruppo di Lie. Questo capitolo dimostra il teorema, e usa lo spazio $X_n$ per studiare vettori corti, forme quadratiche e approssimazione con frazioni.

La Sezione 12.1 rende precisa la domanda. La Sezione 12.2 definisce un reticolo in un gruppo di Lie. Le Sezioni 12.3 e 12.4 dimostrano che $SL(2, \mathbb{Z})$ e $SL(n, \mathbb{Z})$ sono reticoli, con la riduzione di basi. La Sezione 12.5 determina i sottoinsiemi compatti di $X_n$, e la Sezione 12.6 il numero medio di punti in una regione. La Sezione 12.7 costruisce un reticolo con quoziente compatto. Nella Sezione 12.8 le orbite di un flusso su $X_2$ misurano quanto bene le frazioni approssimano un numero reale. La Sezione 12.9 contiene gli algoritmi.

## Obiettivi

Dopo questo capitolo saprai:

- decidere nei casi semplici se un sottogruppo discreto è un reticolo, e calcolare il suo covolume;
- ridurre una base di un reticolo piano e trovare il suo punto nel dominio modulare;
- dimostrare che $SL(n, \mathbb{Z})$ è un reticolo in $SL(n, \mathbb{R})$ con un insieme di Siegel;
- usare il criterio di Mahler per dimostrare che un insieme di reticoli ha chiusura compatta;
- calcolare valori medi su reticoli casuali con la formula di Siegel;
- tradurre una domanda sull'approssimazione con frazioni in una domanda su un'orbita in $X_2$.

## Prerequisiti

Dal Capitolo 2: i sottogruppi discreti di $\mathbb{R}^n$. Dal Capitolo 3: i quozienti $G/H$ e le orbite. Dal Capitolo 5: la misura di Haar, la funzione modulare e le misure invarianti sui quozienti. Da A4: i sottogruppi di $\mathbb{Z}^n$. Da N6: il teorema di Tonelli e il cambio di variabili. Non serve nessun risultato dei Capitoli da 8 a 11.
