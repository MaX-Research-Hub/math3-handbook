---
title: Serie di composizione e teorema di Jordan-Hölder
source: content/A3-groups/09-composition-series/index.md
source_hash: "dea3bc38"
translator: agent
reviewed_by: ""
---

I sottogruppi di $\mathbb{Z}/60$ formano un reticolo, un sottogruppo per ogni divisore di 60, e la @fig:jh-opening lo disegna. Scendi dal vertice fino a $\{0\}$ e a ogni passo passa a un sottogruppo di indice primo. Un cammino divide l'ordine per $2, 2, 3, 5$ e un altro lo divide per $5, 3, 2, 2$. Ogni passo ha un quoziente di ordine primo, e ogni cammino incontra gli stessi quattro quozienti $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$, in un certo ordine.

::: figure fig:jh-opening {fig=a3-jh-opening width=0.9}
Il reticolo dei sottogruppi di $\mathbb{Z}/60$, etichettato con i loro ordini, con una linea per ogni passo di indice primo. Due serie di composizione sono disegnate in grassetto, con i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$ a destra e $\mathbb{Z}/5, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$ a sinistra.
:::

In questo capitolo facciamo lo stesso per ogni gruppo finito. Una serie di composizione taglia un gruppo in pezzi semplici, i suoi fattori di composizione, come un numero si scompone in primi. Il teorema di Jordan-Hölder dice che i pezzi non dipendono dai tagli. Lo dimostriamo due volte, prima per induzione sull'ordine e poi con il lemma di Zassenhaus e il teorema di raffinamento di Schreier, che valgono in ogni gruppo. Poi troviamo i pezzi dei gruppi dei capitoli precedenti, e vediamo che i gruppi semplici finiti sono i pezzi di tutti i gruppi finiti.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se una catena di sottogruppi è una serie subnormale o una serie di composizione, e trovare i suoi fattori;
- trovare una serie di composizione di un gruppo finito a partire dai suoi sottogruppi normali massimali, a mano o con un programma;
- enunciare e dimostrare il teorema di Jordan-Hölder, e usarlo per mostrare che due gruppi non sono isomorfi;
- dimostrare il lemma di Zassenhaus e il teorema di raffinamento di Schreier, e realizzare la costruzione di Schreier per due serie;
- trovare i fattori di composizione dei gruppi ciclici, diedrali, simmetrici e alternati, dei $p$-gruppi e dei prodotti diretti;
- spiegare perché i gruppi semplici finiti sono i mattoni di tutti i gruppi finiti.

## Prerequisiti

Da F1 ti serve la scomposizione unica in primi (@thm:fundamental-theorem-arithmetic). Dai Capitoli 2-6 ti servono il teorema di Lagrange (@thm:cos-lagrange), il secondo e il terzo teorema di isomorfismo (@thm:hom-second-isomorphism, @thm:hom-third-isomorphism) e il teorema di corrispondenza (@thm:hom-correspondence). Ti servono anche i [[simple-group|gruppi semplici]] (@def:alt-simple-group), la semplicità di $A_n$ per $n \geq 5$ (@thm:alt-an-simple) e il centro di un $p$-gruppo (@prop:act-p-group-center).
