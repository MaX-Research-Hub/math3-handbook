---
title: "Una somma infinita può essere finita?"
source: content/S20-sequences-and-series/10-infinite-sums/index.md
source_hash: "f749e546"
translator: agent
reviewed_by: ""
---

Lan è a 1 m da un muro. Cammina metà della distanza, $\frac12$ m. Poi cammina metà di quello che resta, $\frac14$ m, poi di nuovo metà del resto, e così via. Dopo ogni passo resta uno spazio, quindi l'elenco dei passi non finisce mai. Quanto cammina Lan in tutto? Ogni passo aggiunge una lunghezza positiva e i passi sono infiniti. Il totale può essere un numero finito?

::: figure fig:inf-opening {fig=s20-inf-opening width=0.38}
Un quadrato di area 1. Metà è scura, poi metà del resto, poi di nuovo metà del resto. I pezzi $\frac12, \frac14, \frac18, \dots$ riempiono sempre più del quadrato e ogni volta resta uno spazio più piccolo.
:::

La @fig:inf-opening suggerisce la risposta 1. Ma non possiamo sommare infiniti numeri uno dopo l'altro, perché il lavoro non finisce mai. Questo capitolo dà un significato a una somma infinita. Sommiamo i primi $n$ termini e poi chiediamo dove vanno queste somme finite al crescere di $n$. Alcune somme infinite hanno un valore, alcune crescono oltre ogni numero e alcune saltano senza fine tra più valori.

::: note {for=teachers}
La @sec:inf-zeno parte dai rompicapi di Zenone e chiede che cosa significhi una somma infinita. La @sec:inf-partial-sums definisce una serie infinita, le sue somme parziali e la sua somma, con una tolleranza nello stile delle successioni che si stabilizzano del Capitolo 1. La @sec:inf-without-bound mostra serie le cui somme parziali superano ogni numero, tra cui la serie armonica. La @sec:inf-no-sum mostra una serie le cui somme parziali saltano e dimostra che i termini di una serie con somma tendono a zero. La @sec:inf-compare mostra che termini positivi con somme parziali limitate danno una somma e confronta serie. Questo libro non definisce i limiti in generale; lo fa N1, *Analisi*. L'errore tipico è credere che termini che tendono a zero diano sempre una somma. Chiedi agli studenti di scrivere le somme parziali $S_1, S_2, S_3$ di ogni nuova serie prima di fare congetture.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. scrivere le somme parziali di una serie infinita e trovarne una formula nei casi semplici;
2. dire che cosa significa che una serie ha una somma e verificarlo con una tolleranza;
3. dimostrare che una serie non ha somma quando le sue somme parziali superano ogni numero o saltano tra due valori;
4. dimostrare con il raggruppamento di Oresme che la serie armonica non ha somma;
5. usare la grandezza dei termini e un confronto con una serie nota per decidere se una serie ha somma.

## Che cosa ti serve

Dal Capitolo 1 ti serve una [[number-sequence|successione]], i suoi [[sequence-term|termini]], una [[increasing-sequence|successione crescente]] e l'idea di termini che si stabilizzano vicino a un numero. Dal Capitolo 3 ti serve la [[sum-of-first-terms|somma dei primi $n$ termini]]. Dal Capitolo 4 ti serve una [[geometric-sequence|progressione geometrica]] e la sua [[common-ratio|ragione]], e dal Capitolo 5 la [[geometric-sum|serie geometrica]] del @thm:gsm-sum. Dal Capitolo 6 ti servono la [[sigma-notation|notazione di sommatoria]] e la [[telescoping-sum|somma telescopica]], e dal Capitolo 8 la [[mathematical-induction|dimostrazione per induzione]]. Da S10 ti serve il [[absolute-value-as-distance|valore assoluto]] come distanza, e da S18 il [[number-e|numero $e$]] e il [[natural-log|logaritmo naturale]].
