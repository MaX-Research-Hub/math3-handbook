---
title: "Separazione delle variabili e sviluppi in autofunzioni"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/index.md
source_hash: "8a164f57"
translator: agent
reviewed_by: ""
---

Una barra sottile è calda, e le sue due estremità vengono messe nel ghiaccio che fonde. Come si raffredda? La @fig:psv-opening mostra la risposta di questo capitolo. La temperatura iniziale è una somma di onde sinusoidali. Ogni onda conserva la propria forma e diventa solo più piccola, quelle corte molto più in fretta di quelle lunghe. Dopo un breve tempo resta solo l'onda più lunga.

::: figure fig:psv-opening {fig=n9-psv-opening width=0.95}
Una barra $0 < x < 1$ con estremità a temperatura $0$ e dato iniziale $g = \sin \pi x + \frac35 \sin 2\pi x + \frac25 \sin 3\pi x$. (a) La soluzione di $u_t = u_{xx}$ ai tempi $t = 0$, $0.01$, $0.03$ e $0.1$. (b) Le tre onde di $g$. (c) Le loro grandezze $e^{-\pi^2 t}$, $\frac35 e^{-4\pi^2 t}$ e $\frac25 e^{-9\pi^2 t}$ in funzione del tempo.
:::

La stessa idea funziona per un tamburo, per una palla e, alla fine, per ogni aperto limitato. Le onde dell'insieme sono le autofunzioni del laplaciano che si annullano sul bordo. Sono date esplicitamente solo per poche forme, ma esistono sempre e il loro numero obbedisce a una legge semplice: gli autovalori rivelano il volume dell'insieme.

## Obiettivi

Dopo questo capitolo potrai:

- risolvere l'equazione del calore e l'equazione delle onde su un intervallo con serie, e dire in quale senso valgono i dati;
- risolvere problemi su rettangoli, dischi e palle con seni, funzioni di Bessel e armoniche sferiche, e dimostrare che questi sistemi sono completi;
- dimostrare che il laplaciano su un aperto limitato ha un sistema ortonormale completo di autofunzioni, regolari all'interno;
- risolvere l'equazione del calore su un insieme di questo tipo, con il tasso di decadimento;
- confrontare gli autovalori di insiemi diversi e maggiorarli con funzioni test;
- dimostrare la legge di Weyl per il numero di autovalori e calcolare i primi autovalori su una griglia.

## Prerequisiti

Da questo libro: funzioni armoniche, la proprietà del valor medio, il principio del massimo e il lemma di Weyl (Capitolo 3), la formula di Poisson per la palla (Capitolo 4) e il principio del massimo per l'equazione del calore (Capitolo 5). Da N4: il problema agli autovalori su un intervallo e le funzioni di Bessel e di Legendre. Da N7: sistemi ortonormali completi e il teorema spettrale per operatori compatti autoaggiunti. Da N3 e N6: i teoremi di Stone-Weierstrass e di Kolmogorov-Riesz e le classi dense in $L^2$. Da N8: il teorema di Fejér.

Le funzioni sono reali salvo diversa indicazione nel testo. Scriviamo $\langle u, v \rangle = \int_U u v \, dx$ e $\lVert u \rVert$ per il prodotto scalare e la norma di $L^2(U)$. Gli autovalori sono elencati in ordine crescente, ciascuno tante volte quanta è la dimensione del suo autospazio.
