---
title: Note
source: content/S22-statistics/05-z-scores/notes.md
source_hash: "7abadbcb"
translator: agent
reviewed_by: ""
---

## Storia

Le parole di questo capitolo risalgono alla fine del XIX secolo, quando Francis Galton e altri misurarono un gran numero di persone. Nel 1879 Donald McAlister propose i nomi «quartile superiore» e «quartile inferiore» per i due valori che, insieme alla media, dividono una curva di errori in quattro parti uguali. Osservò che corrispondono agli «errori probabili» della teoria degli errori [@miller2026q]. Per una curva normale, l'errore probabile è $0.6745\sigma$, la distanza dalla media a un quartile che abbiamo trovato nella @sec:zsc-percentiles. Galton scrisse del quartile superiore e di quello inferiore in una relazione del 1882 [@miller2026q]. Nel 1885, in una relazione sul suo laboratorio per misurare persone, chiamò il valore mediano «il 50° percentile» [@miller2026p].

Il diagramma a scatola e le sue recinzioni vengono dal libro di John Tukey del 1977 sull'analisi esplorativa dei dati [@tukey1977]. Tukey segnava i valori oltre le recinzioni come valori da riconsiderare, non come errori. La @prop:zsc-normal-box mostra perché questa è una buona regola per una lista normale: segnala solo circa 7 valori su 1000.

## Dove porta questo capitolo

Il Capitolo 6 moltiplica i punteggi z di due liste, valore per valore, e prende la media. Il risultato è il coefficiente di correlazione. Il Capitolo 8 trasforma una media campionaria in un punteggio z con il suo errore standard, e i Capitoli 9 e 10 usano i percentili $z_{97.5} = 1.96$ e $z_{95} = 1.645$ per gli intervalli di confidenza e i test. In P1, i percentili di una lista diventano i quantili di una distribuzione.

## Altri libri

Freedman, Pisani e Purves [@freedman2007] lavorano con «unità standard» e usano la curva normale per percentuali e percentili dei dati, con molti esercizi tratti da indagini reali. Diez, Çetinkaya-Rundel e Barr [@diez2019] presentano i punteggi z e i percentili della distribuzione normale nella loro Sezione 4.1, con dati reali. Tukey [@tukey1977] disegna diagrammi a scatola a mano e mostra molti modi per vedere la forma di una lista.
