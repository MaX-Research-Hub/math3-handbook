---
title: Note
source: content/G17-geometric-group-theory/01-cayley-graphs/notes.md
source_hash: "a42d482b"
translator: agent
reviewed_by: ""
---

## Storia

Cayley disegnò nel 1878 il grafo di un gruppo finito, con un tipo di linea per ogni generatore [@cayley1878]. Dehn usò questo grafo per i gruppi infiniti. Nel 1911 pose il problema della parola per i gruppi con generatori e relazioni [@dehn1911]. Novikov nel 1955 e Boone nel 1959 diedero presentazioni finite con un problema della parola irrisolvibile [@novikov1955; @boone1959]. Sabidussi riconobbe i grafi di Cayley per la loro simmetria nel 1958 [@sabidussi1958].

Malcev dimostrò nel 1940 che i gruppi di matrici finitamente generati sono residualmente finiti e hopfiani [@malcev1940]. Il suo ragionamento dà il @thm:wmet-malcev. Hopf aveva chiesto l'esistenza di un gruppo finitamente generato che non sia hopfiano. I primi esempi, di B. H. Neumann e di Higman, arrivarono intorno al 1950. Nel 1962 Baumslag e Solitar trovarono esempi con un solo relatore [@baumslagsolitar1962]. Il metodo delle due ricerche nel @thm:wmet-mckinsey è spesso attribuito a McKinsey, che lo usò nel 1943 per classi di algebre [@mckinsey1943]. Per i gruppi, Dyson e Mostowski lo scrissero negli anni sessanta. Linton e Nyberg-Brodda raccontano questa storia con le sue fonti [@lintonnybergbrodda2025, Capitolo 1].

## Dove porta

Il Capitolo 2 sostituisce il rapporto limitato tra due metriche delle parole con la quasi-isometria. Il Capitolo 3 studia la crescita di $b(n)$, e il Capitolo 4 i gruppi con una funzione di Dehn lineare. Il Capitolo 6 mostra che $L_2$ non è finitamente presentato, e trova forme normali per tutti i gruppi $BS(m, n)$. Nel Capitolo 11 i dischi del complesso di Cayley diventano cubi. F5 ha la teoria delle funzioni calcolabili dietro il @thm:wmet-word-problem, e G12 tratta il gruppo di Heisenberg con elementi reali.

## Altri libri

Löh tratta generatori, grafi di Cayley e quasi-isometrie con molti esercizi [@loh2017, Capitoli 2, 3 e 5]. Druţu e Kapovich trattano le presentazioni finite, le aree e la finitezza residuale, e poi la distorsione [@drutukapovich2018, Capitoli 7 e 8]. Bridson e Haefliger usano il complesso di Cayley e la funzione di Dehn per gruppi che agiscono su spazi [@bridsonhaefliger1999, Capitolo I.8].

In Mathlib [@mathlib2026] il grafo di Cayley semplice è `SimpleGraph.mulCayley`. I gruppi finitamente presentati sono `Group.IsFinitelyPresented`, e i gruppi residualmente finiti sono `Group.ResiduallyFinite`. La Parte 1 del @thm:wmet-finite-index è `Subgroup.fg_of_index_ne_zero`. La relazione `Subgroup.Commensurable` confronta due sottogruppi di un gruppo, quindi è più ristretta della @def:wmet-commensurable. La lunghezza delle parole è `Group.Generators.wordLength`, e `Group.Generators.normedGroup` dà la metrica delle parole. Non abbiamo trovato lì un complesso di Cayley, una funzione di Dehn o un gruppo hopfiano.
