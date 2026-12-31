---
title: Note
source: content/G12-lie-groups/04-lie-correspondence/notes.md
source_hash: "f570955f"
translator: agent
reviewed_by: ""
---

## Storia

Lie lavorava con trasformazioni infinitesime e con gruppi vicino all'elemento neutro [@lie1888]. Schreier studiò i gruppi continui astratti e costruì il gruppo di rivestimento universale [@schreier1925]. Nello stesso anno Weyl passò da un gruppo compatto a uno complesso per le rappresentazioni dei gruppi semisemplici [@weyl1925]. La trattazione di Cartan del 1930 considera i gruppi di Lie come oggetti globali [@cartan1930]. Il libro di Chevalley del 1946 contiene la corrispondenza per le varietà [@chevalley1946].

Nel 1936 Birkhoff dimostrò che il quoziente del gruppo di Heisenberg per un sottogruppo centrale ciclico infinito non è isomorfo a un gruppo lineare [@birkhoff1936]. L'@exr:lcor-heisenberg-not-matrix lo dimostra. L'@exr:lcor-solvable-subgroups è una parte della Proposizione 4.3 di un articolo esplicativo di Witte, che per questo risultato cita un libro di Hochschild [@witte2001]. Il teorema di Ado è degli stessi anni. Non abbiamo visto i suoi articoli, ma [@jacobson1962] contiene una dimostrazione.

## La fisica

Il gruppo $SL(2, \mathbb{C})$ agisce sullo spazio della relatività ristretta per la parte 5 del @thm:lcor-low-rank. Gli elementi di $\mathbb{C}^2$ su cui agisce si chiamano spinori, e cambiano segno dopo un giro completo. Il Capitolo 14 tratta lo spin nella meccanica quantistica.

## Altri libri

[@lee2013, Capitoli 19-21] usa le foglie della distribuzione per il @thm:lcor-subgroup. [@hall2015, Capitoli 3 e 5] si limita ai gruppi di matrici. [@knapp2023, Capitolo I] tratta i gruppi di Lie generali e i rivestimenti, e [@chevalley1946, Capitolo IV] è la prima trattazione per le varietà.

Mathlib contiene le applicazioni di rivestimento in `Mathlib/Topology/Covering`, e il gruppo di spin di una forma quadratica come `spinGroup` [@mathlib2026].
