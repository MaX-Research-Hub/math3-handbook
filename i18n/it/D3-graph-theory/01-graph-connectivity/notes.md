---
title: Note
source: content/D3-graph-theory/01-graph-connectivity/notes.md
source_hash: "d77e2777"
translator: agent
reviewed_by: ""
---

## Storia

K. Menger dimostrò il suo teorema nel 1927, come lemma nella teoria delle curve [@menger1927]. La sua dimostrazione dava per scontato il caso dei grafi bipartiti, e D. Kőnig dimostrò quel caso nel 1931 [@konig1931]. H. Whitney dimostrò la disuguaglianza $\kappa \le \kappa' \le \delta$ e la forma del teorema di Menger per i grafi $k$-connessi nel 1932 [@whitney1932]. In un altro articolo dello stesso anno descrisse i grafi 2-connessi con le decomposizioni in orecchie. H. E. Robbins dimostrò nel 1939 che i grafi hanno un'orientazione forte esattamente quando sono connessi e privi di ponti [@robbins1939]. G. A. Dirac dimostrò nel 1960 che $k$ vertici di un grafo $k$-connesso appartengono a un ciclo comune [@dirac1960].

W. T. Tutte dimostrò il teorema delle ruote nel 1961 [@tutte1961], e R. Halin trovò il vertice di grado $k$ in un grafo minimalmente $k$-connesso nel 1969 [@halin1969]. W. Mader dimostrò nel 1972 che un grado medio elevato obbliga ad avere un sottografo altamente connesso [@mader1972]. Nello stesso anno R. E. Tarjan trovò i blocchi in tempo lineare con i punti bassi di una visita in profondità [@tarjan1972]. C. Thomassen dimostrò il lemma sugli archi contraibili nel 1980 e lo usò per una dimostrazione breve del teorema di Kuratowski [@thomassen1980]. F. Göring diede una dimostrazione breve del teorema di Menger nel 2000 [@goring2000].

## Dove porta

Il Capitolo 2 costruisce i grafi fattor-critici a partire da orecchie dispari, con il metodo della @sec:kcon-ears. Il Capitolo 9 dimostra di nuovo il teorema di Robbins. C7 Ottimizzazione combinatoria dimostra il teorema del flusso massimo e taglio minimo, e i cammini aumentanti della @sec:kcon-directed sono il suo caso con capacità unitarie. Il Capitolo 12 usa il @thm:kcon-contractible-edge per la dimostrazione di Kuratowski di Thomassen. D10 prosegue con i minori e le decomposizioni ad albero.

## Altri libri

[@diestel2017, Capitolo 3] tratta gran parte di questo capitolo più a fondo, con la dimostrazione di Göring. [@west2001, Capitolo 4] è più lento, con molti esercizi su $\kappa$ e $\kappa'$. [@bondy2008, Capitolo 5] tratta i blocchi e le decomposizioni in orecchie, e [@bondy2008, Capitolo 9] tratta il teorema di Menger e le sue forme.
