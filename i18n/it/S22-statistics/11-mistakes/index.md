---
title: "Errori con la statistica"
source: content/S22-statistics/11-mistakes/index.md
source_hash: "873e2c2e"
translator: agent
reviewed_by: ""
---

Nell'autunno del 1973, 4526 persone fecero domanda ai sei dipartimenti più grandi della scuola di dottorato dell'Università della California a Berkeley. Dei 2691 uomini, il 44.5% fu ammesso. Delle 1835 donne, solo il 30.4% fu ammesso [@bickel1975]. Una differenza di 14 punti percentuali sembra un forte indizio di una preferenza dei dipartimenti per gli uomini. Ma ogni dipartimento decideva da solo sui propri candidati. Dobbiamo quindi esaminare i dipartimenti uno alla volta.

::: figure fig:mis-opening {fig=s22-mis-opening width=1}
I tassi di ammissione degli uomini (punti vuoti) e delle donne (punti pieni) nei sei dipartimenti più grandi di Berkeley nel 1973 [@bickel1975]. Le linee tratteggiate rappresentano i tassi complessivi di tutti e sei i dipartimenti.
:::

La @fig:mis-opening mostra i tassi di ciascun dipartimento. In quattro dei sei dipartimenti, le donne ebbero il tasso più alto. Nel dipartimento A, l'82% delle donne fu ammesso, contro il 62% degli uomini. Quindi il confronto dei totali indica una direzione, mentre il confronto all'interno dei dipartimenti indica la direzione opposta, oppure non mostra quasi alcuna differenza. Entrambi i confronti usano gli stessi conteggi reali. Questo capitolo spiega come sia possibile. Raccoglie anche altri modi comuni in cui numeri corretti portano a conclusioni sbagliate, e per ciascuno dimostra perché inganna.

::: note {for=teachers}
Ogni sezione parte da un errore che gli studenti possono trovare sui giornali e poi dimostra un breve enunciato che lo spiega. Le dimostrazioni usano solo medie ponderate, le regole di probabilità di S21 e l'algebra delle frazioni. I dati di Berkeley sono reali; gli altri insiemi di dati sono inventati e contrassegnati come tali. I Capitoli 7 e 10 espongono la teoria della regressione e dei test; questo capitolo esamina i modi in cui vengono fraintesi.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. individuare un asse troncato o un pittogramma in un grafico e calcolare di quanto ingrandisce un cambiamento;
2. spiegare il paradosso di Simpson con la formula di un tasso come media ponderata e confrontare gruppi con pesi uguali;
3. distinguere una correlazione o una serie temporale da una causa, e spiegare la regressione verso la media;
4. spiegare perché un risultato significativo può derivare da un'ipotesi nulla vera più spesso di quanto suggerisca il livello $\alpha$, e correggere il livello per molti test;
5. distinguere una variazione in punti percentuali da una variazione percentuale e combinare variazioni percentuali successive.

## Che cosa ti serve

Dal Capitolo 1 ti servono le [[confounding-variable|variabili confondenti]] (@def:sty-confounding), il tasso di un gruppo come media ponderata (@prop:sty-rate-mix) e gli [[randomized-controlled-experiment|esperimenti controllati randomizzati]] (@def:sty-rce). Dal Capitolo 2 ti serve la [[weighted-mean|media ponderata]] (@def:dst-weighted). Dal Capitolo 6 ti servono correlazione e causa (@sec:crr-cause), e dal Capitolo 7 l'[[regression-effect|effetto di regressione]] (@def:lsl-regression-effect). Dal Capitolo 10 ti servono il [[p-value-school|valore p]] e il [[significance-level-school|livello di significatività]] (@def:tst-pvalue, @def:tst-level). Da S21 ti serve la [[base-rate|probabilità di base]] (@ex:bay-table), la probabilità di un'unione (@prop:eql-at-most) e la [[percent-change|variazione percentuale]] da S9.
