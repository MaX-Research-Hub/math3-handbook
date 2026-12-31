---
title: Note
source: content/D3-graph-theory/02-general-matchings/notes.md
source_hash: "e9255cf8"
translator: agent
reviewed_by: ""
---

## Storia

J. Petersen dimostrò nel 1891 che un grafo cubico senza ponti ha un accoppiamento perfetto. W. T. Tutte trovò la condizione per tutti i grafi nel 1947, con una dimostrazione che usa i pfaffiani [@tutte1947]. C. Berge dimostrò il teorema sui cammini aumentanti nel 1957 [@berge1957] e la formula per $\nu(G)$ nel 1958 [@berge1958]. T. Gallai dimostrò le identità della @sec:gmat-gallai-identities nel 1959 [@gallai1959]. Nel 1963 e nel 1964 dimostrò il suo lemma e il teorema strutturale [@gallai1964]. J. Edmonds trovò la stessa struttura dall'altra parte nel 1965, con il suo algoritmo [@edmonds1965]. Quell'articolo propose anche di chiamare buono un algoritmo il cui tempo è al più un polinomio nella dimensione dei dati.

I. Anderson diede la dimostrazione del teorema di Tutte con il teorema di Hall nel 1971 [@anderson1971]. L. Lovász dimostrò il teorema delle orecchie per i grafi fattor-critici nel 1972 [@lovasz1972], e la dimostrazione del teorema di Tutte nella @sec:gmat-tutte è anch'essa sua. S. Micali e V. V. Vazirani trovarono un algoritmo con tempo proporzionale a $\sqrt{n}\, m$ nel 1980 [@micali1980]. L. Lovász e M. D. Plummer raccolsero la teoria nel loro libro del 1986 [@lovasz1986].

## Dove porta

Il Capitolo 3 usa il teorema di Tutte per gli $f$-fattori e i grafi regolari. Il Capitolo 10 ritorna alla matrice di Tutte dell'@exr:gmat-tutte-matrix. D12 Algoritmi analizza il tempo dell'algoritmo dei fiori e degli algoritmi più veloci. C7 Ottimizzazione combinatoria tratta gli accoppiamenti pesati e il politopo degli accoppiamenti, dove i fiori appaiono come disuguaglianze.

## Altri libri

[@diestel2017, Capitolo 2] dimostra il teorema di Tutte, il teorema di Gallai-Edmonds e il teorema delle orecchie in forma breve. [@west2001, Capitolo 3] è più lento, con l'algoritmo dei fiori in dettaglio e molti esercizi. [@lovasz1986] è il libro di riferimento sugli accoppiamenti. [@schrijver2005, Capitoli 24 e 25] tratta gli algoritmi e il punto di vista dei poliedri.
