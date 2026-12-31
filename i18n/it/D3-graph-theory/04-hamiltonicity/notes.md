---
title: Note
source: content/D3-graph-theory/04-hamiltonicity/notes.md
source_hash: "bb988aff"
translator: agent
reviewed_by: ""
---

## Cenni storici

W. R. Hamilton inventò il gioco icosiano nel 1857 e T. P. Kirkman studiò circa nello stesso periodo i cicli attraverso tutti i vertici dei poliedri. A. S. Herschel descrisse il grafo della @fig:ham-opening nel 1862. G. A. Dirac dimostrò la sua condizione sul grado nel 1952 [@dirac1952] e O. Ore la indebolì a coppie di vertici non adiacenti nel 1960 [@ore1960]. L. Pósa trovò una condizione sulla successione dei gradi nel 1962 [@posa1962] e V. Chvátal trovò la migliore condizione di questo tipo nel 1972 [@chvatal1972b]. J. A. Bondy e V. Chvátal introdussero la chiusura nel 1976 e dimostrarono che essa unifica queste condizioni [@bondy1976]. Chvátal e P. Erdős pubblicarono il loro teorema sulla connettività e l'indipendenza nel 1972, in un articolo di tre pagine [@chvatal1972].

Chvátal introdusse la tenacità nel 1973 e formulò la sua congettura nello stesso articolo [@chvatal1973]. D. Bauer, H. J. Broersma e H. J. Veldman trovarono nel 2000 grafi con tenacità vicina a $9/4$ privi di ciclo hamiltoniano [@bauer2000]. W. T. Tutte confutò la congettura di Tait nel 1946 [@tutte1946] ed E. Grinberg trovò la sua formula nel 1968 [@grinberg1968]. R. Bellman e, in modo indipendente, M. Held e R. M. Karp diedero la programmazione dinamica sui sottoinsiemi nel 1962 [@bellman1962; @held1962]. Karp inserì il problema del ciclo hamiltoniano nella sua lista di problemi NP-completi nel 1972 [@karp1972]. Pósa introdusse le rotazioni per i grafi casuali nel 1976 [@posa1976].

## Sviluppi

Il Capitolo 5 passa alle colorazioni e il Capitolo 9 dimostra che ogni torneo forte ha un ciclo hamiltoniano. D12 Algoritmi e D14 Complessità computazionale dimostrano che il problema del ciclo hamiltoniano è NP-completo. C7 Ottimizzazione combinatoria tratta il problema del commesso viaggiatore, la versione pesata del problema. I grafi casuali diventano hamiltoniani nel momento in cui il loro grado minimo raggiunge 2, un risultato nato dalle rotazioni di Pósa. La congettura di Chvátal sulla tenacità è ancora aperta.

## Altri libri

[@bondy2008, Capitolo 18] tratta a fondo la chiusura, il teorema di Chvátal-Erdős e la tenacità. [@west2001, Sezione 7.2] presenta le condizioni di Ore e Chvátal con molti esercizi. [@diestel2017, Capitolo 10] dimostra in forma breve il teorema di Chvátal-Erdős e la condizione di Chvátal sul grado.
