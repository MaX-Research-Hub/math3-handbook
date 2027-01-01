---
title: Note
source: content/C5-data-analysis/12-matrix-completion/notes.md
source_hash: "d130ab54"
translator: agent
reviewed_by: ""
---

## Cenni storici

J. von Neumann dimostrò la disuguaglianza sulla traccia nel 1937, in un articolo sulle norme unitariamente invarianti delle matrici, che comprendono la norma nucleare [@vonneumann1937]. M. Fazel dimostrò nella sua tesi del 2002 che la norma nucleare è l'inviluppo convesso del rango sulla palla spettrale, e la usò come euristica per problemi di rango minimo [@fazel2002]. N. Srebro, J. Rennie e T. Jaakkola penalizzarono nel 2004 i fattori di una matrice di valutazioni con la norma traccia, nella forma variazionale del @thm:mcp-variational [@srebro2005].

E. Candès e B. Recht dimostrarono nel 2009 che la minimizzazione della norma nucleare completa una matrice incoerente da pochi elementi casuali [@candes2009]. E. Candès e T. Tao migliorarono il conto dei campioni e mostrarono che è vicino al minimo possibile [@candes2010]. B. Recht diede la dimostrazione breve alla base del @thm:mcp-recovery nel 2011 [@recht2011]. J.-F. Cai, E. Candès e Z. Shen introdussero la soglia sui valori singolari come algoritmo per il completamento [@caicandesshen2010], e R. Mazumder, T. Hastie e R. Tibshirani introdussero soft-impute con il suo percorso di penalità [@mazumder2010].

Il premio Netflix del 2006-2009 chiedeva un migliore completamento di una matrice di circa 100 milioni di valutazioni. I vincitori usarono modelli fattorizzati adattati per minimi quadrati alternati e per passi di gradiente, che Y. Koren, R. Bell e C. Volinsky descrivono [@koren2009]. E. Candès, X. Li, Y. Ma e J. Wright dimostrarono nel 2011 che si possono ricostruire una parte di rango basso e una parte sparsa [@candes2011]. R. Ge, J. Lee e T. Ma mostrarono nel 2016 che un problema fattorizzato di completamento non ha minimi locali spuri [@ge2016].

## Dove porta

Il volume C12 Matematica dell'apprendimento automatico studia i modelli fattorizzati delle valutazioni e si chiede perché la discesa del gradiente sui fattori trovi soluzioni di norma nucleare piccola senza alcuna penalità. Il volume C26 Algebra lineare numerica randomizzata calcola con gli sketch le grandi SVD che servono a soft-impute. Il volume C4 Ottimizzazione fornisce gli operatori prossimali e il metodo delle direzioni alternate che questo capitolo utilizza.

## Altri libri

M. Wainwright [@wainwright2019] tratta la stima di matrici di rango basso con la norma nucleare, con stime dell'errore in presenza di rumore e di campioni casuali. R. Vershynin [@vershynin2018] dimostra una stima per il completamento di matrici a partire dalla concentrazione di matrici aleatorie. T. Hastie, R. Tibshirani e J. Friedman [@hastie2009] collocano la decomposizione ai valori singolari e i suoi usi tra gli altri metodi di apprendimento statistico.
