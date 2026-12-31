---
title: Note
source: content/D3-graph-theory/06-edge-coloring/notes.md
source_hash: "0f60ec22"
translator: agent
reviewed_by: ""
---

## Storia

P. G. Tait collegò le colorazioni degli archi dei grafi cubici al problema dei quattro colori nel 1880 [@tait1880]. J. Petersen diede il suo grafo nel 1898 come un grafo cubico senza ponti che non ha 1-fattorizzazione [@petersen1898]. D. Kőnig dimostrò il teorema della colorazione degli archi per i grafi bipartiti nel 1916 [@konig1916], passando per i grafi bipartiti regolari. C. E. Shannon dimostrò la sua stima per i multigrafi nel 1949 [@shannon1949], per la colorazione dei cavi.

V. G. Vizing dimostrò entrambe le sue stime nel 1964 [@vizing1964]. La dimostrazione con i ventagli, in forma di algoritmo con tempo di esecuzione $O(mn)$, è di J. Misra e D. Gries, del 1992 [@misra1992]. I. Holyer dimostrò nel 1981 che decidere tra le due classi è NP-completo, anche per i grafi cubici [@holyer1981]. R. Isaacs costruì le prime famiglie infinite di snark nel 1975 [@isaacs1975]. K. Appel e W. Haken dimostrarono il teorema dei quattro colori nel 1977 [@appel1977], e N. Robertson, D. Sanders, P. Seymour e R. Thomas diedero una dimostrazione più breve nel 1997 [@robertson1997]. Entrambe le dimostrazioni usano un computer.

## Dove porta

Il Capitolo 7 assegna a ogni arco una sua lista di colori e dimostra il teorema di Galvin, che estende il teorema di Kőnig alle liste. Il Capitolo 12 ritorna al teorema dei quattro colori e alle colorazioni di Tait dei grafi piani. D19 Disegni e decomposizioni studia le 1-fattorizzazioni dei grafi completi, che sono le colorazioni degli archi di $K_{2n}$ con $2n - 1$ colori.

## Altri libri

[@west2001, Sezione 7.1] tratta i grafi delle linee, il teorema di Kőnig, il teorema di Vizing e la stima di Shannon con molti esercizi. [@diestel2017, Sezione 5.3] dimostra i teoremi di Kőnig e Vizing in forma breve. [@bondy2008, Capitolo 17] tratta le colorazioni degli archi e dimostra il teorema di Vizing con i ventagli.
