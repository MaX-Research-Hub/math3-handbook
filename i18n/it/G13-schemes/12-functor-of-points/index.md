---
title: Il funtore dei punti
source: content/G13-schemes/12-functor-of-points/index.md
source_hash: "8c713d81"
translator: agent
reviewed_by: ""
---

L'equazione $x^2 + y^2 = 1$ ha soluzioni in ogni anello. Su $\mathbb{R}$ formano una circonferenza. Su $\mathbb{F}_{13}$ ce ne sono $12$, e su $\mathbb{Z}/8$ ce ne sono $16$ (@fig:fop-opening). Una formula con somme e prodotti aggiunge due angoli sulla circonferenza unitaria reale. La stessa formula combina due soluzioni in ogni altro anello. Non chiede mai in quale anello ci si trova.

::: figure fig:fop-opening {fig=g13-fop-opening width=0.95}
Le soluzioni di $x^2 + y^2 = 1$ in tre anelli: i numeri reali, il campo con $13$ elementi e $\mathbb{Z}/8$. Un programma ha trovato i $12$ e i $16$ punti.
:::

Allora che cos'è «la circonferenza»? Il Capitolo 3 ha dato una risposta: uno spazio con un fascio di funzioni, incollato da spettri di anelli. Questo capitolo dà una seconda risposta. La circonferenza è la regola che manda ogni anello nel suo insieme di soluzioni. Dimostriamo che questa regola conosce tutto sullo schema, e che un morfismo di schemi è la stessa cosa di una famiglia di applicazioni tra gli insiemi delle soluzioni.

Poi ribaltiamo la domanda. Una regola viene prima, e cerchiamo uno schema. Quale schema ha come punti i piani di uno spazio di dimensione $4$, oppure le matrici invertibili, oppure gli insiemi di $n$ punti su una retta? Ci serve un criterio perché una regola provenga da uno schema. Il criterio dice: i suoi elementi si incollano, ed è ricoperto da pezzi che provengono da schemi.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere uno schema e un morfismo con i punti a valori negli anelli;
- decidere se una regola sugli anelli o sugli schemi è un fascio di Zariski, e dimostrare che proviene da uno schema;
- costruire spazi proiettivi, Grassmanniane e fibrati proiettivi a partire dalla regola che rappresentano;
- calcolare spazi tangenti con i numeri duali, per equazioni, per gruppi di matrici e per Grassmanniane;
- lavorare con gruppi di schemi come $\operatorname{GL}_n$, le radici dell'unità e il nucleo dell'applicazione di Frobenius;
- descrivere famiglie di punti su una retta mediante polinomi, e dire che cos'è uno schema di Hilbert;
- spiegare perché i fibrati in rette, e gli oggetti con automorfismi, spesso non hanno uno spazio che li classifichi.

## Prerequisiti

Ti servono il [[yoneda-lemma|lemma di Yoneda]] e i [[representable-functor|funtori rappresentabili]] (F6, Capitolo 4). La @sec:fop-opening, @sec:fop-yoneda e la @sec:fop-zariski usano i Capitoli 1–4 di questo libro. Le sezioni successive usano morfismi propri (Capitolo 6), fibrati in rette e applicazioni allo spazio proiettivo (Capitolo 9), morfismi lisci (Capitolo 10) e famiglie piatte (Capitolo 11). Le varietà di Grassmanniane di G7, Capitolo 10, sono una buona preparazione per la @sec:fop-grassmannian.
