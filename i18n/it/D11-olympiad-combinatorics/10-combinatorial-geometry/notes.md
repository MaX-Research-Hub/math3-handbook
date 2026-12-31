---
title: Note
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/notes.md
source_hash: "e4677f65"
translator: agent
reviewed_by: ""
---

## Storia

E. Klein si chiese all'inizio degli anni Trenta se molti punti in posizione generale debbano contenere i vertici di un poligono convesso con $n$ vertici. Dimostrò che cinque punti contengono un quadrilatero convesso. P. Erdős e G. Szekeres risposero alla sua domanda nel 1935, e il loro articolo riporta che E. Makai aveva dimostrato che nove punti contengono un pentagono convesso [@erdos1935]. La prima pubblicazione della dimostrazione del caso di nove punti è dovuta a J. D. Kalbfleisch, J. G. Kalbfleisch e R. G. Stanton [@kalbfleisch1970], ed è l'@exr:cgeo-pentagon-nine.

La catena monotona dell'@alg:cgeo-hull è dovuta ad A. M. Andrew, che la pubblicò nel 1979 come variante di un metodo precedente che ordina i punti per angolo [@andrew1979]. Ha bisogno solo del segno dell'@eq:cgeo-cross, quindi con coordinate intere non produce errori di arrotondamento.

V. Klee si chiese nel 1973 quante guardie servano in una galleria d'arte con $n$ vertici. V. Chvátal dimostrò due anni dopo che $\lfloor n/3 \rfloor$ guardie sono sempre sufficienti [@chvatal1975]. La sua dimostrazione tagliava il poligono con cura. S. Fisk trovò la dimostrazione con tre colori nel 1978: occupa una pagina della rivista [@fisk1978].

G. Pick pubblicò la sua formula per l'area di un poligono a vertici interi a Praga nel 1899 [@pick1899]. J. E. Reeve mostrò nel 1957 che nessuna formula analoga vale per i poliedri a vertici interi nello spazio, con i tetraedri dell'@exr:cgeo-reeve, e trovò una formula che conta anche i punti di una griglia più fitta [@reeve1957].

Tre problemi del capitolo vengono dalle Olimpiadi Internazionali di Matematica. Il 2006-gono della @prop:cgeo-isosceles è il Problema 2 delle XLVII Olimpiadi, tenutesi a Lubiana nel 2006 [@imo2006]. Il mulino a vento della @prop:cgeo-windmill è il Problema 2 delle LII Olimpiadi, tenutesi ad Amsterdam nel 2011 [@imo2011]. I punti rossi e blu della @prop:cgeo-colombian sono il Problema 2 delle LIV Olimpiadi, tenutesi a Santa Marta nel 2013 [@imo2013].

## Dove porta

G26, Geometria convessa, studia gli insiemi convessi in tutte le dimensioni: i teoremi di Helly, Radon e Carathéodory, i poliedri e i volumi di somme di corpi convessi. D13 conta le regioni determinate da rette e iperpiani con il polinomio caratteristico, che dà la @prop:cgeo-bounded e la sua forma in dimensioni superiori. D23 stima dall'alto il numero di incidenze tra punti e rette con il teorema di Szemerédi-Trotter e il lemma degli incroci, gli strumenti che danno anche una stima dall'alto del numero di rette dimezzanti dell'@exr:cgeo-halving-count. D12 dimostra che l'ordinamento richiede circa $n \log_2 n$ confronti, e che l'inviluppo convesso ne richiede altrettanti, poiché un algoritmo per l'inviluppo convesso può ordinare numeri collocati su una parabola.

La domanda di Klein è ancora aperta. Erdős e Szekeres congetturarono che $2^{n-2} + 1$ punti in posizione generale contengano sempre un poligono convesso con $n$ vertici. A. Suk dimostrò nel 2017 che $2^{n + o(n)}$ punti sono sufficienti, e D23 racconta questa parte della storia.

## Altri libri

[@engel1998] contiene capitoli sul principio dell'estremo e sugli invarianti, con molti problemi su punti, rette e poligoni. [@zeitz2017] tratta l'inviluppo convesso e la retta che ruota come strumenti di risoluzione di problemi, con diversi problemi olimpici di geometria per cui bastano le due parti di una retta.
