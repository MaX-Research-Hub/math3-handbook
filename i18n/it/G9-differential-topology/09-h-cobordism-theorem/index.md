---
title: Il teorema dell'h-cobordismo
source: content/G9-differential-topology/09-h-cobordism-theorem/index.md
source_hash: "0707c64f"
translator: agent
reviewed_by: ""
---

Qualcuno ti dà una varietà $W$ fra due varietà $V$ e $V'$, come un lungo elenco di manici. Sembra complicato, ma tutti i manici potrebbero essere superflui, come nella @fig:hcob-opening. Riesci a scoprire con un calcolo tra interi se $W$ è soltanto un cilindro $V \times [0, 1]$?

::: figure fig:hcob-opening {fig=g9-hcob-opening width=1.0}
Due disegni dello stesso cobordismo. (a) Da $V$ fino a $V'$ con molti manici che si sovrappongono. (b) Il cilindro $V \times [0, 1]$. Se la dimensione è almeno $6$ e tutti i gruppi fondamentali sono banali, l'omologia decide se (a) può essere trasformato in (b).
:::

Il teorema dell'h-cobordismo di Smale risponde a questa domanda per le varietà semplicemente connesse di dimensione almeno $6$. Il calcolo è quello dell'omologia relativa. La dimostrazione elimina i manici due alla volta. Al centro c'è una mossa dalla lunga storia, il trucco di Whitney: trasforma un numero algebrico di punti di intersezione in uno geometrico. Una conseguenza è la congettura di Poincaré in tutte le dimensioni tranne $3$ e $4$.

Una prima lettura può limitarsi all'enunciato (@sec:hcob-statement), ai due teoremi di cancellazione con i loro esempi, alla dimostrazione nella @sec:hcob-matrix e alle conseguenze nella @sec:hcob-spheres. Nella dimostrazione del @thm:hcob-first-cancellation puoi saltare i passi 2, 4 e 5, e nella @sec:hcob-whitney la dimostrazione del @lem:hcob-frame. La @sec:hcob-limits è un resoconto senza dimostrazioni. Il Capitolo 10 richiede il teorema e i risultati sulle sfere di omotopia.

## Obiettivi

Dopo questo capitolo potrai:

- dire che cos'è un h-cobordismo e verificarlo con l'omologia per le varietà semplicemente connesse;
- enunciare il teorema dell'h-cobordismo e dire dove entra ogni ipotesi;
- cancellare due manici le cui sfere si incontrano in un punto;
- trovare un disco di Whitney per due punti di intersezione di segno opposto, e spiegare perché la dimensione $4$ è troppo piccola;
- scambiare un 1-manico con un 3-manico;
- ridurre una matrice intera con determinante $\pm 1$ alla matrice identità con scorrimenti, a mano e con un programma;
- riconoscere dischi e sfere di dimensione $6$ e superiore con la loro omologia;
- fare esempi che mostrano che cosa va storto per altri gruppi fondamentali e in dimensione $5$.

## Prerequisiti

Dal Capitolo 7 servono le decomposizioni in manici con il loro ordine (@thm:hndl-rearrangement), le matrici del complesso di catene dei manici (@thm:hndl-boundary-operator), la decomposizione duale (@prop:hndl-dual, @thm:hndl-duality), gli scorrimenti (@prop:hndl-slide) e la coppia standard (@prop:hndl-standard-pair). Dal Capitolo 5 servono il teorema di prolungamento delle isotopie (@thm:tubn-isotopy-extension), il teorema del disco (@thm:tubn-disc) e l'incollaggio (@prop:tubn-isotopic-gluing). Dal Capitolo 4 servono i numeri di intersezione (@def:oint-intersection-number). Dal Capitolo 2 servono la posizione generale per i dischi (@prop:trnv-discs) e i complementari di sottovarietà (@prop:trnv-complement). Da G5 serve il gruppo fondamentale con il teorema di van Kampen (@thm:svk-van-kampen), e l'omologia relativa con l'escissione (@prop:exc-pair-sequence, @thm:exc-excision). Le Sezioni 9.1 e 9.2 usano la parola cobordismo del Capitolo 8 (@def:cobd-cobordism).
