---
title: Note
source: content/D3-graph-theory/05-vertex-coloring/notes.md
source_hash: "95df9521"
translator: agent
reviewed_by: ""
---

## Storia

R. L. Brooks dimostrò il suo teorema nel 1941 [@brooks1941], e L. Lovász diede la breve dimostrazione della Sezione 5.2 nel 1975 [@lovasz1975]. G. Szekeres e H. S. Wilf dimostrarono la stima con i gradi minimi dei sottografi nel 1968 [@szekeres1968]. A. A. Zykov costruì grafi privi di triangoli con numero cromatico arbitrario nel 1949 [@zykov1949], e J. Mycielski diede la sua costruzione più semplice nel 1955 [@mycielski1955]. P. Erdős dimostrò l'esistenza di grafi con calibro grande e numero cromatico grande nel 1959 [@erdos1959].

G. A. Dirac introdusse i grafi critici nel 1952 [@dirac1952b]. T. Gallai studiò i loro vertici di grado basso nel 1963 [@gallai1963], e G. Hajós diede la sua costruzione nel 1961 [@hajos1961]. G. D. Birkhoff introdusse il polinomio cromatico nel 1912 [@birkhoff1912], con in mente il problema dei quattro colori. K. Appel e W. Haken dimostrarono il teorema dei quattro colori con un elaboratore nel 1977 [@appel1977]. R. Stanley trovò il significato del valore in $-1$ nel 1973 [@stanley1973].

C. Berge introdusse i grafi perfetti e formulò le sue due congetture nel 1961 [@berge1961]. Lovász dimostrò la prima nel 1972 [@lovasz1972b]. La seconda, il teorema forte dei grafi perfetti, fu dimostrata nel 2006 da M. Chudnovsky, N. Robertson, P. Seymour e R. Thomas [@chudnovsky2006]. Dirac dimostrò il suo lemma sui vertici simpliciali nel 1961 [@dirac1961], e D. J. Rose, R. E. Tarjan e G. S. Lueker diedero la visita in ampiezza lessicografica nel 1976 [@rose1976].

## Dove porta

Il Capitolo 6 colora gli archi, il Capitolo 7 assegna a ogni vertice una sua lista di colori, e il Capitolo 8 collega le colorazioni ai numeri estremali. Il Capitolo 10 stima $\chi(G)$ con gli autovalori della matrice di adiacenza, e il Capitolo 12 ritorna al teorema dei quattro colori e alle colorazioni delle superfici. D4 Metodo probabilistico sviluppa il grafo casuale $\mathcal{G}(n, p)$ ben oltre la Sezione 5.4. D10 Teoria strutturale dei grafi tratta i grafi perfetti e il teorema forte dei grafi perfetti. Il polinomio cromatico è un caso particolare del polinomio di Tutte di un matroide, che D13 studia.

## Altri libri

[@west2001, Sezioni 5.1-5.3 e 8.1] tratta questo capitolo con molti esercizi, inclusi grafi cordali e grafi perfetti. [@diestel2017, Sezioni 5.2 e 5.5] dimostra il teorema di Brooks e il teorema dei grafi perfetti in forma breve. [@bondy2008, Capitoli 14 e 15] tratta i grafi critici, la costruzione di Hajós e il polinomio cromatico. [@alon2016, Capitolo 3] dà il teorema di Erdős sul calibro come primo esempio del metodo di eliminazione.
