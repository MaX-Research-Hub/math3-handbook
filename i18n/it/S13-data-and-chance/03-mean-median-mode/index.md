---
title: "Il centro dei dati: media, mediana e moda"
source: content/S13-data-and-chance/03-mean-median-mode/index.md
source_hash: "1a7cdef7"
translator: agent
reviewed_by: ""
---

Dieci alunni scrivono la paghetta di una settimana. Gli importi sono 5, 10, 10, 10, 15, 15, 20, 20, 25 e 120 monete. Ben somma i dieci importi e divide il totale in parti uguali, e dice che la paghetta tipica è 25. Mai mette gli importi in ordine, prende quello del centro e dice che è 15. Kim cerca l'importo che compare più spesso e dice che è 10. Chi ha ragione? Tutti e tre hanno fatto un calcolo corretto, e la @fig:mid-opening mostra i loro tre numeri in un diagramma a punti.

::: figure fig:mid-opening {fig=s13-mid-opening width=1}
La paghetta di 10 alunni in una settimana. La moda è 10, la mediana è 15 e la media è 25. Un alunno prende 120, molto più degli altri, e questo valore trascina la media verso destra.
:::

Ben ha trovato la media, Mai ha trovato la mediana e Kim ha trovato la moda. Ciascuno è un modo per indicare il centro dei dati con un solo numero. Solo due alunni su dieci prendono 25 o più, quindi il numero di Ben non descrive bene un alunno tipico. In questo capitolo impariamo i tre numeri, come trovarli da una lista o da una tabella, e come scegliere quello giusto.

::: note {for=teachers}
La media è nota da S8, dove gli alunni hanno livellato delle torri e imparato «somma e poi dividi». La prima sezione trova la media da una tabella delle frequenze e la stima da una tabella per classi. La seconda sezione definisce la mediana e dimostra che al massimo metà dei valori sta sotto di essa e al massimo metà sopra. La terza sezione definisce la moda, nomina i tre indici di posizione centrale, e dimostra che aggiungendo un numero a ogni valore si spostano tutti e tre di quel numero. La quarta sezione mostra che un valore anomalo sposta la media ma non la mediana, e dimostra che la media di dati simmetrici è il centro di simmetria. Gli errori tipici sono una mediana presa da una lista non ordinata e una media da una tabella divisa per il numero di righe. Altri sono una moda data come frequenza invece che come valore, e la media usata per dati fortemente asimmetrici.
:::

## Obiettivi

Dopo questo capitolo saprai:

- trovare la media di dati da una lista e da una tabella delle frequenze, e stimarla da una tabella delle frequenze per classi;
- trovare la mediana dei dati, sia per un numero dispari sia per un numero pari di valori;
- trovare la moda dei dati, anche qualitativi;
- dire come un valore anomalo cambia la media e la mediana;
- scegliere un indice di posizione centrale adatto ai dati, e spiegare la tua scelta.

## Prima di cominciare

Ti serve la media di S8: somma i valori e dividi la somma per il loro numero. Dal Capitolo 1 ti servono i [[numerical-data|dati quantitativi]], i [[categorical-data|dati qualitativi]] e la [[frequency-table|tabella delle frequenze]], e dal Capitolo 2 il [[dot-plot|diagramma a punti]], la [[grouped-frequency-table|tabella delle frequenze per classi]] e le forme dei [[symmetric-data|dati simmetrici]] e dei [[skewed-data|dati asimmetrici]].
