---
title: Note
source: content/C5-data-analysis/07-k-means/notes.md
source_hash: "65d1f7c2"
translator: agent
reviewed_by: ""
---

## Storia

H. Steinhaus pose il problema dei k-means nel 1956 per un corpo con densità assegnata. Chiese $k$ parti con la somma minima dei momenti d'inerzia rispetto ai loro centri e propose di alternare tra le parti e i centri [@steinhaus1956]. S. Lloyd trovò la stessa alternanza nel 1957 per i livelli di un quantizzatore nella modulazione a codici d'impulsi. Il suo memorandum ai Bell Laboratories fu pubblicato solo nel 1982 [@lloyd1982]. J. MacQueen diede il nome k-means al metodo nel 1967, in una forma che aggiorna una media dopo ogni punto [@macqueen1967].

J. Ward propose nel 1963 di unire a ogni passo i due gruppi con la minore perdita di una funzione obiettivo, usando la somma dei quadrati degli errori come esempio principale [@ward1963]. G. Lance e W. Williams diedero la formula di aggiornamento per i collegamenti comuni nel 1967 [@lance1967]. J. Gower e G. Ross mostrarono nel 1969 che il collegamento singolo è l'albero ricoprente minimo [@gower1969], la cui costruzione golosa era stata dimostrata da J. Kruskal nel 1956 [@kruskal1956].

P. Rousseeuw introdusse le silhouette nel 1987 [@rousseeuw1987], e L. Hubert e P. Arabie corressero l'indice di Rand per tenere conto del caso nel 1985 [@hubert1985]. R. Tibshirani, G. Walther e T. Hastie proposero la statistica gap nel 2001 [@tibshirani2001]. J. Kleinberg dimostrò il suo teorema d'impossibilità nel 2002 [@kleinberg2002]. S. Dasgupta mostrò nel 2008 che il problema è NP-difficile per due cluster in alta dimensione [@dasgupta2008], e D. Aloise e i suoi coautori diedero una breve dimostrazione nel 2009 [@aloise2009]. Sostituiva una dimostrazione di P. Drineas, A. Frieze, R. Kannan, S. Vempala e V. Vinay del 2004 che non era valida. D. Arthur e S. Vassilvitskii proposero k-means++ nel 2007, con la stima del @thm:kmc-plusplus [@arthur2007].

## Dove porta

Il volume C12 Matematica dell'apprendimento automatico tratta il clustering come parte dell'apprendimento non supervisionato.

## Altri libri

T. Hastie, R. Tibshirani e J. Friedman [@hastie2009, Capitolo 14] trattano i k-means, il clustering gerarchico e la statistica gap, con molti esempi. C. Bishop [@bishop2006, Capitolo 9] deriva i k-means come limite dell'algoritmo EM per le misture. J. Kleinberg e É. Tardos [@kleinberg2006, Sezione 4.7] dimostrano che il collegamento singolo massimizza la spaziatura, con l'albero ricoprente minimo.
