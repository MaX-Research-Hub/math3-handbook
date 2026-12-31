---
title: Gruppi di Lie e loro algebre di Lie
source: content/G12-lie-groups/01-lie-groups-and-algebras/index.md
source_hash: "490cf0c3"
translator: agent
reviewed_by: ""
---

Ruota una scatola un po' in avanti, un po' di lato, di nuovo indietro e poi dall'altro lato. Si è mossa, con una piccola rotazione attorno a un terzo asse. Ripeti con rotazioni di un quarto di giro, e finisce lontano dalla posizione iniziale. La @fig:gliea-opening mostra tutte e due le situazioni.

::: figure fig:gliea-opening {fig=g12-gliea-opening width=1.0}
Una scatola dopo quattro rotazioni attorno agli assi $x$, $y$, $x$, $y$, fissi nella stanza. La prima posizione è tratteggiata. (a) Quattro rotazioni di $90^\circ$. Il risultato è una rotazione di $120^\circ$. (b) Quattro rotazioni di $0.4$ radiante. Il risultato è una rotazione di $9.0^\circ$, attorno a un asse a $16^\circ$ dalla verticale.
:::

Il commutatore dell'algebra di Lie spiega la piccola rotazione. Questo libro si chiede quanto un'algebra di Lie conosca del proprio gruppo. Il Capitolo 12 di G4 ha introdotto tutti e due concetti. Qui raccogliamo gli strumenti e gli esempi per il resto del libro.

La Sezione 1.1 calcola le quattro rotazioni. La Sezione 1.2 elenca i gruppi classici, e la Sezione 1.3 determina le loro componenti. Gli omomorfismi-trasportano fatti tra gruppi e algebre (Sezione 1.4). I prodotti semidiretti costruiscono nuovi gruppi (Sezione 1.5). Un gruppo agisce sulla propria algebra di Lie, e questa azione determina il centro (Sezione 1.6). La Sezione 1.7 tratta i gruppi complessi, e nella Sezione 1.8 un programma determina un'algebra di Lie a partire da equazioni.

## Obiettivi

Dopo questo capitolo potrai:

- determinare la dimensione e l'algebra di Lie di un gruppo che conserva una forma, e dire se è compatto;
- determinare la componente identica di un gruppo di Lie, e dimostrare che un gruppo è connesso;
- stabilire quando un omomorfismo di gruppi di Lie è un isomorfismo;
- calcolare l'algebra di Lie di un prodotto semidiretto;
- calcolare $\operatorname{Ad}$ e $\operatorname{ad}$, e usarli per determinare il centro;
- riconoscere forme reali di un'algebra di Lie complessa;
- calcolare un'algebra di Lie e i suoi invarianti con un programma.

## Prerequisiti

Da G4: Capitolo 12, sottovarietà e commutatore di campi vettoriali. Da A9: costanti di struttura e forma di Killing, nei Capitoli 1 e 4. Da A3: prodotti semidiretti. Da A2: il teorema spettrale.
