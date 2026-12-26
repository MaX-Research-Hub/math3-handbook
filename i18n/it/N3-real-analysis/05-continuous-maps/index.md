---
title: Applicazioni continue tra spazi metrici
source: content/N3-real-analysis/05-continuous-maps/index.md
source_hash: "0b99a557"
translator: agent
reviewed_by: ""
---

In N1, una funzione $f$ su un insieme di numeri reali è continua in $x$ quando $f(x')$ è vicino a $f(x)$ per ogni $x'$ vicino a $x$. Le parole «vicino a» richiedono soltanto una distanza, quindi la stessa definizione funziona per un'applicazione tra due spazi metrici qualsiasi. Questo capitolo fa questo passo. Un'applicazione è continua in $x$ quando ogni palla intorno a $f(x)$ contiene l'immagine di una palla intorno a $x$, come nella @fig:mcont-opening.

::: figure fig:mcont-opening {fig=n3-mcont-opening width=1}
Un'applicazione $f$ da uno spazio metrico $X$ a uno spazio metrico $Y$, continua nel punto $x$. Il cerchio tratteggiato delimita la palla di raggio $\varepsilon$ intorno a $f(x)$. Il disco colorato a sinistra è la palla di raggio $\delta$ intorno a $x$, e la sua immagine, l'ellisse colorata a destra, sta dentro la palla intorno a $f(x)$.
:::

I nuovi esempi sono applicazioni su spazi di funzioni. La valutazione in un punto e l'integrale sono applicazioni da $C[a, b]$ a $\mathbb{R}$, e il fatto che siano continue dipende dalla metrica su $C[a, b]$. Il capitolo mostra poi che la continuità dipende soltanto dagli insiemi aperti. Ciò porta alle applicazioni che mettono in corrispondenza gli insiemi aperti di due spazi, gli omeomorfismi, e alle proprietà che gli omeomorfismi conservano.

Negli spazi compatti, le applicazioni continue si comportano come sull'intervallo chiuso $[a, b]$ di N1. Esse mandano insiemi compatti in insiemi compatti, le funzioni reali ammettono un valore massimo e un valore minimo, e la continuità è uniforme. Il capitolo misura la continuità uniforme con il modulo di continuità, e tratta le applicazioni lipschitziane e hölderiane, per le quali il modulo è al più una potenza del passo. Si conclude con una funzione che vale $0$ su un insieme chiuso e $1$ su un altro, costruita a partire dalle distanze dai due insiemi.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che un'applicazione tra spazi metrici è continua, con le palle, con le successioni o con le controimmagini degli insiemi aperti;
- stabilire se due spazi metrici sono omeomorfi in casi semplici, e distinguere le proprietà topologiche dalle altre;
- dimostrare che un'applicazione continua manda insiemi compatti in insiemi compatti, e usarlo per massimi, minimi e applicazioni inverse;
- dimostrare il teorema di Heine-Cantor su uno spazio metrico compatto, e stabilire se un'applicazione è lipschitziana o hölderiana;
- calcolare il modulo di continuità di una funzione, a mano o da dati campionati;
- costruire una funzione continua che separa due insiemi chiusi disgiunti.

## Prerequisiti

Dal Capitolo 1 servono gli spazi metrici, le palle, la distanza da un insieme, lo spazio $C[a, b]$ con le sue due metriche e le metriche prodotto (@def:ms-metric-space, @def:ms-ball, @def:ms-distance-to-set, @prop:ms-distance-to-set-lipschitz, @prop:ms-l1-distance, @def:ms-product-metric). Dal Capitolo 2 servono gli insiemi aperti e chiusi, i limiti, la chiusura, le metriche equivalenti e i sottospazi (@def:mtop-open-set, @def:mtop-closed-set, @def:mtop-limit, @thm:mtop-closed-sequential, @def:mtop-closure, @def:mtop-equivalent-metrics, @prop:mtop-relatively-open). Dal Capitolo 4 servono gli insiemi compatti, la compattezza sequenziale e il numero di Lebesgue (@def:cpt-compact, @thm:cpt-sequential-equivalence, @prop:cpt-closed-bounded, @prop:cpt-closed-subset, @thm:cpt-lebesgue-number). Da N1 servono la continuità e la continuità uniforme delle funzioni reali, il teorema di Weierstrass e il teorema dei valori intermedi (@def:continuous-at, @def:uniformly-continuous, @thm:extreme-value, @thm:heine-cantor, @thm:intermediate-value).
