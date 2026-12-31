---
title: Il teorema di Hopf-Rinow
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/index.md
source_hash: "4d5ee7a8"
translator: agent
reviewed_by: ""
---

Togli l'origine dal piano e cammina da $(-1, 0)$ a $(1, 0)$. Puoi avvicinarti quanto vuoi alla lunghezza $2$, ma nessun cammino ha lunghezza $2$. La @fig:hori-opening mostra alcuni cammini. Sul piano intero, su una sfera e su un toro piatto, due punti qualsiasi sono uniti da un cammino minimo.

::: figure fig:hori-opening {fig=g8-hori-opening width=0.85}
Quattro curve da $p = (-1, 0)$ a $q = (1, 0)$ nel piano privato dell'origine. Passano per $(0, h)$ con $h = 1$, $0.5$, $0.25$ e $0.1$, e le loro lunghezze sono $2.828$, $2.236$, $2.062$ e $2.010$. L'estremo inferiore delle lunghezze è $2$, ma il segmento di lunghezza $2$ passa per il punto mancante.
:::

Che cosa non va nel piano privato di un punto? Alcune geodetiche si interrompono dopo un tempo finito. Alcune successioni di Cauchy non hanno limite. Alcuni insiemi chiusi e limitati non sono compatti. Il teorema di Hopf-Rinow afferma che questi tre difetti sono un solo difetto. Se il difetto non c'è, due punti qualsiasi di una varietà connessa sono uniti da una geodetica minima.

Le Sezioni 6.1 e 6.2 danno l'esempio e la definizione, e la Sezione 6.3 dimostra il teorema. La Sezione 6.4 mostra quali varietà sono complete e rende completa una metrica moltiplicandola per un fattore. La Sezione 6.5 dimostra una versione del teorema per gli spazi metrici. Le altre sezioni usano il teorema: per i rivestimenti (6.6), per le semirette e le geodetiche chiuse (6.7), e per le applicazioni che conservano le distanze (6.8). Alla fine un programma trova i lacci minimi (6.9).

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se una varietà riemanniana è completa;
- dimostrare il teorema di Hopf-Rinow a partire dal lemma di Gauss;
- trovare una metrica completa e una metrica limitata in ogni classe conforme;
- dimostrare il teorema per gli spazi metrici di lunghezza con i punti medi;
- dimostrare che un'isometria locale da una varietà completa a una connessa è un rivestimento;
- trovare semirette e geodetiche chiuse come lacci minimi;
- dimostrare che un'applicazione suriettiva che conserva le distanze è un'isometria;
- accorciare un laccio con un programma e dire che cosa dimostra il risultato.

## Prerequisiti

Il Capitolo 3 di questo libro: l'[[riemannian-exponential-map|applicazione esponenziale]], il lemma di Gauss, le geodetiche brevi e gli intorni normali uniformi. Il Capitolo 1: la distanza, i quozienti e le metriche invarianti a sinistra. Da G4: partizioni dell'unità e l'embedding di una varietà compatta in $\mathbb{R}^N$. Da G5: rivestimenti e sollevamento di cammini. Da G1: spazi metrici compatti e teorema di Ascoli.
