---
title: "La retta per due punti"
source: content/S14-linear-functions/04-two-points/index.md
source_hash: "88c790f0"
translator: agent
reviewed_by: ""
---

Una compagnia di taxi applica un importo fisso per ogni corsa e lo stesso importo per ogni chilometro. Lan paga 14 per una corsa di 3 km. La settimana seguente paga 22 per una corsa di 7 km. Vuole la regola del prezzo, così da poter prevedere il costo di una corsa di 12 km. La @fig:tpt-opening mostra le sue due corse come due punti. La regola del prezzo è una funzione lineare, quindi il suo grafico è una retta, e questa retta passa per entrambi i punti.

::: figure fig:tpt-opening {fig=s14-tpt-opening width=0.6}
Due corse in taxi: 3 km per 14 e 7 km per 22. La retta per i due punti è il grafico della regola del prezzo. Da una corsa all'altra la distanza aumenta di 4 km e il prezzo aumenta di 8, quindi ogni chilometro costa 2.
:::

Bastano due punti. Dalla prima corsa alla seconda la distanza aumenta di 4 km e il prezzo aumenta di 8. Quindi ogni chilometro costa $8 \div 4 = 2$, e questa è la pendenza. Una corsa di 3 km costa 14, e 3 km costano $3 \times 2 = 6$, quindi l'importo fisso è $14 - 6 = 8$. La regola è $y = 2x + 8$, e una corsa di 12 km costa $2 \times 12 + 8 = 32$.

Nel Capitolo 3 abbiamo scritto l'equazione di una retta quando conoscevamo la sua pendenza e il punto in cui interseca l'asse verticale. Nella pratica quel punto lo conosciamo raramente. Conosciamo due punti, come Lan, oppure un punto e la pendenza. Questo capitolo trova l'equazione della retta in ciascun caso e dimostra che l'equazione è sempre la stessa, qualunque siano i punti della retta che usiamo. Poi usa la retta per due punti per stimare valori compresi tra i due.

::: note {for=teachers}
Il capitolo dimostra la forma punto-pendenza $y - y_1 = m(x - x_1)$ della retta per un punto con una data pendenza. Poi dimostra che per due punti con prima coordinata diversa esiste esattamente una retta non verticale, e ne dà la pendenza e l'intercetta. La dimostrazione dell'unicità è pura algebra: sottraiamo le due equazioni. La terza sezione trasforma due fatti di una situazione in una regola lineare. L'ultima sezione tratta l'interpolazione lineare, la stima di un valore fra due valori noti, e avverte contro le stime ben fuori dai dati. Gli errori tipici sono un segno perso in $y - (-3)$, una pendenza con la variazione verticale e la variazione orizzontale prese in ordine diverso, e una formula per una retta verticale che divide per 0. Gli studenti si fidano anche di stime ben fuori dai dati.
:::

## Obiettivi

Dopo questo capitolo saprai:

- scrivere l'equazione della retta per un punto con una data pendenza, in forma punto-pendenza e in forma esplicita;
- scrivere l'equazione della retta per due punti dati;
- riconoscere quando due punti danno una retta verticale e scriverne l'equazione;
- spiegare perché l'equazione non dipende dai due punti della retta che usi;
- trasformare due fatti di una situazione in una regola lineare e dire cosa significano la pendenza e l'intercetta;
- stimare un valore fra due valori noti per interpolazione lineare;
- spiegare perché una stima ben fuori dai dati può essere sbagliata.

## Prima di cominciare

Dal Capitolo 2 ti serve la [[slope-of-line|pendenza]] fra due punti. Ti serve anche il criterio del Capitolo 2 per un punto su una retta. Un punto sta sulla retta per $A$ con pendenza $m$ esattamente quando la pendenza da $A$ al punto è $m$. Dal Capitolo 3 ti serve la [[slope-intercept-form|forma esplicita]] $y = mx + b$, l'[[y-intercept|intercetta verticale]] e le equazioni $x = k$ delle rette verticali. Devi risolvere [[linear-equation|equazioni lineari]] in un'incognita, come in S11, Capitoli 6 e 7, e calcolare con numeri negativi e frazioni, come in S10.
