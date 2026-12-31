---
title: Note
source: content/D3-graph-theory/03-factors/notes.md
source_hash: "61cb8025"
translator: agent
reviewed_by: ""
---

## Storia

J. Petersen scrisse il primo articolo sui fattori nel 1891 [@petersen1891]. Dimostrò che un grafo regolare di grado pari è 2-fattorizzabile e che un grafo cubico privo di ponti ha un 1-fattore. Un esempio di Sylvester mostra che la condizione sui ponti è necessaria. D. Kőnig dimostrò nel 1916 che i grafi bipartiti regolari sono 1-fattorizzabili [@konig1916]. La decomposizione di Walecki di $K_{2k+1}$ in cicli hamiltoniani apparve nel libro ricreativo di É. Lucas nel 1883 [@lucas1883].

T. Schönberger dimostrò nel 1934 che un accoppiamento perfetto di un grafo cubico privo di ponti può evitare due archi scelti a piacere [@schonberger1934], e J. Plesník estese il risultato ai grafi regolari nel 1972 [@plesnik1972]. W. T. Tutte dimostrò il teorema dell'$f$-fattore nel 1952 [@tutte1952], e nel 1954 lo dedusse dal suo teorema sugli accoppiamenti perfetti con il gadget della @sec:fctr-f-factor [@tutte1954]. P. Erdős e T. Gallai trovarono la loro condizione sulle successioni di gradi nel 1960 [@erdos1960]. D. P. Sumner [@sumner1974] e M. Las Vergnas [@lasvergnas1975] dimostrarono indipendentemente il teorema sui grafi privi di artigli.

## Dove porta

Il Capitolo 4 chiede quando un 2-fattore può essere un singolo ciclo, cioè un ciclo hamiltoniano. Il Capitolo 6 tratta le 1-fattorizzazioni come colorazioni degli archi, dimostra che il grafo di Petersen non ne ammette nessuna e introduce gli snark, grafi cubici privi di ponti che non sono 1-fattorizzabili. D19 Disegni e decomposizioni costruisce in molti modi 1-fattorizzazioni e decomposizioni hamiltoniane di grafi completi, e le collega ai disegni a blocchi. I teoremi sui fattori con condizioni su gradi, tenacità o spettri costituiscono un campo attivo di ricerca.

## Altri libri

[@lovasz1986, Capitolo 10] dimostra con cura il teorema dell'$f$-fattore e i teoremi affini. [@akiyama2011] è un libro sui fattori, con molti risultati sui grafi regolari e sulle condizioni sui gradi. [@west2001, Sezione 3.3] tratta i teoremi di Petersen e il gadget dell'$f$-fattore a un ritmo più lento, e [@diestel2017, Capitolo 2] dà i teoremi principali in forma breve.
