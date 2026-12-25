---
title: Insiemi
source: content/F1-proofs/04-sets/index.md
source_hash: "228f611d"
translator: agent
reviewed_by: ""
---

Scrivi i numeri che dividono 12: sono 1, 2, 3, 4, 6 e 12. Ora scrivi i numeri che dividono 18: sono 1, 2, 3, 6, 9 e 18. Ogni elenco è un unico oggetto con sei elementi, e possiamo confrontare i due oggetti. Quattro numeri, 1, 2, 3 e 6, compaiono in entrambi gli elenchi. Sono i divisori comuni di 12 e 18, e il più grande di essi, 6, è il massimo comun divisore. La @fig:sets-opening rappresenta i due elenchi con due cerchi sovrapposti, e i numeri comuni stanno nella zona colorata in cui si incontrano.

::: figure fig:sets-opening {fig=f1-sets-opening width=0.6}
I divisori di 12 (l'insieme $A$) e i divisori di 18 (l'insieme $B$). La zona colorata contiene i numeri presenti in entrambi gli insiemi, $\{1, 2, 3, 6\}$: sono i divisori di 6.
:::

Una raccolta di oggetti che trattiamo come un unico oggetto è un insieme. Gli insiemi sono il linguaggio comune della matematica. Una retta nel piano è un insieme di punti, le soluzioni di un'equazione formano un insieme, e nei prossimi due capitoli una funzione e una relazione saranno insiemi di coppie. Questo capitolo ti dà le parole e i simboli di questo linguaggio: elementi, sottoinsiemi, unioni, intersezioni, differenze e complementari. Ti dà anche un metodo di dimostrazione che userai per il resto del libro. Per dimostrare che due insiemi sono uguali, prendi un elemento di uno e dimostra che appartiene all'altro, e poi fai lo stesso nella direzione opposta. Il capitolo si conclude con un'avvertenza. Non tutte le raccolte che possiamo descrivere sono insiemi, e Bertrand Russell nel 1901 trovò una descrizione che porta a una contraddizione.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un insieme mediante un elenco dei suoi elementi e mediante una proprietà, e stabilire se un oggetto è un elemento di un insieme;
- distinguere tra «appartiene a» e «è un sottoinsieme di»;
- dimostrare che un insieme è un sottoinsieme di un altro, e dimostrare che due insiemi sono uguali mostrando due inclusioni;
- calcolare unioni, intersezioni, differenze e complementari, e rappresentarli con diagrammi di Venn;
- dimostrare leggi degli insiemi, come le leggi distributive e le leggi di De Morgan, a partire dalle leggi della logica;
- calcolare l'unione e l'intersezione di una famiglia infinita di intervalli;
- elencare i sottoinsiemi di un insieme finito, e contare i sottoinsiemi e le coppie ordinate di insiemi finiti;
- spiegare la contraddizione di Russell e come la matematica la evita.

## Prerequisiti

Hai bisogno della logica del Capitolo 1: i connettivi «e», «o» e «non», l'implicazione «se $P$ allora $Q$», il bicondizionale «$P$ se e solo se $Q$», e le leggi di De Morgan per gli enunciati. Dal Capitolo 2 hai bisogno dei quantificatori «per ogni» e «esiste» e della negazione di enunciati quantificati. Dal Capitolo 3 hai bisogno delle dimostrazioni dirette, delle dimostrazioni per assurdo e dei controesempi. Dalla scuola hai bisogno dei numeri interi, razionali e reali, degli intervalli della retta dei numeri e degli insiemi delle soluzioni di un'equazione.
