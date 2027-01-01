---
title: Note
source: content/C5-data-analysis/01-data-as-matrices/notes.md
source_hash: "d3025bf5"
translator: agent
reviewed_by: ""
---

## Storia

P. C. Mahalanobis definì la sua distanza nel 1936 per confrontare gruppi di persone in base alle misurazioni del cranio e del corpo, e il suo articolo tiene conto delle correlazioni tra le misurazioni [@mahalanobis1936]. I. J. Schoenberg trovò nel 1935 il test per una matrice di distanze euclidee al quadrato che il Capitolo 3 dimostra [@schoenberg1935]. D. B. Rubin definì nel 1976 i dati mancanti in modo casuale e osservati in modo casuale, e mostrò quando il meccanismo può essere ignorato in una verosimiglianza [@rubin1976]. Il libro di J. W. Tukey del 1977 fece dell'analisi esplorativa dei dati una disciplina, con grafici disegnati a mano [@tukey1977]. R. Bellman scrisse della «maledizione della dimensionalità» nel suo libro sulla programmazione dinamica del 1957, e il suo libro del 1961 sul controllo adattivo rese nota l'espressione [@bellman1961].

Gli insiemi di dati hanno le loro storie. R. A. Fisher usò nel 1936 le misurazioni dell'iris di E. Anderson per introdurre il suo discriminante lineare [@fisher1936; @anderson1935], e J. C. Bezdek e altri elencarono gli errori nelle copie che circolarono [@bezdek1999]. K. B. Gorman, T. D. Williams e W. R. Fraser misurarono i pinguini dal 2007 al 2009 [@gorman2014]. A. Azzalini e A. W. Bowman analizzarono le eruzioni dell'Old Faithful nell'agosto 1985 [@azzalini1990]. I vini rossi provengono da P. Cortez e altri [@cortez2009], e i tumori da W. N. Street, W. H. Wolberg e O. L. Mangasarian [@street1993]. E. Alpaydin e C. Kaynak raccolsero le cifre [@alpaydin1998], e J. R. Quinlan usò le automobili di Auto MPG [@quinlan1993]. W. W. Zachary osservò la scissione del club di karate [@zachary1977], e le posizioni delle città provengono da GeoNames [@geonames].

## Dove porta

Il Capitolo 2 adatta modelli lineari alle automobili, con le codifiche della @sec:dmx-variables. Il Capitolo 3 calcola le componenti principali dei dati standardizzati e dimostra il teorema di Schoenberg per lo scaling multidimensionale. Il Capitolo 5 classifica con la distanza di Mahalanobis e con i primi vicini, dove ritorna il @thm:dmx-distance-concentration. Il Capitolo 8 riempie i cavalli vapore mancanti con EM, e il Capitolo 12 completa una matrice con molti buchi.

## Altri libri

Jolliffe [@jolliffe2002] discute a lungo la scelta tra matrice di covarianza e matrice di correlazione per le componenti principali. Strang [@strang2019] tratta la matrice di Gram e le matrici di distanza dal lato dell'algebra lineare. Tukey [@tukey1977] resta il miglior libro sull'esplorazione dei dati.
