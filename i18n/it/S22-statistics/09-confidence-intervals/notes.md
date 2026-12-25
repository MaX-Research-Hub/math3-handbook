---
title: Note
source: content/S22-statistics/09-confidence-intervals/notes.md
source_hash: "c0d8da6b"
translator: agent
reviewed_by: ""
---

## Storia

William Sealy Gosset (1876-1937) nel 1899 accettò un posto di chimico alla birreria Guinness di Dublino [@oconnor2003go]. Lì dovette trarre conclusioni da campioni piccoli, per il controllo di qualità della birra [@oconnor2003go]. Gosset trovò la forma della distribuzione $t$ in parte per via matematica e in parte con esperimenti su numeri casuali, uno dei primi usi della simulazione [@oconnor2003go]. Pubblicò nel 1908 sotto lo pseudonimo «Student» [@student1908].

Jerzy Neyman (1894-1981) formulò la teoria degli intervalli di confidenza a Londra tra il 1934 e il 1938 [@oconnor2003ne]. Il suo articolo del 1937 [@neyman1937] espone la teoria in modo completo. Un articolo precedente di Neyman sul campionamento [@neyman1934] confrontava campioni casuali con campioni scelti a giudizio di chi fa l'indagine.

## Dove porta questo capitolo

Il Capitolo 10 pone la domanda opposta. Invece di tutti i valori di $p$ compatibili con i dati, chiede se un singolo valore dichiarato sia compatibile. Il @thm:cfi-cover ritorna anche lì: un test al livello del 5% rifiuta un valore esattamente quando l'intervallo al 95% non lo contiene. In P1 il teorema del limite centrale viene dimostrato, e il metodo di questo capitolo diventa esatto nel limite.

## Altri libri

Freedman, Pisani e Purves [@freedman2007] spiegano con cura che cosa significa un livello di confidenza, con molti esempi di sondaggi e dei loro errori. Diez, Çetinkaya-Rundel e Barr [@diez2019] costruiscono l'intervallo per una proporzione a partire da simulazioni, come fa la Sezione 3.
