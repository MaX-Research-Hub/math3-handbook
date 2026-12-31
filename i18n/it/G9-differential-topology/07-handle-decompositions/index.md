---
title: Decomposizioni in manici
source: content/G9-differential-topology/07-handle-decompositions/index.md
source_hash: "db510e6c"
translator: agent
reviewed_by: ""
---

Una cella di dimensione $1$ in una superficie è un segmento, e un segmento non ha larghezza. Dagli una larghezza, e diventa una striscia che puoi incollare al bordo di un disco. La @fig:hndl-opening mostra le celle spesse di dimensione $3$. Ognuna di esse è una palla, e l'unica differenza è la parte della sua superficie che viene incollata. Sai costruire ogni varietà compatta con questi mattoni, e cosa puoi cambiare nell'elenco dei mattoni senza cambiare la varietà?

::: figure fig:hndl-opening {fig=g9-hndl-opening width=1.0}
I quattro manici di dimensione $3$, incollati lungo la parte scura della loro superficie. (a) Indice $0$, una palla che non viene incollata da nessuna parte. (b) Indice $1$, un'asta che viene incollata alle sue due estremità. (c) Indice $2$, una piastra che viene incollata lungo il suo bordo. (d) Indice $3$, una palla che chiude un buco.
:::

In questo capitolo leggiamo una funzione di Morse come un elenco di questo tipo. Un punto critico di indice $\lambda$ è un manico di indice $\lambda$. I manici si possono ordinare, capovolgere e fare scorrere l'uno sull'altro. Per un complesso di catene uno scorrimento è un passo nella forma normale di Smith. Quindi calcoliamo con le varietà quasi come con le matrici.

Una prima lettura può limitarsi alle Sezioni 7.1-7.6 e, dalla Sezione 7.8, alla chirurgia con la sua traccia (@def:hndl-surgery, @prop:hndl-trace). I Capitoli 8 e 9 si basano su questi risultati. La Sezione 7.7, il resto della Sezione 7.8 e la Sezione 7.9 possono aspettare. Il Capitolo 8 usa quattro fatti di lì: l'elenco delle superfici chiuse (@thm:hndl-surfaces), la superficie che un nodo delimita (@lem:hndl-seifert), il teorema di Lickorish e Wallace (@thm:hndl-lickorish-wallace) e l'esempio $E_8$ (@ex:hndl-e8). Puoi consultarli quando ti servono.

## Obiettivi

Dopo questo capitolo potrai:

- incollare un manico a una varietà e dire quali dati dell'incollaggio contano;
- trasformare una funzione di Morse in una decomposizione in manici, e una decomposizione in manici in una funzione di Morse;
- disporre i manici secondo l'ordine degli indici, e rimuovere i manici di indice $0$ e $n$ che non servono;
- scrivere il complesso di catene di una decomposizione in manici a partire dai numeri d'intersezione, e dimostrarne la dualità di Poincaré per un cobordismo;
- fare scorrere un manico sull'altra, e dire che cosa ciò fa alle matrici;
- classificare le superfici chiuse con strisce su un disco;
- calcolare la forma d'intersezione di una varietà di dimensione $4$ e l'omologia del suo bordo a partire da un link con framing;
- calcolare gruppi di omologia con un programma che lavora con interi esatti.

## Prerequisiti

Dal Capitolo 4 ti servono i numeri d'intersezione (@def:oint-intersection-number) e i numeri di allacciamento (@def:oint-linking-number). Dal Capitolo 5 ti servono il teorema di prolungamento dell'isotopia (@thm:tubn-isotopy-extension), il teorema del disco (@thm:tubn-disc), i collari e l'incollaggio (@thm:tubn-collar, @prop:tubn-gluing) e gli angoli (@prop:tubn-corners). Dal Capitolo 6 ti servono le funzioni di Morse con campi di tipo gradiente (@def:mrse-gradient-like) e i due dischi di un punto critico (@prop:mrse-discs). Da G5 ti servono l'[[relative-homology|omologia relativa]] con le sue successioni esatte (@prop:exc-pair-sequence), il [[sphere-map-degree|grado]] di un'applicazione tra sfere, il teorema di dualità (@thm:pdual-duality) e la classificazione delle superfici (@thm:cw-classification). I calcoli usano la [[smith-normal-form|forma normale di Smith]] di una matrice a interi.
