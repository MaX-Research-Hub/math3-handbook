---
title: "Due condizioni insieme: sistemi di equazioni"
source: content/S14-linear-functions/06-two-conditions/index.md
source_hash: "6dac221d"
translator: agent
reviewed_by: ""
---

Mai ha 10 monete in tasca. Alcune sono monete da 2 e altre sono monete da 5, e insieme valgono 32. Quante monete di ogni tipo ha? Sia $x$ il numero di monete da 2 e $y$ il numero di monete da 5. Il primo dato dice che $x + y = 10$. Il secondo dato dice che $2x + 5y = 32$. La @fig:tcs-opening mostra i grafici delle due equazioni.

::: figure fig:tcs-opening {fig=s14-tcs-opening width=0.6}
I grafici di $x + y = 10$ e $2x + 5y = 32$. Ogni retta contiene tutte le coppie che soddisfano un dato. Le due rette si incontrano in un punto, $(6, 4)$: 6 monete da 2 e 4 monete da 5.
:::

Ogni dato ha molte soluzioni. Sei monete da 2 e quattro monete da 5 fanno 10 monete, ma anche tre e sette fanno 10. Le coppie $(6, 4)$ e $(1, 6)$ valgono entrambe 32, ma $(1, 6)$ dà solo 7 monete. Una sola coppia soddisfa entrambi i dati: $(6, 4)$. Verifica: $6 + 4 = 10$ e $2 \times 6 + 5 \times 4 = 12 + 20 = 32$. Nella figura, questa coppia è il punto in cui le due rette si incontrano.

Due equazioni che devono valere insieme formano un sistema. Questo capitolo definisce i sistemi e le loro soluzioni, li risolve con tabelle e con grafici, e dimostra che un sistema di due equazioni lineari ha esattamente una soluzione, nessuna soluzione o infinite soluzioni. I Capitoli 7 e 8 presentano poi due metodi che trovano sempre la soluzione esatta.

::: note {for=teachers}
Il capitolo definisce un sistema di due equazioni lineari in due incognite e la sua soluzione, una coppia che soddisfa entrambe le equazioni. Risolve i sistemi $x + y = s$, $ax + by = c$ con una tabella, e dimostra che il valore di $ax + by$ varia di $a - b$ a ogni passo lungo la prima retta. Poi dimostra che le soluzioni sono i punti comuni dei due grafici, e risolve sistemi con un grafico e una verifica. La terza sezione dimostra che c'è esattamente una soluzione quando le pendenze sono diverse, nessuna soluzione per rette parallele, e infinite soluzioni quando le due equazioni danno la stessa retta. Dimostra anche che un sistema non ha mai esattamente due soluzioni. L'ultima sezione trasforma problemi in sistemi. Gli errori tipici sono: una coppia verificata in una sola equazione, un punto letto da un grafico considerato esatto, e «stessa pendenza, quindi nessuna soluzione» senza controllare le intercette. Gli studenti confondono anche le unità di misura nelle due equazioni di un problema.
:::

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un sistema di due equazioni a partire da due dati, e verificare se una coppia è una soluzione;
- risolvere un sistema con una tabella, quando un'equazione è $x + y = s$;
- risolvere un sistema con un grafico, e verificare il punto in entrambe le equazioni;
- spiegare perché un punto letto da un grafico può essere sbagliato, e quando il grafico dà solo una stima;
- decidere dalle pendenze e dalle intercette se un sistema ha una soluzione, nessuna soluzione o infinite soluzioni;
- spiegare perché un sistema di due equazioni lineari non ha mai esattamente due soluzioni;
- trasformare un problema con due incognite in un sistema, risolverlo e verificare la risposta nel problema.

## Prima di cominciare

Dal Capitolo 3 ti servono le [[linear-equation-in-two-variables|equazioni lineari in due variabili]] $px + qy = r$, e il fatto che il grafico di un'equazione di questo tipo è una retta. Ti servono anche la [[slope-intercept-form|forma esplicita]] $y = mx + b$, la [[slope-of-line|pendenza]] e l'[[y-intercept|intercetta verticale]]. Dal Capitolo 4 ti serve il fatto che per due punti distinti passa esattamente una retta. Dal Capitolo 5 ti serve il teorema che due rette diverse non verticali sono parallele esattamente quando hanno la stessa pendenza. Da S11 ti serve la [[solution|soluzione]] di un'equazione, e i passi che risolvono le [[linear-equation|equazioni lineari]] in un'incognita.
