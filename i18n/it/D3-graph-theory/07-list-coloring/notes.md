---
title: Note
source: content/D3-graph-theory/07-list-coloring/notes.md
source_hash: "ed51680e"
translator: agent
reviewed_by: ""
---

## Storia

V. G. Vizing introdusse le colorazioni con liste nel 1976 [@vizing1976], e P. Erdős, A. L. Rubin e H. Taylor le studiarono indipendentemente nel 1979 [@erdos1979]. Erdős, Rubin e Taylor caratterizzarono i grafi 2-selezionabili, dimostrarono che $K_{m,m}$ con $m = \binom{2k-1}{k}$ non è $k$-selezionabile e determinarono i grafi selezionabili per grado. Chiesero inoltre se ogni grafo planare sia 5-selezionabile e se esista un grafo planare non 4-selezionabile. C. Thomassen rispose alla prima domanda nel 1994 con la dimostrazione della @sec:lcol-thomassen [@thomassen1994], e M. Voigt rispose alla seconda nel 1993 con un grafo di 238 vertici [@voigt1993]. S. Gutner trovò esempi più piccoli e mostrò che decidere la 4-selezionabilità dei grafi planari è difficile [@gutner1996]. J. Kratochvíl e Zs. Tuza osservarono la stima per i grafi planari privi di triangoli [@kratochvil1994].

N. Alon e M. Tarsi dimostrarono il loro teorema nel 1992 con un metodo basato su polinomi [@alon1992]. In seguito Alon diede a questo metodo la forma del Nullstellensatz combinatorio. J. H. Dinitz pose la sua domanda sulle matrici nel 1979, e F. Galvin la risolse nel 1995 [@galvin1995]. La dimostrazione di Galvin unisce il metodo del nucleo, che proviene dalla teoria dei giochi e dagli studi sui grafi perfetti, con gli accoppiamenti stabili di D. Gale e L. S. Shapley [@gale1962].

## Dove porta

La congettura delle colorazioni con liste è ancora aperta. J. Kahn dimostrò che $\operatorname{ch}'(G) = (1 + o(1)) \Delta(G)$ con i metodi di D4 Metodo probabilistico. Il Capitolo 9 studia i tornei e i loro nuclei, e il Capitolo 12 dimostra i fatti sulle triangolazioni piane e sui sistemi di rotazione che la @sec:lcol-thomassen usa.

## Altri libri

[@west2001, Sezione 8.4] tratta le colorazioni con liste e la selezionabilità con molti esercizi. [@diestel2017, Sezione 5.4] dimostra il teorema di Thomassen e il teorema di Galvin con i nuclei, come fa questo capitolo. [@bondy2008, Sezione 14.5] tratta le colorazioni con liste.
