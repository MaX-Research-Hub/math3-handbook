---
title: "Lo stesso fattore: progressioni geometriche"
source: content/S20-sequences-and-series/04-geometric-sequences/index.md
source_hash: "99fd7cfd"
translator: agent
reviewed_by: ""
---

Una pallina cade da un'altezza di 2 m. Dopo ogni rimbalzo sale a $\frac34$ dell'altezza da cui è caduta. A che altezza sale dopo il 10º rimbalzo? Dopo quale rimbalzo sale meno di 1 cm? Smetterà mai di rimbalzare?

::: figure fig:gsq-opening {fig=s20-gsq-opening width=0.8}
La pallina della domanda iniziale. Cade da 2 m, poi sale a 1.5 m, 1.125 m, 0.84 m e 0.63 m. Ogni altezza è $\frac34$ dell'altezza precedente.
:::

Le altezze sono $2, 1.5, 1.125, 0.84375, \dots$ metri. Le loro differenze non sono uguali, quindi non formano una progressione aritmetica. Ma ogni altezza è la precedente moltiplicata per lo stesso numero $\frac34$. Dopo 10 rimbalzi la pallina sale a $2 \cdot \left(\frac34\right)^{10} \approx 0.113$ m. In questo capitolo studiamo le successioni in cui ogni termine è il termine precedente moltiplicato per lo stesso fattore. Queste successioni descrivono rimbalzi, formati della carta, note musicali e risparmi.

::: note {for=teachers}
In S18 si è vista la crescita con un fattore fisso, con valori positivi. Questo capitolo trasforma l'idea in una successione, con un primo termine qualsiasi e una ragione qualsiasi diversa da 0. Gli strumenti principali sono $a_n = a_1 r^{n-1}$, i logaritmi per trovare il primo termine oltre una certa soglia e la disuguaglianza di Bernoulli per la grandezza di $r^n$. Il fatto che $r^n$ si avvicini a 0 per $|r| < 1$ ritorna nei Capitoli 10 e 11. Le somme delle progressioni geometriche sono rimandate al Capitolo 5.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. stabilire se una successione è geometrica e trovare la sua ragione;
2. trovare un termine qualsiasi di una progressione geometrica a partire dal primo termine e dalla ragione, oppure da due suoi termini;
3. stabilire se un numero è un termine, e usare i logaritmi per trovare il primo termine sopra o sotto una certa soglia;
4. descrivere il comportamento dei termini per ogni tipo di ragione: positiva o negativa, maggiore o minore di 1 in valore assoluto;
5. usare il fatto che il quadrato di ogni termine è il prodotto dei suoi vicini, e inserire medie geometriche tra due numeri;
6. descrivere formati della carta, scale musicali, rimbalzi e interesse composto con progressioni geometriche.

## Che cosa ti serve

Dal Capitolo 1 ti servono le [[number-sequence|successioni]], i loro [[sequence-term|termini]] $a_1, a_2, a_3, \dots$, la [[nth-term|formula per l'n-esimo termine]] e le successioni [[increasing-sequence|crescenti]] e [[decreasing-sequence|decrescenti]]. Dal Capitolo 2 ti serve la [[arithmetic-sequence|progressione aritmetica]] e la sua [[common-difference|ragione]]. Da S18 ti servono il [[growth-factor|fattore di crescita]], la [[exponential-growth|crescita esponenziale]] e il [[exponential-decay|decadimento esponenziale]], la disuguaglianza di Bernoulli (@prop:dbl-bernoulli) e il [[logarithm|logaritmo]]. Da S17 ti serve la [[geometric-mean|media geometrica]], e da S15 il fatto che la media di due numeri positivi è maggiore o uguale alla loro media geometrica (@prop:mm-mean).
