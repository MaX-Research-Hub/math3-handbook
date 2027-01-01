---
title: Note
source: content/C5-data-analysis/03-pca/notes.md
source_hash: "3ed7a906"
translator: agent
reviewed_by: ""
---

## Storia

K. Pearson adattò rette e piani di miglior approssimazione a punti nel 1901 [@pearson1901], e H. Hotelling derivò le componenti principali dalla matrice di covarianza nel 1933 [@hotelling1933]. C. Eckart e G. Young dimostrarono la migliore approssimazione di rango inferiore nella norma di Frobenius nel 1936 [@eckart1936]. J. von Neumann caratterizzò le norme unitariamente invarianti con funzioni di gauge simmetriche nel 1937 [@vonneumann1937]. K. Fan trovò la forma massima delle somme di autovalori [@fan1951], e L. Mirsky estese il teorema di Eckart e Young a tutte le norme unitariamente invarianti nel 1960 [@mirsky1960].

Le regole sul numero di componenti derivarono dalla psicologia. H. Kaiser propose la sua regola nel 1960 [@kaiser1960], J. Horn propose l'analisi parallela nel 1965 [@horn1965], e R. Cattell diede il nome allo scree plot nel 1966 [@cattell1966]. C. Davis e W. Kahan dimostrarono il teorema $\sin \Theta$ nel 1970 [@davis1970], e B. Efron introdusse il bootstrap nel 1979 [@efron1979].

I. Schoenberg caratterizzò le matrici di distanze euclidee nel 1935 [@schoenberg1935], e G. Young e A. Householder diedero il test con la doppia centratura nel 1938 [@younghouseholder1938]. W. Torgerson ne fece un metodo di psicologia nel 1952 [@torgerson1952]. J. Gower mostrò nel 1966 che esso fornisce le componenti principali quando le distanze provengono da punti, e lo chiamò analisi delle coordinate principali [@gower1966]. K. Gabriel introdusse il biplot nel 1971 [@gabriel1971]. M. Tipping e C. Bishop diedero il modello probabilistico nel 1999 [@tipping1999]. Il libro di I. Jolliffe è l'esposizione standard dell'intero argomento [@jolliffe2002].

## Dove porta

Il Capitolo 4 di questo volume usa le direzioni principali per leggere la regressione ridge come contrazione lungo di esse. Il Capitolo 12 completa una matrice di rango basso a partire da pochi dei suoi elementi, con la norma nucleare del @cor:eym-nuclear come sostituto convesso del rango. Scompone anche una matrice di dati in una parte di rango basso e una parte sparsa di errori grossolani. C4, Capitolo 12, studia in generale i problemi non convessi benigni della @sec:eym-choose. Il volume C12 Matematica dell'apprendimento automatico approfondisce le componenti principali, per esempio con i kernel, e C30 Analisi topologica dei dati incontra di nuovo lo scaling classico.

## Altri libri

I. Jolliffe [@jolliffe2002] tratta le componenti principali in profondità, con molti esempi applicativi, e I. Jolliffe e J. Cadima [@jolliffe2016] forniscono una breve rassegna moderna. T. Hastie, R. Tibshirani e J. Friedman [@hastie2009, Capitolo 14] trattano insieme le componenti principali, lo scaling multidimensionale e l'analisi delle componenti indipendenti. R. Horn e C. Johnson [@hornjohnson2013] dimostrano il teorema di von Neumann sulle norme unitariamente invarianti. G. Stewart [@stewart1993] racconta la storia iniziale della SVD e del teorema di approssimazione di Schmidt, Eckart e Young.
