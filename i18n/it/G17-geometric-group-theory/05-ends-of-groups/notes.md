---
title: Note
source: content/G17-geometric-group-theory/05-ends-of-groups/notes.md
source_hash: "d894d9fd"
translator: agent
reviewed_by: ""
---

## Storia

Freudenthal definì le estremità di uno spazio topologico nel 1931 e studiò le estremità dei gruppi topologici [@freudenthal1931]. Hopf trattò i gruppi discreti che agiscono su spazi in un articolo del 1943 [@hopf1943]. Stallings dimostrò il teorema strutturale per i gruppi con più di un'estremità, prima per i gruppi senza torsione [@stallings1968] e poi per tutti i gruppi finitamente generati [@stallings1971].

Dunwoody trovò la dimostrazione mediante tagli annidati e la estese ai grafi che non sono grafi di Cayley [@dunwoody1982]. La dimostrazione breve del @thm:gend-nested, con il minor numero di intersezioni, è dovuta a Krön [@kron2010]. Risale al suo lavoro con Dunwoody sui tagli che rimuovono vertici. Nelle Sezioni 5.5 e 5.6 seguiamo il suo articolo, che attribuisce la dimostrazione breve del @lem:gend-finitely-many a Thomassen e Woess. Per l'albero Krön usa blocchi di vertici, mentre noi usiamo classi di tagli. Wall congetturò nel 1971 che tutti i gruppi finitamente generati sono accessibili [@wall1971]. Dunwoody lo dimostrò per i gruppi finitamente presentati [@dunwoody1985] e trovò un controesempio per il caso generale [@dunwoody1993].

## Dove porta

Il Capitolo 6 legge la struttura di $G$ dall'albero del @thm:gend-structure-tree e dimostra il teorema di Stallings. Il Capitolo 4 costruisce un bordo per i gruppi iperbolici, più fine dello spazio delle estremità. D3 tratta i tagli nei grafi finiti, D12 tratta i flussi e G27 studia gli insiemi di Cantor.

## Altri libri

Bridson e Haefliger trattano gli estremi in [@bridsonhaefliger1999, Capitolo I.8], Löh in [@loh2017, Capitolo 8] e Druţu e Kapovich in [@drutukapovich2018, Capitoli 9 e 20].

Mathlib ha le estremità di un grafo come `SimpleGraph.end` [@mathlib2026], e `SimpleGraph.nonempty_ends_of_infinite` è una parte della @prop:gend-topology. Non vi abbiamo trovato né tagli annidati né alberi strutturali.
