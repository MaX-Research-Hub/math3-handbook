---
title: Note
source: content/C5-data-analysis/08-mixture-models/notes.md
source_hash: "e6902647"
translator: agent
reviewed_by: ""
---

## Storia

K. Pearson adattò la prima mistura di due curve normali nel 1894, a un istogramma asimmetrico di 1000 granchi di Napoli misurati da W. F. R. Weldon. Uguagliò cinque momenti e risolse a mano un'equazione di nono grado [@pearson1894]. S. Yakowitz e J. Spragins dimostrarono nel 1968 che le misture finite di leggi normali sono identificabili [@yakowitz1968].

A. Dempster, N. Laird e D. Rubin diedero la forma generale nel 1977, le diedero il nome, dimostrarono che la verosimiglianza non diminuisce mai e diedero la velocità di convergenza in termini di informazione mancante [@dempster1977]. La loro dimostrazione di convergenza dei parametri presentava una lacuna. C. F. J. Wu la trovò e diede condizioni corrette nel 1983 [@wu1983]. R. Neal e G. Hinton interpretarono EM come un'ascesa per coordinate su un'unica funzione nel 1998, cosa che giustificò le varianti incrementali e sparse [@neal1998].

D. Rubin definì i meccanismi dei dati mancanti nel 1976 e mostrò quando il meccanismo può essere ignorato [@rubin1976]. G. Schwarz ricavò il criterio informativo bayesiano nel 1978 come approssimazione della probabilità a posteriori di un modello [@schwarz1978]. I dati di Old Faithful provengono da A. Azzalini e A. W. Bowman [@azzalini1990], i pinguini da K. Gorman, T. Williams e W. Fraser [@gorman2014], e le automobili da R. Quinlan [@quinlan1993].

## Sbocchi

Il volume C12 Matematica dell'apprendimento automatico tratta i modelli a variabili latenti e l'inferenza variazionale, dove l'ELBO della @def:gmm-elbo viene massimizzata su una famiglia di leggi semplici $q$. Questo capitolo omette le misture di leggi $t$ e altre leggi non normali, le misture bayesiane, le forme accelerate di EM e i dati mancanti non casuali. Questi ultimi richiedono un modello del meccanismo. McLachlan e Peel trattano i primi tre.

## Altri libri

G. McLachlan e D. Peel [@mclachlan2000] trattano in profondità le misture finite, con l'identificabilità, la verosimiglianza non limitata e la scelta del numero di componenti. C. Bishop [@bishop2006, Capitolo 9] ricava EM per le misture gaussiane, il limite k-means e il punto di vista dell'ELBO. T. Hastie, R. Tibshirani e J. Friedman [@hastie2009, Sezione 8.5] presentano EM come una massimizzazione su due blocchi di variabili.
